[← 8. Разработка](Разработка) | [На главную](Home)

# Архитектура генерации случайного лута в контейнерах (ContainerLoot)

* **Коммиты:** PR #31 (`6310717`, `r3322`), PR #32 (`4e56e01`), `r3323` (`4595809`, переключатель `ENABLE_CONTAINER_LOOT`) и PR #36 (`6c1beb7`, `r3328`, runtime-переключатели `AUDIT_LOG` и `ALLOW_VISITED_SECTORS`) — `travnik`
* **Автор:** `travnik`
* **Тег правок в legacy-коде:** `// travnik:`
* **Модуль:** `Feature/ContainerLoot/` (17 файлов `.h`/`.cpp`), `GameDirectory/Data/Scripts/containerloot.lua`, `GameDirectory/Data*/TableData/Loot/EnvironmentLoot.xml`
* **Первоисточники в репозитории:** `docs/loot/container_loot_feature.md`, `docs/loot/container_loot_configuration.md`, `docs/loot/xml_environment_loot.md`, `docs/loot/mod_loot_mapping_report.md`

---

## 1. Назначение и границы подсистемы

Подсистема **ContainerLoot** реализует процедурное наполнение контейнеров и объектов окружения при первом входе игрока в сектор по принципу **Isolate & Inject** (`CODING_GUIDELINES.md`): вся новая логика инкапсулирована в каталоге `Feature/ContainerLoot/`, а в legacy-файлы добавлены только минимальные хуки.

**Жесткие архитектурные инварианты:**
- Новые поля в сериализуемые структуры сохранений (`SOLDIERTYPE`, `OBJECTTYPE`, `SECTORINFO`, `DOOR`) **не добавляются**.
- Генерация выполняется ровно один раз на сектор и не запускается при загрузке сохранения (`LOADING_SAVED_GAME`), в редакторе карт (`gfEditMode`), в мультиплеере (`is_networked`), во время `meanwhile` и до загрузки мира (`!gfWorldLoaded`).
- Не обрабатываются уже открытые контейнеры, клетки с существующим `ITEM_POOL`, двери/окна/заборы/переключатели/стены/крыши, персонажи/трупы, реальный транспорт, а также специальные клетки доставки (`OMERTA_LEAVE_EQUIP_GRIDNO`, `BOBBYR_SHIPPING_DEST_GRIDNO`, `gModSettings.iAirportDropOff` и все записи `DESTINATION` из `ShippingDestinations.xml` по кортежу `(ubMapX, ubMapY, ubMapZ, sGridNo)`).

---

## 2. Поток выполнения и компоненты

Точка входа встроена в `Strategic/strategicmap.cpp` внутри `EnterSector()` **до** вызова `SaveWorldItemsToTempItemFile()`, благодаря чему созданные предметы и записи `DoorTable` автоматически попадают в штатный temp-файл сектора и в сохранения игры:

```cpp
#if CONTAINER_LOOT_ENABLED
// container_loot: gate sector loot generation on ENABLE_CONTAINER_LOOT INI option.
if (gGameExternalOptions.fEnableContainerLoot && !(gTacticalStatus.uiFlags & LOADING_SAVED_GAME))
{
    ContainerLoot::ProcessSector(sSectorX, sSectorY, (INT8)bSectorZ);
}
#endif
```

В `r3323` добавлен runtime master-switch `gGameExternalOptions.fEnableContainerLoot` (`[Tactical container loot]` -> `ENABLE_CONTAINER_LOOT`, по умолчанию `FALSE`), который проверяется в `EnterSector()`, `ContainerLoot::ProcessSector()` и `ContainerLoot::OnContainerOpening()`.

```mermaid
flowchart TD
    A["EnterSector() (Strategic/strategicmap.cpp)"] --> B["ContainerLoot::ProcessSector()"]
    B --> C{"Guard-проверки и SF_CONTAINER_LOOT_GENERATED?"}
    C -- "Пропуск" --> Z["SaveWorldItemsToTempItemFile()"]
    C -- "Первый вход" --> D["ContainerLootSectorContext::Resolve()"]
    D --> E["ContainerLootXml::EnsureLoaded()"]
    E --> F["ContainerLootScanner::CollectSites()"]
    F --> G["ContainerLootLua::Generate() -> containerloot.lua"]
    G --> H["ContainerLootSpawner::Apply()"]
    H --> I["CreateMoney() / CreateItems() / ContainerLootRandomItems"]
    I --> J["ContainerLootSecurity::Apply() -> DoorTable"]
    J --> K["SetSectorFlag(SF_CONTAINER_LOOT_GENERATED)"]
    K --> Z
```

### Карта модулей `Feature/ContainerLoot/`

| Файл | Ответственность |
| :--- | :--- |
| `ContainerLoot.h/.cpp` | Оркестрация `ProcessSector()`, guard-проверки, диагностический `Trace()`/`FlushTrace()`, установка флага сектора |
| `ContainerLootTypes.h` | Структуры данных (`Context`, `Site`, `LootProfile`, `SecurityProfile`, `SpawnPlan`), compile-time макросы (`CONTAINER_LOOT_*`), жесткие лимиты (`MAX_ITEMS_PER_SITE = 12`, `MAX_COUNT = 10`, `MAX_MONEY = 10000`, `MAX_LOCK_ID = 11`) |
| `ContainerLootSectorContext.h/.cpp` | Сбор контекста сектора: `sectorType`, `sectorTags`, `difficulty`, `progress`/`currentProgress`, `sectorCoolness`, `threat`/`wealth`/`traffic`, `enemyControlled`, `isUnderground`, `foodSystem` |
| `ContainerLootXml.h/.cpp` | Expat-парсер `TableData/Loot/EnvironmentLoot.xml`, статическое кэширование, поиск профиля `FindProfileForSector()` и fallback `FindAllowedProfile()` |
| `ContainerLootScanner.h/.cpp` | Обход структур карты (`CollectSites()`), классификация сайтов (`container`/`prop`/`vehicle`/`nature`/`surface`), фильтрация спецтайлов доставки и проверка локальной проходимости для `hidden`-тайников (`hiddenNoAccessSkipped`) |
| `ContainerLootLua.h/.cpp` | C++ prefilter записей пула, маршалинг таблицы `ctx` в Lua 5.1.5, вызов `GenerateSectorLoot(ctx)` в `Data/Scripts/containerloot.lua`, десериализация плана |
| `ContainerLootSpawner.h/.cpp` | Сортировка плана по `priority` и `randomKey`, повторная валидация `placement`/`maxSites`/`MAX_SPAWNS_PER_SECTOR`, создание денег и предметов, флаг `WORLD_ITEM_CONTAINER_LOOT` |
| `ContainerLootRandomItems.h/.cpp` | Разрешение `RANDOM_ITEM` через `RandomItem.xml` с фильтрацией по `maxCoolness`, `ItemIsLegal()`, `defaultundroppable`, `IC_KEY` |
| `ContainerLootSecurity.h/.cpp` | Инициализация 12 шаблонов процедурных замков (`240..251`), запись замков и ловушек в `DoorTable`, очистка `ClearGeneratedForSector()` |

### Дополнительные legacy-хуки
- `Strategic/Campaign Types.h` — бит `#define SF_CONTAINER_LOOT_GENERATED 0x00010000` в `SECTORINFO.uiFlags`.
- `Tactical/World Items.h` и `Tactical/Handle Doors.cpp` — флаг `WORLD_ITEM_CONTAINER_LOOT`; `OnContainerOpening()` снимает `WORLD_ITEM_DONTRENDER` только с предметов, созданных этой фичей, не меняя видимость map-authored лута.
- `Tactical/Keys.h/.cpp` и `Editor/EditorBuildings.cpp` — безопасное расширение `DoorTable`, резервирование `RESERVED_LOCK_ID_FIRST..LAST` (`240..251`), запрет ключей (`AttemptToUnlockDoor()`, `AttemptToLockDoor()`, `ValidKey()` возвращают `FALSE`) и ограничение редактора карт значением `239`.
- `Laptop/PostalService.h/.cpp` — предоставление координат `DESTINATION` из `ShippingDestinations.xml` для защиты клеток доставки Bobby Ray (включая Медуну N3, `gridNo = 10959`).
- `SaveLoadGame.cpp`, `Strategic/Game Init.cpp` — сохранение и восстановление зерна кампании в существующем `GENERAL_SAVE_INFO::uiSeedNumber` (для старых сейвов с `0` генерируется новый seed и записывается при следующем сохранении).
- `GameSettings.h/.cpp` — чтение 9 параметров `[Tactical container loot]` и отладочного зеркала консоли `TACTICAL_CONSOLE_LOG` (`Utils/TacticalConsoleLog.h/.cpp`, `Utils/message.cpp`).

---

## 3. Контекст сектора и сканирование сайтов

### Подземные vs наземные секторы
Для `sectorZ > 0` (`ContainerLootSectorContext::Resolve()`) данные берутся из `UNDERGROUND_SECTORINFO` и `SectorInfo[].fPlayer[sectorZ]`; `townId` выставляется в `BLANK_SECTOR`, `sectorType` — в `"underground"`, а наземные флаги `town`/`sam`/`mine`/`airport`, `threat` и `enemyControlled` **не наследуются**. `sectorCoolness` остается двумерным свойством `gCoolnessBySector[]`.

### Классификация сайтов и доступность `hidden`
| Тип сайта | Флаги структуры | Возможности |
| :--- | :--- | :--- |
| `container` | `STRUCTURE_OPENABLE` (кроме дверей/окон/заборов/переключателей) | `canOpen`, иногда `canSurface` |
| `prop` | `STRUCTURE_GENERIC` или скрытый контейнер | `canHide`, иногда `canSurface` |
| `vehicle` | `STRUCTURE_VEHICLE` | `canHide` |
| `nature` | `STRUCTURE_TREE` и природные объекты | `canHide` |
| `surface` | `STRUCTURE_HASITEMONTOP` у generic | `canHide` + `canSurface` |

- Скрытые объекты с `STRUCTURE_OPENABLE` получают `canOpen = TRUE, canHide = FALSE` (размещение только через `open` + допускают замок/ловушку). Исключение — тайлы с профилем, у которого задан исключительно `hidden`-placement (например, `alcohol_cache`): они остаются `canOpen = FALSE, canHide = TRUE`.
- Для всех сайтов с `canHide` проверяется локальная проходимость самой клетки или соседнего тайла (для multi-tile структур — по всем occupied-тайлам); недоступные кандидаты отбрасываются со счетчиком `hiddenNoAccessSkipped`.

---

## 4. C++ Prefilter, планирование Lua и валидация спавнера

1. **C++ Prefilter (до вызова Lua):** отбрасывает прямые `ITEM` с ID `0`/вне `Items.xml`, `SWITCH`/`ACTION_ITEM`/`OWNERSHIP`, пустым `usItemClass`, не прошедшие `ItemIsLegal()`, `defaultundroppable`, `IC_KEY`, а также `RANDOM_ITEM` с `class="0"` или без валидных кандидатов.
2. **Детерминированный PRNG в Lua:** `seedLootRandom()` инициализирует локальный PRNG от `ctx.campaignSeed` (`GENERAL_SAVE_INFO::uiSeedNumber`) и координат сектора; в C++ `MakeSiteRandomKey()` также использует seed кампании. Это дает разные наборы контейнеров в разных кампаниях, но воспроизводимый результат при загрузке сейва до входа в сектор.
3. **Повторная валидация в `ContainerLootSpawner::Apply()`:**
   - план сортируется по `priority` и `randomKey`;
   - проверяются дубликаты, допустимость `placement` (`corpse` отклоняется), лимиты `maxSites`, `MAX_ITEMS_PER_SITE = 12` (излишек обрезается с предупреждением), `MAX_COUNT = 10`, `MAX_MONEY = 10000` и глобальный `gGameExternalOptions.iContainerLootMaxSpawns` (`MAX_SPAWNS_PER_SECTOR`);
   - для `hidden` дополнительно синхронизируется `ITEM_POOL::bVisible` и снимается `WORLD_ITEM_DONTRENDER`;
   - `SF_CONTAINER_LOOT_GENERATED` выставляется в конце `Apply()` даже при пустом плане; при ошибке выполнения Lua `Apply()` не вызывается и флаг не ставится, что позволяет повторить попытку при следующем входе.

---

## 5. Модель безопасности (`ContainerLootSecurity`) и `DoorTable`

Замки и ловушки контейнеров хранятся в штатной `DoorTable` (`DOOR`: `sGridNo`, `fLocked`, `ubLockID`, `ubTrapID`, `ubTrapLevel`), поэтому не требуют отдельной сериализации.

- **Условия применения (`Apply()`):** `KIND_CONTAINER`, `canOpen && !isOpen`, реально создан хотя бы один предмет/деньги, `hasLock || hasTrap`, `lockId` в `0..11`, на тайле отсутствует map-authored запись `DOOR`, и `DoorTable` не достигла предела `255` записей.
- **Инвариант ловушек:** отдельное trap-only состояние отсутствует — ловушка всегда выставляет `fLocked = TRUE`. Некорректные `trapId`/`trapLevel` отключают только ловушку, сохраняя замок. Ловушки на отдельных предметах (`data.bTrap`) больше не создаются (старые сейвы не мигрируются).
- **Резервирование `LockTable[240..251]`:**
  - `ContainerLootSecurity::InitializeLockTemplates()` вызывается один раз в `InitTacticalEngine()` после загрузки `Locks.bin`/`Locks.xml` и копирует 12 монотонных шаблонов (`{0, 1, 3, 4, 6, 14, 7, 5, 13, 12, 10, 8}`) в слоты `240..251` с `usKeyItem = 0` и `ubLockType = LOCK_REGULAR`.
  - `NormalizeDifficulty()` подставляет fallback при нулевой сложности и ограничивает значения `101..253` до `MAX_SAFE_LOCK_DIFFICULTY = 100` (кроме sentinel `OPENING_NOT_POSSIBLE = 254`), чтобы избежать переполнения знакового `-(INT8)difficulty` в legacy `SkillCheck()`.
  - `ID 252..254` сохранены за `ANYKEY`, `AUTOUNLOCK` и `OPENING_NOT_POSSIBLE`.
  - `ClearGeneratedForSector()` безопасно удаляет только процедурные замки, распознавая их по `IsGeneratedLockId(ubLockID)` (`240..251`).

---

## 6. Диагностика, отладочные макросы и coverage-анализ

Все отладочные макросы объявлены через `#ifndef` в `Feature/ContainerLoot/ContainerLootTypes.h` и **выключены по умолчанию** как в `Debug`, так и в `Release` (поведение обеих сборок идентично):

| Макрос / INI-параметр | По умолчанию | Назначение |
| :--- | :---: | :--- |
| `CONTAINER_LOOT_ENABLED` (макрос) | `TRUE` | Компиляционное включение модуля |
| `ENABLE_CONTAINER_LOOT` (INI) | `FALSE` | Runtime master-switch в `[Tactical container loot]` (`r3323`) |
| `AUDIT_LOG` (INI, с `r3328`) | `FALSE` | Буферизованная запись `ContainerLoot_debug.log` (`std::ofstream`, `FlushTrace()` в конце `ProcessSector()` и `Reset()`) |
| `ALLOW_VISITED_SECTORS` (INI, с `r3328`) | `FALSE` | Разрешить обработку уже посещенных секторов для отладки |
| `CONTAINER_LOOT_FORCE_REGENERATE` (макрос) | `FALSE` | Однократный сброс флага сектора и процедурных замков за сессию *(уже созданные предметы не удаляет)* |
| `CONTAINER_LOOT_SCAN_ALL_MAPS` (макрос) | `FALSE` | Генерация CSV-отчетов покрытия всех карт (`ContainerLoot_allmaps.csv`, `ContainerLoot_catalog_template.csv`, `ContainerLoot_coverage.csv` со статусами `assigned` / `generic` / `skip` / `missing`) |
| `CONTAINER_LOOT_GENERATE_CONTACT_SHEETS` (макрос) | `FALSE` | Генерация контактных листов тайлов |
| `CONTAINER_LOOT_DEBUG_VISIBLE_HIDDEN` (макрос) | `FALSE` | Отображать скрытый (`hidden`) лут видимым для визуальной проверки |

Дополнительно в этом же PR добавлен независимый инструмент `Utils/TacticalConsoleLog.h/.cpp` (включается в `Ja2_Options.INI`: `[Tactical Interface Settings]` -> `TACTICAL_CONSOLE_LOG = TRUE`), зеркалирующий сообщения тактической консоли в файл `TacticalConsole.txt`.

---

[← 8. Разработка](Разработка) | [Настройка случайного лута (для мододелов)](Настройка-случайного-лута-EnvironmentLoot) | [Случайный лут (для игроков)](Случайный-лут-в-контейнерах-и-тайниках) | [На главную](Home)
