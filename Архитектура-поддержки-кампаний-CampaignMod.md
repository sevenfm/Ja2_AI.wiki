[← 8. Разработка](Разработка) | [На главную](Home)

# Архитектура поддержки кампаний и полных конверсий (`CampaignMod`)

* **Коммит:** `921f291` — `Add Feature/CampaignMod abstraction and mod-agnostic legacy hooks (by Gemini)`
* **Модуль:** `Feature/CampaignMod/` — реализация **Tier 4** (`class ICampaignMod` + фасад `namespace CampaignMod`, ISO C++14), зарегистрирован в `Tactical/Tactical_VS2022.vcxproj` и `.vcxproj.filters`
* **Секция сохранений:** `SAVE_SECTION_CAMPAIGN_MOD = 0x00000003` (`Feature/SaveSections/`)
* **Модульные тесты:** `.agents/tests/test_campaign_mod.cpp` (`doctest` + ASan)
* **Связанные разделы:** [Поддержка кампаний и модов (`CampaignMod`) — руководство мододела](Поддержка-кампаний-и-модов-CampaignMod), [Архитектура расширяемых сохранений (`SaveSections`)](Save-Sections-Architecture), [Скриптинг на Lua 5.1.5](Скриптинг-Lua-руководство-мододела)

---

## 1. Назначение и мотивация

Крупные сюжетные кампании и полные конверсии для JA2 1.13 (например, **Legion 2** или **Vengeance Reloaded**) исторически требовали отдельного `.exe`-файла со множеством `#ifdef`-веток в legacy-коде:
- они переиспользуют диапазоны числовых `enum` (факты `369–376` и `560–607`, действия NPC `300–403` и `800–816`, записи истории `78+`, стратегические события `80–250`, реплики гражданских);
- отключают жёстко зашитые механики ванильной Арулько (сцены Meanwhile, глобальную лояльность, эндгейм Королевы, особое поведение Надзирателя Тиксы, авто-старт квеста Мадлаба, автоматическую конвертацию гражданских в шахтёров);
- добавляют собственные сохраняемые структуры в `TacticalStatusType`, `GENERAL_SAVE_INFO` или `GAME_OPTIONS`, ломая бинарную совместимость сохранений.

Подсистема **`Feature/CampaignMod/`** решает эти проблемы в рамках **одного единого `ja2+AI.exe`**:
1. **Полиморфный интерфейс `ICampaignMod` (Tier 4 по `CODING_GUIDELINES.md §1`):** legacy-файлы движка **не содержат** имён конкретных модов и цепочек `if (ModA) else if (ModB)`. Вся маршрутизация идёт через один активный указатель `ICampaignMod*` (по умолчанию указывает на статический `VanillaCampaignMod`, никогда не бывает `nullptr`).
2. **Полное сохранение ABI:** ни одна существующая сериализуемая структура (`TacticalStatusType`, `GAME_OPTIONS`, `SOLDIERTYPE`, `MERCPROFILESTRUCT`, `GENERAL_SAVE_INFO`) не меняется. Мод-специфичное состояние хранится в секции `SAVE_SECTION_CAMPAIGN_MOD` (`Feature/SaveSections/`), которая в ванильном режиме записывает **0 байт**.
3. **Централизация вместо распыления:** отключение Meanwhile и глобальной лояльности сосредоточено в `Strategic/Meanwhile.cpp` и `Strategic/Strategic Town Loyalty.cpp`, а не разбросано по десяткам файлов.

```mermaid
flowchart LR
    Legacy["Legacy-код движка (C++03)<br/>Quests, Dialogue, Meanwhile,<br/>Overhead, opplist, Lua и др."]
    Facade["namespace CampaignMod<br/>(CampaignMod.h / .cpp)"]
    Interface["class ICampaignMod<br/>(ICampaignMod.h)"]
    Vanilla["VanillaCampaignMod<br/>(дефолт 1.13 — no-op)"]
    Legion2["Legion2Mod<br/>(будущая Фаза 2)"]
    VR["VengeanceReloadedMod<br/>(будущая интеграция)"]
    SaveSec["Feature/SaveSections/<br/>SAVE_SECTION_CAMPAIGN_MOD (0x3)"]

    Legacy -->|"1-строчные C++03-вызовы"| Facade
    Facade -->|"gActiveMod (не NULL)"| Interface
    Interface <|-- Vanilla
    Interface <|-- Legion2
    Interface <|-- VR
    SaveSec -->|"Write / Read / Reset"| Facade
```

---

## 2. Структура модуля `Feature/CampaignMod/`

| Файл | Назначение |
| :--- | :--- |
| `Feature/CampaignMod/CampaignModTypes.h` | Лёгкий заголовок (зависит только от `Types.h`): постоянные `ModId` (`MOD_ID_VANILLA = 0`, `MOD_ID_LEGION2 = 1`, `MOD_ID_VENGEANCE_RELOADED = 2`), режимы выбора `SelectionMode` (`SELECT_AUTO`, `SELECT_VANILLA`, `SELECT_LEGION2`, `SELECT_VENGEANCE_RELOADED`), переназначаемые слоты фактов `FactSlot` (`369–376`) и функция `ParseSelectionMode()`. |
| `Feature/CampaignMod/ICampaignMod.h` | Полиморфный базовый класс `ICampaignMod` с виртуальными методами по умолчанию, дословно сохраняющими поведение ванильной 1.13 (все `AllowVanilla*()` возвращают `TRUE`, все `Handle*()` возвращают `FALSE`, `HasSaveData()` возвращает `FALSE`, `GetFactId()` возвращает ванильные `369–376`). Использует forward-объявления `class SOLDIERTYPE;`, `struct STRATEGICEVENT;`, `struct lua_State;` для минимизации зависимостей заголовков. |
| `Feature/CampaignMod/CampaignMod.h` | Тонкий C++03-совместимый публичный фасад `namespace CampaignMod`, подключаемый в legacy `.cpp`-файлы без STL и без доступа к указателю `ICampaignMod*`. |
| `Feature/CampaignMod/CampaignMod.cpp` | Реализация фасада, статический `VanillaCampaignMod`, `ParseSelectionMode()` (регистронезависимый разбор с обрезкой пробелов), `DetectActiveMod()`, тестовый переключатель `SetActiveModForTesting()` и обработчики `SaveSections`. |

---

## 3. Выбор активного мода и `SaveSections`

### 3.1. Инициализация при запуске (`GameSettings.cpp`)

В конце `LoadModSettings()` (`GameSettings.cpp`) читается опциональный строковый ключ из `Mod_Settings.ini`:

```ini
[Mod Settings]
CAMPAIGN_MOD = AUTO
```

Поддерживаемые значения `ParseSelectionMode()` (регистронезависимо, с обрезкой пробелов):
- `AUTO` (по умолчанию, а также пустое или неизвестное значение) — автоматический выбор по маркерным файлам в VFS;
- `VANILLA` / `NONE` / `DEFAULT` — принудительно `VanillaCampaignMod`;
- `LEGION2` — зарезервировано под будущий `Legion2Mod`;
- `VR` / `VENGEANCE` / `VENGEANCE_RELOADED` — зарезервировано под будущий `VengeanceReloadedMod`.

В Фазе 1 зарегистрирован только `VanillaCampaignMod`, поэтому любые значения безопасно разрешаются в `MOD_ID_VANILLA` без изменения поведения существующих сборок.

### 3.2. Формат секции `SAVE_SECTION_CAMPAIGN_MOD` (`0x00000003`)

В `Feature/SaveSections/SaveSectionTypes.h` зарезервирован постоянный идентификатор `SAVE_SECTION_CAMPAIGN_MOD = 0x00000003`, а в `SaveSections.cpp` зарегистрирована тройка `{ WriteSaveSection, ReadSaveSection, ResetSaveSection }`:

```text
+-------------------------------+-------------------------------+---------------------------------------+
| uiModId (UINT32, 4 байта)     | uiModSaveVersion (UINT32, 4б) | Полезная нагрузка мода (uiSize - 8 б) |
+-------------------------------+-------------------------------+---------------------------------------+
```

Инварианты безопасности:
1. **Нулевой след в ванильном режиме:** если `gActiveMod->HasSaveData() == FALSE` (как у `VanillaCampaignMod`), `WriteSaveSection()` немедленно возвращает `TRUE` **без вызова `BeginSection()`** — в файл сохранения дописывается ровно **0 байт**.
2. **Защита при загрузке чужого сохранения:** если `header.uiModId != gActiveMod->GetModId()` или `uiSize < 8`, `ReadSaveSection()` вызывает `SaveSections::SkipBytes()` и корректно пропускает секцию, не повреждая поток чтения и не вызывая сбой.
3. **Изоляция версий:** каждый мод ведёт собственную нумерацию `GetSaveFormatVersion()` независимо от `SAVE_GAME_VERSION` и от других модов.

---

## 4. Каталог точек внедрения (хуков) в legacy-коде

Все правки в legacy-файлах выполнены строго в ISO C++03 и помечены комментариями `// sevenfm_AI:`. В Фазе 1 каждая точка полностью нейтральна для ванильной игры.

### 4.1. Централизованные правила ванильной Арулько (`AllowVanilla*`)

| Метод `CampaignMod` | Legacy-файлы | Что контролирует |
| :--- | :--- | :--- |
| `AllowVanillaMeanwhiles()` | `Strategic/Meanwhile.cpp` (`ScheduleMeanwhileEvent`, `BeginMeanwhile`, `CheckForMeanwhileOKStart`, `AreInMeanwhile`, `HandleFirstBattleEndingWhileInTown`), `Strategic/Game Event Hook.cpp` (`EVENT_MEANWHILE`) | Полное отключение сюжетных вставок Meanwhile без правок в 20+ вызывающих файлах. |
| `AllowVanillaLoyaltyEvents()` | `Strategic/Strategic Town Loyalty.cpp` (`HandleGlobalLoyaltyEvent`) | Глобальные события изменения лояльности городов Арулько. |
| `AllowVanillaQueenEndgame()` | `Tactical/Overhead.cpp`, `Tactical/Soldier Init List.cpp` | Триггеры смерти `QUEEN`/`QUEENMONSTER` и спецнастройка дворца Королевы. |
| `AllowVanillaWardenAI()` | `TacticalAI/AIMain.cpp`, `DecideActionRed.cpp`, `DecideActionBlack.cpp`, `PanicButtons.cpp`, `Tactical/Soldier Create.cpp` | Особая логика тревоги/панических кнопок и авто-враждебности для профиля `WARDEN` в Тиксе. |
| `AllowVanillaMadlabQuest()` | `Tactical/Campaign.cpp` | Автоматический запуск квеста Мадлаба по достижении порога прогресса кампании. |
| `AllowVanillaMercIntroEmail()` | `Strategic/Game Event Hook.cpp` (`EVENT_DAY3_ADD_EMAIL_FROM_SPECK`) | Ванильное вводное письмо от Спека на 3-й день. |
| `AllowVanillaMedunaFlorist()` | `Laptop/florist Order Form.cpp` | Сцена доставки цветов в Медуну (`gubCurrentlySelectedFlowerLocation == 7`). |
| `AllowAutoConvertCivsToMiners()` | `Tactical/Map Information.cpp` (`UpdateOldVersionMap`) | Автоматическая конвертация гражданских в `SOLDIER_CLASS_MINER` на старых картах тайлсета `1` (пещеры/шахты). |

### 4.2. Диспетчеры перекрывающихся `enum` и переназначаемые факты

| Метод `CampaignMod` | Legacy-файлы | Назначение |
| :--- | :--- | :--- |
| `GetFactId(FactSlot)` | `Strategic/Map Screen Interface Border.cpp`, `Strategic/Map Screen Helicopter.cpp`, `Tactical/Dialogue Control.cpp`, `Tactical/Interface Dialogue.cpp`, `TacticalAI/NPC.cpp` | Разрешает 8 слотов фактов (`369–376`: `FACT_MOBILE_RESTRICTIONS_VIEWED` и факты Уолдо), с которыми конфликтуют кастомные кампании. |
| `HandleCheckFact(usFact, ubProfileID)` | `Strategic/Quests.cpp` (`CheckFact`) | Перехват вычисления пользовательских или перекрывающихся фактов до ванильного `switch`. |
| `HandleNpcAction(ubNPC, usAction, ubQuote)` | `Tactical/Interface Dialogue.cpp` (`HandleNPCDoAction`) | Перехват кастомных действий NPC (`300–403` в Legion 2, `800–816` в VR и др.). |
| `HandleStrategicEvent(pEvent)` | `Strategic/Game Event Hook.cpp` (`ExecuteStrategicEvent`) | Перехват пользовательских стратегических событий (например, `80–250` в Lua). |
| `GetCustomHistoryText(...)` | `Laptop/history.cpp` (`ProcessHistoryTransactionString`) | Форматирование пользовательских записей журнала истории (`78+`). |
| `ResolveCivQuoteFile(...)` | `Tactical/Civ Quotes.cpp` (`GetCivQuoteText`) | Переопределение имени `.edt`-файла реплик гражданских. |
| `HandleRefusedSlotItem(...)` | `Tactical/Interface Panels.cpp` (рядом с `HandleNailsVestFetish`) | Блокировка снятия/замены закреплённых предметов наёмников (слоты A/B в Legion 2, очки Babyface в VR). |

### 4.3. События жизненного цикла, Lua, стратегии и тактики

| Метод `CampaignMod` | Legacy-файл и точка вызова | Назначение |
| :--- | :--- | :--- |
| `OnInitGameplayData()` | `Init.cpp` (`LoadExternalGameplayData`) | Загрузка дополнительных XML/INI/Lua-таблиц мода. |
| `OnProfilesLoaded()` | `Tactical/Soldier Profile.cpp` (`LoadMercProfiles`) | Переопределение профилей/имён наёмников и NPC после загрузки базовых данных. |
| `OnNewCampaignInit()` / `OnNewGameInit()` | `Strategic/Campaign Init.cpp`, `Strategic/Game Init.cpp` | Скрипты старта новой кампании и новой игры. |
| `OnPostLoadSaveGame()` | `SaveLoadGame.cpp` (после `SaveSections::ReadAll` и `FileClose`) | Пост-загрузочные патчи и восстановление производного состояния мода. |
| `RegisterLuaBindings(L)` / `PushLuaGlobals(L)` | `Strategic/LuaInitNPCs.cpp` (`IniFunction`), `Strategic/Luaglobal.cpp` (`IniGlobalGameSetting`) | Регистрация дополнительных C-функций и глобальных переменных Lua 5.1. |
| `OnHourlyUpdate()` / `OnEarlyMorningUpdate()` | `Strategic/Hourly Update.cpp`, `Strategic/Strategic Event Handler.cpp` | Почасовые и утренние сюжетные проверки, письма и спавны. |
| `ResolveAltMapSuffix(...)` / `OnSectorEntered(...)` | `Strategic/strategicmap.cpp` (`GetMapFileName`, `SetCurrentWorldSector`) | Альтернативные суффиксы карт (`_new_map.dat`) и триггеры входа в сектор. |
| `OnMercFired(pSoldier)` | `Strategic/Merc Contract.cpp` (`StrategicRemoveMerc`) | Реакция мода на увольнение/уход наёмника. |
| `OnSoldierDeath(pSoldier)` | `Tactical/Overhead.cpp` | Сюжетные триггеры смерти NPC/боссов. |
| `OnSoldierSeen(pObserver, pSeen)` | `Tactical/opplist.cpp` (`ManSeesMan`) | Триггеры первого визуального контакта между персонажами. |
| `OnDoorTouched(pSoldier)` | `Tactical/Handle Doors.cpp` (`ProcessImplicationsOfPCMessingWithDoor`) | Реакция фракций/охранников на взлом дверей в запретных комнатах. |
| `HandleCustomItemUse(...)` | `Tactical/Handle Items.cpp` (`HandleItem`) | Особое применение квестовых предметов (возврат `ITEM_HANDLE_OK`). |
| `HandleExplosionAtGridNo(...)` | `TileEngine/Explosion Control.cpp` | Скриптовые разрушаемые переходы/объекты в секторах. |

---

## 5. Как подключить новый кампанейский мод (пример архитектуры)

При добавлении конкретной кампании (например, `Feature/Legion2/` или `Feature/VengeanceReloaded/`) **legacy-файлы движка менять не требуется** для всех уже выведенных хуков:

1. Создайте новый каталог `Feature/<ModName>/` (UTF-8 без BOM, ISO C++14) и зарегистрируйте файлы в `Tactical/Tactical_VS2022.vcxproj` и `.vcxproj.filters`.
2. Унаследуйте класс от `CampaignMod::ICampaignMod`, объявив все специфичные `enum` (факты, действия NPC, коды истории, события) строго внутри `namespace <ModName>` — без изменения глобальных `Quests.h` / `history.h` / `interface Dialogue.h`.
3. Переопределите только нужные методы (`AllowVanilla*`, `GetFactId`, `Handle*`, `On*`, `RegisterLuaBindings`) и, при наличии сохраняемого состояния, `HasSaveData()`, `SaveState()` и `LoadState()`.
4. Добавьте выбор и VFS-автоопределение нового мода в `CampaignMod::DetectActiveMod()` (`Feature/CampaignMod/CampaignMod.cpp`).

---

## 6. Верификация и тестирование

* **Модульные тесты (`.agents/tests/test_campaign_mod.cpp`):** запускаются отдельно от движка через `python .agents/tests/run_tests.py test_campaign_mod.cpp --asan` (с `#define CAMPAIGN_MOD_STANDALONE_TEST`). Проверяют `ParseSelectionMode()`, все инварианты `VanillaCampaignMod` (включая точное соответствие слотов `369–376`), полиморфную маршрутизацию через `MockCampaignMod` и безопасный сброс к ванильному моду (3 тест-кейса, 63 проверки, ASan без ошибок).
* **Сборка:** обе конфигурации `Debug|Win32` и `MapEditor|Win32` собираются с 0 ошибок.
* **Статический анализ:** 0 замечаний Cppcheck и clang-tidy как в строгом режиме по `Feature/CampaignMod/CampaignMod.cpp`, так и по диффу всех 39 затронутых legacy-файлов.
* **Контроль ABI сохранений:** `ja2_build.py --layout TacticalStatusType GAME_OPTIONS SOLDIERTYPE MERCPROFILESTRUCT --compare-ref HEAD` подтверждает полную побайтовую идентичность всех четырёх базовых структур (`664`, `515`, `3016` и `1000` байт).

---

[← 8. Разработка](Разработка) | [На главную](Home) | [Поддержка кампаний и модов (`CampaignMod`) →](Поддержка-кампаний-и-модов-CampaignMod)
