[← 8. Разработка](Разработка) | [На главную](Home)

# JA2 1.13 / Ja2_AI — Система подкреплений: подробный анализ кода, аудит багов и предложение по переработке

В этой статье подробно разобрано, как в `Ja2_AI` на данный момент устроена система подкреплений во всех игровых режимах: **автобой (Auto-Resolve)**, **стратегический старт боя (атака и оборона)**, **активный тактический бой**, **ручной вызов через радиста (тактика и стратегическая карта)**, **мобильное ополчение** и **стратегический ИИ Королевы**.

- **Часть I** — понятный справочник текущих механик и параметров `Ja2_Options.INI` (со сверкой значений по умолчанию в C++ и реальных конфигов из `Gamedir`).
- **Часть II** — подтверждённый аудит багов и противоречий в исходном коде с точными файлами и строками.
- **Часть III** — предложение по очистке архитектуры, приведению правил к единому стандарту и добавлению новых понятных INI-опций.

---

## Часть I — Как подкрепления работают сейчас

### 1. Обзор архитектуры (почему в коде путаница)

Логика подкреплений не сосредоточена в одном модуле — она размазана по **семи пересекающимся слоям**, дописывавшимся разными авторами поверх ванильной JA2, 1.13, HAM, STOMP, Flugente и `Ja2_AI`:

```mermaid
flowchart TD
    INI["Ja2_Options.INI (GameSettings.cpp)"]
    DIR["MilitiaSquads.cpp::GenerateDirectionInfos<br/>+ CheckStandardConditionsForDirection"]
    ALLOW["Reinforcement.cpp::AllowReinforceSector"]

    AR["1. Автобой (Auto-Resolve)<br/>(Auto Resolve.cpp)"]
    INV["2. Старт боя: вторжение врага<br/>(Queen Command.cpp:607)"]
    MPROMPT["3. Старт боя: запрос ополчения<br/>(MilitiaSquads.cpp:1948)"]
    TAC_E["4. Активная тактика: враги<br/>(Queen Command.cpp:1478 -> Reinforcement.cpp:263)"]
    TAC_M["5. Активная тактика: ополчение<br/>(Reinforcement.cpp:424 -> 368)"]
    RADIO["6. Ручной вызов радистом<br/>(SkillMenu / StrategicMilitiaCall -> MilitiaSquads.cpp:1805)"]
    SAI["7. Стратегический ИИ и мобильное ополчение<br/>(Strategic AI.cpp / MilitiaSquads.cpp)"]

    INI --> DIR
    INI --> ALLOW
    DIR --> AR
    DIR --> INV
    DIR --> MPROMPT
    DIR --> TAC_E
    DIR --> TAC_M
    ALLOW -. "применяется непоследовательно" .-> AR
    ALLOW --> TAC_E
    INI --> RADIO
    INI --> SAI
```

Главный источник путаницы заключается в том, что **все автоматические пути подкреплений (и вражеских, и ополчения)** вызывают `GenerateDirectionInfos(x, y, &ubDirNumber, pusMoveDir, FALSE, TRUE)` в `Strategic/MilitiaSquads.cpp:1325`, которая изначально писалась под **передвижение ополчения** (`CheckStandardConditionsForDirection`, строки 1034–1220). Поверх неё накладывается второй фильтр `AllowReinforceSector()` в `Strategic/Reinforcement.cpp:107`, который в одних местах вызывается, а в других закомментирован или вовсе отсутствует.

---

### 2. Базовые правила смежности и допуска секторов

Когда движок проверяет, *«какие из 4 ортогональных соседних секторов (С/В/Ю/З) могут прислать подкрепление в `(sSectorX, sSectorY)`?»*, могут сработать два разных фильтра:

#### Фильтр A — `CheckStandardConditionsForDirection(..., fForBattle = TRUE)` (`Strategic/MilitiaSquads.cpp:1034–1220`)
Используется **всеми** автоматическими путями подкреплений врага и ополчения (кроме ручного вызова радистом и `InvestigateSector`). При `fForBattle == TRUE` функция внутри меняет местами `(source, target)`, так что `source` — это соседний сектор-донор, а `target` — сектор боя.

Соседний сектор проходит Фильтр A **тогда и только тогда**, когда выполняются условия:
1. **Проходимость:** `GetTraversability(source, target)` не равен `GROUNDBARRIER` и не равен `EDGEOFWORLD`.
2. **Правило типов секторов:** все сектора делятся на 4 категории:
   - **Крупный город (Major Town):** `GetTownIdForSector != BLANK_SECTOR` и `gfMilitiaAllowedInTown[townId] == TRUE` (Драссен, Альма, Камбрия, Читзена, Грумм, Балим, Медуна).
   - **Малый город (Minor Town):** `GetTownIdForSector != BLANK_SECTOR` и `gfMilitiaAllowedInTown[townId] == FALSE` (Омерта, Сан-Мона, Эстони, Тикса, Орта).
   - **Сектор ПВО (SAM Site):** `IsThisSectorASAMSector(x, y, 0) == TRUE` (и не город).
   - **Дикая местность (Wilderness):** всё остальное.
   - Далее применяется правило:
     - Если `ALLOW_REINFORCEMENTS_ONLY_IN_CITIES = TRUE`: **и источник, и цель** обязаны быть **крупными городами** (`fSourceIsMajorTown && fTargetIsMajorTown`). Малые города, ПВО и дикая местность полностью заблокированы **и для ополчения, и для врагов**.
     - Если `ALLOW_REINFORCEMENTS_ONLY_IN_CITIES = FALSE`: **крупному городу или сектору ПВО запрещено подкреплять дикую местность и малые города** (`(fSourceIsMajorTown || fSourceIsSamSite) && !(fTargetIsMajorTown || fTargetIsSamSite)` -> `FALSE`). Все остальные сочетания разрешены (Дикая местность/Малый город -> Куда угодно; Крупный город/ПВО -> Крупный город/ПВО).
3. **Ограничения роуминга (`RESTRICT_ROAMING`)** при `fForBattle == TRUE` явно игнорируются.

> [!IMPORTANT]
> Поскольку код вражеских подкреплений вызывает `GenerateDirectionInfos(..., FALSE, TRUE)`, **Фильтр A действует и на врагов**. Даже при `ALLOW_REINFORCEMENTS_ONLY_IN_CITIES = FALSE` вражеские войска (включая мобильные патрули!), находящиеся в крупном городе или на базе ПВО, **не могут** прийти на помощь в соседний дикий сектор или малый город (Тикса, Орта, Сан-Мона, Эстони).

#### Фильтр B — `AllowReinforceSector(battleX, battleY, srcX, srcY)` (`Strategic/Reinforcement.cpp:107–114`)
```cpp
if (!IsThisSectorASAMSector(sNextSectorX, sNextSectorY, 0) &&
    (!gGameExternalOptions.gfAllowReinforcementsOnlyInCity ||
     (GetTownIdForSector(sSectorX, sSectorY) != BLANK_SECTOR &&
      GetTownIdForSector(sNextSectorX, sNextSectorY) != BLANK_SECTOR)))
    return TRUE;
```
- Блокирует **сектора ПВО как источник подкреплений**.
- Повторно проверяет `ALLOW_REINFORCEMENTS_ONLY_IN_CITIES` (через `!= BLANK_SECTOR`, что мягче, чем проверка `fSourceIsMajorTown` в Фильтре A).

#### Особые глобальные правила
- **Подземелья (`bSectorZ > 0`):** подкрепления под землёй **полностью отключены** во всех путях (`PrepareEnemyForUndergroundBattle`, `AddPossiblePendingEnemiesToBattle`, `AddPossiblePendingMilitiaToBattle`, `MilitiaHelpFromAdjacentSectors`, `CanCharacterCallMilitia`).
- **Исключение для Омерты:** на всех сложностях, кроме `DIF_LEVEL_INSANE`, вражеские подкрепления отключены, если бой идёт в секторе `OMERTA` (проверяется в `GetNumberOfEnemiesInFiveSectors`, `DoReinforcementAsPendingEnemy` и `PrepareEnemyForSectorBattle`, но *не* в `IsGroupInARightSectorToReinforce`).
- **Неприкосновенный резерв стационарного гарнизона врага (`gubReinforcementMinEnemyStaticGroupSize = 12`):** зашито в `Strategic/Reinforcement.cpp:28`. Соседний **стационарный гарнизон** отдаёт в подкрепление только бойцов **сверх 12 человек** (минимум 12 бойцов всегда остаются охранять свой сектор). У мобильных вражеских отрядов резерва **нет** — в бой уходит вся группа целиком.
- **Неприкосновенный резерв ополчения:** **отсутствует (0).** Соседний сектор ополчения может быть выгребен подкреплениями вплоть до нуля.
- **Приоритет отбора бойцов:** и враги, и ополчение всегда забирают сначала **старшие ранги** (Элита -> Солдаты -> Охранники; Элитное -> Регулярное -> Зелёное ополчение).

#### Сводная матрица: какие фильтры где реально применяются сейчас

| Сценарий / тип войск | `ALLOW_REINFORCEMENTS` | Фильтр A (`GenerateDirectionInfos`) | Фильтр B (`AllowReinforceSector`: запрет ПВО-источника) | Исключение Омерты (`!= Insane`) | Мин. остаток гарнизона (12) | `TACTICAL_REINFORCEMENTS` | `SectorJammed()` | `RADIO_OPERATOR_REINFORCEMENTS` |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Автобой: стационарные враги** | Да | Да | Да *(баг: в `AssociateEnemies` проверяется `gWorldSector`)* | Да | Да (>12) | Нет | Нет | Нет |
| **Автобой: мобильные враги** | Да | Да | **Нет** (закомментировано) | Подсчёт: Да / Привязка: **Нет** | Нет | Нет | Нет | Нет |
| **Автобой: ополчение** | Да | Да | **Нет** | Нет | Нет (0) | Нет | Нет | Нет |
| **Старт боя (вторжение врага): мобильные враги** | Да | Да | **Нет** (закомментировано) | Да | Нет | Нет | Нет | Нет |
| **Старт боя (атака игрока): враги** | — *(на 0-м ходу не приходят)* | — | — | — | — | — | — | — |
| **Старт боя: запрос ополчения (`MilitiaHelpFromAdjacentSectors`)** | Да | Да | **Нет** | Нет | Нет (0) | Нет | Нет | Нет |
| **Активная тактика: мобильные враги** | Да | Да | Да | Да | Нет | Да | Да | Да *(при `fAssignTraitsToEnemy`)* |
| **Активная тактика: стационарные враги** | Да | Да | Да | Да | Да (>12) | Да | Да | Да *(при `fAssignTraitsToEnemy`)* |
| **Активная тактика: ополчение** | Да | Да | **Нет** | Нет | Нет (0) | Да | Да | Нет |
| **Ручной вызов радистом (тактика)** | Да | **Нет** *(только проходимость)* | **Нет** | Нет | Нет (0) | Нет | Да | Нужен радист игрока |
| **Ручной вызов радистом (страт. карта, незагруженный сектор)** | Да | **Нет** *(только проходимость)* | **Нет** | Нет | Нет (0) | Нет | Нет | Нужен радист игрока |

---

### 3. Подробный разбор по режимам боя

#### Режим A — Автобой (`Strategic/Auto Resolve.cpp`)

1. **Подсчёт сил (`CalculateAutoResolveInfo`, строки 3112–3198):**
   - **Враги (не жуки):** вызывается `GetNumberOfEnemiesInFiveSectors(gpAR->ubSectorX, gpAR->ubSectorY, &ubAdmins, &ubTroops, &ubElites)`:
     - Берёт всех стационарных и мобильных врагов в секторе боя.
     - Если `ALLOW_REINFORCEMENTS = TRUE` (и не Омерта, если сложность не Insane), обходит соседей из `GenerateDirectionInfos(..., FALSE, TRUE)`:
       - Если пройден `AllowReinforceSector`: добавляет стационарных врагов **сверх 12** (Элита -> Солдаты -> Охранники).
       - **Безусловно** (без проверки `AllowReinforceSector`): добавляет **все** мобильные группы врага в этом соседнем секторе (`GetNumberOfMobileEnemiesInSectorWithoutRoadBlock`).
     - Ограничивает `gpAR->ubEnemies = min(total, 255)` (`MAX_AR_TEAM_SIZE`).
   - **Ополчение:** вызывается `CountAllMilitiaInFiveSectors(gpAR->ubSectorX, gpAR->ubSectorY)` (сектор боя + все соседи, прошедшие `GenerateDirectionInfos(..., FALSE, TRUE)`), с ограничением до `255`.
     - **Важно:** автобой **не проверяет флаг `WANT_MILITIA_REINFORCEMENTS`**. Даже если игрок нажал «Нет» в окне запроса подкрепления ополчения, в автобое соседнее ополчение всё равно вступит в сражение.
   - **Наёмники игрока:** участвуют только отряды, находящиеся непосредственно в секторе боя (наёмники из соседних секторов в автобой автоматически не подтягиваются).

2. **Создание ячеек и привязка к исходным секторам (`CreateAutoResolveInterface` строки 2393–2453; `AssociateEnemiesWithStrategicGroups` строки 722–927):**
   - **Ополчение:** сначала создаются бойцы местного сектора, затем каждого допустимого соседа; каждый временный `SOLDIERTYPE` хранит свой **исходный сектор** в `pSoldier->sSectorX/Y`.
   - **Враги:** создаются в порядке **рангов** (сначала вся Элита со всех 5 секторов -> затем все Солдаты -> затем все Охранники), изначально с `sSectorX/Y = gpAR->ubSectorX/Y`. Затем `AssociateEnemiesWithStrategicGroups()` размечает ячейки:
     1. Местные стационарные (`ubGroupID = 0`, сектор боя).
     2. Местные мобильные (`ubGroupID = pGroup->ubGroupID`).
     3. Соседние мобильные (`IsGroupInARightSectorToReinforce` -> `ubGroupID = pGroup->ubGroupID`).
     4. Соседние стационарные сверх 12 (`ubGroupID = 0`, `sSectorX/Y = соседний сектор`) — *подвержено багу C1!*

3. **Задержка вступления подкреплений в автобое (`CalculateAttackValues`, строки 4029–4032 и 4091–4094):**
   - Ячейки ополчения с индексом `i >= CountAllMilitiaInSector(battle)` получают начальную задержку атаки `1000 * CountAllMilitiaInSector(battle)` мс (`REINFORCMENT_ATTACK_DELAY_PER_SOLDIER_IN_SECTOR = 1000`).
   - Ячейки врагов с индексом `i >= NumEnemiesInSector(battle)` получают задержку `1000 * NumEnemiesInSector(battle)` мс — *подвержено багу M4!*

4. **Учёт потерь и результатов после автобоя (`RemoveAutoResolveInterface`, строки 2711–2808):**
   - **Погибшее ополчение (`bLife < OKLIFE/2`):** вычитается из своего исходного сектора (`pSoldier->sSectorX/Y`) через `StrategicRemoveMilitiaFromSector`. Выжившие бойцы подкрепления **остаются в своих домашних секторах** и могут получить там повышение.
   - **Погибшие враги (`bLife < OKLIFE`):** списываются через `ProcessQueenCmdImplicationsOfDeath(pSoldier)` (если `ubGroupID != 0` — из своей мобильной группы, иначе — из `SectorInfo[pSoldier->sSectorX, sSectorY]`).
   - **При победе игрока:** `EliminateAllEnemies(gpAR->ubSectorX, gpAR->ubSectorY)` обнуляет остатки врагов в секторе боя.
   - **При поражении/отступлении игрока:** выжившие подкрепления врага остаются в своих соседних секторах; `ResetMovementForEnemyGroupsInLocation` пересчитывает маршруты только группам в самом секторе боя.

---

#### Режим B — Стратегическая атака / оборона (старт боя и подход отрядов во время боя)

Существуют **четыре** разные точки входа при начале боя или прибытии стратегической группы:

1. **Враг атакует сектор игрока/ополчения (`PrepareEnemyForSectorBattle`, `Strategic/Queen Command.cpp:607–670`):**
   - Срабатывает, когда `gpBattleGroup && !gpBattleGroup->fPlayer`.
   - Сначала вводит в бой саму атакующую группу через `HandleArrivalOfReinforcements(gpBattleGroup)`.
   - Если `ALLOW_REINFORCEMENTS = TRUE` (и не Омерта, если сложность не Insane):
     - Перебирает соседей из `GenerateDirectionInfos(..., FALSE, TRUE)`.
     - **Мгновенно телепортирует все мобильные вражеские группы из соседних секторов** в `(gWorldSectorX, gWorldSectorY)` (записывая их прежний сектор в `ubPrevX/Y`, чтобы они вошли с нужного края карты) и сразу вызывает для каждой `HandleArrivalOfReinforcements(pGroup)`!
     - `HandleArrivalOfReinforcements` ставит `gfPendingEnemies = TRUE` и вызывает `AddPossiblePendingEnemiesToBattle(FALSE)` (`fTactical = FALSE`), спавня их сразу на краях карты вплоть до `MAX_NUMBER_ENEMIES_IN_TACTICAL` — **в обход** `TACTICAL_REINFORCEMENTS`, `SectorJammed()`, `RADIO_OPERATOR_REINFORCEMENTS` и `AllowReinforceSector()` (фильтр ПВО закомментирован).
     - Соседние **стационарные** гарнизоны на старте боя **не** подтягиваются — они могут прийти только позже в ходе тактических ходов.

2. **Игрок атакует вражеский сектор (`PrepareEnemyForSectorBattle`, строки 672–865):**
   - `gpBattleGroup` равен `NULL` либо принадлежит игроку (`gpBattleGroup->fPlayer == TRUE`), поэтому блок 607–670 **пропускается**.
   - На карте расставляются только враги, **уже находящиеся в этом секторе** (сначала стационарные, затем местные мобильные группы), в пределах `min(mapMaximumNumberOfEnemies, ubGameMaximumNumberOfEnemies)`.
   - Если в секторе врагов больше, чем вмещает карта, выставляется `gfPendingEnemies = TRUE` — излишек местных врагов будет выходить с краёв карты позже.
   - Вражеские отряды из соседних секторов на 0-м ходу **не** вступают в бой; они ждут активных тактических проверок подкреплений.

3. **Запрос ополчения игрока при старте боя (`CheckConditionsForBattle` -> `MilitiaHelpFromAdjacentSectors`, `Strategic/Strategic Movement.cpp:1252`, `Strategic/MilitiaSquads.cpp:1749–1975`):**
   - Вызывается, когда в бою участвует боеспособный наёмник (`pPlayerDialogGroup != NULL`), бой идёт на поверхности (`ubSectorZ == 0`) и `ALLOW_REINFORCEMENTS = TRUE`.
   - Сначала сбрасывает флаг `WANT_MILITIA_REINFORCEMENTS`.
   - Если в любом соседнем секторе из `GenerateDirectionInfos(..., FALSE, TRUE)` есть ополчение (`IsThereMilitiaInAdjacentSector`), показывает диалог Да/Нет: *«Призвать ополчение из соседних секторов на помощь в `<сектор>`?»*
   - **Если игрок нажал «Да» (`MSCallBack`):**
     - Включает `gTacticalStatus.uiFlags |= WANT_MILITIA_REINFORCEMENTS`.
     - **Сразу же** запускает `DoMilitiaHelpFromAdjacentSectors()`, по очереди (round-robin, от старшего ранга к младшему) перебрасывая ополчение из соседних секторов в `SectorInfo[battle]` до достижения `iMaxMilitiaPerSector` и записывая составы и направления входа в глобальные `gpAttackDirs[1..4]` / `guiDirNumber`.
     - При загрузке тактики (`PrepareMilitiaForTactical`) местное ополчение спавнится обычно (`gpAttackDirs[0]`), а подтянутое из соседних секторов — сразу на соответствующих краях карты (`gpAttackDirs[1..guiDirNumber-1]`).
   - **Если игрок нажал «Нет»:** `WANT_MILITIA_REINFORCEMENTS` остаётся сброшенным -> ополчение не придёт ни на старте боя, **ни** автоматически во время тактических ходов (но ручной вызов через радиста всё равно работает).

4. **Стратегическая группа приходит в уже загруженный тактический бой (`CheckConditionsForBattle`, `Strategic/Strategic Movement.cpp:1045–1064`):**
   - Если `gfWorldLoaded && !gbWorldSectorZ && gTacticalStatus.fEnemyInSector` и в `(gWorldSectorX, gWorldSectorY)` прибывает любая группа:
     - **Группа игрока:** все наёмники мгновенно спавнятся на краю карты со стороны `ubPrevX/Y -> ubSectorX/Y`, звучит реплика прибытия и сообщение о подкреплении игрока.
     - **Группа врага:** вызывается `HandleArrivalOfReinforcements(pGroup)` -> выставляет `gfPendingEnemies = TRUE` и вызывает `AddPossiblePendingEnemiesToBattle(FALSE)` (выход на край карты со стороны движения по мере наличия слотов).

---

#### Режим C — Активный тактический бой

В активном тактическом режиме подкрепления вызываются из **трёх** мест:
- **Пошаговый бой:** `EndTurn()` (`Tactical/TeamTurns.cpp:397–400`) вызывает `AddPossiblePendingEnemiesToBattle(TRUE)` и `AddPossiblePendingMilitiaToBattle()` в конце хода **каждой команды** (Игрок, Враги, Ополчение, Гражданские, Существа — то есть **несколько раз за один полный игровой ход!**).
- **Реальное время (вне боя или RT-бой):** `HandleTacticalEndTurn()` (`Tactical/Tactical Turns.cpp:185–188`), вызываемый периодически из `UpdateStrategicTurn()` (`Strategic/Strategic Turns.cpp:92`, раз в `NUM_REAL_SEC_PER_TACTICAL_TURN` с учётом ускорения времени) и при выходе из боевого режима (`HandleStrategicTurnImplicationsOfExitingCombatMode`).
- **Проверка победы в бою:** `CheckForEndOfBattle()` (`Tactical/Overhead.cpp:7794–7804`) также вызывает `AddPossiblePendingEnemiesToBattle(TRUE)` при `!gbWorldSectorZ && fBattleWon`.

##### 1. Вражеские подкрепления в активной тактике (`Queen Command.cpp:1478–1805` и `Reinforcement.cpp:263–350`)

Пошаговая работа `AddPossiblePendingEnemiesToBattle(BOOLEAN fTactical)`:
1. **Ранний выход**, если бой под землёй (`gbWorldSectorZ != 0`), либо в секторе нет ни наёмников, ни ополчения, либо `NumEnemiesInSector == 0`.
2. Вычисляет `ubSlots = NumFreeEnemySlots()` (`MAX_NUMBER_ENEMIES_IN_TACTICAL` минус число активных слотов врага в `Menptr`).
3. **Ограничитель задержки и размера волны (строки 1508–1522):**
   ```cpp
   UINT8 ubNumEnemy = pSector->ubNumElites + pSector->ubNumTroops + pSector->ubNumAdmins;
   if (gTacticalStatus.Team[ENEMY_TEAM].bTeamActive && ubNumEnemy > 0 && ubNumEnemy > ubSlots)
   {
       if (gTacticalStatus.Team[ENEMY_TEAM].bAwareOfOpposition < sMinDelayEnemyReinforcements)
           ubSlots = 0;
       ubSlots = min(ubSlots, max(1, sMinEnterEnemyReinforcements) + Random(sRndEnterEnemyReinforcements + 1));
       if (Random(sRndDelayEnemyReinforcements) != 0)
           ubSlots = 0;
   }
   ```
   - `bAwareOfOpposition` начинается с `0`, становится `1` при поднятии тревоги у врага и увеличивается на `+1` в начале каждого хода врага (`BeginTeamTurn`, `TeamTurns.cpp:575–577`, максимум `MAX_AWARE_OF_OPPOSITION = 100`).
   - **Критическая оговорка (Баг C5):** поскольку `ubNumEnemy` считает только *стационарных* врагов и требует `ubNumEnemy > ubSlots`, весь этот блок задержек и лимита волны **полностью пропускается** в боях с чисто мобильными врагами и во всех боях, где стационарных врагов <= свободных слотов!
4. **Подтягивание соседей (строки 1530–1562) — ТОЛЬКО если `!gfPendingEnemies`:**
   - Цикл `while (ubSlots)`:
     - Проверяет:
       - `ALLOW_REINFORCEMENTS == TRUE`
       - `gTacticalStatus.Team[ENEMY_TEAM].bAwareOfOpposition > 0`
       - При `fTactical == TRUE`:
         - `TACTICAL_REINFORCEMENTS == TRUE`
         - `!SectorJammed()` (ни один живой боец в секторе не глушит эфир флагом `SOLDIER_RADIO_JAMMING`)
         - `(!RADIO_OPERATOR_REINFORCEMENTS || !fAssignTraitsToEnemy || TeamHasActiveRadioOperator(ENEMY_TEAM))`
     - Вызывает `DoReinforcementAsPendingEnemy(gWorldSectorX, gWorldSectorY)`:
       - Пропускает Омерту (кроме `DIF_LEVEL_INSANE`).
       - **Первый цикл (строки 282–303):** по всем соседям, прошедшим `GenerateDirectionInfos` и `AllowReinforceSector`, **телепортирует ВСЕ мобильные вражеские группы** в текущий сектор и ставит `gfPendingEnemies = TRUE`.
       - **Второй цикл (строки 305–346):** выбирает случайного соседа, прошедшего `GenerateDirectionInfos` и `AllowReinforceSector`, где `NumEnemiesInSector(neighbor) > 12`. Переносит **1 стационарного врага** (Элита -> Солдат -> Охранник) в `SectorInfo[current]` и **сразу спавнит его** через `AddEnemiesToBattle(NULL, dir, ..., FALSE)`.
       - Возвращает направление входа (уменьшая `ubSlots--`) либо `255`, если соседей с >12 врагами нет (выход из цикла).
5. **Спавн ожидающих местных стационарных и мобильных врагов (строки 1564–1804):**
   - Спавнит ещё не вышедших на карту местных стационарных врагов (`pSector->ubNum* - ub*InBattle`), выбирая край входа со стороны соседнего сектора с врагами (В -> З -> Ю -> С), иначе со стороны соседа без ополчения, иначе случайно.
   - Спавнит не вышедших на карту бойцов мобильных групп сектора (включая только что телепортированных на шаге 4!), выбирая край входа по `ubPrevX/Y` (или `ubNextX/Y`, или по лучшему `CountGoodMapEdgePoints`).
   - Если после спавна всех местных врагов остались свободные `ubSlots > 0`, сбрасывает `gfPendingEnemies = FALSE` (вновь разрешая шаг 4 на следующих ходах).

##### 2. Подкрепления ополчения в активной тактике (`Reinforcement.cpp:352–503`)

Пошаговая работа `AddPossiblePendingMilitiaToBattle()`:
1. **Ранний выход**, если подземелье, нет наёмников игрока в секторе, не стоит флаг `WANT_MILITIA_REINFORCEMENTS` или `NumEnemiesInSector == 0`.
2. Вычисляет `ubSlots = NumFreeMilitiaSlots()` — по задумке `iMaxMilitiaPerSector - activeMilitia`, *но подвержено беззнаковому переполнению (Баг C3)*.
3. Проверяет задержку и размер волны:
   - `if (gTacticalStatus.Team[MILITIA_TEAM].bAwareOfOpposition < sMinDelayMilitiaReinforcements)` -> `ubSlots = 0`.
   - `ubSlots = min(ubSlots, max(1, sMinEnterMilitiaReinforcements) + Random(sRndEnterMilitiaReinforcements + 1))`.
   - `if (Random(sRndDelayMilitiaReinforcements) != 0)` -> `ubSlots = 0`.
4. Если от прошлого вызова остались `static ubPredefinedInsertionCode/Rank`, спавнит **1** ополченца на этом краю карты через `AddSoldierInitListMilitiaOnEdge(...)` и делает `ubSlots--`.
5. Если `ubSlots > 0`, вызывает `DoReinforcementAsPendingMilitia(gWorldSectorX, gWorldSectorY, &ubPredefinedRank)`:
   - Проверяет `ALLOW_REINFORCEMENTS && TACTICAL_REINFORCEMENTS && !SectorJammed()`.
   - **Не** проверяет `AllowReinforceSector` (ПВО могут подкреплять другие ПВО/крупные города, если позволяет Фильтр A) и **не** требует радиста.
   - Выбирает случайного соседа из `GenerateDirectionInfos(..., FALSE, TRUE)` с ополчением и переносит **1** лучшего ополченца в `SectorInfo[current]`.
   - Затем **рекурсивно вызывает `AddPossiblePendingMilitiaToBattle()`** — *запуская Баг C4 (повторный бросок `Random(sRndDelayMilitiaReinforcements)` на каждого отдельного бойца!)*.

##### 3. Индикатор в тактическом интерфейсе (`Tactical/Interface Panels.cpp:10988–11031`)
Когда игрок знает численность врага в секторе (или у команды есть прослушивающий радист), панель выводит строку `Враги: <местные> [<подкрепления>]`, где:
- `<местные>` окрашены в **зелёный**, если `gfPendingEnemies == TRUE`, иначе светло-хаки.
- `[<подкрепления>]` показывается при `ALLOW_REINFORCEMENTS && TACTICAL_REINFORCEMENTS && !gbWorldSectorZ && ubReinforcements > 0` (учитываются только соседние сектора, о численности врага в которых игрок знает, `fForPlayer = TRUE`):
  - **Бежевый (`FONT_BEIGE`):** `SectorJammed()` (связь заглушена — подкрепления не придут).
  - **Серый (`FONT_METALGRAY`):** `RADIO_OPERATOR_REINFORCEMENTS && fAssignTraitsToEnemy && !TeamHasActiveRadioOperator(ENEMY_TEAM)` (у врага нет активного радиста).
  - **Хаки (`FONT_KHAKI`):** подкрепления могут прибыть.

---

### 4. Ручной вызов радистом, мобильное ополчение и стратегический ИИ Королевы

#### A. Вызов ополчения радистом игрока
- **Тактическое меню навыков (`Tactical/SkillMenu.cpp:1020–1189` -> `SoldierSkillsRadio.cpp:1894–1934` -> `MilitiaSquads.cpp:1805–1891`):**
  - Требует `ALLOW_REINFORCEMENTS = TRUE`, радиста (`CanUseRadio()`, ОД/батарейки) и `!SectorJammed()`.
  - Вызывает `CallMilitiaReinforcements(targetX, targetY, srcX, srcY, sNumber)`:
    - Проверяет **только** смежность (`|dx|+|dy| == 1`) и проходимость границы (`!= GROUNDBARRIER && != EDGEOFWORLD`).
    - Перебрасывает до `sNumber` лучших ополченцев (до потолка `iMaxMilitiaPerSector` в целевом секторе) и **немедленно спавнит их на нужном краю карты** через `PrepareMilitiaForTactical(FALSE)`.
    - Временно выставляет `WANT_MILITIA_REINFORCEMENTS` и затем восстанавливает прежнее значение.
    - **Обходит** `ALLOW_REINFORCEMENTS_ONLY_IN_CITIES`, `TACTICAL_REINFORCEMENTS` и Фильтр A (позволяет вытянуть стационарный гарнизон города или ПВО в дикий сектор!).
- **Меню радиста на стратегической карте (`Strategic/StrategicMilitiaCall/StrategicMilitiaCall.cpp:61–123`):**
  - Требует `ALLOW_REINFORCEMENTS = TRUE`, живого наёмника в сознании на поверхности, не в пути/вертолёте, `CanUseRadio(FALSE)`.
  - Если радист в **загруженном** тактическом секторе — делегирует в `pSoldier->RadioCallReinforcements(...)` (то же, что в тактике).
  - Если радист в **незагруженном** секторе — тратит использование рации (`UseRadio`), не проверяет `SectorJammed()` и вызывает `CallMilitiaReinforcementsNoTactical()` (`MilitiaSquads.cpp:1894–1921`), мгновенно перебрасывая `5/10/15/20/30/40/Всех` ополченцев через любую проходимую границу до `iMaxMilitiaPerSector` за 0 минут игрового времени и в обход всех ограничений города/роуминга.

#### B. Тактический ИИ радистов врага и глушение (`TacticalAI/DecideActionBase.cpp:818–889`, `TacticalAI/Attacks.cpp:4627–4636`)
- У вражеского радиста **нет** отдельного активного действия «вызвать подкрепление» — вражеские подкрепления в тактике запускаются автоматически в `AddPossiblePendingEnemiesToBattle`, пока жив хотя бы один вражеский радист (`TeamHasActiveRadioOperator(ENEMY_TEAM)`) и `!SectorJammed()`.
- Вместо этого ИИ радиста использует функцию `MoreFriendsThanEnemiesInNearbysectors()`: если рядом больше вражеских подкреплений, чем ополчения, он **выключает собственное глушение** (чтобы не мешать своим); если рядом больше ополчения игрока — **включает глушение**, чтобы заблокировать подкрепления ополчения и артиллерию игрока.

#### C. Стратегическое движение мобильного ополчения (`Strategic/MilitiaSquads.cpp:475–555, 920–935, 1223–1270`)
- Работает отдельно от боевых подкреплений (`fForBattle = FALSE`) и управляется секцией `[Mobile Militia Movement Settings]`:
  - `ALLOW_MOBILE_MILITIA_REINFORCE_TOWN_GARRISONS` и `ALLOW_MOBILE_MILITIA_REINFORCE_SAM_GARRISONS` (дополнительно требуют `ALLOW_MOBILE_MILITIA = TRUE` и `MUST_TRAIN_MOBILE_MILITIA = TRUE`): разрешают бродячему мобильному ополчению в мирное время заходить в подконтрольный игроку, свободный от врагов крупный город или ПВО с `< iMaxMilitiaPerSector` ополченцев и пополнять его постоянный гарнизон.
  - При перемещении по дикой местности `MoveMilitiaSquad()` вызывает `NumEnemiesInFiveSectors()` и `CountAllMilitiaInFiveSectors()` для расчёта шанса рассредоточения отряда.

#### D. Стратегический ИИ Королевы (`Strategic/Strategic AI.cpp`)
- **Пул войск Королевы (`QUEENS_INITIAL_POOL_OF_TROOPS_*`):** задаёт запас резервов, из которого Королева пополняет гарнизоны и отправляет патрули/контратаки по глобальной карте (к мгновенным подкреплениям из соседних секторов напрямую не относится).
- **`REASSIGN_PENDING_REINFORCEMENTS` (`Strategic AI.cpp:5439–5465`):** при захвате игроком гарнизонного сектора, если `TRUE`, стратегический отряд Королевы, уже шедший пополнять этот гарнизон (`gGarrisonGroup[id].ubPendingGroupID`), отменяет приказ и переназначается.
- **`ENEMY_INVESTIGATE_SECTOR` (`Strategic AI.cpp:5276–5399, 5475–5505`):** при захвате сектора многосекторного города в тактике, если `TRUE`, планирует событие `EVENT_INVESTIGATE_SECTOR` (через `45 * ubInvestigativeState + Random(60)` секунд). При срабатывании (если игрок всё ещё в этом секторе в тактике) каждый соседний сектор с `> 4` стационарными врагами посылает по 1–2 бойца (Охранники -> Солдаты -> Элита) прямо на край карты через `AddEnemiesToBattle(..., fMagicallyAppeared = TRUE)` — полностью в обход `ALLOW_REINFORCEMENTS`, `TACTICAL_REINFORCEMENTS`, `SectorJammed()` и `RADIO_OPERATOR_REINFORCEMENTS`!

---

### 5. Полный справочник INI-опций (C++ по умолчанию vs конфиги `Gamedir`)

| Секция и параметр | По умолчанию в C++ (диапазон) | `Data-1.13` | `Data-User` | Другие моды (`AFS`/`SDO`/`AV`) | Что обещает комментарий в INI vs что реально делает код |
|---|---|---:|---:|---:|---|
| **`[Strategic Gameplay Settings]`** | | | | | |
| `ALLOW_REINFORCEMENTS` | `FALSE` | `TRUE` | `TRUE` | `TRUE` | Главный рубильник для автобоя, старта боя, тактики и ручных радиовызовов ополчения. **Не** отключает `ENEMY_INVESTIGATE_SECTOR`. |
| `ALLOW_REINFORCEMENTS_ONLY_IN_CITIES` | `FALSE` | `FALSE` | `FALSE` | `AFS`/`IoV`/`AIM`: `FALSE`; `SDO`/`KSM`/`DSM`: `TRUE` | Комментарий в `Data-1.13` утверждает: *«Влияет только на ополчение, не на врагов»*. **Ложь:** влияет **и на врагов, и на ополчение** через `GenerateDirectionInfos` (только крупные города) и `AllowReinforceSector`. Игнорируется ручным вызовом радиста. |
| `MIN_DELAY_ENEMY_REINFORCEMENTS` | `7` (0–100) | `0` | `0` | `0` | Минимум ходов `bAwareOfOpposition` до подхода тактических подкреплений врага. **Пропускается**, когда `ubNumStationary <= ubFreeSlots` (Баг C5). |
| `RND_DELAY_ENEMY_REINFORCEMENTS` | `8` (0–100) | `5` | *(наследует 5)* | `5` | Комментарий обещает *«дополнительную случайную задержку к минимуму»*. **На деле:** вероятностная проверка `Random(N) == 0` (шанс `1/N` на каждый вызов `EndTurn` — а их несколько за раунд!). При `0` или `1` проходит всегда. Тоже обходится Багом C5. |
| `MIN_ENTER_ENEMY_REINFORCEMENTS` | `6` (1–64) | `8` | *(наследует 8)* | `8` | Минимум врагов за волну (`max(1, min) + Random(rnd + 1)`). Обходится Багом C5. |
| `RND_ENTER_ENEMY_REINFORCEMENTS` | `6` (1–64) | `8` | *(наследует 8)* | `8` | Случайная добавка к размеру волны (`0..rnd`). Обходится Багом C5. |
| `MIN_DELAY_MILITIA_REINFORCEMENTS` | `10` (0–100) | `0` | `0` | `0` | Минимум ходов `MILITIA_TEAM.bAwareOfOpposition` до подхода тактического ополчения. |
| `RND_DELAY_MILITIA_REINFORCEMENTS` | `10` (0–100) | `5` | *(наследует 5)* | `5` | **На деле:** шанс `1/N` бросается **дважды для 1-го бойца и по разу на каждого следующего** из-за сломанной рекурсии (Баг C4). |
| `MIN_ENTER_MILITIA_REINFORCEMENTS` | `6` (1–64) | `6` | *(наследует 6)* | `6` | Фактически сломан Багом C4 (при `RND_DELAY > 1` почти всегда входит 0–1 боец, а при `RND_DELAY <= 1` лимит вообще игнорируется). |
| `RND_ENTER_MILITIA_REINFORCEMENTS` | `4` (1–64) | `6` | *(наследует 6)* | `6` | Фактически сломан Багом C4. |
| **`[Extended Options]`** | | | | | |
| `TACTICAL_REINFORCEMENTS` | `TRUE` | *(не задан -> TRUE)* | *(не задан -> TRUE)* | `Data-AV`: `TRUE` | Включает/выключает подкрепления из соседних секторов в активном тактическом бою (и для врагов при `fTactical == TRUE`, и для ополчения). **Не** влияет на автобой, вторжение врага на старте боя, запрос ополчения на старте боя и ручные вызовы радиста. |
| `RADIO_OPERATOR_REINFORCEMENTS` | `TRUE` | *(не задан -> TRUE)* | `TRUE` | *(по умолч. TRUE)* | Комментарий в `Data-User` утверждает: *«В городских секторах подкрепления врага приходят всегда независимо от этой опции»*. **Ложь:** в коде нет исключения для городов — работает везде, где включён `fAssignTraitsToEnemy`. Проверяется только в активной тактике (не в автобое и не при старте вторжения). |
| **`[System Limit Settings]` и `[Militia Training Settings]`** | | | | | |
| `MAX_NUMBER_ENEMIES_IN_TACTICAL` | `32` (16–64) | `32` | *(закомм.)* | `32` | Лимит одновременно активных врагов на тактической карте; остальные ждут в `gfPendingEnemies`. |
| `MAX_NUMBER_MILITIA_IN_TACTICAL` | `32` (16–64) | `32` | *(закомм.)* | `32` | Общее число слотов `MILITIA_TEAM` в массиве `Menptr`. |
| `MAX_MILITIA_PER_SECTOR` | `20` (1–64) | `20` | `10` | `AV`: `32` | Стратегический потолок ополчения в секторе и задуманный лимит подкреплений в тактике (ломается Багом C3 при превышении). |
| **`[Strategic Enemy AI Settings]`** | | | | | |
| `REASSIGN_PENDING_REINFORCEMENTS` | `TRUE` | `FALSE` | `TRUE` | `FALSE` | Отменяет/переназначает стратегические подкрепления Королевы, шедшие в только что освобождённый сектор. |
| `ENEMY_INVESTIGATE_SECTOR` | `FALSE` | `FALSE` | `FALSE` | `FALSE` | Спавнит 1–2 разведчиков из соседних секторов (>4 стационарных) вскоре после захвата сектора многосекторного города в тактике. |
| **`[Mobile Militia Movement Settings]`** | | | | | |
| `ALLOW_MOBILE_MILITIA_REINFORCE_TOWN_GARRISONS` | `FALSE` | `TRUE` | `TRUE` | `TRUE` | Разрешает мобильному ополчению мирно пополнять гарнизоны дружественных городов (требует `ALLOW_MOBILE_MILITIA` + `MUST_TRAIN_MOBILE_MILITIA`). |
| `ALLOW_MOBILE_MILITIA_REINFORCE_SAM_GARRISONS` | `FALSE` | `TRUE` | `TRUE` | `TRUE` | То же самое для гарнизонов дружественных ПВО. |
| *(Закомментировано)* `REINFORCEMENTS_ARRIVE_WITH_ZERO_AP` | *(откл.)* | — | — | — | Закомментировано в `GameSettings.h:1084` / `GameSettings.cpp:1197`. |

---

## Часть II — Подтверждённый аудит багов и противоречий

Все перечисленные ниже дефекты проверены непосредственно по исходному коду.

### Критические баги

#### C1. В автобое проверяется `gWorldSectorX/Y` вместо `gpAR->ubSectorX/Y` — бесконечные фантомные подкрепления врага
- **Где:** `Strategic/Auto Resolve.cpp:880` (`AssociateEnemiesWithStrategicGroups`)
- **Код:**
  ```cpp
  if (!AllowReinforceSector(gWorldSectorX, gWorldSectorY, sNextSectorX, sNextSectorY))
      continue;
  ```
- **Суть бага:** проверяется текущий загруженный тактический сектор (`gWorldSectorX, gWorldSectorY`) вместо сектора, в котором идёт автобой (`gpAR->ubSectorX, gpAR->ubSectorY`).
- **Последствия:** при `ALLOW_REINFORCEMENTS_ONLY_IN_CITIES = TRUE`, если автобой идёт в удалённом городском секторе, а в тактике загружен дикий сектор (или `0,0`), `AllowReinforceSector` возвращает `FALSE` для всех соседей. Стационарные подкрепления врага остаются привязаны к `gpAR->ubSectorX/Y` вместо соседнего сектора. При их гибели `ProcessQueenCmdImplicationsOfDeath` вычитает их из сектора боя (где уже 0), а **соседние вражеские гарнизоны не несут никаких потерь и могут подкреплять бесконечно**.

#### C2. Переполнение буфера кучи в автобое, если в 5 секторах > 255 врагов
- **Где:** `Strategic/Auto Resolve.cpp:3123–3126`, `2418–2451`, `Strategic/Reinforcement.cpp:30–105`
- **Суть бага:** массив `gpEnemies` выделяется на `MAX_AR_TEAM_SIZE` (255) элементов (`Auto Resolve.cpp:587`). `CalculateAutoResolveInfo` обрезает `gpAR->ubEnemies` до `255`, **но не обрезает `gpAR->ubElites`, `gpAR->ubTroops` и `gpAR->ubAdmins`**. Затем `CreateAutoResolveInterface` в трёх циклах заполняет `gpEnemies[index++]` далеко за границу `gpEnemies[254]`. Кроме того, `GetNumberOfEnemiesInFiveSectors` суммирует врагов в `UINT8*`, молча переполняя счётчики по модулю 256 (и `NumEnemiesInFiveSectors` тоже переполняет `UINT8`).
- **Последствия:** запись за пределы выделенной памяти кучи / вылет в крупных многосекторных битвах (особенно на Insane или в модах с высокой плотностью врагов).

#### C3. Беззнаковое переполнение (underflow) в `NumFreeMilitiaSlots()` превращает 0 слотов в 255
- **Где:** `Strategic/Reinforcement.cpp:352–365`
- **Код:**
  ```cpp
  return max( 0 , ubNumFreeSlots - ( gGameExternalOptions.ubGameMaximumNumberOfRebels - gGameExternalOptions.iMaxMilitiaPerSector ) );
  ```
- **Суть бага:** `ubGameMaximumNumberOfRebels` имеет тип `UINT32` (32), `iMaxMilitiaPerSector` — `INT32` (например, `10` в `Data-User`), `ubNumFreeSlots` — `UINT8`. В C++ разность `ubNumFreeSlots - (UINT32)(...)` имеет **беззнаковый тип `UINT32`**. Макрос `max(0, unsigned_val)` приводит `0` к `0u`, поэтому `0 > unsigned_val` **всегда ложно**.
- **Последствия:**
  - Как только активного ополчения на карте становится больше `iMaxMilitiaPerSector` (например, 11 бойцов при `MAX_MILITIA_PER_SECTOR = 10`), `21u - 22u` уходит в `0xFFFFFFFF` и обрезается до `UINT8(255)` — движок считает, что есть **255 свободных слотов**, и продолжает спавнить ополчение до полного заполнения всех `ubGameMaximumNumberOfRebels` (32) слотов движка.
  - Если в INI задать `iMaxMilitiaPerSector > ubGameMaximumNumberOfRebels` (это разрешено диапазонами INI: до 64 vs 32 по умолчанию), переполняется уже внутренняя разность и функция возвращает больше слотов, чем физически существует.

#### C4. Сломанная рекурсия в `AddPossiblePendingMilitiaToBattle()` «подвешивает» ополчение и ломает INI-настройки волн
- **Где:** `Strategic/Reinforcement.cpp:424–503`
- **Суть бага:**
  1. `AddPossiblePendingMilitiaToBattle()` проверяет `Random(sRndDelayMilitiaReinforcements) != 0`, затем (если боец ещё не подготовлен) вызывает `DoReinforcementAsPendingMilitia()` — та **сразу** переносит **1** ополченца из соседнего сектора в `SectorInfo[current]` и сохраняет `(ubPredefinedInsertionCode, ubPredefinedRank)` в `static`-переменных — после чего **рекурсивно вызывает `AddPossiblePendingMilitiaToBattle()`** (строка 499).
  2. Рекурсивный вызов **повторно бросает `Random(sRndDelayMilitiaReinforcements) != 0`**. При `RND_DELAY = 5` (80% провала) или `10` (90% провала) в 80–90% случаев рекурсивный вызов сразу выходит, **так и не заспавнив** только что списанного у соседа ополченца!
  3. Даже при успехе спавнится всего **1** боец (цикл `// while( ubSlots )` на строке 465 закомментирован), после чего забирается следующий боец и снова идёт рекурсия — чтобы за один ход вышла волна из $k$ бойцов, нужно выбросить `0` ровно $k+1$ раз подряд (для 6 бойцов при `RND_DELAY = 5` вероятность $(1/5)^7 \approx 0{,}0013\%$).
  4. Наоборот, если поставить `RND_DELAY_MILITIA_REINFORCEMENTS = 0` или `1`, `Random(0)` / `Random(1)` всегда возвращает `0`, а каждый рекурсивный кадр пересчитывает `ubSlots` заново от `NumFreeMilitiaSlots()` — **полностью игнорируя `MIN_ENTER`/`RND_ENTER`** и вываливая всё доступное ополчение за один ход.
  5. Локальные `static UINT8 ubPredefinedInsertionCode` и `ubPredefinedRank` **никогда не сбрасываются** при смене сектора, окончании боя или загрузке сейва, перенося «хвост» состояния в следующие бои.

#### C5. INI-опции задержки и размера волн врага пропускаются в большинстве боёв
- **Где:** `Strategic/Queen Command.cpp:1497, 1508–1522`
- **Код:**
  ```cpp
  UINT8 ubNumEnemy = pSector->ubNumElites + pSector->ubNumTroops + pSector->ubNumAdmins;
  ...
  if (gTacticalStatus.Team[ENEMY_TEAM].bTeamActive &&
      ubNumEnemy > 0 &&
      ubNumEnemy > ubSlots)
  {
      // Проверки MIN_DELAY, MIN_ENTER, RND_ENTER, RND_DELAY живут ТОЛЬКО здесь!
  }
  ```
- **Суть бага:** `ubNumEnemy` считает **только стационарных** врагов (игнорируя мобильные группы в секторе), а условие требует `ubNumEnemy > ubSlots` (где `ubSlots = MAX_NUMBER_ENEMIES_IN_TACTICAL - activeEnemies`).
- **Последствия:**
  - В **любом** бою, где в секторе только мобильные враги (встречи в дикой местности, оборона города игрока от вражеского отряда), `ubNumEnemy == 0` -> **все 4 опции задержки и размера волны врага полностью игнорируются**.
  - В **любом** гарнизонном бою, где стационарных врагов <= 16 (при `MAX_NUMBER_ENEMIES_IN_TACTICAL = 32`), `ubNumEnemy <= ubSlots` -> **все 4 опции игнорируются** с самого первого хода (или как только игрок убьёт врагов до <= 16).
  - В первый же ход тревоги (`bAwareOfOpposition == 1`) цикл `while (ubSlots)` разом заливает все доступные соседние подкрепления до заполнения всех слотов без задержек и без ограничения волны.

---

### Серьёзные баги (High)

#### C6. Вражеские подкрепления наследуют сугубо ополченческие правила `CheckStandardConditionsForDirection()`
- **Где:** `Strategic/MilitiaSquads.cpp:1178–1220`, вызывается из `Strategic/Reinforcement.cpp:51, 133, 148, 280` и `Strategic/Queen Command.cpp:625`
- **Суть бага:** поскольку вражеский код использует `GenerateDirectionInfos(..., FALSE, TRUE)`, на врагов действуют ограничения стационарных гарнизонов ополчения:
  - Даже при `ALLOW_REINFORCEMENTS_ONLY_IN_CITIES = FALSE` строки 1199–1204 запрещают **любому** крупному городу и ПВО подкреплять дикий сектор или малый город (*«No! Static troops cannot reinforce Mobile troops for any reason»*). Из-за этого **вражеские гарнизоны и даже мобильные вражеские патрули в Драссене/Альме/Камбрии/Грумме/Медуне/ПВО никогда не могут помочь соседним дорогам, лесам, Сан-Моне, Эстони, Тиксе или Орте**.
  - При `ALLOW_REINFORCEMENTS_ONLY_IN_CITIES = TRUE` малые города (`!gfMilitiaAllowedInTown`) считаются не-городами для обеих сторон.

#### C7. `MilitiaHelpFromAdjacentSectors()` преждевременно переселяет ополчение и оставляет «грязные» `guiDirNumber`/`gpAttackDirs`
- **Где:** `Strategic/MilitiaSquads.cpp:1749–1802, 1923–1975`, `Strategic/Strategic Movement.cpp:1252`
- **Суть бага:** нажатие **«Да»** в окне запроса подкрепления ополчения **немедленно** перемещает ополчение из соседних секторов в сектор боя и заполняет глобальные `guiDirNumber` и `gpAttackDirs[5][4]` — ещё **до** того, как игрок выберет в предбоевом меню «Войти в сектор», «Автобой» или «Отступить».
- **Последствия:**
  - Если игрок затем нажимает **«Автобой»** или **«Отступить»**, `guiDirNumber` **никогда не очищается**. При следующей загрузке *любого* тактического сектора `PrepareMilitiaForTactical()` увидит `guiDirNumber != 0` и заспавнит фантомное ополчение из старого `gpAttackDirs` на краях совершенно другого сектора!
  - Если игрок нажал **«Отступить»**, переброшенное ополчение остаётся брошенным во вражеском секторе.
  - Если игрок нажал **«Автобой»**, ополчение, сдвинутое диалогом, навсегда меняет прописку на сектор боя (тогда как при ответе **«Нет»** автобой всё равно введёт в бой всё соседнее ополчение через `CountAllMilitiaInFiveSectors`, но выжившие останутся в своих домашних секторах!).

#### C8. Перехват идущих в пути мобильных групп врага без очистки `fBetweenSectors` и `EVENT_GROUP_ARRIVAL`
- **Где:** `Strategic/Reinforcement.cpp:249–260, 291–302`; `Strategic/Queen Command.cpp:637–644`
- **Суть бага:** `GetEnemyGroupInSector()` ищет группы по `ubSectorX == sMapX && ubSectorY == sMapY && !fPlayer && ubGroupID`, **не проверяя `!curr->fBetweenSectors`**. Когда `DoReinforcementAsPendingEnemy` или `PrepareEnemyForSectorBattle` телепортируют такую группу в сектор боя (`ubSectorX = ubNextX = sMapX`), они не сбрасывают `fBetweenSectors` и не удаляют запланированное событие `EVENT_GROUP_ARRIVAL`.
- **Последствия:** если группа не была уничтожена в бою (например, игрок отступил), устаревшее событие `EVENT_GROUP_ARRIVAL` сработает позже с `ubSectorX == ubNextX` и повреждённым состоянием маршрута.

---

### Средние и мелкие баги / несогласованности

| ID | Место в коде | Проблема и эффект |
|---|---|---|
| **M1** | `Queen Command.cpp:1544` vs `Data-User/Ja2_Options.INI:416–418` | Комментарий в INI утверждает: *«В городских секторах враг подкрепляется всегда независимо от этой опции»*, но в коде **нет исключения для городов**. Также `RADIO_OPERATOR_REINFORCEMENTS` не проверяется на старте вражеского вторжения и в автобое. |
| **M2** | `Queen Command.cpp:607–663` | **Асимметрия атаки и обороны:** при вторжении врага все соседние мобильные группы врага мгновенно входят на 0-м ходу (в обход `TACTICAL_REINFORCEMENTS`, `RADIO_OPERATOR_REINFORCEMENTS`, `SectorJammed()` и `AllowReinforceSector`), а при атаке игрока на 0-м ходу никто не подтягивается. |
| **M3** | `Tactical/SkillMenu.cpp:1123–1153` | Пропущены вызовы `GetPopup()->addOption(*pOption)` для пунктов **20 ополченцев** и **30 ополченцев** в тактическом меню радиста — пункты не отображаются и дают утечку двух объектов `POPUP_OPTION` при каждом открытии меню. |
| **M4** | `Strategic/Auto Resolve.cpp:2418–2452, 4091–4094` | Ячейки врагов в автобое отсортированы по **рангам** (сначала вся Элита со всех 5 секторов), а не «сначала местные». Проверка `i >= NumEnemiesInSector(...)` пускает вражескую Элиту из подкрепления в бой без задержки, а штрафует задержкой местных Солдат и Охранников. |
| **M5** | `Tactical/Overhead.cpp:7793–7804` | В комментарии написано `// sevenfm: disable to prevent bug with enemy appearing in sector after the battle end`, но сам код **не отключён**. Если последний враг без сознания/при смерти (`NumCapableEnemyInSector() == 0`, но `NumEnemiesInSector() > 0`), `CheckForEndOfBattle()` вызывает `AddPossiblePendingEnemiesToBattle(TRUE)` и может подтянуть подкрепления из соседнего сектора в момент победы игрока (если `RADIO_OPERATOR_REINFORCEMENTS` или трейты врагов отключены). |
| **M6** | `MilitiaSquads.cpp:1805–1921`, `StrategicMilitiaCall.cpp:86–123` | Ручные вызовы радистом игнорируют `ALLOW_REINFORCEMENTS_ONLY_IN_CITIES`, `TACTICAL_REINFORCEMENTS` и запрет вывода городских гарнизонов в дикую местность. Стратегический вызов в незагруженный сектор (`CallMilitiaReinforcementsNoTactical`) позволяет мгновенно телепортировать гарнизоны городов по всей карте за 0 минут. |
| **M7** | `Tactical/Soldier Init List.cpp:3054–3057` | `AddSoldierInitListMilitiaOnEdge` проверяет `if (pSoldier->bTeam == OUR_TEAM)` для установки `INCIDENT_REINFORCEMENTS_PLAYERSIDE`. Поскольку у ополчения `bTeam == MILITIA_TEAM`, каждое подкрепление ополчения записывается в историю кампании как `INCIDENT_REINFORCEMENTS_ENEMY`. |
| **M8** | `TacticalAI/Attacks.cpp:4627–4636` | `MoreFriendsThanEnemiesInNearbysectors` вычитает подземных врагов (`NumEnemiesInAnySector(aX, aY, aZ)`) из поверхностных (`NumEnemiesInFiveSectors(aX, aY)`) в `UINT16`, уходя в беззнаковое переполнение (~65535) при `aZ > 0`. |
| **M9** | `Reinforcement.cpp:65, 89, 130`, `Queen Command.cpp:633` | **Непоследовательная фильтрация ПВО и Омерты:** запрет ПВО-источников (`AllowReinforceSector`) работает для стационарных врагов в автобое и для всех врагов в тактике, но закомментирован для мобильных врагов в автобое (`IsGroupInARightSectorToReinforce`) и при вторжении (`PrepareEnemyForSectorBattle`), и вообще не применяется к ополчению. Исключение Омерты отсутствует в `IsGroupInARightSectorToReinforce`. |
| **M10** | `TeamTurns.cpp:397–400` | `AddPossiblePendingEnemiesToBattle` и `AddPossiblePendingMilitiaToBattle` запускаются в конце хода **каждой команды** (Игрок, Враг, Ополчение, Гражданские, Существа), а не раз в раунд. При 3–4 активных командах `Random(RND_DELAY)` бросается 3–4 раза за раунд (и `RND_DELAY = 5` на практике превращается в ~1,3–1,7 хода вместо 5). |
| **M11** | `Reinforcement.cpp:176–247`, `Assignments.cpp:2279–2384`, `Queen Command.cpp:1495`, `Reinforcement.h:5` | **Мёртвый код:** `ARRemoveMilitiaMan`, `ARMoveBestMilitiaManFromAdjacentSector`, `MilitiaInFiveSectorsOfRank` (нигде не вызываются, а в первых двух есть потенциально бесконечные циклы); дубликаты `CanCharacterCallMilitia` и `ExecuteStrategicMilitiaCall` в `Assignments.cpp` (не используются вместо `StrategicMilitiaCall`); `static ubPredefinedInsertionCode` в `Queen Command.cpp:1495` (всегда 255); неиспользуемый макрос `IS_ONLY_IN_CITIES`. |

---

## Часть III — Предложение по переработке и новые INI-опции

### 1. Архитектурная очистка (как сделать систему прозрачной и предсказуемой)

Чтобы убрать путаницу и скрытые побочные эффекты, логику подкреплений стоит свести в **единый модуль правил и состояния** (в `Strategic/Reinforcement.h/.cpp` или `Feature/Reinforcements.*`) на базе **трёх простых принципов**:

#### Принцип 1 — Единая функция допуска (`CanSectorReinforce`)
Перестать вызывать `MilitiaSquads.cpp::GenerateDirectionInfos` для вражеских подкреплений. Ввести один чистый, зависящий от фракции и контекста запрос:

```cpp
enum class ReinforcementFaction { ENEMY_STATIONARY, ENEMY_MOBILE, MILITIA };
enum class ReinforcementContext { AUTO_RESOLVE, BATTLE_START, TACTICAL_TURN, RADIO_CALL };

BOOLEAN CanSectorReinforce(INT16 battleX, INT16 battleY, INT16 srcX, INT16 srcY,
                           ReinforcementFaction faction, ReinforcementContext ctx);
```

Эта функция становится **единственным источником правды** для:
- Проходимости (`GROUNDBARRIER` / `EDGEOFWORLD`)
- Защиты Омерты (`!= INSANE`)
- Правил для ПВО (источник и цель)
- Правил «Города vs Дикая местность» (с независимой настройкой для **врагов** и **ополчения**!)
- Минимального остатка гарнизона в соседнем секторе (и для врагов, и для ополчения!)
- Требования радиста и глушения (включая опциональное исключение для городов)

Все потребители — подсчёт и привязка ячеек в автобое, старт боя, активная тактика, индикатор `[N]` на тактической панели и оценка ИИ радиста — вызывают **одну и ту же функцию**. Это гарантирует 100% совпадение между тем, что показывает интерфейс, кто входит в бой и с какого сектора списываются потери.

#### Принцип 2 — Чистый таймер волн на бой (починка задержек и размеров волн)
Убрать и сломанный пропуск при `ubNumEnemy > ubSlots` (C5), и сломанную рекурсию ополчения (C4), а саму проверку в пошаговом бою вызывать **ровно один раз за раунд** (например, в `BeginTeamTurn(ENEMY_TEAM)` для врагов и `BeginTeamTurn(MILITIA_TEAM)` для ополчения, плюс раз в тактический ход в `HandleTacticalEndTurn` для реального времени), а не на каждом `EndTurn` каждой подкоманды.

Хранить явное состояние счётчика волн на текущий бой (сбрасываемое при загрузке сектора / конце боя):
1. Ждать тревоги (`bAwareOfOpposition >= 1`).
2. При поднятии тревоги (и после выхода каждой волны) один раз бросать таймер следующей волны:
   - Первая волна: `nextWaveTurn = currentTurn + MIN_DELAY + Random(RND_DELAY + 1)`
   - Последующие волны: `nextWaveTurn = currentTurn + max(1, MIN_DELAY_NEXT) + Random(RND_DELAY + 1)` (или `1 + Random(RND_DELAY + 1)`, чтобы `MIN_DELAY` был именно начальной задержкой подхода, а `RND_DELAY` задавал интервал между волнами).
3. Когда `currentTurn >= nextWaveTurn`:
   - Один раз бросать размер волны: `waveSize = min(freeSlots, MIN_ENTER + Random(RND_ENTER + 1))`.
   - В простом цикле `for` (без рекурсии!) набрать до `waveSize` бойцов, сгруппировав бойцов из одного соседнего сектора в один вызов `AddEnemiesToBattle` / `AddSoldierInitListMilitiaOnEdge`, чтобы они выходили на край карты слаженной группой.
   - Никогда не списывать из соседнего `SectorInfo` больше бойцов, чем реально заспавнилось (никаких «зависших» бойцов и утечек `static`-переменных).

#### Принцип 3 — Починка жизненного цикла старта боя и предбоевого диалога
- **Отложить `DoMilitiaHelpFromAdjacentSectors()`** до момента, когда игрок реально нажал **«Войти в сектор»** (не двигать ополчение и не заполнять `gpAttackDirs` внутри коллбэка диалога Да/Нет до выбора исхода в Pre-Battle Interface!).
  - Если игрок нажал **«Отступить»**: никто никуда не переброшен, `gpAttackDirs` чист.
  - Если игрок нажал **«Автобой»**: автобой уважает флаг `WANT_MILITIA_REINFORCEMENTS` (отказался — соседнее ополчение не участвует; согласился — участвует, а выжившие остаются в своих домашних секторах).
- **Явно настроить симметрию атаки и обороны на 0-м ходу** (опцией ниже) и при перехвате мобильной вражеской группы всегда очищать `fBetweenSectors` + `EVENT_GROUP_ARRIVAL`.

---

### 2. Предлагаемые INI-опции (понятные, гибкие и обратно совместимые)

Старые ключи можно сохранить как фоллбэки для совместимости со старыми модами, а новую схему сделать максимально наглядной:

#### A. География и зона действия
```ini
[Reinforcements Settings]

; Главный выключатель всех автоматических подкреплений между соседними секторами.
ALLOW_REINFORCEMENTS = TRUE

; Откуда и куда могут приходить подкрепления ВРАГА:
;   0 = Выключено
;   1 = Только между городскими секторами
;   2 = Города <-> Города/ПВО, Дикая местность <-> Куда угодно (без Город/ПВО -> Дикая местность) [как сейчас]
;   3 = Откуда угодно и куда угодно (через любую проходимую границу)
ENEMY_REINFORCEMENTS_SCOPE = 3

; Откуда и куда могут приходить подкрепления ОПОЛЧЕНИЯ:
;   0 = Выключено
;   1 = Только между крупными городами
;   2 = Города <-> Города/ПВО, Мобильное/Дикие сектора -> Куда угодно (гарнизоны не уходят в лес) [как сейчас]
;   3 = Откуда угодно и куда угодно (через любую проходимую границу)
MILITIA_REINFORCEMENTS_SCOPE = 2

; Могут ли стационарные гарнизоны ПВО посылать подкрепления в соседние сектора?
ALLOW_ENEMY_REINFORCEMENTS_FROM_SAM = FALSE
ALLOW_MILITIA_REINFORCEMENTS_FROM_SAM = FALSE

; Минимальный остаток стационарного гарнизона, который ОБЯЗАН остаться в соседнем секторе.
; (Выносит в INI зашитый gubReinforcementMinEnemyStaticGroupSize = 12 и добавляет симметричный резерв для ополчения)
MIN_ENEMY_GARRISON_REMAINING = 12
MIN_MILITIA_GARRISON_REMAINING = 4
```

#### B. Разделение по режимам боя (Автобой, Старт боя, Активная тактика)
```ini
; Разрешить подкрепления из соседних секторов в автобое (Auto-Resolve)?
AUTORESOLVE_REINFORCEMENTS = TRUE

; Могут ли соседние мобильные отряды врага входить мгновенно на 0-м ходу тактического боя:
;   0 = Никогда на 0-м ходу (все соседние подкрепления приходят только волнами в тактике)
;   1 = Только когда враг атакует сектор игрока [текущее поведение]
;   2 = И при обороне, и при атаке игрока
BATTLE_START_ENEMY_REINFORCEMENTS = 1

; Разрешить подкрепления волнами во время активного тактического боя?
TACTICAL_ENEMY_REINFORCEMENTS = TRUE
TACTICAL_MILITIA_REINFORCEMENTS = TRUE

; Если TRUE — ополченцы, пришедшие из соседних секторов в тактический бой,
; после победы возвращаются в свои исходные сектора (как в автобое), не оголяя гарнизоны.
MILITIA_REINFORCEMENTS_RETURN_AFTER_BATTLE = FALSE
```

#### C. Радиосвязь и ручные вызовы
```ini
; Требуется ли врагу живой радист для вызова тактических подкреплений:
;   0 = Не требуется
;   1 = Требуется вне городов (в городских секторах есть проводная связь / подкрепления идут всегда)
;   2 = Требуется везде, включая города [фактическое поведение кода сейчас]
ENEMY_RADIO_OPERATOR_REINFORCEMENTS = 1

; Может ли радист игрока вручную вызывать ополчение в обход MILITIA_REINFORCEMENTS_SCOPE
; (например, вытягивать городской гарнизон в дикий сектор)?
RADIO_CALL_IGNORE_CITY_RESTRICTIONS = FALSE

; Разрешить радистам мгновенно перебрасывать ополчение между незагруженными секторами на стратегической карте?
; (0 = только в тактике / загруженном секторе, 1 = и на стратегической карте)
ALLOW_STRATEGIC_RADIO_MILITIA_CALL = TRUE
```

#### D. Темп волн, размер и честность выхода на край карты
```ini
; Темп тактических волн врага (ходов после поднятия тревоги ENEMY_TEAM)
MIN_DELAY_ENEMY_REINFORCEMENTS = 3
RND_DELAY_ENEMY_REINFORCEMENTS = 4
MIN_ENTER_ENEMY_REINFORCEMENTS = 4
RND_ENTER_ENEMY_REINFORCEMENTS = 4

; Темп тактических волн ополчения (ходов после поднятия тревоги MILITIA_TEAM)
MIN_DELAY_MILITIA_REINFORCEMENTS = 4
RND_DELAY_MILITIA_REINFORCEMENTS = 4
MIN_ENTER_MILITIA_REINFORCEMENTS = 4
RND_ENTER_MILITIA_REINFORCEMENTS = 4

; Процент ОД (0..100), с которым подкрепления выходят на край карты в ход появления.
; 0 = 0 ОД в ход выхода (возвращает идею HEADROCK); 50 = половина ОД; 100 = полные ОД.
REINFORCEMENTS_ARRIVAL_AP_PERCENT = 50
```

---

### 3. Рекомендуемый порядок внедрения (если переходить к правкам кода)

1. **Этап 1 — Чистые багфиксы (без изменения дизайна):**
   - Исправить **C1** (`Auto Resolve.cpp:880`: `gpAR->ubSectorX, gpAR->ubSectorY`), **C2** (обрезка `ubElites`/`ubTroops`/`ubAdmins` до `MAX_AR_TEAM_SIZE` и расширение сумм до `UINT16`), **C3** (знаковая арифметика в `NumFreeMilitiaSlots`), **M3** (добавление пропущенных `addOption` в `SkillMenu.cpp`), **M4** (пометка вражеских подкреплений в автобое флагом `CELL_REINFORCEMENT` или порядок «сначала местные»), **M7** (проверка `MILITIA_TEAM` в `Soldier Init List.cpp`), **M8** (защита от `aZ > 0` в `MoreFriendsThanEnemiesInNearbysectors`), **C8** (`!fBetweenSectors` или удаление `EVENT_GROUP_ARRIVAL`), а также вычистить мёртвый код (**M11**).
2. **Этап 2 — Починка тактических волн и предбоевого диалога:**
   - Заменить рекурсивную `AddPossiblePendingMilitiaToBattle()` (**C4**) и сломанную проверку `ubNumEnemy > ubSlots` (**C5**) единым таймером волн, тикающим раз за раунд (**M10**).
   - Отложить `DoMilitiaHelpFromAdjacentSectors()` до реального входа в тактику и сбрасывать `guiDirNumber` при автобое/отступлении (**C7**).
   - Не позволять `CheckForEndOfBattle()` тянуть соседние подкрепления, когда на карте остались только умирающие враги (**M5**).
3. **Этап 3 — Единая политика допуска и новые INI-опции:**
   - Внедрить `CanSectorReinforce(...)`, отвязав врагов от `MilitiaSquads.cpp::GenerateDirectionInfos` (**C6**, **M9**).
   - Добавить новые INI-опции из списка выше с аккуратным маппингом старых ключей `ALLOW_REINFORCEMENTS_ONLY_IN_CITIES` и `RADIO_OPERATOR_REINFORCEMENTS` для обратной совместимости.

---

[← 8. Разработка](Разработка) | [На главную](Home)
