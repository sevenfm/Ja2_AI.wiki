[← 7. Модификация игры](Модификация-игры) | [На главную](Home)

# Скриптинг на Lua 5.1.5: руководство мододела, хуки и API

Скриптовая подсистема **Ja2+AI** основана на встроенном интерпретаторе **Lua 5.1.5** и выносит значительную часть сюжетной, стратегической и тактической логики из исполняемого файла в обычные текстовые файлы `.lua`. Мододелы, картографы и авторы сборок могут изменять квесты, добавлять гражданских и торговцев, настраивать ночные рейды и засады, управлять погодой, стартовым наймом, шахтами, подземельями и случайными событиями с помощью любого текстового редактора — без перекомпиляции игры.

---

## 1. Обзор скриптовой подсистемы Lua 5.1.5 в Ja2+AI

### 1.1. Расположение файлов и приоритеты VFS

Скрипты подчиняются общим правилам виртуальной файловой системы (VFS), описанным в разделе [7. Модификация игры — обзор архитектуры и VFS](Модификация-игры):

- `Data\Scripts\` (и `Data-1.13\Scripts\` в базовой раскладке) — стандартные скрипты основной кампании.
- `Data-UB\Scripts\` — параллельный набор скриптов для кампании Unfinished Business.
- `Data-User\Scripts\` (или папка `Scripts\` внутри каталога вашего мода в `vfs.ini`) — слой пользовательского перекрытия. Чтобы изменить поведение любого стандартного скрипта, скопируйте его в каталог своего мода или `Data-User\Scripts\` с тем же именем и правьте копию, не трогая оригинальные файлы.

> **Важно про сохранения:** результаты работы скриптов инициализации (`GameInit.lua`, `initunderground.lua`, `initmines.lua`) записываются в файл сохранения при старте кампании, поэтому их правки вступают в силу только в **новой игре**. Напротив, изменения в обработчиках событий (`HourlyUpdate.lua`, `strategicmap.lua`, `Overhead.lua`, `InterfaceDialogue.lua`, `Messages.lua`) начинают работать сразу при следующем вызове соответствующего хука в уже начатой кампании.

### 1.2. Основные файлы поставки `Data\Scripts\`

| Файл | Назначение |
|---|---|
| `HourlyUpdate.lua` | Почасовое обновление мира (`HourlyQuestUpdate()`): расписание борделя, ночного клуба и музея, цикл отдыха боксеров, а также сценарий «Ночная засада» (`NightForestAmbush()`). |
| `strategicmap.lua` | События стратегической и тактической карты: вход и выход из сектора (`HandleQuestCodeOnSectorEntry`, `HandleQuestCodeOnSectorExit`), тактический вход (`HandleSectorTacticalEntry`), освобождение сектора (`HandleSectorLiberation`), найм RPC (`RecruitRPCAdditionalHandling`), команды управления ночными засадами. |
| `containerloot.lua` | Планировщик процедурного лута в контейнерах и тайниках (`GenerateSectorLoot(ctx)`): расчет уровня (tier), выбор профилей и пулов из `EnvironmentLoot.xml`, размещение, деньги и расчет замков/ловушек (подробнее см. [Настройка случайного лута на картах](Настройка-случайного-лута-EnvironmentLoot)). |
| `interactiveactions.lua` | Сценарии интерактивных объектов (`HandleInteractiveActionResult(ctx)`): вызывается при наличии `<luaactionid>` в `InteractiveActions.xml`, принимает таблицу контекста `ctx`, возвращает `true`/`false`/`nil` для управления списанием `<usUses>` и может делегировать встроенному исходу через `DoInteractiveActionDefaultResult()` (подробнее см. [Настройка интерактивных объектов](Настройка-интерактивных-объектов-InteractiveActions)). |
| `Messages.lua` / `Russian.Messages.lua` | Локализованные текстовые строки для Lua-скриптов. Загружаются автоматически по префиксу активного языка (английская версия без префикса, русская — `Russian.Messages.lua`). |
| `GameInit.lua` | Инициализация новой кампании (`InitNewGame`, `InitNPCs`, `InitStrategicLayer`): расстановка NPC, стартовый найм, альтернативные секторы, стартовые письма, активация враждебности пользовательских гражданских фракций. |
| `Quests.lua` | Таблица идентификаторов квестов (до 254 записей), логика проверки фактов (`CheckFact`) и обработчики начала/окончания квестов (`InternalStartQuest`, `InternalEndQuest`). Внутри самого `Quests.lua` нельзя рекурсивно вызывать `StartQuest` и `EndQuest`. |
| `Overhead.lua` | Тактические триггеры: гибель NPC и бойцов игрока (`HandleNPCTeamMemberDeath`, `HandlePlayerTeamMemberDeath`), переход бойца на новую клетку (`HandleAtNewGridNo`), квестовые проверки на тактической карте. |
| `InterfaceDialogue.lua` | Обработка диалогов с NPC (`HandleNPCDoAction`), таблицы профилей и гражданских группировок. Для отдельных действий используются скрипты `Scripts\HandleNPCDoAction\NNN.lua` с функцией `LoadScr`. |
| `MiniEvents.lua` | Система случайных стратегических мини-событий с выбором игрока из двух вариантов (см. [Городские занятия наемников, сбор трофеев и скриптовые события](Городские-занятия-трофеи-и-события-кампании)). |
| `initmines.lua` | Инициализация шахт, старших шахтеров и параметров заражения шахт. Вызывается при создании стратегического слоя и входе в сектор шахты. |
| `initunderground.lua` | Описание всех подземных секторов: координаты, гарнизоны, популяции монстров и загрузочные экраны. Подключает файл названий `undergroundsectornames.lua` (с языковым префиксом). |
| `StrategicEventHandler.lua` / `GameEventHook.lua` | Выполнение запланированных стратегических событий (`ExecuteStrategicEvent`) и рассылка сюжетных писем на ноутбук. |
| `StrategicTownLoyalty.lua` | Расчет и модификация лояльности городов. |
| `ExplosionControl.lua` | Обработчики событий, связанных со взрывами, и сопутствующие константы команд/тревоги. |
| `Music.lua` | Настройка и управление игровыми музыкальными треками (`Music()`). |
| `Intro.lua` | Порядок показа вступительных, заправочных и финальных видеороликов (`SetIntroType`, `GetNextIntroVideo`, `PrepareToExitIntroScreen`). |
| `InitStrategicLayer.lua` / `MakeMapsOnHardDrive.lua` | Инициализация стратегического слоя и списка карт (применяются преимущественно в кампании Unfinished Business). |

### 1.3. Настройки включения и режимов Lua в INI-файлах

Ключевые параметры находятся в `Ja2_Options.INI` (подробнее — в [Справочнике параметров конфигурационных файлов INI](Справочник-параметров-INI)):

```ini
[Script Settings]
; Режим работы почасового обновления квестов:
; 0 - только встроенная логика игры (HourlyUpdate.lua не вызывается; значение по умолчанию)
; 1 - комбинированный режим: выполняется HourlyUpdate.lua, затем встроенная логика игры
; 2 - только Lua-скрипт HourlyUpdate.lua (при ошибке скрипта игра откатывается к встроенной логике)
HOURLY_QUEST_UPDATE_MODE = 1

[Tactical Interface Settings]
; Разрешает спавн дополнительных гражданских и кастомных торговцев через HandleSectorTacticalEntry()
ALLOW_EXTRA_CIVILIANS = TRUE

[Mini Events Settings]
; Система случайных стратегических мини-событий (MiniEvents.lua)
MINI_EVENTS_ENABLED = FALSE
MINI_EVENTS_MIN_HOURS_BETWEEN_EVENTS = 120
MINI_EVENTS_MAX_HOURS_BETWEEN_EVENTS = 240
```

Дополнительно в `Mod_Settings.ini` в секции `[Meanwhile]` параметры `ADD_MADLAB_SECTOR_1_X` .. `ADD_MADLAB_SECTOR_4_Y` позволяют либо зафиксировать координаты появления Мэдлаба, либо задать `0, 0`, передав выбор случайного сектора Lua-скрипту.

---

## 2. Встроенные объектные классы Lua (4 класса)

Движок предоставляет скриптам 4 объектных класса с общим числом **20 атрибутов и методов**. При записи значений проверяются допустимые диапазоны: выход за границы приводит к ошибке Lua и прерыванию текущего вызова.

### 2.1. Сводная таблица классов и атрибутов

| Класс (глобальный доступ) | Атрибут / метод | Доступ | Диапазон / аргументы | Описание |
|---|---|---|---|---|
| **`Environment`** (`Environment`) | `rain` | Чтение / запись | `0..2` | Интенсивность дождя: `0` — прекратить дождь, `1` — слабый дождь, `2` — ливень. |
| | `ambient` | Чтение / запись | `0..255` | Уровень общего освещения поверхности; при записи вне подземелий сразу обновляет свет на карте. |
| | `nightlights(state)` | Метод | `0` или `1` | Включает (`1`) или выключает (`0`) ночные источники света на карте. |
| | `primelights(state)` | Метод | `0` или `1` | Включает (`1`) или выключает (`0`) основные источники света на карте. |
| **`Soldier`** (`Soldiers`) | `name` | Только чтение | строка | Короткое имя / позывной бойца. |
| | `fullname` | Только чтение | строка | Полное имя из профиля персонажа (для безымянных бойцов возвращает `name`). |
| | `grid` | Чтение / запись | номер клетки карты | Текущая клетка бойца; присваивание мгновенно телепортирует бойца на указанную клетку. |
| | `level` | Чтение / запись | `0` или `1` | Уровень высоты (`0` — земля, `1` — крыша) с автоматическим обновлением маркера крыши и высоты. |
| | `APs` | Чтение / запись | `1..255` | Текущие очки действия (AP) бойца. |
| | `walkto(grid)` | Метод | номер клетки карты | Отдает бойцу команду идти шагом к указанной клетке. |
| | `runto(grid)` | Метод | номер клетки карты | Отдает бойцу команду бежать к указанной клетке. |
| | `changestance(stance)` | Метод | код стойки | Меняет стойку бойца (стоя / в приседе / лежа). |
| **`Sector`** (`Sectors`) | `numadmins` | Чтение / запись | `0..255` | Количество вражеских администраторов (желтые рубашки) в секторе. |
| | `numtroops` | Чтение / запись | `0..255` | Количество регулярных солдат (красные рубашки) в секторе. |
| | `numelites` | Чтение / запись | `0..255` | Количество элитных солдат (черные рубашки) в секторе. |
| | `numcreatures` | Чтение / запись | `0..255` | Количество монстров (жуков) в секторе. |
| **`MobileGroup`** (`MobileGroups`) | `grouplist` | Коллекция | — | Доступ к списку активных мобильных групп на стратегической карте. |
| | `get` | Метод / доступ | ID группы | Получение объекта мобильной группы. |
| | `new` | Метод / конструктор | — | Создание нового объекта мобильной группы. |
| | `addwaypoint(x, y)` | Метод | `x`, `y` (`1..16`) | Добавляет путевую точку `(x, y)` в маршрут группы; возвращает `1` при успехе или `0` при ошибке. |

### 2.2. Примеры использования объектных классов

```lua
-- Управление погодой и освещением (класс Environment)
if Environment.rain == 0 then
    Environment.rain = 2          -- запустить сильный ливень
end
Environment.ambient = 12          -- задать сумрачное освещение
Environment.nightlights(1)        -- включить ночные фонари

-- Работа с тактическим бойцом (класс Soldier)
local s = Soldiers[1]
if s ~= nil then
    local who = s.fullname
    if s.level == 0 then
        s.grid = 12880            -- телепортация на клетку 12880
        s.APs = 80                -- выдать запас AP
        s:runto(13200)            -- отправить бегом к новой клетке
    end
end

-- Корректировка гарнизона сектора (класс Sector)
local sec = Sectors[1]
if sec ~= nil then
    sec.numtroops = 6
    sec.numelites = 2
end

-- Построение маршрута мобильной группы (класс MobileGroup)
local grp = MobileGroups.get(grpID)
if grp ~= nil then
    grp:addwaypoint(9, 4)         -- направить группу в сектор D9 (X=9, Y=4)
end
```

---

## 3. Экспортированные глобальные переменные и константы

Движок передает в среду Lua **224 глобальные переменные**, отражающие настройки новой игры, параметры INI-конфигураций и текущее состояние кампании.

### 3.1. Основные группы глобальных переменных

| Категория | Ключевые глобальные переменные | Назначение |
|---|---|---|
| **Стиль и сложность новой игры** | `newGAME_STYLE`, `gameStyle`, `newDIFFICULTY_LEVEL`, `difficultyLevel`, `UB_difficultyLevel`, `enableCrepitus`, `is_networked`, `TestUB`, `gbPlayerNum` | Определение режима (`0` — реалистичный, `1` — sci-fi), уровня сложности (`1..4`), сетевого режима и флага Unfinished Business. |
| **Экономика и правила кампании (`ini*`)** | `iniSTARTING_CASH_NOVICE`, `iniSTARTING_CASH_EXPERIENCED`, `iniSTARTING_CASH_EXPERT`, `iniSTARTING_CASH_INSANE`, `startingCashNovice`..`startingCashInsane`, `iniENABLE_CREPITUS`, `iniENEMY_INVESTIGATE_SECTOR`, `iniMERC_WEBSITE_IMMEDIATELY_AVAILABLE`, `iniCHANCE_TONY_AVAILABLE`, `iniCAN_TRUE_CIVILIANS_BECOME_HOSTILE`, `fCanTrueCiviliansBecomeHostile`, `gfInvestigateSector`, `fMercDayOne` | Значения, считанные из `Ja2_Options.INI` и настроек кампании: стартовый бюджет по сложностям, доступность сайта M.E.R.C., шанс появления Тони, враждебность гражданских. |
| **Секторы высадки и финала (`ini*`)** | `iniDEFAULT_ARRIVAL_SECTOR_X`, `iniDEFAULT_ARRIVAL_SECTOR_Y`, `iniNEW_MERC_ARRIVAL_LOCATION`, `ubDefaultArrivalSectorX`, `ubDefaultArrivalSectorY`, `iFirstArrivalDelay`, `iniOMERTA_DROPOFF_X`, `iniOMERTA_DROPOFF_Y`, `iniOMERTA_DROPOFF_Z`, `iniOMERTA_DROPOFF_GRIDNO`, `iniDEFAULT_END_SECTOR_X/Y/Z` | Координаты стартовой высадки, точки сброса в Омерте и финального сектора. |
| **Квестовые локации, комнаты и точки карты (`ini*`)** | `iniKINGPIN_MONEY_SECTOR_X/Y/Z`, `iniHOSPITAL_SECTOR_X/Y/Z`, `iniADD_MADLAB_SECTOR_1_X`..`iniADD_MADLAB_SECTOR_4_Y`, `iniROCKETRIFLE_POSITION`, `iniPORN_SHOP_ROOM_HANS`, `iniHANS_POSTION`, `iniPORN_SHOP_ROOM_BRENDA`, `iniPORN_SHOP_ROOM_TONY`, `iniANGELS_LEATHERSHOP`, `iniDOOR_TO_BAMBIS_ROOM`..`iniDOOR_TO_MARIAS_ROOM`, `iniFIRST_ROOM_IN_BROTHEL`, `iniLAST_ROOM_IN_BROTHEL`, `iniBROTHEL_GUARD_ROOM`, `iniBROTHEL_DOOR_1`..`3`, `iniHIDEOUT_SECTOR_X/Y/Z`, `iniHIDEOUT_ENTRY`, `iniHIDEOUT_EXIT`, `iniHIDEOUT_SURFACE_X/Y/Z`, `iniBASEMENT_ENTRY_1`..`10`, `iniBASEMENT_EXIT_1`..`12`, `iniFINAL_CRATE_GRID`, `iniCRATE_TILE_DEF`, `iniTRAPDOOR_TILE_DEF` | Квестовые координаты и номера комнат/дверей из `Mod_Settings.ini`, позволяющие скриптам не «хардкодить» привязку к стандартной карте Арулько. |
| **Стартовый вертолет и параметры UB** | `iniINITIALHELIGRIDNO1`..`7`, `iniJERRYGRIDNO`, `iniLAPTOP_QUEST`, `iniJERRY`, `iniJERRYQUOTES`, `iniINGAMEHELICRASH`, `iniINGAMEHELI` (и аналоги `UB_ini*`) | Стартовые клетки высадки с вертолета, параметры Джерри и квеста с ноутбуком. |
| **Текущий сектор, карта и время** | `gWorldSectorX`, `gWorldSectorY`, `gWorldSectorZ`, `gbWorldSectorZ`, `sSelMapX`, `sSelMapY`, `iCurrentMapSectorZ`, `gfEnteringMapScreen`, `guiNumWorldItems`, `cDay`, `cHour`, `cMin` | Координаты активного тактического сектора, выбранного сектора на стратегической карте и игровые счетчики времени. |
| **Состояние подсистем (бокс, госпиталь, музыка, видео)** | `gfBoxersResting`, `gubBoxersRests`, `gubBoxingMatchesWon`, `giHospitalTempBalance`, `gbHospitalPriceModifier`, `giHospitalRefund`, `guiHelicopterSkyriderTalkState`, `guiTimeOfLastSkyriderMonologue`, `gubBloodcatLairSectorId`, `giLairID`, `gubSrcSoldierProfile`, `giNPCReferenceCount`, `gubWaitingForAllMercsToExitCode`, `uiMusicHandle`, `gubMusicMode`, `fMusicPlaying`, `guiIntroExitScreen`, `gfIntroScreenExit` | Состояние боксерских матчей, расчетов с госпиталем Камбрии, диалогов Скайрайдера, логова кошек, воспроизведения музыки и заставки. |

### 3.2. Пример проверки глобальных переменных в скрипте

```lua
-- В GameInit.lua: настройка кампании в зависимости от режима и сложности
if newGAME_STYLE == 0 then
    -- Только для реалистичного режима: включить альтернативный сектор A9
    local secA9 = { altSector = "A9" }
    AddAlternateSector(secA9)
end

if newDIFFICULTY_LEVEL >= 3 then
    -- На Эксперте и Безумии выдать дополнительное предупреждение на старте
    SetScreenMsg(144, "Повышенная сложность: ночные патрули врага активны.")
end

-- В strategicmap.lua: проверка выхода из сектора с деньгами Кингпина без привязки к жестким координатам
if sOldSectorX == iniKINGPIN_MONEY_SECTOR_X
   and sOldSectorY == iniKINGPIN_MONEY_SECTOR_Y
   and bOldSectorZ == iniKINGPIN_MONEY_SECTOR_Z then
    CheckForKingpinsMoneyMissing(true)
end
```

---

## 4. Каталог ключевых функций API (по категориям)

В Lua 5.1.5 в Ja2+AI зарегистрировано **576 функций**. Ниже приведены наиболее востребованные рабочие функции, сгруппированные по задачам мододела.

### 4.1. Наемники, NPC, профили, характеристики и инвентарь

| Подгруппа | Функции API | Краткое назначение |
|---|---|---|
| **Найм и состав команды** | `HireMerc`, `RecruitRPC`, `RecruitEPC`, `UnRecruitEPC`, `IsMercHireable`, `SetSalary`, `SetMercStatus`, `GetMercStatus`, `NumberOfMercsOnPlayerTeam`, `PlayerTeamFull`, `CurrentSquad`, `GetPlayerMercID`, `WhatKindOfMercAmI`, `WhichBuddy` | Наем бойцов на старте или по сюжету, присоединение/отсоединение RPC и EPC, проверка заполненности команды и зарплат. |
| **Спавн и перемещение NPC / гражданских** | `AddNPC`, `AddNPCtoSector`, `AddProfileToMap`, `CreateCivilian`, `CreateArmedCivilain`, `ChangeNpcToDifferentSector`, `SetProfileStrategicInsertionData`, `CheckProfileStrategicInsertionData`, `SetCharacterSectorX`, `SetCharacterSectorY`, `SetCharacterSectorZ`, `GetCharacterSectorX`, `GetCharacterSectorY`, `GetCharacterSectorZ`, `MercPtsrTeleportToSector`, `TeleportSoldier` | Размещение сюжетных NPC, создание обычных и вооруженных гражданских (внимание на точное имя `CreateArmedCivilain`), задание точки спавна и телепортация. |
| **Проверки состояния и поиск бойцов** | `FindSoldierByProfileID`, `FindProfile`, `CheckMercIsDead`, `IsMercDead`, `MercIsDead`, `CheckNPCLife`, `GetNPCLifeMax`, `SetNPCLife`, `CheckNPCInOkayHealth`, `CheckNPCWounded`, `CheckNPCBleeding`, `CheckNPCIsUnderFire`, `CheckNPCCowering`, `CheckNPCIsRPC`, `CheckNPCIsEPC`, `CheckNPCIsEnemy`, `CheckNPCAt`, `CheckNPCWithin`, `AIMMercWithin`, `ClosestPC`, `NumMercsNear`, `NumWoundedMercsNearby`, `FemalePresent`, `NumMalesPresent`, `GetNPCGridNo`, `GetSoldierSectorX/Y/Z`, `GetSoldierTeam`, `CheckSoldierActive`, `CheckSoldierInSector`, `CheckSoldierAlertStatus`, `CheckSoldierAttitude`, `CheckSoldierBodyType`, `CheckSoldierCivilianGroup`, `CheckSoldierNeutral`, `CheckSoldierSide` | Поиск персонажей по ID профиля, проверка здоровья, ранений, пола, принадлежности к команде/гражданской группе, близости к игроку. |
| **Опыт, стороны, бокс и флаги** | `GiveExp`, `ChangeSoldierTeam`, `ChangeMercPtrsTeam`, `MakeHostile`, `MakeMercPtrsHostile`, `SetSoldierNonNeutral`, `SetSoldierOrders`, `SetSoldierSide`, `SetAlertStatus`, `CancelAIAction`, `InitNewSoldierAnim`, `WearGasMaskIfAvailable`, `SetNPCBalance`, `GetNPCBalance`, `SetNPCData1`, `SetNPCData2`, `CheckNPCData1`, `CheckNPCData2`, `SetMiscFlags1`, `SetMiscFlags2`, `CheckMiscFlags1`, `CheckMiscFlags2`, `HealBoxers`, `ResetBoxers`, `SetgfBoxersResting`, `SetgubBoxersRests`, `gfBoxerFought` | Перевод персонажей во враги/союзники, выдача опыта, смена приказов AI, управление состоянием боксеров. |
| **Предметы, ключи и деньги** | `AddItemToInventory`, `CreateItem`, `CreateItemInvOrFloor`, `AddCreateItemToPool`, `AddCreateItemsToUnLoadedSector`, `ProfilGiveItem`, `SoldierGiveItem`, `HasItemInInventory`, `FindItemProfile`, `FindItemSoldier`, `FindItemSoldierAddItemToPool`, `DestroyOneItemInInventory`, `DeleteMercInventory`, `DeleteSlotMercInventory`, `RemoveObjectFromSoldierProfile`, `GuaranteeAtLeastXItemsOfIndex`, `GuaranteeAtMostNumOfItemsForItem`, `ItemExistsAtLocation`, `ItemTypeExistsAtLocation`, `CreateKeyProfInv`, `CreateKeyAndAddKeyToPool`, `CreateKeyProfInvAndAddKeyToPool`, `SetKeyProfile`, `CreateMoney`, `SetMoney`, `CheckMoney`, `SetMoneyInSoldierProfile`, `SoldierSpendMoney`, `AddTransactionToPlayersBook` | Выдача и удаление предметов в инвентаре или на земле (в т.ч. в незагруженных секторах), генерация ключей, операции со счетом игрока и наличными. |

### 4.2. Стратегическая карта, секторы, патрули, враги и гражданские фракции

| Подгруппа | Функции API | Краткое назначение |
|---|---|---|
| **Координаты и метаданные секторов** | `SECTOR`, `SECTORX`, `SECTORY`, `CALCULATE_STRATEGIC_INDEX`, `GetSectorTerrain`, `GetTownIdForSector`, `GetIdOfMineForSector`, `DoesSAMExistHere`, `StrategicPythSpacesAway`, `PythSpacesAway`, `ConvertGridNoToXY` | Преобразование координат, определение типа местности (`TROPICS`, `DENSE`, `TOWN` и др.), принадлежности к городу, шахте или ПВО. |
| **Контроль и численность войск** | `SectorEnemyControlled`, `SectorEnemy`, `GetNumHostilesInSector`, `NumNonPlayerTeamInSector`, `PlayerMercsInSector`, `GetPlayerMercsInSector`, `PlayerGroupsInSector`, `GetPlayerGroupsInSector`, `GetNumberOfWholeTownsUnderControl`, `IsTownUnderCompleteControlByPlayer`, `CheckIfEntireTownHasBeenLiberated`, `CheckIfEntireTownHasBeenLost`, `CurrentPlayerProgressPercentage` | Проверка контроля сектора/города, подсчет бойцов игрока и противника, получение процента прогресса кампании. |
| **Мобильные группы, рейды и засады** | `CreateEnemyGroup`, `PlaceGroupInSector`, `AddWaypointToGroup`, `GetGroup`, `SetGroupFlag`, `GetGroupFlag`, `SetGroupHighAmbushPotential`, `SetSectorAmbushLocation`, `SendGroupToSectorNow`, `SetGroupSectorValue`, `SetGroupNextSectorValue`, `ExecuteStrategicAIAction`, `SetInvestigateSector`, `CheckInvestigateSector`, `UpdateMercsInSector` | Создание вражеских отрядов и рейдовых групп, настройка флага засады, немедленная отправка отряда в целевой сектор. |
| **Гражданские фракции** | `SetCivGroupHostile`, `CheckCivGroupHostile`, `CheckMercPtrsInCivilianGroup`, `AddToShouldBecomeHostileOrSayQuoteList`, `RecalculateOppCntsDueToNoLongerNeutral` | Перевод пользовательской или стандартной гражданской группировки (из `CivGroupNames.xml`) во враждебное состояние и проверка ее статуса. |
| **Альтернативные секторы, подземелья, транспорт** | `AddAlternateSector`, `AddAltSector`, `AddAltSectorNew`, `AddAltUGSector`, `AddAltUGSectorNew`, `AddAltUnderGroundSector`, `AddEnemyToUnderGroundSector`, `FindUnderGroundSector`, `FindUnderGroundSectorVisited`, `UnderGroundSectorVisited`, `EnterSector`, `SetCurrentWorldSector`, `ChangeSelectedMapSector`, `SetDefaultArrivalSector`, `SetDefaultArrivalSectorX`, `SetDefaultArrivalSectorY`, `SetDefaultArrivalGridNo`, `SetUpHelicopterForPlayer`, `UpdateAndDamageSAMIfFound`, `UpdateSAMDoneRepair` | Подключение альтернативных карт, заполнение подземелий, управление сектором высадки, вертолетом и ПВО. |

### 4.3. Квесты, факты, почта (`Email`), таймеры и события

| Подгруппа | Функции API | Краткое назначение |
|---|---|---|
| **Квесты и факты** | `StartQuest`, `EndQuest`, `CheckQuest`, `SetQuest`, `gubQuest`, `GetTimeQuestWasStarted`, `GiveQuestRewardPoint`, `CheckFact`, `GetFact`, `SetFact`, `SetFactTrue`, `SetFactFalse`, `gubFact`, `GetgubFact`, `GetModderLUAFact`, `SetModderLUAFact` | Управление статусами квестов и квестовыми фактами. Игровые факты (`0..499`) сохраняются в сейве; для собственных модов используйте свободный диапазон `431..499` (системные занимают `0..430`, причём `431..434` зарезервированы под «Ночную засаду»). **Внимание:** `GetModderLUAFact` / `SetModderLUAFact` (индексы `0..999`) работают **только в рамках текущей сессии и не сохраняются в сейве** — не используйте их для состояния, которое должно переживать сохранение/загрузку. |
| **Журнал и миссии** | `AddHistoryToPlayersLog`, `AddFilesToPlayersLog`, `SetHistoryFact`, `ResetHistoryFact`, `CheckMission`, `SetStartMission`, `SetEndMission` | Записи в журнал истории и файлы ноутбука, отметки сюжетных вех. |
| **Почта ноутбука (`Email`)** | `AddEmail`, `AddCustomEmail`, `AddPreReadEmail`, `AddEmailXML`, `AddEmailMercAvailableXML`, `AddEmailMercLevelUpXML`, `SetBobbyRSiteCanBeAccessed`, `SetLaptopBroken`, `CountNumberOfBobbyPurchasesThatAreInTransit` | Отправка стандартных и XML-писем игроку, открытие сайта Бобби Рэя, управление исправностью ноутбука. |
| **Время и расписание событий** | `GetWorldDay`, `GetWorldHour`, `GetWorldMinutesInDay`, `GetWorldTotalMin`, `GetWorldTotalSeconds`, `GetWorldDayInMinutes`, `GetWorldDayInSeconds`, `GetFutureDayInMinutes`, `GetMidnightOfFutureDayInMinutes`, `DayTime`, `NightTime`, `AddSameDayStrategicEvent`, `AddFutureDayStrategicEvent`, `AddAdvancedStrategicEvent`, `PauseGame`, `RESETTIMECOUNTER` | Получение точного игрового времени, планирование отложенных стратегических событий и постановка времени на паузу. |
| **Глобальные флаги** | `GetGlobalVal`, `SetGlobalVal`, `CheckGlobalVal`, `CheckGlobalBool`, `SetGlobalBool`, `SetGlobalTrue`, `SetGlobalFalse` | Чтение и запись глобальных числовых и логических флагов. |

> **Примечание о `MiniEvents.lua`:** скрипт случайных мини-событий работает в собственной среде и использует отдельный набор функций с префиксом `C`: `CResolveEvent` (обязательное завершение события с возможностью запланировать продолжение через заданное число часов), `CScreenMsg`, `CAddIntel`, `CAddMoneyToPlayerAccount`, `CAddSkill` и др. Полный перечень задокументирован в шапке самого `MiniEvents.lua`.

### 4.4. Диалоги, сообщения, локализация, звуки и музыка

| Подгруппа | Функции API | Краткое назначение |
|---|---|---|
| **Сообщения и язык** | `SetScreenMsg`, `StartDialogueMessageBox`, `GetUsedLanguage` | Вывод цветных строк в тактический/стратегический лог (`SetScreenMsg(цвет, текст)`), показ диалоговых окон подтверждения, определение активного языка локализации. |
| **Диалоги и реплики NPC** | `TacticalCharacterDialogue`, `TacticalCharacterDialogueWithSpecialEvent`, `TalkingMenuDialogue`, `TriggerNPCRecord`, `TriggerNPCRecordImmediately`, `TriggerNPCWithIHateYouQuote`, `HasNpcSaidQuoteBefore`, `HandleNPCDoAction`, `HandleNPCTriggerNPC`, `HandleNPCClosePanel`, `DeleteTalkingMenu`, `EnterShopKeeperInterfaceScreen`, `IssueHeadMinerQuote`, `PlayerSpokeToHeadMiner`, `SpokenToHeadMiner` | Запуск реплик и диалоговых записей NPC, открытие экрана торговца, управление репликами старших шахтеров. |
| **Звуки, музыка и видео** | `PlayJA2Sample`, `PlaySound`, `GetSoundEffectsVolume`, `SetSoundEffectsVolume`, `GetSpeechVolume`, `SetSpeechVolume`, `AddMusic`, `MusicPlay`, `MusicIdPlay`, `SetMusicID`, `GetMusicID`, `SetMusicMode`, `MusicGetVolume`, `MusicSetVolume`, `SetVideo`, `StartVideo`, `StopVideo`, `FadeInGameScreen`, `FadeOutGameScreen`, `DisplaySirtechSplashScreen` | Проигрывание звуковых эффектов и музыкальных тем (см. также [Модификация звука: система NWSS, боевые реплики и эмбиент](Звуковые-системы-NWSS-реплики-и-эмбиент)), затемнение экрана и запуск роликов. |

Коды популярных цветов для `SetScreenMsg(color, text)`: `6` — красный, `1` — синий, `2` — зеленый, `76` — оранжевый, `133` — серый, `144` — светло-желтый (стандартный для `[LUA]`-уведомлений), `208` — белый, `218` — темно-красный.

### 4.5. Тактика, взрывы, окружение и лояльность городов

| Подгруппа | Функции API | Краткое назначение |
|---|---|---|
| **Тактический бой, шум и видимость** | `CheckCombatMode`, `EnterGroupCombatMode`, `EnterTeamCombatMode`, `GetTacticalStatusEnemyInSector`, `GetTacticalStatusFirstID`, `GetTacticalStatusLastID`, `CheckGuyVisible`, `SoldierTo3DLocationLineOfSightTest`, `WhoIs`, `WhoIsThere2`, `InARoom`, `NPCInRoom`, `NPCInRoomRange`, `PCInSameRoom`, `NPCGotoGridNo`, `HandleNPCGotoGridNo`, `HavePersonAtGridnoStop`, `ActionStopMerc`, `InternalLocateGridNo`, `SetTurnTimeLimit`, `MakeNoise`, `SetNoiseGridno`, `SetNoiseVolume`, `SetPublicNoiseGridNo`, `SetPublicNoiseVolume` | Проверка боевого режима, линии видимости и комнат, перемещение камеры к клетке, генерация шума, остановка и передвижение NPC. |
| **Взрывы, двери, ловушки и объекты карты** | `SetOffBombs`, `SetOffBombsInGridNo`, `SetOffBombsByFrequency`, `SetOffPanicBombs`, `ActiveTimedBombExists`, `RemoveAllActiveTimedBombs`, `ActivateSwitchInGridNo`, `ToggleActionItemsByFrequency`, `TogglePressureActionItemsInGridNo`, `ActionDoor`, `ActionDoorOpen`, `ActionDoorClose`, `DoInteractiveActionDefaultResult`, `Add3X3Pit`, `Add5X5Pit`, `AddExitGridToWorld`, `AddStructToHead`, `RemoveStruct`, `AddObjectToUnLoadedMapTempFile`, `AddStructToUnLoadedMapTempFile`, `RemoveStructFromUnLoadedMapTempFile`, `ApplyMapChangesToMapTempFile`, `WorldLevelDataTerrainID`, `WorldLevelDataMapElementRevealed` | Подрыв зарядов по клетке или радиочастоте, активация переключателей, сирен, тревог и ловушек, открытие/закрытие и разблокировка дверей (см. [Интерактивное окружение: двери, окна и разрушение крыш](Интерактивное-окружение-двери-окна-и-крыши)), запуск встроенного результата интерактивного объекта (`DoInteractiveActionDefaultResult(gridNo, ubId, success)` возвращает `true`/`false`), раскрытие комнат, а также добавление или удаление объектов на загруженных и незагруженных картах. |
| **Погода и лояльность городов** | `EnvBeginRainStorm`, `EnvEndRainStorm`, `GetTownLoyaltyRating`, `SetTownLoyalty`, `SetTownLoyaltyRating`, `IncrementTownLoyalty`, `DecrementTownLoyalty`, `IncrementTownLoyaltyEverywhere`, `DecrementTownLoyaltyEverywhere`, `AffectAllTownsLoyaltyByDistanceFrom`, `SetGlobalLoyaltyEvent`, `SetTownLoyaltyStarted`, `GetTownLoyaltyStarted`, `SetTownUsesLoyalty`, `GetTownUsesLoyalty`, `VisibleTown`, `HiddenTown`, `PredictDailyIncomeFromAMine` | Управление дождем, чтение и изменение лояльности конкретного города или всех городов, скрытие/отображение города на карте, расчет дохода шахты. |

---

## 5. Точки входа (хуки) и события, вызываемые игрой в Lua

Игра вызывает строго определенные глобальные функции в конкретных файлах. Если функция существует в скрипте, движок передает ей нужные аргументы.

### 5.1. Справочник основных хуков

| Файл скрипта | Имя функции и аргументы | Когда вызывается |
|---|---|---|
| `HourlyUpdate.lua` | `HourlyQuestUpdate()` | Каждый игровой час, если `HOURLY_QUEST_UPDATE_MODE` в `Ja2_Options.INI` равен `1` или `2`. |
| `strategicmap.lua` | `HandleQuestCodeOnSectorEntry(sNewSectorX, sNewSectorY, bNewSectorZ)` | При входе отряда игрока в сектор. |
| `strategicmap.lua` | `HandleQuestCodeOnSectorExit(sOldSectorX, sOldSectorY, bOldSectorZ)` | При уходе отряда игрока из сектора. |
| `strategicmap.lua` | `HandleSectorTacticalEntry(sSectorX, sSectorY, bSectorZ, fHasEverBeenPlayerControlled)` | При загрузке тактической карты сектора. Флаг `fHasEverBeenPlayerControlled` показывает, контролировался ли сектор игроком ранее. |
| `strategicmap.lua` | `HandleSectorLiberation(sNewSectorX, sNewSectorY, bNewSectorZ, fFirstTime)` | При освобождении сектора от противника. `fFirstTime == true` только при первом освобождении данного сектора. |
| `strategicmap.lua` | `RecruitRPCAdditionalHandling(usProfile)` | Сразу после найма наемника-RPC с указанным ID профиля. |
| `strategicmap.lua` | `CheckForKingpinsMoneyMissing(...)`, `HandleDelayedItemsArrival(...)` | При проверке пропажи денег Кингпина и прибытии отложенных посылок. |
| `GameInit.lua` | `InitNewGame()` | Один раз при старте новой кампании: наемники, альтернативные секторы, стартовые письма, активация враждебности пользовательских гражданских фракций. |
| `GameInit.lua` | `InitNPCs()` | При инициализации стартовых позиций NPC новой кампании. |
| `GameInit.lua` / `InitStrategicLayer.lua` | `InitStrategicLayer()` | При создании стратегического слоя новой кампании. |
| `Overhead.lua` | `HandleNPCTeamMemberDeath(ProfileId)` | При гибели персонажа из команды NPC/гражданских. |
| `Overhead.lua` | `HandlePlayerTeamMemberDeath(ProfileId)` | При гибели бойца из команды игрока. |
| `Overhead.lua` | `HandleAtNewGridNo(ProfileId)` | Когда боец с указанным профилем переходит на новую клетку тактической карты. |
| `Quests.lua` | `CheckFact(...)`, `InternalStartQuest(ubQuest, sSectorX, sSectorY, fUpdateHistory)`, `InternalEndQuest(ubQuest, sSectorX, sSectorY, fUpdateHistory)` | При проверке квестовых фактов, а также при старте и завершении квестов. |
| `InterfaceDialogue.lua` | `HandleNPCDoAction(...)` | При выполнении диалогового действия NPC. |
| `HandleNPCDoAction\NNN.lua` | `LoadScr(ubTargetNPC, usActionCode, ubQuoteNum)` | При выполнении конкретного кода действия NPC (`NNN` — трехзначный номер кода, например `001.lua`). |
| `GameEventHook.lua` | `ExecuteStrategicEvent(EventCallbackID, EventTimeStamp, EventTimeOffset, ...)` | При срабатывании запланированного стратегического события. |
| `initmines.lua` | Скрипт инициализации шахт | При старте кампании и при входе в сектор шахты. |
| `initunderground.lua` | Скрипт инициализации подземелий | При старте новой кампании. |
| `MiniEvents.lua` | `BeginRandomEvent()`, `BeginSpecificEvent()` | При срабатывании случайного или цепочного стратегического мини-события. |
| `interactiveactions.lua` | `HandleInteractiveActionResult(ctx)` | При выполнении действия над интерактивной структурой с заданным `<luaactionid>` в `InteractiveActions.xml` (см. [Настройка интерактивных объектов](Настройка-интерактивных-объектов-InteractiveActions)). |
| `containerloot.lua` | `GenerateSectorLoot(ctx)` | При первом входе в сектор для расчёта процедурного лута, замков и ловушек контейнеров (см. [Настройка случайного лута на картах](Настройка-случайного-лута-EnvironmentLoot)). |
| `Music.lua` | `Music()` | При инициализации и выборе музыкального сопровождения. |
| `Intro.lua` | `SetIntroType(bIntroType)`, `GetNextIntroVideo(uiCurrentVideo)`, `PrepareToExitIntroScreen()` | При показе и завершении заставки и видеороликов. |

### 5.2. Практические мини-рецепты для ключевых хуков

**Рецепт 1 — старт кампании (`GameInit.lua`):** размещение NPC, найм наемника и активация враждебности пользовательской гражданской группировки (заданной в `CivGroupNames.xml`, см. [Модификация XML-таблиц предметов, оружия, карт и персонажей](Модификация-XML-таблиц-и-ресурсов)):

```lua
-- Поместить Фатиму (профиль 101) в сектор A10 на поверхности
AddNPC( { MercProfiles = 101, sector = "A10-0" } )

-- Нанять Ивана (профиль 7) на старте кампании
HireMerc(7)

-- Сделать пользовательскую гражданскую фракцию (например, ID 20) изначально враждебной
SetCivGroupHostile(20, 3)
```

**Рецепт 2 — спавн дополнительных гражданских и вооруженной охраны при входе на тактическую карту (`strategicmap.lua`):** требует `ALLOW_EXTRA_CIVILIANS = TRUE` в `Ja2_Options.INI`:

```lua
function HandleSectorTacticalEntry( sSectorX, sSectorY, bSectorZ, fHasEverBeenPlayerControlled )
    -- Добавить охрану только в секторе C9 (X=9, Y=3) на поверхности, если игрок еще не захватывал сектор
    if sSectorX == 9 and sSectorY == 3 and bSectorZ == 0 and not fHasEverBeenPlayerControlled then
        -- Безоружный гражданский на клетке 12880
        CreateCivilian( 12880, 1, -1, 11, 7, 3, 2, 0, -1, -1, -1, -1 )

        -- Вооруженные гражданские (охотники за головами, группа 2)
        -- Внимание: имя функции в API пишется именно CreateArmedCivilain
        CreateArmedCivilain( 2, 1, 12882, 0 )
        CreateArmedCivilain( 2, 3, 12884, 0 )
    end
end
```

**Рецепт 3 — награда за первое освобождение сектора (`strategicmap.lua`):**

```lua
function HandleSectorLiberation( sNewSectorX, sNewSectorY, bNewSectorZ, fFirstTime )
    if fFirstTime and sNewSectorX == 13 and sNewSectorY == 2 and bNewSectorZ == 0 then
        -- Первое освобождение аэропорта Драссена (B13): бонус 1500 долл. и уведомление
        AddTransactionToPlayersBook( 1, 0, GetWorldTotalMin(), 1500 )
        SetScreenMsg( 144, "[LUA] Местные жители передали фонду сопротивления 1500 долл." )
    end
end
```

---

## 6. Практический разбор реального примера из поставки Ja2+AI: «Ночная засада»

В стандартной поставке Ja2+AI (`Data\Scripts\HourlyUpdate.lua`, `Data\Scripts\strategicmap.lua`, `Data\Scripts\Messages.lua` и `Data\Scripts\Russian.Messages.lua`) реализован полноценный рабочий сценарий **«Ночная засада в лесу» (`NightForestAmbush`)**. Разберем его архитектуру по шагам — это готовый шаблон для создания собственных динамических событий.

### 6.1. Идея сценария и активация

Ночью (с `22:00` до `05:59`), если отряд игрока стоит лагерем в лесном или пустынно-дорожном секторе без врагов, с заданным шансом за каждый час из соседнего вражеского сектора выдвигается рейдовый отряд. Отряду назначаются флаги засады, и он прибывает к лагерю игрока за 20 игровых минут, инициируя ночную засаду.

Чтобы скрипт выполнялся каждый час, в `Ja2_Options.INI` необходимо выставить:

```ini
[Script Settings]
HOURLY_QUEST_UPDATE_MODE = 1
```

### 6.2. Константы, настройки и система координат

В `HourlyUpdate.lua` все балансные параметры вынесены в отдельную таблицу `NightAmbush`, а коды типов местности — в таблицу `Terrain`:

```lua
Terrain = {
    TOWN = 0, ROAD = 1, PLAINS = 2, SAND = 3, SPARSE = 4, DENSE = 5,
    SWAMP = 6, WATER = 7, HILLS = 8, GROUNDBARRIER = 9,
    NS_RIVER = 10, EW_RIVER = 11, EDGEOFWORLD = 12,
    TROPICS = 13, FARMLAND = 14, PLAINS_ROAD = 15, SPARSE_ROAD = 16,
    FARMLAND_ROAD = 17, TROPICS_ROAD = 18, DENSE_ROAD = 19, COASTAL = 20,
    HILLS_ROAD = 21, COASTAL_ROAD = 22, SAND_ROAD = 23, SWAMP_ROAD = 24,
}

NightAmbush = {
    ChancePerHour     = 100,  -- шанс проверки за каждый ночной час (%)
    RaidCooldownHours = 6,    -- минимальная пауза между рейдами в часах
    TravelMinutes     = 20,   -- время подхода рейдеров (мин.)
    MinTroops         = 3,    -- минимум регулярных солдат
    MaxTroops         = 4,    -- максимум регулярных солдат
    MinElites         = 1,    -- минимум элиты
    MaxElites         = 2,    -- максимум элиты
    LogMessages       = true, -- выводить сообщение на экран
}

LUAGROUPFLAG_HIGH_POTENTIAL_FOR_AMBUSH = 0x10 -- встреча станет засадой (90%)
LUAGROUPFLAG_RAID_GROUP                = 0x40 -- пометка рейдового отряда

FACT_NIGHT_AMBUSH_ENABLED = 431 -- мастер-переключатель (1 = включено)
FACT_NIGHT_AMBUSH_COUNT   = 432 -- счетчик проведенных рейдов
FACT_NIGHT_AMBUSH_TIME_LO = 433 -- время последнего рейда (младший байт)
FACT_NIGHT_AMBUSH_TIME_HI = 434 -- время последнего рейда (старший байт)
```

Особое внимание обратите на **две разные формулы индексации секторов**, которые используются разными функциями API:

```lua
-- Линейный номер сектора (0..255) для координат x, y в диапазоне 1..16
-- Используется, например, в CreateEnemyGroup(...)
function SectorID( x, y )
    return ( y - 1 ) * 16 + ( x - 1 )
end

-- Стратегический индекс с учетом служебной рамки карты (ширина строки = 18)
-- Используется в SectorEnemyControlled(...)
function StrategicIndex( x, y )
    return x + y * 18
end
```

### 6.3. Проверка времени, защитный кулдаун и хранение состояния в сейве

Обычные переменные Lua сбрасываются при загрузке игры. Чтобы время последнего рейда не терялось при сохранении/загрузке, абсолютный игровой час (`GetWorldDay() * 24 + GetWorldHour()`) разбивается на два 8-битных факта (`0..255`), которые движок автоматически сохраняет в сейв:

```lua
-- Проверка ночного окна (22:00 - 05:59)
local h = GetWorldHour()
if ( h < 22 and h > 5 ) then
    return
end

-- Проверка вероятности за час
if ( math.random( 100 ) > NightAmbush.ChancePerHour ) then
    return
end

-- Восстановление времени последнего рейда из двух фактов
local uiAbsNow = GetWorldDay() * 24 + GetWorldHour()
local uiLastRaid = GetFact( FACT_NIGHT_AMBUSH_TIME_LO ) + GetFact( FACT_NIGHT_AMBUSH_TIME_HI ) * 256

if ( uiLastRaid > 0 and uiAbsNow >= uiLastRaid ) then
    local uiElapsedHours = uiAbsNow - uiLastRaid
    if ( NightAmbush.RaidCooldownHours > 0 and uiElapsedHours < NightAmbush.RaidCooldownHours ) then
        if ( Messages and Messages.NightAmbushInProgress ) then
            SetScreenMsg( 144, tostring( Messages.NightAmbushInProgress ) )
        end
        return
    end
end
```

> **Прием расширения:** таким же способом можно добавить проверку лояльности ближайшего города — например, отменять засаду, если `local townId = GetTownIdForSector(x, y)` больше `0` и `GetTownLoyaltyRating(townId) >= 60`, чтобы мирное население в лояльных районах предупреждало отряд.

### 6.4. Поиск лагеря игрока, выбор вражеского сектора и запуск рейда

Скрипт перебирает все поверхностные секторы (`x = 1..16`, `y = 1..16`). Сектор подходит под засаду, если в нем есть бойцы игрока (`PlayerMercsInSector(x, y, 0) > 0`), местность относится к тропикам, густому лесу или пустынной дороге (`Terrain.TROPICS`, `Terrain.DENSE` или `Terrain.SAND_ROAD`), в секторе нет врагов (`GetNumHostilesInSector(x, y, 0) == 0`) и он не контролируется врагом (`not SectorEnemyControlled(StrategicIndex(x, y))`).

Далее функция `FindRaiderSpawnSector(x, y)` проверяет четырех ортогональных соседей в случайном порядке, отдавая приоритет вражескому сектору с максимальным гарнизоном (`NumNonPlayerTeamInSector(nx, ny, 1)`), а если войска отсутствуют — любому вражескому соседу.

Когда пара `(лагерь игрока, сектор выхода)` найдена, создается и отправляется рейдовая группа:

```lua
local grpID = CreateEnemyGroup( SectorID( spawnX, spawnY ), 0, troops, elites )
if ( grpID ~= nil and grpID > 0 ) then
    -- Пометить группу как рейдовую с 90% шансом засады
    SetGroupFlag( grpID, LUAGROUPFLAG_RAID_GROUP, true )
    SetGroupHighAmbushPotential( grpID )

    -- Отправить отряд к сектору игрока с прибытием через TravelMinutes минут
    SendGroupToSectorNow( grpID, x, y, NightAmbush.TravelMinutes )

    -- Обновить статистику и сохранить время выдвижения в двух фактах
    SetFact( FACT_NIGHT_AMBUSH_COUNT, GetFact( FACT_NIGHT_AMBUSH_COUNT ) + 1 )
    SetFact( FACT_NIGHT_AMBUSH_TIME_LO, uiAbsNow % 256 )
    SetFact( FACT_NIGHT_AMBUSH_TIME_HI, math.floor( uiAbsNow / 256 ) )

    -- Вывести локализованное сообщение
    if ( NightAmbush.LogMessages and Messages and Messages.NightAmbushSpawned ) then
        SetScreenMsg( 144, string.format(
            Messages.NightAmbushSpawned,
            troops + elites, spawnX, spawnY, x, y
        ) )
    end
end
return -- достаточно одного рейда за текущий час
```

Для управления сценарием в `strategicmap.lua` предусмотрены вспомогательные функции `NightAmbushControl(1)` / `NightAmbushControl(0)` (записывают факт `431`) и `NightAmbushStats()` (выводит счетчик из факта `432`). Чтобы задействовать проверку мастер-ключа, достаточно раскомментировать блок `CheckFact(FACT_NIGHT_AMBUSH_ENABLED, 0)` в начале `NightForestAmbush()`.

### 6.5. Многоязычные строки (`Messages.lua` и `Russian.Messages.lua`)

Перед выполнением `HourlyUpdate.lua` движок автоматически загружает файл строк с префиксом текущего языка: для английской версии — `Messages.lua`, для русской — `Russian.Messages.lua`.

`Data\Scripts\Messages.lua`:

```lua
Messages = {
    NightAmbushInProgress = "[LUA] Night ambush: raid already in progress, skipping",
    NightAmbushSpawned    = "[LUA] Night ambush: enemy party (%d men) dispatched from %d/%d to your camp in %d/%d",
}
```

`Data\Scripts\Russian.Messages.lua`:

```lua
Messages = {
    NightAmbushInProgress = "[LUA] Ночная засада: отряд уже выдвинулся, новый не создаётся",
    NightAmbushSpawned    = "[LUA] Ночная засада: отряд врагов (%d чел.) выдвинулся из %d/%d к вашему лагерю в %d/%d",
}
```

Использование `string.format` с таблицей `Messages` позволяет держать логику в одном файле `HourlyUpdate.lua`, а переводы — отдельно по языкам, не дублируя код.

---

## 7. Советы по отладке скриптов Lua и типовые ошибки

### 7.1. Кодировка и маркер BOM

- Все рабочие скрипты (`HourlyUpdate.lua`, `strategicmap.lua`, `Messages.lua`, `Russian.Messages.lua`, `GameInit.lua` и др.) **обязательно сохраняйте в UTF-8 без BOM**. Интерпретатор Lua 5.1 не распознает сигнатуру BOM в начале файла и отклоняет скрипт с синтаксической ошибкой.
- Исключением является файл названий подземелий `undergroundsectornames.lua` (и его локализованные варианты), для которого рекомендуется кодировка UTF-8 с BOM.
- Не редактируйте файлы в устаревших редакторах, молча пересохраняющих кириллицу в Windows-1251: это приводит к «кракозябрам» в игровом чате и комментариях. Оптимальный выбор — VS Code, Notepad++ или Sublime Text с явным отображением кодировки в статусной строке.

### 7.2. Особенности Lua 5.1.5 и частые ошибки новичков

1. **Индексация массивов и игровых ID:** таблицы-списки в самом языке Lua нумеруются с `1`, но большинство игровых идентификаторов — квесты (`0..254`), факты (`0..499`), линейные номера секторов (`0..255`), уровень карты (`bSectorZ = 0` — поверхность), слоты боксеров (`0..2`) — начинаются с `0`. Координаты сетки карты `sSectorX` и `sSectorY`, наоборот, лежат в диапазоне `1..16`.
2. **Путаница между `SectorID` и `StrategicIndex`:** функции вроде `CreateEnemyGroup` ожидают линейный индекс `(y - 1) * 16 + (x - 1)`, тогда как `SectorEnemyControlled` требует стратегический индекс `x + y * 18`.
3. **Истинность числа `0` в Lua:** в Lua ложны **только** `false` и `nil`. Число `0` в условии `if GetFact(431) then` всегда расценивается как истина! Числовые значения нужно сравнивать явно (`if GetFact(431) == 1 then`).
4. **Синтаксис версии 5.1.5:** конструкции из более новых версий Lua — целочисленное деление `//`, побитовые операторы `&`, `|`, `~`, оператор `goto` — в Lua 5.1.5 **не поддерживаются**. Для целочисленного деления используйте `math.floor(a / b)`, а для флагов групп — функции API (`SetGroupFlag`, `GetGroupFlag`).
5. **Точное написание имен функций API:** некоторые функции сохраняют историческое написание базовой `JA2 1.13` (например, `CreateArmedCivilain`, `ProfilGiveItem`, `GetMercPtsrProfileID`, `CheckLastDateSpokenTot`). Всегда сверяйте точное имя функции по каталогу выше.
6. **Упаковка больших чисел в факты:** один факт хранит целое число в пределах `0..255`. Для хранения счетчиков больше `255` или меток времени используйте пару фактов (младший байт `val % 256` и старший байт `math.floor(val / 256)`), как в примере «Ночной засады».
7. **Бокс в `HourlyUpdate.lua` и профиль Даррена (`87`):** в `Ja2+AI` (начиная с `ec72cd1`) почасовое лечение боксёров `HealBoxers()` и сброс дневного счётчика Даррена выполняются в C++ во всех режимах `HOURLY_QUEST_UPDATE_MODE` — **не добавляйте вызов `HealBoxers()` в `HourlyUpdate.lua`**, чтобы скрипт оставался совместимым со старыми `.exe`. Ограничения при переиспользовании профиля `87` (`087.npc`) в тотальных конверсиях разобраны в разделе [2.1. Особенности модификации Даррена и бокса](Модификация-игры#21-особенности-модификации-даррена-профиль-87-087npc-и-бокса).

### 7.3. Инструменты диагностики и быстрый цикл тестирования

- **Предварительная проверка синтаксиса до запуска игры:** прогоняйте отредактированный файл через консольный компилятор Lua 5.1 командой `luac -p Data-User\Scripts\HourlyUpdate.lua` — она мгновенно покажет номер строки с забытым `end`, лишней запятой или скрытым BOM.
- **Экранный вывод отладки:** добавьте в скрипт простую обертку `SetScreenMsg(144, "[LUA] " .. tostring(msg))` и выводите ключевые переменные при срабатывании условий (используйте `tostring(...)`, чтобы склейка с `nil` или `boolean` не вызывала ошибку выполнения).
- **Игровой лог квестов и скриптов:** все изменения фактов, статусов квестов и отладочные события скриптов отображаются в панели текстового лога (в широкоэкранном режиме переключение вкладок выполняется нажатием `ПКМ` по панели текста) и автоматически дублируются в файл `Logs\QuestInfo.txt`.
- **Быстрая проверка почасовых хуков:** сделайте резервную копию скриптов и тестовое сохранение за пару игровых минут до смены часа. На стратегической карте используйте прокрутку до начала следующего часа (`Alt + Пробел` или `Alt + ЛКМ` по часам — см. [Горячие клавиши и управление](Горячие-клавиши-и-управление)), чтобы проверять правки в `HourlyUpdate.lua` за считанные секунды без долгого ожидания.
- **Контроль области действия правок:** если изменение в `GameInit.lua`, `initmines.lua` или `initunderground.lua` «не работает» на старом сохранении — начните новую кампанию, так как эти скрипты формируют данные, сохраняемые в сейв при старте игры.

---

## См. также

- [7. Модификация игры — обзор архитектуры и VFS](Модификация-игры)
- [Модификация XML-таблиц предметов, оружия, карт и персонажей](Модификация-XML-таблиц-и-ресурсов)
- [Справочник параметров конфигурационных файлов INI](Справочник-параметров-INI)
- [Городские занятия наемников, сбор трофеев и скриптовые события](Городские-занятия-трофеи-и-события-кампании)
- [Разведка, патрули противника и система подкреплений](Разведка-патрули-и-подкрепления)
- [Экономика, прогресс кампании, трофеи и армия Королевы](Экономика-прогресс-и-правила-кампании)
