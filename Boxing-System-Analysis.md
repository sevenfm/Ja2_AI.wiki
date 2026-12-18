[← 8. Разработка](Разработка) | [На главную](Home)

# JA2 1.13 / Ja2_AI — Система бокса в Сан-Моне: подробный анализ кода, аудит багов и план рефакторинга

В этой статье выполнен сквозной технический разбор подсистемы бокса в **Ja2_AI** в связке с базовыми данными **`Data-1.13`** (и ванильными ресурсами `Data/` / `.slf` по `vfs_config.113.ini`): C++-логики ядра, NPC-скриптов (`087.npc`, `086.npc`, `093.npc`), карты `D5.DAT`, скриптов Lua (`HourlyUpdate.lua`, `strategicmap.lua`, `StrategicEventHandler.lua`), XML-таблиц (`Items.xml`) и тактического ИИ (`BoxerDecideAction.cpp`).

* **Часть I** — полная архитектура подсистемы: конечный автомат, запуск и завершение боя, NPC/Lua-сценарии, создание/масштабирование/лечение боксёров, экономика, тактические правила и ИИ.
* **Часть II** — подтверждённый аудит багов и краевых случаев (**C1–C5**, **M1–M9**, **L1–L9**) с точными файлами, строками и статусом исправления.
* **Часть III** — план низкорискового рефакторинга и дальнейших улучшений в соответствии с `docs/CODING_GUIDELINES.md` и `docs/REFACTORING_GUIDELINES.md`.

> [!NOTE]
> **Статус исправлений в ветке `main`:**
> * **`fdb28ee`** — полностью исправлены все критические, серьёзные и минорные баги **C1–C5**, **M1–M9**, **L1–L8** в C++ (без правки бинарных `.npc`, `Items.xml` и без смены `SAVE_GAME_VERSION = 151`) и синхронизирован `GameDirectory/Data/Scripts/HourlyUpdate.lua` (а также все 5 копий `HourlyUpdate.lua` в модпаке `Gamedir`: `Data`, `Data-1.13`, `Data-AV`, `Data-Bigmaps`, `Data-DSM`). Введено автоматическое восстановление живых отдохнувших боксёров при входе в D5 (`HealRestedBoxersOnSectorEntry()`), единые хелперы `IsBoxingSector()`, `ResetBoxerIDs()`, `IsLegalBoxingKnuckles()`. Из списка аудита остаётся только краевой случай **L9** (предметы, разложенные до старта боя / прямой сброс из панели инвентаря) и опциональное выделение чистой математики в `Feature/Boxing/`.
> * **`ec72cd1`** — усилена совместимость с тотальными модами и старыми `.exe`: `HealBoxers()` и `ResetDarrenBoxingDialogueDay()` выполняются в C++ до раннего выхода `HOURLY_QUEST_LUA_ONLY` (убран вызов `HealBoxers()` из `HourlyUpdate.lua`, чтобы скрипт безопасно работал даже на старых/до-фиксовых сборках); сброс `ubLastDateSpokenTo` Даррена в `15:00` ограничен условием `CheckFact(FACT_VAN_HAUSSEN_EXPLAINED_BOXING_RULES, DARREN)`; подавление дублирующей записи `32` (`MONEY`) в `NPC.cpp` ограничено проверкой сигнатуры `087.npc` (`Rec 23: NPC_ACTION_DARREN_PAYS_PLAYER -> DARREN:32`), чтобы не затрагивать моды вроде Urban Chaos, переиспользующие профиль `87`.
> * **`04918f6`** — унифицировано постепенное восстановление здоровья боксёров на уровне **`Random(2)` HP/час** (`0–1` HP/час, в среднем `~12` HP/сутки) как при загруженном D5 (`HealBoxers()`), так и при выгруженном секторе (`NewWayOfLoadingCiviliansFromTempFile()` в `Tactical/Enemy Soldier Save.cpp` через `IsBoxerGridNo()` + `CalcOfflineBoxerHealing()` вместо прежних `+4` HP/час); удалено мгновенное лечение на входе `HealRestedBoxersOnSectorEntry()`, так что реальное время простоя каждого боксёра индивидуально зависит от тяжести полученных им в бою травм.
> * **`8effdb2`** — вызов `CheckOnBoxers()` перенесён в `HealBoxers()` (чтобы раненые боксёры в D5 лечились каждый час даже без предварительного разговора с Дарреном), а избыточный хак `if (ubNPC == DARREN) CheckOnBoxers();` и лишний `#include "Boxing.h"` удалены из `TacticalAI/NPC.cpp`.

Связанное руководство для игроков: **[Бокс в Сан-Моне](Бокс-в-Сан-Моне)**.

---

## Часть I — Архитектура и техническое устройство

### 1. Карта исходного кода и файлов данных

Логика бокса распределена по 6 слоям движка и игровых данных:

| Слой | Ключевые файлы | Ответственность |
| :--- | :--- | :--- |
| **Ядро бокса** | `Tactical/Boxing.h`, `Tactical/Boxing.cpp` | Конечный автомат `gTacticalStatus.bBoxingState`, поиск/выбор/лечение боксёров, проверка движения в ринге, завершение боя и выход из ринга (`ExitBoxing`, `EndBoxingMatch`, `BoxingPlayerDisqualified`, `TriggerEndOfBoxingRecord`, `HealBoxers`) |
| **Диалоги и NPC** | `Tactical/Interface Dialogue.cpp`, `Tactical/interface Dialogue.h`, `TacticalAI/NPC.cpp`, `TacticalAI/NPC.h`, `Data-1.13/NpcData/087.npc`, `Data/Npcdata.slf` (`086.NPC`, `093.NPC`, `*.EDT`) | Ставки `$1000–$5000`, вызов Кингпина через Спайка, запуск гонга, выплата выигрыша, переключение на квест Золотой Чаши |
| **Стратегия, время и Lua** | `Strategic/Hourly Update.cpp`, `Strategic/Quests.cpp`, `Strategic/Strategic Event Handler.cpp`, `Strategic/strategicmap.cpp`, `Strategic/Strategic Movement.cpp`, `Strategic/LuaInitNPCs.cpp`, `Strategic/Luaglobal.cpp`, `Data-1.13/Scripts/HourlyUpdate.lua`, `strategicmap.lua`, `StrategicEventHandler.lua` | Часы работы клуба (`15:00–02:00`), суточный отдых после 3 побед, почасовое лечение, сброс `gubBoxerID` при входе в D5, полночный сброс кассы Даррена (`$15 000`), динамические факты `FACT_*` |
| **Тактические правила и боёвка** | `Tactical/Overhead.cpp`, `Tactical/Soldier Control.cpp`, `Tactical/SoldierDamage.cpp`, `Tactical/HandToHand.cpp`, `Tactical/Handle Items.cpp`, `Tactical/Points.cpp`, `Tactical/TeamTurns.cpp`, `Tactical/DoorInterruptHandler.cpp`, `Tactical/Interface Panels.cpp`, `Tactical/SoldierUtils.cpp`, `Tactical/fov.cpp`, `Tactical/opplist.cpp`, `Tactical/PATHAI.cpp` | Половинные ОД, реген дыхания, CTH, контратаки/перехваты OIS, анти-инстакилл, мгновенный KO, правила оружия и дисквалификации, подавление обычных перехватов, маскировка `CONSIDERED_NEUTRAL` |
| **Тактический ИИ** | `ModularizedTacticalAI/src/LegacyAIPlan.cpp`, `TacticalAI/BoxerDecideAction.cpp`, `TacticalAI/CivilianDecideAction.cpp`, `TacticalAI/FindLocations.cpp`, `TacticalAI/AIMain.cpp`, `TacticalAI/DecideAction.cpp`, `TacticalAI/Knowledge.cpp`, `TacticalAI/AIList.cpp`, `TacticalAI/AICoverTerrain.cpp`, `TacticalAI/AIRolesWeapons.cpp` | Вход/выход из ринга, выбор удара и обхода, выдача кастета, отступление при нехватке дыхания, поведение зрителей, игнорирование не-боксёров |
| **Данные карты, профилей, сейвов и INI** | `Data/Maps.slf:D5.DAT`, `Data-1.13/TableData/Items/Items.xml`, `Data-1.13/TableData/MercProfiles.xml`, `Data-1.13/Skills_Settings.INI`, `Data-1.13/Mod_Settings.ini`, `SaveLoadGame.cpp`, `Laptop/history.cpp` | Размещение 3 боксёров на тайлах `11393/11233/11073` в комнате рядом с рингом (комната `29`), сериализация глобалов в `sGeneralInfo`, журнал истории |

### 2. Конечный автомат (`BoxingStates`)

Состояние бокса хранится в `gTacticalStatus.bBoxingState` (`Tactical/Overhead Types.h:632-641`):

```mermaid
stateDiagram-v2
    [*] --> NOT_BOXING
    NOT_BOXING --> BOXING_WAITING_FOR_PLAYER : Даррен Rec 20/31<br/>NPC_ACTION_START_BOXING_MATCH<br/>(PauseGame + гонг)
    BOXING_WAITING_FOR_PLAYER --> PRE_BOXING : 1 PC вошёл в Room 29<br/>(PickABoxer -> ИИ-боксёр non-neutral)
    BOXING_WAITING_FOR_PLAYER --> NOT_BOXING : 2+ PC в Room 29<br/>(Disqualified -> NOT_BOXING)
    PRE_BOXING --> BOXING : В Room 29 ровно 2 бойца<br/>(1 PC + 1 AI -> EnterCombatMode)
    PRE_BOXING --> NOT_BOXING : 2+ PC в Room 29 или [M] Abandon
    BOXING --> WON_ROUND : ИИ-боксёр KO (HandleCollapseCheck)<br/>или убит (bLife <= 0)
    BOXING --> LOST_ROUND : PC-боксёр KO или убит
    BOXING --> DISQUALIFIED : Выход с ринга / 2+ PC /<br/>запрещённое оружие / дроп / бросок
    BOXING --> NOT_BOXING : Огнестрел/открытая война<br/>или [M] Abandon
    WON_ROUND --> NOT_BOXING : ExitBoxing() -> выход из Room 29<br/>-> TriggerEndOfBoxingRecord()<br/>(UnPauseGame + ClearAllBoxerFlags)
    LOST_ROUND --> NOT_BOXING : ExitBoxing() -> выход из Room 29<br/>-> TriggerEndOfBoxingRecord()
    DISQUALIFIED --> NOT_BOXING : ExitBoxing() -> выход из Room 29<br/>-> TriggerEndOfBoxingRecord()
```

**Ключевые константы (`Tactical/Boxing.h`):**
* Сектор клуба: `BOXING_SECTOR_X = 5`, `BOXING_SECTOR_Y = 4`, `BOXING_SECTOR_Z = 0` (**D5**).
* Номер комнаты ринга: `BOXING_RING = 29`; зал вокруг ринга: `ROOM_SURROUNDING_BOXING_RING = 3` (в `Tactical/fov.cpp:870` при снятии крыши комнаты `3` в D5 принудительно снимается и крыша комнаты `29`).
* Стартовые позиции 3 боксёров (`Tactical/Boxing.cpp:27`): `gsBoxerGridNo[3] = { 11393, 11233, 11073 }`.
* Сериализуемые глобалы (`SaveLoadGame.cpp:320-386, 7780-7853, 8335-8411`): `gsBoxerGridNo[3]`, `gubBoxerID[3]`, `gfBoxerFought[3]`, `gfLastBoxingMatchWonByPlayer`, `gubBoxingMatchesWon`, `gubBoxersRests`, `gfBoxersResting`, плюс `gTacticalStatus.bBoxingState`.

---

### 3. Сценарий запуска, завершения и выплаты (NPC-скрипты `Data-1.13`)

В `Data-1.13/NpcData/087.npc` (Даррен, профиль `87`) отличается от ванильного `Data/Npcdata.slf:087.NPC` снятием условия `factF=230` (`FACT_NO_CLUB_FIGHTING_ALLOWED`) на записях **21, 22, 23, 24** — это 1.13-фикс, чтобы Даррен завершал 3-й бой и выплачивал выигрыш даже когда `BoxersAvailable()` уже стал `0`.

**Полная цепочка событий:**

1. **Инициация разговора с Дарреном (`NPC.cpp:1985-2025`):**
   * При проверке фактов бокса (`FACT_NO_CLUB_FIGHTING_ALLOWED`, `FACT_NO_BOXERS_AVAILABLE`, `FACT_ANOTHER_FIGHT_POSSIBLE`), запуске боя (`NPC_ACTION_START_BOXING_MATCH`) и в `HealBoxers()` вызывается `CheckOnBoxers()` *(старый избыточный хак `if (ubNPC == DARREN) CheckOnBoxers();` в `NPC.cpp` удалён в `8effdb2`)*.
   * Если `FACT_VAN_HAUSSEN_EXPLAINED_BOXING_RULES` (`281`) ещё `FALSE`, принудительно сбрасывается `QUOTE_FLAG_SAID` у записи `11` (`NPC.cpp:1993`).
   * **Первый визит** (или повторный, пока `FACT 281 == FALSE`): дружелюбный/прямой подход попадает в **Rec 11** (`quote 15-16`, `factF=230`, `action=135 = NPC_ACTION_DARREN_REQUESTOR`).
   * **Последующие дни** (когда `FACT 281 == TRUE` и `Rec 11` уже стерта флагом `QUOTE_FLAG_ERASE_ONCE_SAID`): при подходе на новый день (`uiDay > ubLastDateSpokenTo`) должна срабатывать `APPROACH_SPECIAL_INITIAL_QUOTE` → **Rec 28** (`quote 35`, `factT=281`, `factF=230`, `action=135`). *(Сломано багом **C1**!)*
   * **Повторный бой в тот же вечер:** после завершения предыдущего боя (победа: **Rec 33** `APPROACH_DONE_GIVING_ITEM` → `action=249 = NPC_ACTION_TRIGGER_DARREN_OR_KINGPIN_IMPRESSED` → если `BoxerAvailable()`, триггерит **Rec 25**; поражение: **Rec 24** → триггерит **Rec 25**). **Rec 25** требует `FACT_ANOTHER_FIGHT_POSSIBLE` (`210`) и вызывает `action=207 = NPC_ACTION_FIGHT_AGAIN_REQUESTOR`.
   * В окне Да/Нет (`Interface Dialogue.cpp:4825-4844`):
     * `DARREN_REQUESTOR`: Да → **Rec 13** (`setFact=99 = FACT_DARREN_EXPECTING_MONEY`, триггерит Спайка `93:13` — отойти на `10450`); Нет → **Rec 12** (`action=250 = NPC_ACTION_TRIGGER_KINGPIN_IMPRESSED`).
     * `FIGHT_AGAIN_REQUESTOR`: Да → **Rec 30** (`setFact=99`); Нет → **Rec 12**.
2. **Приём ставки (`NPC.cpp:1208-1286`):**
   * Игрок передаёт `MONEY` (`usItem=219`), попадает в **Rec 14** (`factT=99`, `factF=230`, `action=141 = NPC_ACTION_DARREN_GIVEN_CASH`).
   * `< $1000` → **Rec 15** (`action=1`, отказ); `> $5000` → **Rec 16** (`action=1`, отказ).
   * `$1000..$5000`: записывается `gMercProfiles[DARREN].iBalance = uiMoneyAmount`, сбрасывается `FACT_DARREN_EXPECTING_MONEY`, деньги зачисляются через `PlaceObjectInSoldierProfile(DARREN, pObj)` (`NPC.cpp:2291`).
   * Если Кингпин в своём доме (`IN_KINGPIN_HOUSE`, комнаты `30..39` из `Mod_Settings.ini`) или **Rec 17** ещё не звучала:
     * **Даррен Rec 17** (`setFact=106`, `TURN_UI_OFF=65000`, `trig 93:11`) → **Спайк Rec 11** (бежит к `9673`, триггерит **Даррена Rec 19** — объяснение правил + `setFact=281`) → **Спайк Rec 12** (возврат на `9818`, триггерит **Кингпина Rec 11**) → **Кингпин Rec 11** (`NPC_ACTION_TELEPORT_NPC` на `11117`) → **Rec 12** (идёт на `10763 = KINGPIN_RING_TILE`) → **Rec 13** (`NPC_ACTION_KINGPIN_TRIGGER_25_OR_14`) → **Rec 14** (или **Rec 25**, если уже представлялся: `TURN_UI_ON=65001`, триггерит **Даррена Rec 20**).
   * Если Кингпин уже в клубе: сразу **Даррен Rec 31**.
   * И **Rec 20**, и **Rec 31** запускают `action=138 = NPC_ACTION_START_BOXING_MATCH` (`Interface Dialogue.cpp:2495`): `CheckOnBoxers()` → звук `BOXING_BELL` → `ClearAllBoxerFlags()` → `SetBoxingState(BOXING_WAITING_FOR_PLAYER)` (ставит паузу `PauseGame()`).
3. **Вход на ринг и старт (`Boxing.cpp:221-334`, `562-583`):**
   * На каждой пройденной клетке (`Overhead.cpp:1624, 1697` и `Soldier Ani.cpp:3104`) вызывается `BoxingMovementCheck(pSoldier)`.
   * Вход **1 PC** в комнату `29` в состоянии `BOXING_WAITING_FOR_PLAYER` переводит в `PRE_BOXING` и вызывает `PickABoxer()` (временно вешая `SOLDIER_BOXER` на PC, чтобы маскированный шпион стал видимым для боксёра — r8482 Flugente).
   * ИИ-боксёр подходит к рингу (`DecideActionBoxerEnteringRing`). Как только в комнате `29` оказывается `ubTotalInRing == 2 && ubPlayersInRing == 1`, обоим ставится `SOLDIER_BOXER`, состояние → `BOXING`, `gfLastBoxingMatchWonByPlayer = FALSE`, вызывается `EnterCombatMode(pInRing[Random(2)]->bTeam)`.
4. **Окончание боя и выход (`Boxing.cpp:37-194`):**
   * **KO (`Soldier Control.cpp:7662`):** в `HandleCollapseCheck()` (вызывается в начале хода) если боксёр в состоянии `bCollapsed` не может встать (`bLife < OKLIFE || bBreath < OKBREATH || bSleepDrugCounter > 0 || !fEnoughPlace`), sevenfm закомментировал проверку `if (bTurnsCollapsed > 1)` → **`EndBoxingMatch(this)` вызывается немедленно на первом же ходе**!
   * **Смерть (`Overhead.cpp:10242`):** при `pTarget->stats.bLife <= 0` в `BOXING` сразу вызывается `EndBoxingMatch(pTarget)`.
   * `EndBoxingMatch(pLoser)`: ставит `WON_ROUND` (увеличивает `gubBoxingMatchesWon`, ставит `gfLastBoxingMatchWonByPlayer = TRUE`, звук `BoxingVictory`) или `LOST_ROUND` (звук `BoxingLose`), триггерит **Даррена Rec 22** (`quote 24`, `action=205 = NPC_ACTION_HANDLE_END_OF_FIGHT`).
   * `BoxingPlayerDisqualified(pOffender, bReason)`: ставит `DISQUALIFIED`, звук `BoxingDisqualified`, триггерит **Даррена Rec 21** (`quote 29`, `action=205`).
   * `NPC_ACTION_HANDLE_END_OF_FIGHT` вызывает `ExitBoxing()`:
     * В два прохода (сначала ИИ-боксёр, затем PC-боксёр) для всех с `SOLDIER_BOXER` **внутри `BOXING_RING`**: ИИ-боксёр переводится в neutral (`SetSoldierNeutral` + `RecalculateOppCntsDueToBecomingNeutral`), PC получает временный флаг `SOLDIER_PCUNDERAICONTROL` (чтобы ИИ сам вывел его с ринга), снимается `SOLDIER_ENGAGEDINACTION`, `bAlertStatus = STATUS_GREEN`, восстанавливаются ОД (минимум 60% от `AP_MAXIMUM`), а живые раненые/без сознания поднимаются до `bLife = max(30, bLife)` и `bBreath = 100` с анимацией `BeginSoldierGetup()`.
     * Завершает боевой режим (`CheckForEndOfCombatMode(FALSE)`), ставит блокировку UI (`LU_BEGINUILOCK`).
   * Когда боец выходит из комнаты `29`, `BoxerDecideActionGreen` (`BoxerDecideAction.cpp:515`) вызывает `TriggerEndOfBoxingRecord(pSoldier)`:
     * Разблокирует UI (`LU_ENDUILOCK`), пишет запись в журнал (`HISTORY_WON_BOXING` / `LOST` / `DISQUALIFIED`), при победе триггерит **Даррена Rec 23**, при поражении **Rec 24**, затем ставит `SetBoxingState(NOT_BOXING)` (`UnPauseGame()`) и вызывает `ClearAllBoxerFlags()`.
   * **Выплата (`Rec 23` → `Interface Dialogue.cpp:3224-3270`):** `NPC_ACTION_DARREN_PAYS_PLAYER` выделяет из `bMoneySlot` Даррена сумму `iBalance * 2` в `bEmptySlot`, отдаёт её `ClosestPC` через `SoldierGiveItem` (плюс Rec 23 по ошибке также триггерит **Rec 32** с `gift=219` — см. баг **M6**). По окончании передачи срабатывает `APPROACH_DONE_GIVING_ITEM` → **Rec 33** (`NPC_ACTION_TRIGGER_DARREN_OR_KINGPIN_IMPRESSED`): если остался доступный боксёр — Даррен предлагает следующий бой (**Rec 25**); если `gfLastBoxingMatchWonByPlayer && !BoxerAvailable()` — срабатывает **Кингпин Rec 15** (приглашение в особняк, `FACT_CONVO_KINGPIN_1 = 98`, опыт `NPC_ACTION_GRANT_EXPERIENCE_3` в Rec 28, уход на `10149` → телепорт домой `13893`).

---

### 4. Создание, привязка, прогрессия и лечение боксёров

#### Создание на карте `D5.DAT`
Боксёры не имеют записей в `MercProfiles.xml` (`ubProfile == NO_PROFILE (200)`). Они размещены вручную в файле карты **`Data/Maps.slf:D5.DAT`** как 3 детальных слота гражданских (`bTeam = CIV_TEAM (4)`, `ubCivilianGroup = KINGPIN_CIV_GROUP (2)`, `fPriorityExistance = 1`, `bOrders = STATIONARY`, `bAttitude = DEFENSIVE`, без оружия):

| Слот | `gsBoxerGridNo` | `bBodyType` | `bLifeMax` | `bStrength` | `bDexterity` | `bAgility` | `bWisdom` | `bExpLevel` | Навыки STOMP из `PickABoxer()` (`Boxing.cpp:418-433`) |
| :-: | :-: | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :--- |
| `0` | `11393` | `BIGMALE (1)` | 70 | 83 | 60 | 60 | 64 | 3 | `BODYBUILDING_NT` (слот 0) |
| `1` | `11233` | `BIGMALE (1)` | 84 | 92 | 65 | 75 | 60 | 3 | `MARTIAL_ARTS_NT` (0) + `ATHLETICS_NT` (1) |
| `2` | `11073` | `REGMALE (0)` | 75 | 80 | 85 | 85 | 50 | 3 | `MARTIAL_ARTS_NT` (0) + `MARTIAL_ARTS_NT` (1) *(только если `REGMALE`)* |

> **Примечание:** поскольку у боксёров `ubProfile == NO_PROFILE`, работа их STOMP-навыков обеспечивается явным исключением `this->IsBoxer()` в `SOLDIERTYPE::CanHaveSkill()` (`Tactical/SoldierUtils.cpp:1356`).

#### Привязка (`CheckOnBoxers` / `ResetBoxers`)
* При входе в D5 (`Data-1.13/Scripts/strategicmap.lua:186` → `ResetBoxers()` в `LuaInitNPCs.cpp:10501`, а в C++ без Lua — `Strategic/strategicmap.cpp:2831`) массив `gubBoxerID[0..2]` сбрасывается в `NOBODY` (при этом `gfBoxerFought[]` сохраняется!).
* При проверке `BoxerAvailable()` / `BoxersAvailable()`, запуске боя (`NPC_ACTION_START_BOXING_MATCH`) и в `HealBoxers()` вызывается `CheckOnBoxers()` (`Boxing.cpp:411-451`), который для каждого `gubBoxerID[i] == NOBODY` в D5 берёт `WhoIsThere2(gsBoxerGridNo[i], 0)` и проверяет `bTeam == CIV_TEAM && ubProfile == NO_PROFILE && FindObjClass(pSoldier, IC_WEAPON) == NO_SLOT && IS_MERC_BODY_TYPE(pSoldier)`. *(Так как `IC_PUNCH` не входит в маску `IC_WEAPON`, кастет не ломает распознавание.)*

#### Прогрессия при повторных циклах (`gubBoxersRests`)
* В `PickABoxer()` (`Boxing.cpp:413-416`): `bStrength`, `bDexterity`, `bAgility`, `bLifeMax` увеличиваются на `gubBoxersRests * 5` (с ограничением `min(100, ...)`). *(Из-за кумулятивности и несинхронного `bLife` это содержит баг **M5**.)*
* В `SOLDIERTYPE::GetDamageResistance()` (`Tactical/Soldier Control.cpp:11878-11885`): если у солдата нет `BODYBUILDING_NT` (т.е. боксёры `1` и `2`; боксёр `0` уже имеет `25%` от `BODYBUILDING_NT`) и его `ubID` совпадает с `gubBoxerID[i]`, добавляется `min(gSkillTraitValues.ubBBDamageResistance, gubBoxersRests * 5)` (до `25%` по `Data-1.13/Skills_Settings.INI:627`). *(Утекает в другие сектора — см. **M8**.)*

#### Лечение и проверка готовности
* В ванильной JA2 боксёр считался доступным при `bLife >= OKLIFE (15)`. В **Ja2_AI** sevenfm ужесточил проверку в `PickABoxer()`, `BoxerAvailable()` и `BoxersAvailable()` (`Boxing.cpp:498, 560, 587`) до **`pBoxer->stats.bLife == pBoxer->stats.bLifeMax`**.
* Для восстановления здоровья при загруженном D5 работает `HealBoxers()` (`Boxing.cpp:730-763`), вызываемая **раз в час** из C++ `HourlyQuestUpdate()` (`Strategic/Hourly Update.cpp:294`, до ветвления `HOURLY_QUEST_LUA_ONLY`): полностью восстанавливает дыхание, обнуляет кровотечение и `iHealableInjury`, и добавляет **`Random(2)`** (`0..1`, в среднем `0.5` HP/час ≈ **`12` HP/сутки**, снижено с `Random(3)` в `04918f6`) к `bLife`.
* При **выгруженном** секторе D5 `NewWayOfLoadingCiviliansFromTempFile()` (`Tactical/Enemy Soldier Save.cpp:1230-1248`) для обычных гражданских начисляет `+4 HP/час` (`uiTimeSinceLastLoaded / 15`), но для тайлов боксёров D5 (`IsBoxingSector() && bTeam == CIV_TEAM && IsBoxerGridNo(sInsertionGridNo)`) с коммита `04918f6` вызывается `CalcOfflineBoxerHealing(uiElapsedMin)` — ровно то же `Random(2)` за каждый прошедший час (с ограничением цикла в `300` часов на экстремальных пропусках времени). Благодаря этому время восстановления каждого боксёра одинаково в онлайне и оффлайне и напрямую зависит от тяжести травм (лёгкий нокаут по дыханию ≈ 1 день, тяжёлое избиение до `30 HP` ≈ 3–5 дней).
* В Lua (`Strategic/LuaInitNPCs.cpp:12916`) функция `l_HealBoxers` делегирует в C++ `HealBoxers()` (сохранена для обратной совместимости), но `HourlyUpdate.lua` её не вызывает.

---

### 5. Экономика, расписание и конфликт C++ vs Lua (`HOURLY_QUEST_UPDATE_MODE`)

Ключевая настройка `HOURLY_QUEST_UPDATE_MODE` (`GameSettings.cpp:1013`) в `Data-1.13/Ja2_Options.INI` отсутствует, поэтому по умолчанию действует **`HOURLY_QUEST_CPP_ONLY = 0`**. Сравнение всех трёх режимов:

| Событие | `0 = CPP_ONLY` *(дефолт)* (`Hourly Update.cpp`) | `2 = LUA_ONLY` (`Data-1.13/Scripts/HourlyUpdate.lua`) | `1 = CPP_AND_LUA` |
| :--- | :--- | :--- | :--- |
| Открытие клуба (`FACT_CLUB_OPEN = TRUE`) | `15:00` | `15:00` | `15:00` (дважды) |
| Закрытие клуба (`FACT_CLUB_OPEN = FALSE`) | `02:00` | `02:00` | `02:00` (дважды) |
| Сброс `gfBoxerFought[0..2] = FALSE` | **`02:00`** | **`15:00`** | И в `15:00`, и в `02:00` |
| Цикл отдыха (`gfBoxersResting` / `gubBoxersRests`) | **`02:00`** (работает) | **`15:00` — СЛОМАНО** (`SetgfBoxersResting`/`SetgubBoxersRests` закомментированы!) | Работает только C++ в `02:00` |
| Лечение боксёров (`HealBoxers()`) | Каждый час (`+Random(3)` HP, только в D5) | **НЕТ** (не вызывается вообще!) | Каждый час |
| Сброс `DARREN.ubLastDateSpokenTo` | Каждый час — **СЛОМАНО** (баг **C1**: ставит `= uiDay`, блокируя повторные дни!) | Не выполняется (повторные дни доступны, но боксёры не лечатся!) | **СЛОМАНО** (баг **C1**) |

**Денежные потоки:**
* Ставка: `$1 000 .. $5 000`; выплата при победе: `2 × ставка` (чистый доход до `$5 000` за бой, `$15 000` за 3 боя).
* Касса Даррена сбрасывается в **00:00** (прямо посреди работы клуба `15:00–02:00`!) на `$15 000` и `iBalance = 0` (`StrategicEventHandler.lua:578-579` / `Strategic Event Handler.cpp:643-644`).
* Поскольку `NPC_ACTION_DARREN_PAYS_PLAYER` уменьшает только `pSoldier->inv[bMoneySlot]`, не обновляя `gMercProfiles[DARREN].uiMoney`, при ставках `$5000` × 3 профиль Даррена раздувается `$15 000 → $20 000 → $25 000 → $30 000`, оставляя у него в кармане `$20 000` после выплаты `$15 000` чистого выигрыша (см. **M6**).

---

### 6. Тактические правила и взаимодействие с другими системами

* **Очки действия (`Tactical/Soldier Control.cpp:846, 876`):** в `PRE_BOXING` и `BOXING` для **всех** солдат сектора `CalcActionPoints()` делится на `2`, а `MAX_AP_CARRIED` — на `2`.
* **Восстановление дыхания (`Tactical/Points.cpp:1230-1237`):** в `BOXING` боксёрам добавляется `sUnusedAPs += APBPConstants[AP_MINIMUM] * bLife / 100`, а общее ускорение регенерации ИИ (`!IsSoldierPC()`) для боксёров отключено.
* **Точность и урон H2H (`Tactical/HandToHand.cpp`, `Tactical/SoldierDamage.cpp`):**
  * Базовый CTH (`HandToHand.cpp:1780`): `50 + (iAttRating - iDefRating) / 3` вместо `67 + ...`.
  * Бонус за атаку со спины (`HandToHand.cpp:1834` и дубль в `360`): `+ (100 - iChance) / 2` *(применяется дважды — см. **M7**)*.
  * Защита от мгновенного убийства (`SoldierDamage.cpp:526-534`): для `IsBoxer()` в `BOXING` от `TAKE_DAMAGE_HANDTOHAND` при `bLife >= OKLIFE` урон ограничивается, чтобы оставить бойца при смерти (`1..6 HP`), а не убить с одного удара.
  * Реакция толпы (`SoldierDamage.cpp:1571`): звук `BoxingHitPlayer` при попадании в голову или высоком уроне.
* **Спецреакции в OIS (`!gGameOptions.fImprovedInterruptSystem`):**
  * **Контратака на промах (`HandToHand.cpp:946-995`):** если стоящий боксёр с `bActionPoints > 0` уклонился от удара спереди/сбоку, с шансом `EffectiveDexterity * (100 + bBreath) / 200` (вдвое ниже при `TakenHit()`) он немедленно бьёт в ответ (здесь `bAimMeleeLocation` выставляется корректно!).
  * **Встречный удар при движении (`Overhead.cpp:3210-3300`):** в `HandleAtNewGridNo` стоящий боксёр на расстоянии `<= 1` клетки может остановить двигающегося соперника и нанести удар *(содержит баги **M1** и **M4**)*.
* **Перехваты и двери:** `TeamTurns.cpp:1482` и `DoorInterruptHandler.cpp:299` полностью отключают обычные и дверные перехваты при `bBoxingState != NOT_BOXING`.
* **Оружие и предметы (`Overhead.cpp:9845-9868`, `Handle Items.cpp:2018-2073`):**
  * Разрешены только `NOTHING` и предметы с флагом `<BrassKnuckles>1</BrassKnuckles>` в `Items.xml` (в `Data-1.13` это `49 Dusters`, а также случайно `1626 Stun Gun`, `1636/1637 Flashlight` — см. **M9**).
  * `IC_BLADE` и остальные `IC_PUNCH` по боксёру → `BoxingPlayerDisqualified(..., BAD_ATTACK)`.
  * `SoldierHandleDropItem` внутри ринга и `HandleSoldierThrowItem` в клетку ринга во время `BOXING` → `BoxingPlayerDisqualified(..., BAD_ATTACK)`.
  * Любая другая атака (огнестрел, взрывчатка, метательное, атака не-боксёром) → `SetBoxingState(NOT_BOXING)` и враждебность `KINGPIN_CIV_GROUP`.
* **Шпионаж / маскировка (`Soldier Control.h:773`):** макрос `CONSIDERED_NEUTRAL(me, them)` явно добавляет `&& !(me->flags.uiStatusFlags & SOLDIER_BOXER && them->flags.uiStatusFlags & SOLDIER_BOXER)` (r8482), чтобы замаскированные наёмники могли боксировать.
* **Стратегическое движение (`Strategic/Strategic Movement.cpp:1578`):** пока `bBoxingState != NOT_BOXING`, входящие в D5 вражеские отряды ставятся в очередь исключений (`fExceptionQueue = TRUE`), чтобы бой армии не прервал поединок.
* **Сброс рюкзаков / разгрузка (`Tactical/TacticalActionHandlers.cpp:1155, 1192`):** командный сброс/подбор рюкзака игнорирует активных боксёров (`!IsBoxer()`).
* **Зрение (`Tactical/opplist.cpp:2458, 7618`):** для боксёров отключён `gfAllowLimitedVision` и подавляется часть стандартных проверок боевого обзора.
* **Быстрая перемотка ИИ (`TacticalAI/AIMain.cpp:3200`):** `SetFastForwardMode` отключён при `bBoxingState != NOT_BOXING`.

---

### 7. Тактический ИИ в боксе

Маршрутизация выполняется в `ModularizedTacticalAI/src/LegacyAIPlan.cpp` (`80, 101, 111, 121, 131`): любой боец с `IsBoxer()` направляется в `BoxerDecideActionGreen/Yellow/Red/Black` (`TacticalAI/BoxerDecideAction.cpp`). Остальные NPC на время `PRE_BOXING / BOXING / WON_ROUND / LOST_ROUND` пропускают ходы в `AIMain.cpp:317` и `AIList.cpp:183`, а в `CivilianDecideAction.cpp:60` лишь поворачиваются лицом к `CENTER_OF_RING`.

```mermaid
flowchart TD
    Plan["LegacyAIPlan (IsBoxer)"] --> State{"gTacticalStatus.bBoxingState"}
    State -- "PRE_BOXING" --> Enter["DecideActionBoxerEnteringRing()<br/>Идти в FindClosestBoxingRingSpot(TRUE)<br/>и повернуться к PC"]
    State -- "WON / LOST / DISQUALIFIED" --> Exit["BoxerDecideActionGreen()<br/>AI -> gsBoxerGridNo[i]<br/>PC -> FindClosestBoxingRingSpot(FALSE)<br/>Вышел -> TriggerEndOfBoxingRecord()"]
    State -- "BOXING" --> Black["BoxerDecideActionBlack()<br/>bAIMorale = MORALE_FEARLESS"]
    Black --> Punch["1. BoxerEvaluateAndExecutePunch()<br/>- CalcBestStab (IC_PUNCH или пустая рука)<br/>- Осторожность: резерв ОД на 2 удара при dist > 2<br/>- Не бить умирающего / без сознания<br/>- Попытка обойти с фланга (не в лоб)<br/>- Выбор зоны удара (БАГ M1: bAimShotLocation!)"]
    Punch -- "AI_ACTION_NONE" --> Close["2. BoxerCloseOrReposition()<br/>- Выдать BRASS_KNUCKLES если у PC кастет<br/>- Сближение с резервом ОД (или 1 шаг)<br/>- Пауза на дыхание (БАГ L1: всегда 0!)<br/>- Отход назад/по диагонали при низком дыхании<br/>- Поворот лицом к PC"]
```

**Дополнительные ограничения ИИ во время бокса:**
* `FindLocations.cpp:974, 2397`: запрет поиска укрытий и подбора оружия с земли.
* `PATHAI.cpp:1740`: штраф `+20` к стоимости прохода по клеткам с кровью и шариками (`MarblesExistAtLocation` / `BloodStrength`).
* `Knowledge.cpp:2248` и `AICoverTerrain.cpp:259`: единственная валидная цель/угроза для боксёра — другой боксёр.

---

## Часть II — Подтверждённый аудит багов и краевых случаев

Все перечисленные дефекты были подтверждены по исходному коду `Ja2_AI` и файлам `Data-1.13`; дефекты **C1–C5**, **M1–M9** и **L1–L8** исправлены в коммите **`fdb28ee`** *(отмечены ниже)*.

### Критические баги (ломают геймплей или другие сектора)

| ID | Статус | Место в коде | Суть дефекта и последствия |
| :---: | :---: | :--- | :--- |
| **C1** | ✅ `fdb28ee` | `Strategic/Hourly Update.cpp:344-348` | **Блокировка повторных дней бокса (опечатка `= uiDay` внутри `DebugQuestInfo`):** `pProfile->ubLastDateSpokenTo = uiDay - 1;` на следующей же строке перезаписывается выражением `pProfile->ubLastDateSpokenTo = uiDay` внутри аргумента `DebugQuestInfo(String(...))` (выполняется и в Release, и в Debug каждый час). В итоге на 2-й и все последующие дни условие `uiDay > pProfile->ubLastDateSpokenTo` (`NPC.cpp:2006`) **всегда ложно**, `APPROACH_SPECIAL_INITIAL_QUOTE` (запись 28 Даррена) не срабатывает, а запись 11 уже стёрта после `FACT 281`. В дефолтном режиме `HOURLY_QUEST_CPP_ONLY` повторный бокс в последующие дни полностью невозможен. |
| **C2** | ✅ `fdb28ee` | `Data-1.13/Scripts/HourlyUpdate.lua:32-42` | **Нерабочий `HOURLY_QUEST_LUA_ONLY` и конфликт с `CPP_AND_LUA`:** в `HourlyUpdate.lua` вызовы `SetgfBoxersResting(...)` и `SetgubBoxersRests(...)` закомментированы и заменены присваиванием локальным Lua-переменным (уничтожаемым при выходе из `LuaScopeState`), а `HealBoxers()` вообще не вызывается. В `LUA_ONLY` боксёры никогда не отдыхают и не лечатся; в `CPP_AND_LUA` сброс `gfBoxerFought` и отдых конфликтуют между `15:00` (Lua) и `02:00` (C++). *(Исправлено в `Hourly Update.cpp` и во всех `HourlyUpdate.lua`.)* |
| **C3** | ✅ `fdb28ee` | `Tactical/Boxing.cpp:649-675`<br>`Strategic/LuaInitNPCs.cpp:12916-12936`<br>`Strategic/strategicmap.cpp:2831` | **Четыре бага `HealBoxers()` и «заморозка» раненых боксёров:**<br>1. `gubBoxerID[0..2]` не сбрасывается при **выходе** из D5 (`HandleQuestCodeOnSectorExit`), а `HealBoxers()` не проверяет текущий сектор D5 → после ухода из D5 почасовое лечение лечит случайных солдат/врагов в других секторах с совпадающими `ubID`.<br>2. Выгруженный сектор D5 (`Maps\Temp\m_D5_0.dat`) никогда не лечится → уйдя из D5 после боя (где боксёра подняли до 30 HP), даже через 30 игровых дней боксёры останутся с 30 HP и не смогут драться (нужно ~40–70 часов сидеть внутри загруженного D5).<br>3. Нет проверки `pBoxer->bActive && pBoxer->stats.bLife > 0` → убитый в D5 боксёр (пока сектор не выгружен) **воскрешается** по `+0..2 HP/час` с `0` до `bLifeMax`.<br>4. В `l_HealBoxers` вдобавок отсутствует проверка `pSoldier != NULL`. |
| **C4** | ✅ `fdb28ee` | `TacticalAI/CivilianDecideAction.cpp:89-107` | **Утечка логики комнаты №29 на все сектора Арулько:** в `CivilianHandleBoxingSpectatorOrRingExit()` при `bBoxingState == NOT_BOXING` проверяется `InARoom(..., &usRoom) && usRoom == BOXING_RING` (`29`) **без проверки сектора `D5 (5, 4, 0)`**. Любой нейтральный гражданский в комнате `29` на **любой** карте Арулько принудительно выбегает из неё, а если его `ubID` совпал со старым `gubBoxerID[i]`, он бежит через всю карту на тайл `11393/11233/11073`. |
| **C5** | ✅ `fdb28ee` | `Tactical/Interface Panels.cpp:8515-8524` | **Сломанный выход на карту `[M]` во время боя:** `AbandonBoxingCallback` при подтверждении вызывает только `SetBoxingState(NOT_BOXING)`, но **не** вызывает `ExitBoxing()`, `ClearAllBoxerFlags()`, `SetSoldierNeutral()` и `LU_ENDUILOCK`. ИИ-боксёр остаётся враждебным (`bNeutral == FALSE`), на бойцах висят `SOLDIER_BOXER` / `SOLDIER_PCUNDERAICONTROL`, тактика остаётся в сломанном боевом состоянии. |

### Серьёзные баги (ломают ИИ, баланс, правила и экономику)

| ID | Статус | Место в коде | Суть дефекта |
| :---: | :---: | :--- | :--- |
| **M1** | ✅ `fdb28ee` | `TacticalAI/BoxerDecideAction.cpp:73, 271, 276, 281`<br>`Tactical/Overhead.cpp:3287-3296` | **Выбор зоны удара ИИ-боксёра не работает:** оба блока пишут выбранную цель (`AIM_SHOT_HEAD / LEGS / TORSO`) в `bAimShotLocation`, тогда как вся рукопашная логика (`HandToHand.cpp:128, 792, 846, 1157, 1795, 1800, 1808` и `Soldier Control.cpp:10215-10305`) читает **`bAimMeleeLocation`**, который остаётся `AIM_SHOT_RANDOM`. |
| **M2** | ✅ `fdb28ee` | `TacticalAI/BoxerDecideAction.cpp:189-219, 386-432`<br>`Tactical/Boxing.cpp:59, 573-582` | **ИИ-боксёр может выйти из ринга и дисквалифицировать игрока:** при обходе с фланга и отступлении ИИ-боксёра не проверяется `usRoom == BOXING_RING`. Если он шагнёт в дверной проём ринга (комната `3`), `BoxingMovementCheck` вызывает `BoxingPlayerDisqualified(pAIBoxer, BOXER_OUT_OF_RING)` (игрок теряет ставку), пишет `NO_PROFILE` в историю, снимает `SOLDIER_BOXER` с ИИ-боксёра, после чего `ExitBoxing()` **не сбрасывает его в neutral**, оставляя враждебным. |
| **M3** | ✅ `fdb28ee` | `TacticalAI/FindLocations.cpp:3149` | **Ошибка приоритета операторов `\|\|` / `&&`:** `(fInRing && usRoom == BOXING_RING) \|\| (!fInRing && usRoom != BOXING_RING) && LegalNPCDestination(...)` — при `fInRing == TRUE` (вход на ринг) `LegalNPCDestination()` не проверяется вообще, позволяя выбрать непроходимую клетку со структурой/канатами. |
| **M4** | ✅ `fdb28ee` | `Tactical/Overhead.cpp:3245` | **Инвертированный расчёт шанса во встречном ударе (OIS):** шанс встречной атаки считается от `EffectiveAgility(pSoldier)` и `pSoldier->bBreath` (**двигающегося** бойца вместо атакующего `pOpponent`!). *(Проверка `pOpponent->bActionPoints > 0` на строке `3239` намеренная: боксёр может уходить в отрицательные ОД при встречном ударе, поскольку `HandleItem`/`EVENT_SoldierBeginPunchAttack` для `IC_PUNCH` не блокируются `EnoughPoints`.)* |
| **M5** | ✅ `fdb28ee` | `Tactical/Boxing.cpp:413-416` | **Кумулятивный рост статов и несинхронный `bLifeMax`:** при каждом `PickABoxer()` статы растут на `+gubBoxersRests * 5` **поверх уже увеличенных** (за 3 отдыха `+5 + 10 + 15 = +30`, мгновенно упираясь в `100`), причём `bLifeMax` повышается без повышения `bLife` — боксёр выходит на ринг раненым (и потом требует ещё больше часов на лечение до `bLifeMax`). |
| **M6** | ✅ `fdb28ee` | `Tactical/Interface Dialogue.cpp:3224-3270`<br>`Data-1.13/NpcData/087.npc` (Rec 23 & 32)<br>`Tactical/Items.cpp:7609` | **Двойная выдача выигрыша (эксплойт) и рассинхрон кошелька Даррена:** Rec 23 вызывает `NPC_ACTION_DARREN_PAYS_PLAYER` (`SoldierGiveItem`) **и** триггерит Rec 32 (`gift=219 = MONEY`, если `!FACT_NO_CLUB_FIGHTING_ALLOWED`). Если `gpSrcSoldier` отошёл/недосягаем, `HandleNPCItemGiven` (`Interface Dialogue.cpp:1496`) роняет дубликат `2 × ставка` (до `$10 000`) на пол у ног Даррена, не отменяя основную передачу. Кроме того, `NPC_ACTION_DARREN_PAYS_PLAYER` не уменьшает `gMercProfiles[DARREN].uiMoney` (кошелёк Даррена раздувается до `$30 000`), не защищён от беззнакового переполнения `UINT32` при нехватке наличных и не удаляет пустой стек `$0`. *(Исправлено полностью в C++ без правки `087.npc`.)* |
| **M7** | ✅ `fdb28ee` | `Tactical/HandToHand.cpp:358-368, 1833-1845` | **Двойной бонус за удар со спины:** формула `iChance += (100 - iChance) / 2` применяется сначала внутри `CalcChanceToPunch()` (`1844`), а затем повторно сразу после возврата из неё (`367`), сокращая шанс промаха в 4 раза вместо 2. |
| **M8** | ✅ `fdb28ee` | `Tactical/Soldier Control.cpp:11878-11885` | **Утечка сопротивления урону боксёров в другие сектора:** из-за несброшенного `gubBoxerID` любой солдат (включая врагов) в другом секторе с `ubID == gubBoxerID[i]` получает бесплатное сопротивление урону `min(25, gubBoxersRests * 5)%`. |
| **M9** | ✅ `fdb28ee` | `Data-1.13/TableData/Items/Items.xml` (`1626, 1636, 1637`)<br>`Tactical/Overhead.cpp:9848` | **Электрошокер (`Stun Gun`, ID `1626`) и фонарики (`1636, 1637`) легальны на ринге:** в `Items.xml` у них выставлен тег `<BrassKnuckles>1</BrassKnuckles>`, поэтому проверка `!Item[usAttackingWeapon].brassknuckles` пропускает их без дисквалификации (а ИИ-боксёр получает в ответ только обычный кастет `BRASS_KNUCKLES`). *(Исправлено в C++ через `IsLegalBoxingKnuckles()` без правки `Items.xml`.)* |

### Минорные дефекты и краевые случаи

| ID | Статус | Место в коде | Суть дефекта |
| :---: | :---: | :--- | :--- |
| **L1** | ✅ `fdb28ee` | `TacticalAI/BoxerDecideAction.cpp:362` | Целочисленное деление `(100 - bBreath) * (100 - bBreath) / (2 * 100 * 100)` всегда равно `0` (`<= 10000 / 20000`) — вероятностная пауза для восстановления дыхания никогда не срабатывает (исправлено на `/ (2 * 100)`). |
| **L2** | ✅ `fdb28ee` | `TacticalAI/BoxerDecideAction.cpp:268-278` | Два последовательных `>` на одном `uiRoll` (`uiRoll > 100 - ubChanceHead`, затем `else if uiRoll > 100 - ubChanceLegs`) делают удары в ноги невозможными при `ubChanceLegs <= ubChanceHead`. |
| **L3** | ✅ `fdb28ee` | `TacticalAI/BoxerDecideAction.cpp:515-518`<br>`Tactical/Boxing.cpp:177-187`<br>`Laptop/history.cpp:1212` | Если ИИ-боксёр выходит с ринга последним (`CountPeopleInBoxingRing() == 0`), `TriggerEndOfBoxingRecord(pAIBoxer)` пишет в историю `ubProfile == NO_PROFILE (200)`, отображая пустое/некорректное имя в журнале. |
| **L4** | ✅ `fdb28ee` | `Tactical/Boxing.cpp:344-357, 369-381` | `CheckOnBoxers()` не проверяет `bTeam == CIV_TEAM` (безоружный PC на `11393/11233/11073` может быть записан в `gubBoxerID`), `BoxerExists()` не проверяет ни команду, ни оружие; в логе строки `355` выводится `ubID` вместо `uiLoop`. |
| **L5** | ✅ `fdb28ee` | `Tactical/Boxing.cpp:259-274` | Заход 2-го PC на ринг в фазе `PRE_BOXING` ставит `SetBoxingState(NOT_BOXING)` без `ExitBoxing()`/`ClearAllBoxerFlags()` (оставляя уже выбранного ИИ-боксёра не-нейтральным); нет проверки `pNonBoxingPlayer != NULL` перед `BoxingPlayerDisqualified()`. |
| **L6** | ✅ `fdb28ee` | `TacticalAI/BoxerDecideAction.cpp:315-325` | Выдача кастета ИИ-боксёру выполняется только в `BoxerCloseOrReposition()` (т.е. не на 1-м ходе, если боксёр сразу бьёт), а выданный `OBJECT_UNDROPPABLE` кастет остаётся у него навсегда и в последующих боях на голых кулаках. |
| **L7** | ✅ `fdb28ee` | `Tactical/Boxing.cpp:614-620` | Устаревший костыль в `SetBoxingState(NOT_BOXING)` принудительно выставляет `gfBoxerFought[0] = TRUE` при `BoxersAvailable() == 3`, сжигая первого боксёра при дисквалификации до `PickABoxer()`. |
| **L8** | ✅ `fdb28ee` | `Tactical/Boxing.h:25, 41`<br>`Tactical/Boxing.cpp:494` | Мёртвые символы: `extern INT8 gbBoxingState;` (нигде не определён, используется `gTacticalStatus.bBoxingState`) и неиспользуемая функция `BoxersAlive()`. |
| **L9** | ⏳ Открыт | `Tactical/Handle Items.cpp:2018-2073`<br>`Tactical/Overhead.cpp:9848` | Разложенные на ринге **до** перехода в `BOXING` шарики/предметы и сброс предметов напрямую из панели инвентаря в обход `SoldierHandleDropItem` не дисквалифицируют игрока; голый удар боксёра по зрителю не перехватывается блоком `Overhead.cpp:9848`. |

---

## Часть III — Оценка рефакторинга: низкий риск и высокий выигрыш

Подсистема бокса компактна (`~675` строк в `Boxing.cpp` + `~590` в `BoxerDecideAction.cpp` + точечные хуки), хорошо локализована и **отлично подходит для поэтапного низкорискового оздоровления** без риска для бинарного формата сохранений (`SAVE_GAME_VERSION = 151` менять не нужно).

### Жёсткие ограничения совместимости (`REFACTORING_GUIDELINES.md`)
* **Не менять** раскладку полей `sGeneralInfo` в `SaveLoadGame.cpp` (`sBoxerGridNo`, `ubBoxerID`, `fBoxerFought`, `fLastBoxingMatchWonByPlayer`, `ubBoxingMatchesWon`, `ubBoxersRests`, `fBoxersResting`) и `gTacticalStatus.bBoxingState`.
* Если потребуется сохранять дополнительные метаданные (например, базовые статы боксёров до буста или время последнего ухода из D5 для оффлайн-лечения) — использовать опциональную секцию `SaveSections` ([Save-Sections-Architecture](Save-Sections-Architecture)), а лучше вообще обойтись без новых полей сохранений.

### Этап 1 — Точечные исправления (Tier 1, минимальный риск, максимальный эффект) — ✅ реализовано в `fdb28ee`

Все 6 блоков исправлений выполнены точечными правками C++03 без изменения бинарного формата сохранений, без редактирования `.npc` и `Items.xml` (с верификацией сборок `Debug|Win32`, `MapEditor|Win32`, `Release|Win32` и `ja2_static_analyze.py`):

1. **Починить повторные дни бокса (C1):** в `Strategic/Hourly Update.cpp` убрано `= uiDay` из `DebugQuestInfo`, сброс `ubLastDateSpokenTo` перенесён на `uiHour == 15` (работает во всех режимах `HOURLY_QUEST_UPDATE_MODE`), добавлена защита от двойного переключения `gfBoxersResting` в `HOURLY_QUEST_CPP_AND_LUA`.
2. **Оградить все проверки бокса сектором D5 и очищать `gubBoxerID` при выходе (C3, C4, M8):** добавлены `IsBoxingSector()` и `ResetBoxerIDs()` (вызывается в `HandleQuestCodeOnSectorExit()` при выходе из D5); проверками `IsBoxingSector()` и `bActive && bInSector && bLife > 0` защищены `HealBoxers()`, `l_HealBoxers()`, `CivilianHandleBoxingSpectatorOrRingExit()` и `Soldier Control.cpp:11878`.
3. **Починить ИИ-боксёра (M1, M2, M3, M4, L1, L2):**
   * Заменено `bAimShotLocation` → `bAimMeleeLocation` (с синхронизацией `bAimShotLocation`) в `BoxerDecideAction.cpp` и `Overhead.cpp`.
   * Исправлены скобки в `FindLocations.cpp:3149`.
   * Добавлена проверка `usRoom == BOXING_RING` в обходе и отходе ИИ-боксёра (`BoxerDecideAction.cpp`), а в `BoxingMovementCheck()` дисквалификация за выход с ринга ограничена командой `OUR_TEAM`.
   * В `Overhead.cpp:3245` заменено `pSoldier` → `pOpponent` при расчёте `ubChance` (с сохранением намеренной проверки `pOpponent->bActionPoints > 0` для ухода в отрицательные ОД).
   * Исправлены делитель паузы на дыхание (`2 * 100`) и кумулятивная шкала выбора зоны удара.
4. **Починить двойной бонус спины (M7):** удалён дублирующий блок в `HandToHand.cpp:359-368`.
5. **Починить выход на карту `[M]` и `PRE_BOXING` дисквалификацию (C5, L5):** в `AbandonBoxingCallback` и при дисквалификации в `PRE_BOXING` выполняются `ExitBoxing()` + `ClearAllBoxerFlags()` + `LU_ENDUILOCK`; добавлена проверка `pOffender != NULL`.
6. **Починить журнал истории, `CheckOnBoxers`, выплату Даррена и фильтр кастетов — полностью в C++ (L3, L4, M6, M9):**
   * `TriggerEndOfBoxingRecord` всегда резолвит профиль PC-боксёра (не передаёт `NO_PROFILE`).
   * `CheckOnBoxers` и `BoxerExists` проверяют `IsBoxingSector()`, `bTeam == CIV_TEAM` и `ubProfile == NO_PROFILE`.
   * `NPC_ACTION_DARREN_PAYS_PLAYER` синхронизирует `gMercProfiles[DARREN].uiMoney`, защищён от underflow, удаляет пустой стек `$0` и обнуляет `iBalance`; в `NPC.cpp` подавлен дублирующий `usGiftItem == MONEY` на записи 32 Даррена.
   * В `Overhead.cpp` и `BoxerDecideAction.cpp` используется `IsLegalBoxingKnuckles()` (`brassknuckles && !electronic && !needsbatteries`), исключающий `Stun Gun 1626` и `Flashlight 1636/1637`.

### Этап 2 — Системное оздоровление (Tier 2/3) — частично реализовано в `fdb28ee`

1. **✅ Единое постепенное лечение боксёров онлайн и оффлайн (C3, обновлено в `04918f6`):** в `HealBoxers()` темп лечения снижен до `Random(2)` HP/час (~12 HP/сутки), мгновенное восстановление `HealRestedBoxersOnSectorEntry()` удалено, а в `NewWayOfLoadingCiviliansFromTempFile()` (`Tactical/Enemy Soldier Save.cpp`) для боксёров D5 добавлен `CalcOfflineBoxerHealing()` с тем же темпом `Random(2)` за каждый прошедший час (вместо `+4 HP/час` для прочих гражданских). Формат сохранений не менялся.
2. **✅ Некумулятивное масштабирование статов (M5):** `PickABoxer()` добавляет линейно `+5` при `gubBoxersRests > 0` и синхронно повышает `bLife` вместе с `bLifeMax`.
3. **✅ Синхронизация `HourlyUpdate.lua` (C2) и очистка (L6, L7, L8):** обновлены `GameDirectory/Data/Scripts/HourlyUpdate.lua` и все 5 копий в модпаке (`Data`, `Data-1.13`, `Data-AV`, `Data-Bigmaps`, `Data-DSM`); удалены мёртвые `gbBoxingState`, `BoxersAlive()` и костыль `gfBoxerFought[0] = TRUE`; временный кастет ИИ выдаётся в начале хода (`BoxerEquipMatchingKnuckles`) и снимается в `ExitBoxing()`.
4. **⏳ На будущее (опционально):** закрытие краевого случая **L9** (проверка предметов на ринге до начала боя / прямой сброс из панели инвентаря) и, при желании, вынос чистой математики выбора зоны удара и масштабирования в `Feature/Boxing/BoxingLogic.{h,cpp}` (`namespace BoxingLogic`, Tier 3) с модульными тестами `doctest`.

---

[← 8. Разработка](Разработка) | [Бокс в Сан-Моне (для игроков) →](Бокс-в-Сан-Моне) | [На главную](Home)
