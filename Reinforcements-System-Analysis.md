[← 8. Разработка](Разработка) | [На главную](Home)

# JA2 1.13 / Ja2_AI — Система подкреплений: подробный анализ кода, аудит багов и предложение по переработке

В этой статье подробно разобрано, как в `Ja2_AI` на данный момент устроена система подкреплений во всех игровых режимах: **автобой (Auto-Resolve)**, **стратегический старт боя (атака и оборона)**, **активный тактический бой**, **ручной вызов через радиста (тактика и стратегическая карта)**, **мобильное ополчение** и **стратегический ИИ Королевы**.

- **Часть I** — понятный справочник текущих механик и параметров `Ja2_Options.INI` (со сверкой значений по умолчанию в C++ и реальных конфигов из `Gamedir`).
- **Часть II** — подтверждённый аудит багов и противоречий в исходном коде с точными файлами и строками (с отметками об уже исправленных дефектах).
- **Часть III** — предложение по дальнейшей переработке механики и добавлению новых понятных INI-опций.

> [!NOTE]
> **Статус исправлений в ветке `main`:**
> - `37fadd8` — удалён мёртвый код и дубликаты функций подкреплений (**M11**).
> - `56697fc` — выделена чистая C++14-логика правил и математики в `Feature/Reinforcements/ReinforcementLogic.{h,cpp}` с модульными тестами `doctest` (ASan).
> - `1ecba7c` — исправлены критические и средние баги **C1, C2, C3, C4, C5, C7, C8, M3, M4, M5, M7, M8** (без редизайна правил и новых INI-опций — часть **C6, M1, M2, M6, M9** и Этап 3 оставлены на будущую переработку фичи).
> - `e8566b7` — исправлены баги подкреплений при засаде (**C9**): в засаде (`ENEMY_AMBUSH_CODE` / `BLOODCAT_AMBUSH_CODE`) отключены мгновенные стартовые подкрепления (и врага, и ополчения) и автоматические тактические подкрепления ополчения; кольцо засады (`fAmbushRing`) ограничено только стартовой расстановкой атакующего рейда (запоздавшие тактические подкрепления врага выходят с края карты после обычной задержки); ручной вызов ополчения радистом игрока в тактике остаётся доступен.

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
- **Пошаговый бой:** `EndTurn()` (`Tactical/TeamTurns.cpp:397–400`) вызывает `AddPossiblePendingEnemiesToBattle(TRUE)` и `AddPossiblePendingMilitiaToBattle()` в конце хода игрока (`OUR_TEAM`; `EndAITurn()` их не вызывает — проверка выполняется **один раз за полный боевой раунд**).
- **Реальное время (вне боя или RT-бой):** `HandleTacticalEndTurn()` (`Tactical/Tactical Turns.cpp:185–188`), вызываемый периодически из `UpdateStrategicTurn()` (`Strategic/Strategic Turns.cpp:92`, раз в `NUM_REAL_SEC_PER_TACTICAL_TURN` с учётом ускорения времени) и при выходе из боевого режима (`HandleStrategicTurnImplicationsOfExitingCombatMode`).
- **Проверка победы в бою:** `CheckForEndOfBattle()` (`Tactical/Overhead.cpp:7794–7804`) вызывает `AddPossiblePendingEnemiesToBattle(FALSE)` только при `!gbWorldSectorZ && fBattleWon && gfPendingEnemies` (исправлено в `1ecba7c`, чтобы не подтягивать соседние сектора в момент победы).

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

#### Режим D — Засады (`ENEMY_AMBUSH_CODE` и `BLOODCAT_AMBUSH_CODE`, обновлено в `e8566b7`)

Когда отряд игрока попадает в засаду, действуют особые правила:

| Тип подкреплений | Засада врага (`ENEMY_AMBUSH_CODE`) | Засада блудкатов (`BLOODCAT_AMBUSH_CODE`) |
|---|---|---|
| **Стартовые (0-й ход) подкрепления врага** | **Отключены.** На карте стартует только сама группа засады (в кольце вокруг центра карты). | Неприменимо (только блудкаты). |
| **Стартовые (0-й ход) подкрепления ополчения** | **Отключены.** Диалог запроса ополчения не показывается (перенесён в `InitPreBattleInterface` после определения типа столкновения). | **Отключены.** |
| **Активные тактические подкрепления врага** | **Разрешены после обычной задержки** (`MIN_DELAY`/`RND_DELAY`, радист, отсутствие глушения, правила зоны) — и **всегда выходят с края карты**, а не телепортируются в кольцо засады (`fAmbushRing` активен только на 0-м ходу для исходного рейда). | Неприменимо. |
| **Автоматические тактические подкрепления ополчения** | **Отключены** (`AddPossiblePendingMilitiaToBattle` пропускает засаду). | **Отключены.** |
| **Ручной вызов ополчения радистом игрока в тактике** | **Разрешён** после начала тактического боя (ополчение выходит с соответствующего края карты, с учётом глушения и ОД). | **Разрешён** (если есть радист и соседнее ополчение). |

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

#### C1. ✅ Исправлено (`1ecba7c`) — В автобое проверялся `gWorldSectorX/Y` вместо `gpAR->ubSectorX/Y` (бесконечные фантомные подкрепления врага)
- **Где:** `Strategic/Auto Resolve.cpp:880` (`AssociateEnemiesWithStrategicGroups`)
- **Код (до исправления):**
  ```cpp
  if (!AllowReinforceSector(gWorldSectorX, gWorldSectorY, sNextSectorX, sNextSectorY))
      continue;
  ```
- **Суть бага:** проверялся текущий загруженный тактический сектор (`gWorldSectorX, gWorldSectorY`) вместо сектора, в котором идёт автобой (`gpAR->ubSectorX, gpAR->ubSectorY`).
- **Последствия:** при `ALLOW_REINFORCEMENTS_ONLY_IN_CITIES = TRUE`, если автобой шёл в удалённом городском секторе, а в тактике был загружен дикий сектор (или `0,0`), `AllowReinforceSector` возвращал `FALSE` для всех соседей, и соседние гарнизоны не несли потерь.
- **Исправление (`1ecba7c`):** заменено на `AllowReinforceSector(gpAR->ubSectorX, gpAR->ubSectorY, sNextSectorX, sNextSectorY)`, добавлены проверки `gfAllowReinforcements` и Омерты (включая `IsGroupInARightSectorToReinforce`).

#### C2. ✅ Исправлено (`1ecba7c`) — Переполнение буфера кучи в автобое, если в 5 секторах > 255 врагов
- **Где:** `Strategic/Auto Resolve.cpp:3123–3126`, `2418–2451`, `Strategic/Reinforcement.cpp:30–105`
- **Суть бага:** `gpEnemies` выделяется на `MAX_AR_TEAM_SIZE` (255) элементов, но `gpAR->ubElites`, `gpAR->ubTroops` и `gpAR->ubAdmins` не обрезались при сумме > 255, а `GetNumberOfEnemiesInFiveSectors` накапливал суммы в `UINT8*` с переполнением по модулю 256.
- **Исправление (`1ecba7c`):** подсчёт переведён на 16-битный `Reinforcements::EnemyCounts` с обрезкой через `Reinforcements::ClampEnemyCountsToMax(..., 255)` (плюс защитное насыщающее вычитание в `AssociateEnemiesWithStrategicGroups`).

#### C3. ✅ Исправлено (`1ecba7c`) — Беззнаковое переполнение (underflow) в `NumFreeMilitiaSlots()` превращало 0 слотов в 255
- **Где:** `Strategic/Reinforcement.cpp:352–365`
- **Суть бага:** выражение `max(0, ubNumFreeSlots - (ubGameMaximumNumberOfRebels - iMaxMilitiaPerSector))` выполняло беззнаковое вычитание `UINT32` и при `activeMilitia > iMaxMilitiaPerSector` (например, 11 бойцов при `MAX_MILITIA_PER_SECTOR = 10` в `Data-User`) переполнялось в `255` свободных слотов.
- **Исправление (`1ecba7c`):** заменено на знаковую проверенную тестами `Reinforcements::ComputeFreeMilitiaSlots(...)`.

#### C4. ✅ Исправлено (`1ecba7c`) — Сломанная рекурсия в `AddPossiblePendingMilitiaToBattle()` «подвешивала» ополчение и ломала INI-настройки волн
- **Где:** `Strategic/Reinforcement.cpp:424–503`
- **Суть бага:** рекурсивный вызов повторно бросал `Random(sRndDelayMilitiaReinforcements) != 0` на каждого отдельного бойца, оставляя 80–90% списанного у соседа ополчения незаспавненным в `static`-переменных (которые ещё и не сбрасывались между боями), и ломал `MIN_ENTER`/`RND_ENTER`.
- **Исправление (`1ecba7c`):** рекурсия и `static`-переменные полностью удалены; волна ополчения вычисляется один раз через `Reinforcements::ShouldDelayReinforcementWave` / `ComputeWaveBudget`, набирается в плоском цикле `while` и спавнится сгруппированно по направлениям входа (`AddSoldierInitListMilitiaOnEdge`).

#### C5. ✅ Исправлено (`1ecba7c`) — INI-опции задержки и размера волн врага пропускались в большинстве боёв
- **Где:** `Strategic/Queen Command.cpp:1497, 1508–1522`
- **Суть бага:** `ubNumEnemy` считал только *стационарных* врагов, а условие `ubNumEnemy > 0 && ubNumEnemy > ubSlots` полностью пропускало `MIN_DELAY`/`RND_DELAY`/`MIN_ENTER`/`RND_ENTER` во всех боях с мобильными врагами и во всех гарнизонных боях с <= 16 стационарными врагами.
- **Исправление (`1ecba7c`):** ограничение темпа и размера волны применяется для всех активных тактических боёв (`if (fTactical && gTacticalStatus.Team[ENEMY_TEAM].bTeamActive)`) через `Reinforcements::ShouldDelayReinforcementWave` / `ComputeWaveBudget`, сохраняя мгновенный выход атакующих групп на 0-м ходу (`fTactical == FALSE`).

---

### Серьёзные баги (High)

#### C6. ⏳ Открыто (оставлено на Этап 3 — редизайн) — Вражеские подкрепления наследуют сугубо ополченческие правила `CheckStandardConditionsForDirection()`
- **Где:** `Strategic/MilitiaSquads.cpp:1178–1220`, вызывается из `Strategic/Reinforcement.cpp` и `Strategic/Queen Command.cpp:625`
- **Суть бага:** поскольку вражеский код использует `GenerateDirectionInfos(..., FALSE, TRUE)`, на врагов действуют ограничения стационарных гарнизонов ополчения:
  - Даже при `ALLOW_REINFORCEMENTS_ONLY_IN_CITIES = FALSE` строки 1199–1204 запрещают **любому** крупному городу и ПВО подкреплять дикий сектор или малый город (*«No! Static troops cannot reinforce Mobile troops for any reason»*). Из-за этого **вражеские гарнизоны и даже мобильные вражеские патрули в Драссене/Альме/Камбрии/Грумме/Медуне/ПВО никогда не могут помочь соседним дорогам, лесам, Сан-Моне, Эстони, Тиксе или Орте**.
  - При `ALLOW_REINFORCEMENTS_ONLY_IN_CITIES = TRUE` малые города (`!gfMilitiaAllowedInTown`) считаются не-городами для обеих сторон.

#### C7. ✅ Исправлено (`1ecba7c`) — `MilitiaHelpFromAdjacentSectors()` преждевременно переселяла ополчение и оставляла «грязные» `guiDirNumber`/`gpAttackDirs`
- **Где:** `Strategic/MilitiaSquads.cpp:1923–1975`, `Strategic/PreBattle Interface.cpp`, `Strategic/Auto Resolve.cpp:565`
- **Суть бага:** нажатие «Да» в диалоге подкрепления мгновенно перемещало ополчение до выбора в Pre-Battle Interface, оставляя `guiDirNumber`/`gpAttackDirs` грязными при отступлении/автобое и бросая ополчение во вражеском секторе при отступлении.
- **Исправление (`1ecba7c`):** перенос отложен до `GoToSectorCallback()` через `ApplyPendingMilitiaHelpForTactical()`; при автобое, отступлении и чит-победе вызывается `ClearPendingMilitiaHelp()` (сбрасывает флаг и `guiDirNumber = 0`).

#### C8. ✅ Исправлено (`1ecba7c`) — Перехват идущих в пути мобильных групп врага без очистки `fBetweenSectors` и `EVENT_GROUP_ARRIVAL`
- **Где:** `Strategic/Reinforcement.cpp:182–192, 246–253`; `Strategic/Queen Command.cpp:637–644`
- **Суть бага:** `GetEnemyGroupInSector()` захватывал отряды в пути (`fBetweenSectors == TRUE`), оставляя висячее событие `EVENT_GROUP_ARRIVAL`.
- **Исправление (`1ecba7c`):** `GetEnemyGroupInSector()` пропускает отряды в пути (`!curr->fBetweenSectors`), а проверка стационарного гарнизона в `DoReinforcementAsPendingEnemy()` считает непосредственно стационарных бойцов `SectorInfo`.

#### C9. ✅ Исправлено (`e8566b7`) — Стартовые подкрепления и «телепорт в кольцо засады» при `ENEMY_AMBUSH_CODE`
- **Где:** `Strategic/Queen Command.cpp:607–663, 1920–1940`; `Strategic/Strategic Movement.cpp:1252`; `Strategic/PreBattle Interface.cpp:885, 1525`; `Strategic/Reinforcement.cpp:368`
- **Суть бага:**
  1. При ночном рейде-засаде `PrepareEnemyForSectorBattle()` всё равно подтягивал соседние мобильные группы врага на 0-м ходу и спавнил их в кольце засады.
  2. Поскольку `gubEnemyEncounterCode` оставался равен `ENEMY_AMBUSH_CODE` на протяжении всего тактического боя, **даже запоздавшие тактические подкрепления врага** в `AddEnemiesToBattle()` попадали под `fAmbushRing == TRUE` и телепортировались прямо в кольцо вокруг центра карты вместо края карты.
  3. Диалог запроса ополчения вызывался до определения `ENEMY_AMBUSH_CODE`, позволяя стартовые и автоматические подкрепления ополчения в засаде.
- **Исправление (`e8566b7`):** `gfDeployingAmbushGroup` ограничивает `fAmbushRing` строго стартовой расстановкой исходного рейда; отключены стартовые вражеские подкрепления на 0-м ходу при `ENEMY_AMBUSH_CODE`; диалог ополчения перенесён в `InitPreBattleInterface` после расчёта типа боя и отключён при засадах, как и автоматические волны ополчения (ручной вызов радистом игрока в тактике сохранён).

---

### Средние и мелкие баги / несогласованности

| ID | Статус | Место в коде | Проблема и эффект |
|---|---|---|---|
| **M1** | ⏳ Открыто (Этап 3) | `Queen Command.cpp:1544` vs `Data-User/Ja2_Options.INI:416–418` | Комментарий в INI утверждает: *«В городских секторах враг подкрепляется всегда независимо от этой опции»*, но в коде **нет исключения для городов**. Также `RADIO_OPERATOR_REINFORCEMENTS` не проверяется на старте вражеского вторжения и в автобое. |
| **M2** | ⏳ Открыто (Этап 3) | `Queen Command.cpp:607–663` | **Асимметрия атаки и обороны:** при вторжении врага все соседние мобильные группы врага мгновенно входят на 0-м ходу (в обход `TACTICAL_REINFORCEMENTS`, `RADIO_OPERATOR_REINFORCEMENTS`, `SectorJammed()` и `AllowReinforceSector`), а при атаке игрока на 0-м ходу никто не подтягивается. |
| **M3** | ✅ Исправлено (`1ecba7c`) | `Tactical/SkillMenu.cpp:1123–1157` | Добавлены пропущенные вызовы `GetPopup()->addOption(*pOption)` для пунктов **20 ополченцев** и **30 ополченцев** (устранена утечка памяти и пропажа пунктов меню). |
| **M4** | ✅ Исправлено (`1ecba7c`) | `Strategic/Auto Resolve.cpp:225, 840–922, 4112` | Добавлен флаг `CELL_REINFORCEMENT` (`0x00400000`) для ячеек соседних врагов в `AssociateEnemiesWithStrategicGroups()` — задержка атаки в автобое теперь применяется к реальным подкреплениям, а не по индексу ранга. |
| **M5** | ✅ Исправлено (`1ecba7c`) | `Tactical/Overhead.cpp:7794–7804` | `CheckForEndOfBattle()` теперь заходит в блок только при `gfPendingEnemies == TRUE`, вызывает `AddPossiblePendingEnemiesToBattle(FALSE)` и проверяет `gfPendingEnemies || NumCapableEnemyInSector() > 0`, не подтягивая соседние сектора в момент победы. |
| **M6** | ⏳ Открыто (Этап 3) | `MilitiaSquads.cpp:1805–1921`, `StrategicMilitiaCall.cpp:86–123` | Ручные вызовы радистом игнорируют `ALLOW_REINFORCEMENTS_ONLY_IN_CITIES`, `TACTICAL_REINFORCEMENTS` и запрет вывода городских гарнизонов в дикую местность. Стратегический вызов в незагруженный сектор (`CallMilitiaReinforcementsNoTactical`) позволяет мгновенно телепортировать гарнизоны городов по всей карте за 0 минут. |
| **M7** | ✅ Исправлено (`1ecba7c`) | `Tactical/Soldier Init List.cpp:3054–3059` | В `AddSoldierInitListMilitiaOnEdge` добавлена проверка `pSoldier->bTeam == MILITIA_TEAM` — подкрепления ополчения теперь корректно пишутся в историю кампании как `INCIDENT_REINFORCEMENTS_PLAYERSIDE`. |
| **M8** | ✅ Исправлено (`1ecba7c`) | `TacticalAI/Attacks.cpp:4627–4646` | `MoreFriendsThanEnemiesInNearbysectors` возвращает `FALSE` под землёй (`aZ > 0`) и использует безопасное вычитание `Reinforcements::ComputeNearbyReinforcementCount(...)` без переполнения `UINT16`. |
| **M9** | ⏳ Частично (Омерта исправлена в `1ecba7c`; ПВО — Этап 3) | `Reinforcement.cpp:65, 89, 130`, `Queen Command.cpp:633` | Несогласованность фильтра ПВО (`AllowReinforceSector`) между стационарными/мобильными врагами и ополчением оставлена на Этап 3; проверка Омерты приведена в соответствие в `IsGroupInARightSectorToReinforce` и `AssociateEnemiesWithStrategicGroups`. |
| **M10** | ℹ️ Не подтверждено (ложная тревога) | `TeamTurns.cpp:379–453` | При проверке всех вызовов `EndTurn()` подтверждено, что `EndTurn()` вызывается **только** по окончании хода игрока (`OUR_TEAM`), тогда как ИИ-команды вызывают `EndAITurn()` (где подкрепления не тикают). Таким образом, проверка уже выполняется один раз за раунд. |
| **M11** | ✅ Исправлено (`37fadd8`) | `Reinforcement.h/.cpp`, `Assignments.h/.cpp`, `Queen Command.cpp` | Удалён весь неиспользуемый мёртвый код (`ARRemoveMilitiaMan`, `ARMoveBestMilitiaManFromAdjacentSector`, `MilitiaInFiveSectorsOfRank`, `IS_ONLY_IN_CITIES`, дубликаты в `Assignments.cpp`, мёртвый `static ubPredefinedInsertionCode`). |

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
- Проходимости (`GROUNDBARRIER` / `EDGEOFWORLD`) и дорожных границ (`GetTraversability() == ROAD`)
- Защиты Омерты (`!= INSANE`)
- Правил для ПВО (`REINFORCEMENTS_FROM_SAM`) и разделения «Города/ПВО vs Дикая местность» (`REINFORCEMENTS_SCOPE`)
- Зелёных/жёлтых/красных ограничений роуминга ополчения в дикой местности (`MILITIA_REINFORCEMENTS_RESPECT_ROAMING_RESTRICTIONS`, при этом ручной радиовызов игрока всегда имеет приоритет)
- Минимального остатка гарнизона в соседнем секторе (`MIN_ENEMY_GARRISON_REMAINING`, `MIN_MILITIA_GARRISON_REMAINING`)
- Требования радиста и глушения (включая опциональное исключение для городов)

Все потребители — подсчёт и привязка ячеек в автобое, старт боя, активная тактика, индикатор `[N]` на тактической панели и оценка ИИ радиста — вызывают **одну и ту же функцию**. Это гарантирует 100% совпадение между тем, что показывает интерфейс, кто входит в бой и с какого сектора списываются потери.

Важно: **стратегические атаки несколькими группами**, которые реально входят в сектор боя одновременно (например, массированная контратака на Драссен или атака игрока несколькими отрядами с разных сторон), являются стратегическим входом в бой, а не подкреплением из соседних секторов — поэтому `REINFORCEMENTS_SCOPE` на них не влияет.

#### Принцип 2 — Единый таймер волн на бой (унифицированный для врагов и ополчения)
Убрать и сломанный пропуск при `ubNumEnemy > ubSlots` (C5), и сломанную рекурсию ополчения (C4), используя единый набор опций темпа и размера волн (`MIN_DELAY_REINFORCEMENTS`, `RND_DELAY_REINFORCEMENTS`, `MIN_ENTER_REINFORCEMENTS`, `RND_ENTER_REINFORCEMENTS`) для обеих сторон.

Хранить явное состояние счётчика волн на текущий бой (сбрасываемое при загрузке сектора / конце боя):
1. Ждать тревоги (`bAwareOfOpposition >= 1`).
2. При поднятии тревоги (и после выхода каждой волны) один раз бросать таймер следующей волны:
   - Первая волна: `nextWaveTurn = currentTurn + MIN_DELAY_REINFORCEMENTS + Random(RND_DELAY_REINFORCEMENTS + 1)`
   - Последующие волны: `nextWaveTurn = currentTurn + 1 + Random(RND_DELAY_REINFORCEMENTS + 1)` (чтобы `MIN_DELAY_REINFORCEMENTS` был именно начальной задержкой подхода, а `RND_DELAY_REINFORCEMENTS` задавал интервал между волнами).
3. Когда `currentTurn >= nextWaveTurn`:
   - Один раз бросать размер волны: `waveSize = min(freeSlots, MIN_ENTER_REINFORCEMENTS + Random(RND_ENTER_REINFORCEMENTS + 1))`.
   - В простом цикле `for` (без рекурсии!) набрать до `waveSize` бойцов, сгруппировав бойцов из одного соседнего сектора в один вызов `AddEnemiesToBattle` / `AddSoldierInitListMilitiaOnEdge`, чтобы они выходили на край карты слаженной группой.
   - Никогда не списывать из соседнего `SectorInfo` больше бойцов, чем реально заспавнилось (никаких «зависших» бойцов и утечек `static`-переменных).

#### Принцип 3 — Жизненный цикл старта боя, засад и возврата ополчения
- **Отложенный `DoMilitiaHelpFromAdjacentSectors()`** до реального входа в тактику (уже исправлено в `1ecba7c` / `r3334`).
- **Защита засад:** запрет мгновенных и автоматических подкреплений ополчения при засаде врага при сохранении ручного радиовызова в тактике (уже исправлено в `e8566b7` / `r3335`).
- **Безопасный возврат ополчения после победы (`MILITIA_REINFORCEMENTS_RETURN_AFTER_BATTLE = TRUE`):**
  - Во время боя ведутся только счётчики по 4 направлениям (`uint8_t militiaSentFromDir[4][3]` — `С/В/Ю/З × Зелёные/Обычные/Ветераны` + `uint16_t nonReturningMilitia` для местного гарнизона и ручных радиовызовов) в `Feature/Reinforcements/ReinforcementState` (сохраняются при сохранении посреди боя через `SAVE_SECTION_REINFORCEMENTS` без смены версии сейва `151` и без поюнитового трекинга; обнуляются после боя).
  - При чистой победе в секторе внутри `HandleMilitiaPromotions()` **после** повышений и **до** `ResetMilitia()`:
    1. `Reinforcements::ComputeMilitiaReturnPlan()` вычисляет пропорциональную долю выживших для каждого соседнего направления (с учётом лимита сектора и отсутствия врагов), возвращая сначала исходные ранги (`ELITE -> REGULAR -> GREEN`), а при сдвиге рангов после повышений — добирая из старших выживших рангов.
    2. Счётчики переносятся обратно через `StrategicRemoveMilitiaFromSector` / `StrategicAddMilitiaToSector`, после чего счётчики боя сбрасываются.
    3. `ResetMilitia()` сначала вызывает `TeamDropAll(MILITIA_TEAM)` (всё снаряжение безопасно остаётся на земле в секторе боя, ничего не теряется и не телепортируется) и переспавнивает только оставшийся местный гарнизон.

---

### 2. Финальный план INI-опций (упрощённая и единая схема)

Из старых ключей сохраняется только `ALLOW_REINFORCEMENTS` (как главный выключатель для совместимости со старыми модами); скрытых фоллбэков на остальные устаревшие ключи нет, чтобы избежать путаницы.

#### A. География, зона действия и резервы гарнизонов
```ini
[Reinforcements Settings]

; Главный выключатель всех подкреплений (сохранён для совместимости со старыми INI модов).
ALLOW_REINFORCEMENTS = TRUE

; Зона действия автоматических подкреплений из соседних секторов (единая для ВРАГОВ и ОПОЛЧЕНИЯ):
;   0 = Выключено (автоматических подкреплений между секторами нет)
;   1 = Только Город/ПВО <-> Город/ПВО (любой городской сектор через GetTownIdForSector() + ПВО)
;   2 = Город/ПВО <-> Город/ПВО, а также любые соседние сектора, соединённые ДОРОГОЙ
;       (GetTraversability() == ROAD) — разрешает Дикая местность <-> Дикая местность и Дикая местность <-> Город/ПВО по дорогам
;   3 = Откуда угодно и куда угодно (включая бездорожье в дикой местности и вне дорог Город/ПВО <-> Дикая местность)
; Примечание: во всех режимах 1..3 выход из ПВО и выход из Города в дикую местность отдельно
; регулируются опциями REINFORCEMENTS_FROM_SAM и REINFORCEMENTS_FROM_TOWN ниже.
REINFORCEMENTS_SCOPE = 2

; Могут ли стационарные гарнизоны ПВО покидать свой сектор ПВО для подкрепления соседнего сектора (враги и ополчение).
; (Соседние города по-прежнему могут приходить на помощь атакованному ПВО при REINFORCEMENTS_SCOPE >= 1.)
REINFORCEMENTS_FROM_SAM = FALSE

; Могут ли городские гарнизоны покидать зону Город/ПВО для подкрепления соседнего ДИКОГО сектора (враги и ополчение).
; (НЕ блокирует подкрепления Город <-> Город и Город -> ПВО; действует в SCOPE = 2 по дорогам и в SCOPE = 3 везде.)
REINFORCEMENTS_FROM_TOWN = FALSE

; Минимальный остаток стационарного гарнизона в соседнем секторе (оставлены раздельными ради геймплея).
MIN_ENEMY_GARRISON_REMAINING = 12
MIN_MILITIA_GARRISON_REMAINING = 0
```

#### B. Режимы боя (Автобой, Старт боя, Активная тактика)
```ini
; Разрешить подкрепления из соседних секторов в автобое (враги и ополчение)?
AUTORESOLVE_REINFORCEMENTS = TRUE

; Разрешить подкрепления волнами во время активного тактического боя (враги и ополчение)?
TACTICAL_REINFORCEMENTS = TRUE

; Могут ли соседние мобильные отряды врага входить мгновенно на 0-м ходу тактического боя
; (всегда выключено при засаде врага):
;   0 = Никогда на 0-м ходу (все соседние подкрепления приходят только волнами в тактике)
;   1 = Только когда враг атакует сектор игрока [текущее поведение]
;   2 = И при обороне, и при атаке игрока
BATTLE_START_ENEMY_REINFORCEMENTS = 1

; Если TRUE — выжившие ополченцы, пришедшие из соседних секторов в тактический бой,
; после победы возвращаются в свои исходные сектора (с сохранением повышений;
; снаряжение предварительно сбрасывается в секторе боя через TeamDropAll).
MILITIA_REINFORCEMENTS_RETURN_AFTER_BATTLE = FALSE
```

#### C. Радиосвязь и ограничения роуминга ополчения
```ini
; Требуется ли врагу живой радист для вызова тактических подкреплений:
;   0 = Не требуется
;   1 = Требуется вне городов (в городских секторах есть проводная связь / подкрепления идут всегда)
;   2 = Требуется везде, включая города [фактическое поведение кода сейчас]
ENEMY_RADIO_OPERATOR_REINFORCEMENTS = 1

; Может ли радист игрока вручную вызывать ополчение в обход REINFORCEMENTS_SCOPE / REINFORCEMENTS_FROM_SAM / REINFORCEMENTS_FROM_TOWN?
RADIO_CALL_IGNORE_SCOPE = FALSE

; Разрешить радистам мгновенно перебрасывать ополчение между незагруженными секторами на стратегической карте?
ALLOW_STRATEGIC_RADIO_MILITIA_CALL = TRUE

; При RESTRICT_ROAMING = TRUE требовать, чтобы АВТОМАТИЧЕСКИЕ подкрепления ополчения в дикой местности
; соблюдали выставленные игроком зелёные/жёлтые/красные сектора на стратегической карте:
;   - Красный (NO_ENTER) на секторе боя: ополчение само туда не пойдёт
;   - Жёлтый (NO_LEAVE) на соседнем секторе: ополчение само не покинет пост
; (Действует только в дикой местности; ручной радиовызов игрока всегда имеет приоритет.)
MILITIA_REINFORCEMENTS_RESPECT_ROAMING_RESTRICTIONS = TRUE
```

#### D. Единый темп волн, размер и честность выхода на край карты
```ini
; Единый темп и размер тактических волн (для ВРАГОВ и ОПОЛЧЕНИЯ)
MIN_DELAY_REINFORCEMENTS = 3
RND_DELAY_REINFORCEMENTS = 4
MIN_ENTER_REINFORCEMENTS = 4
RND_ENTER_REINFORCEMENTS = 4

; Процент ОД (0..100), с которым подкрепления выходят на край карты в ход появления.
; 0 = 0 ОД в ход выхода (возвращает идею HEADROCK); 50 = половина ОД; 100 = полные ОД.
REINFORCEMENTS_ARRIVAL_AP_PERCENT = 50
```

---

### 3. Статус внедрения и дальнейший план

1. **✅ Этап 1 — Очистка и чистые багфиксы (выполнено в `37fadd8`, `56697fc`, `1ecba7c` / `r3334`):**
   - Удалён мёртвый код (**M11**), выделена тестируемая чистая логика в `Feature/Reinforcements/ReinforcementLogic.{h,cpp}` с тестами `doctest` (ASan).
   - Исправлены **C1**, **C2**, **C3**, **C8**, **M3**, **M4**, **M7**, **M8**.
2. **✅ Этап 2 — Починка тактических волн, предбоевого диалога и засад (выполнено в `1ecba7c` / `r3334` и `e8566b7` / `r3335`):**
   - Заменена рекурсивная `AddPossiblePendingMilitiaToBattle()` (**C4**) и исправлена проверка темпа волн в `AddPossiblePendingEnemiesToBattle()` (**C5**) с сохранением текущей вероятностной модели INI без изменения формата сейвов.
   - Отложен `DoMilitiaHelpFromAdjacentSectors()` до реального входа в тактику и добавлена очистка `guiDirNumber` при автобое/отступлении (**C7**).
   - `CheckForEndOfBattle()` больше не подтягивает соседние сектора при победе (**M5**), исправлены баги подкреплений при засадах (**C9**).
3. **✅ Этап 3 — Единая политика допуска и упрощённые INI-опции (выполнено в `18f0b26` / `r3337`):**
   - Внедрены `CanSectorReinforce(...)` и `GetReinforcingAdjacentSectors(...)`, враги и боевые подкрепления полностью отвязаны от `MilitiaSquads.cpp::GenerateDirectionInfos` (**C6**, **M9**), поддержаны `REINFORCEMENTS_SCOPE` (0–3 с проверкой дорог `ROAD`), `REINFORCEMENTS_FROM_SAM`, `REINFORCEMENTS_FROM_TOWN` и `MILITIA_REINFORCEMENTS_RESPECT_ROAMING_RESTRICTIONS`.
   - Добавлены `Feature/Reinforcements/ReinforcementState.{h,cpp}` + `SAVE_SECTION_REINFORCEMENTS` (без поломки формата сейвов), детерминированные таймеры волн на бой, масштабирование ОД при появлении в `BeginTeamTurn` (`REINFORCEMENTS_ARRIVAL_AP_PERCENT`), разделение стратегических атак несколькими группами и подкреплений на 0-м ходу (`BATTLE_START_ENEMY_REINFORCEMENTS` 0/1/2), опция `ENEMY_RADIO_OPERATOR_REINFORCEMENTS` (0/1/2) в волнах и индикаторе `[N]`, учёт отказа «Нет» в автобое и счётчиковый возврат ополчения `MILITIA_REINFORCEMENTS_RETURN_AFTER_BATTLE` (**M1**, **M2**, **M6**). Базовый `Data-1.13\Ja2_Options.INI` обновлён, пройдены 133/133 ASan-теста `doctest` и сборка `Debug`/`Release`/`MapEditor`.
   - **Оптимизация формата сохранения (`fcca0ae` / `r3400`):** пообъектный флаг прибытия с масштабированными ОД перенесён из 256-байтного массива `arrivalApPending[256]` в неиспользуемый бит `SOLDIER_REINFORCEMENT_ARRIVAL_AP` (`0x00000100`) поля `SOLDIERTYPE::usSoldierFlagMask2`, что сократило секцию `SAVE_SECTION_REINFORCEMENTS` с `284` байт (V1) до `28` байт (V2) с автоматической миграцией старых V1-сейвов без потерь и убрало хук `ClearSoldierTracking` из `TacticalRemoveSoldier`.

---

[← 8. Разработка](Разработка) | [На главную](Home)
