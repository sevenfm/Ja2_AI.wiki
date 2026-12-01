[← 8. Разработка](Разработка) | [На главную](Home)

# Исправление двойного удаления структур трупов и зависания при загрузке сектора

Технический разбор критического дефекта в цикле выгрузки/загрузки тактического сектора (`EnterSector()` → `LoadWorld()` → `TrashWorld()`), приводившего к повреждению памяти из-за двойного освобождения структур трупов (`STRUCTURE_CORPSE`), зацикливанию обхода связных списков тайла, вложенным вызовам очистки мира и зависанию при переходе между секторами.

| Параметр | Значение |
|---|---|
| **Ветка / сборка** | JA2 1.13 r7609 + AI (Seven), Visual Studio 2022, Win32 (`Debug` / `Release`) |
| **Затронутая подсистема** | Загрузка тактического сектора (`LoadWorld()`, `TrashWorld()`), тайловые структуры (`STRUCTURE`, `LEVELNODE`), анимированные тайлы (`ANITILE`), трупы (`ROTTING_CORPSE`) |
| **Первопричина** | Двойное удаление структуры трупа в `RemoveCorpse()` → висячий указатель `pLevelNode->pStructureData` при наличии двух и более трупов в одном тайле → бесконечный цикл при обходе повреждённого списка |
| **Вторичный эффект** | Повторный (вложенный) вызов `TrashWorld()` во время активной очистки мира и ложное срабатывание assert'а размещения бойцов чужого сектора |
| **Затронутые модули** | `Tactical/Rotting Corpses.cpp`, `TileEngine/worlddef.cpp`, `TileEngine/structure.cpp`, `TileEngine/Tile Animation.cpp`, `TileEngine/worldman.cpp`, `Strategic/strategicmap.cpp`, `Strategic/Map Screen Interface Bottom.cpp`, `Standard Gaming Platform/DEBUG.*`, `Standard Gaming Platform/debug_win_util.cpp` |
| **Совместимость сохранений** | Полная (формат сериализации сохранений не изменялся) |

---

## 1. Симптомы и условия воспроизведения

### Сценарий воспроизведения

Дефект стабильно воспроизводился при наличии на текущей карте сектора тайлов с несколькими трупами (`ROTTING_CORPSE`), наложенными на одну и ту же клетку (`sGridNo`):

1. Загружается сохранение, сделанное в тактическом секторе **I8** (в тестовом прогоне на карте присутствовало 87 трупов, включая пары трупов с совпадающими `sGridNo`).
2. Отряд 2 совершает переход **I8 → I9**; отряд 3 остаётся в секторе **I8**.
3. На стратегической карте игрок выбирает сектор **I9** и инициирует вход в тактический режим.

### Поведение в `Debug` и `Release`

* **Сборка `Debug`:** при входе в тактический сектор возникает `Assertion Failure` в `Strategic/strategicmap.cpp` (фактические строки **2160** / **2155** по данным `Profiles\assert.log`), после чего игрока возвращает на стратегическую карту. Сектор фактически не загружается, наёмники в секторе не отображаются, дальнейшая игра становится невозможной. При снятии ложного assert'а процесс намертво зависает в момент очистки предыдущего сектора внутри `TrashWorld()` → `RemoveCorpses()`.
* **Сборка `Release`:** видимый `Assertion Failure` отсутствует, а специфика аллокатора в Release-конфигурации (отсутствие отладочного заполнения освобождённой памяти паттернами вроде `0xDD` / `0xFE`) маскировала висячий указатель, из-за чего дефект мог не приводить к немедленному зависанию, оставаясь скрытым нарушением целостности памяти (Use-After-Free).

### Разделение первичного и вторичного симптомов

На первом этапе диагностики проявился `Assertion Failure` в `Strategic/strategicmap.cpp` — проверка того, что все активные бойцы размещены в загружаемом секторе:

* Бойцы отряда 3 (`assignment = SQUAD_3`, группа 47), оставшиеся в **I8** (`8,9,0`), после вызова `RemoveMercsInSector()` (выполняется в `EnterSector()` до `LoadWorld()`) сохраняли флаг `bInSector = 1` при `sGridNo = -1`.
* Для загрузки *другого* сектора (`I9`) такое состояние «висячего» `bInSector` у бойцов прежнего сектора не является фатальной ошибкой: они принадлежат сектору **I8** и корректно расставляются при возвращении в него.
* Однако этот assert лишь маскировал основную неисправность: реальной причиной «выброса» на стратегическую карту являлось зависание самой процедуры `LoadWorld()`, из-за которого загрузка сектора не доходила до завершения.

---

## 2. Анализ первопричины (Root Cause Analysis)

### 2.1. Локализация точки зависания

После добавления пошагового логирования в `Profiles\assert.log` была зафиксирована точная хронология падения при загрузке `I9.DAT` (350 967 байт):

```text
[27.19]  LoadWorld: begin file=I9.DAT force=-
[27.19]  LoadWorld: file size=350967
[27.19]  LoadWorld: read 350967 bytes
[27.20]  LoadWorld: progress set, calling TrashWorld
[27.20]  TrashWorld: begin depth=1
...
[27.20]  RemoveCorpses: count=87
...      corpses id=0..51 удаляются нормально (~1.5 мс каждый)
[44.58]  RemoveCorpse: id=52 gridNo=9734 begin
[44.58]  DeleteAniTile: begin tile=2DDA4DD0 level=4 grid=9734 flags=0x5C08200
[44.58]  DeleteAniTile: tile found in list
[44.58]  RemoveStructFromLevelNode: begin grid=9734 node=350D8D48 usIndex=36001
[44.58]  RemoveStructFromLevelNode: node found
[44.58]  RemoveStructFromLevelNode: deleting structure
         <бесконечное зависание внутри DeleteStructureFromWorld>
```

Ключевые наблюдения из диагностического лога:

1. Чтение файла карты `I9.DAT` проходит без ошибок — проблема не в данных загружаемого сектора, а в выгрузке предыдущего (`TrashWorld()`).
2. Флаги анимированного тайла `flags=0x5C08200` означают: `ubLevelID = 4` (`ANI_STRUCT_LEVEL`), флаг `ANITILE_EXISTINGTILE` (`0x400`) **не выставлен**. Следовательно, `DeleteAniTile()` выполняет удаление через уровень структур тайла (`RemoveStructFromLevelNode()` → `DeleteStructureFromWorld(pStruct->pStructureData)`).
3. В том же прогоне обнаружены два трупа на одной клетке: `id=12` и `id=40` в тайле `gridNo=17062`. Именно при удалении `id=40` зафиксирована пауза **3,45 секунды** и **вложенный вызов `TrashWorld()`** (в логе появились два `TrashWorld: begin` и два `RemoveCorpses: count=87` без промежуточного `TrashWorld: end`), а окончательное зависание произошло на трупе `id=52` (`gridNo=9734`).

### 2.2. Цепочка вызовов и механизм двойного удаления

При создании трупа в `AddRottingCorpse()` выполняются два связанных действия:
1. Вызывается `CreateAnimationTile()` на уровне `ANI_STRUCT_LEVEL`, создающий `ANITILE` и связанный с ним узел `LEVELNODE`.
2. Вызывается `CheckForAndAddTileCacheStructInfo()`, которая через `AddStructureToWorld()` создаёт структуру с флагом `STRUCTURE_CORPSE` и привязывает её напрямую к `pLevelNode->pStructureData`.

В исходной реализации `RemoveCorpse()` (`Tactical/Rotting Corpses.cpp`) удаление выполнялось в два этапа:

```cpp
gRottingCorpse[iCorpseID].fActivated = FALSE;

DeleteAniTile(gRottingCorpse[iCorpseID].pAniTile);   // (1) уже удаляет структуру трупа через pLevelNode
FreeCorpsePalettes(&(gRottingCorpse[iCorpseID]));

// remove corpse structure from world when removing corpse (by Asdow)
const auto sGridNo = gRottingCorpse[iCorpseID].def.sGridNo;
auto pStructure = FindLastStructure(sGridNo, STRUCTURE_CORPSE);
DeleteStructureFromWorld(pStructure);                // (2) повторное удаление "последней" corpse-структуры тайла
```

При выполнении шага **(1)** `DeleteAniTile()` вызывает `RemoveStructFromLevelNode()`, которая вызывает `DeleteStructureFromWorld(pNode->pStructureData)` → `DeleteStructureFromTile()`, где память структуры освобождается через `MemFree(pStructure)`.

Далее срабатывал шаг **(2)**:

* **Случай 1 (один труп в тайле):** структура уже удалена на шаге (1), поэтому `FindLastStructure(sGridNo, STRUCTURE_CORPSE)` возвращает `NULL`, и `DeleteStructureFromWorld(NULL)` безопасно завершается по проверке `CHECKF`. Баг оставался незамеченным.
* **Случай 2 (два и более трупов в одном тайле, например `id=12` и `id=40` в `gridNo=17062`):**
  1. При удалении первого трупа (`id=12`) шаг **(1)** корректно удаляет и освобождает его структуру `Struct_A`.
  2. Шаг **(2)** ищет в том же тайле `STRUCTURE_CORPSE`, находит структуру **второго** трупа (`Struct_B`) и освобождает её через `DeleteStructureFromWorld(Struct_B)` → `MemFree(Struct_B)`.
  3. Однако узел `LEVELNODE` второго трупа (`id=40`) об этом не знает — его поле `pLevelNode->pStructureData` превращается в **висячий указатель (dangling pointer)** на освобождённый блок памяти.
  4. Когда цикл `RemoveCorpses()` доходит до второго трупа (`id=40`), `DeleteAniTile()` → `RemoveStructFromLevelNode()` передаёт этот висячий указатель в `DeleteStructureFromWorld()`.
  5. Разыменование освобождённой/перезаписанной памяти в `FindBaseStructure()` и `FindStructureByID()` приводит к чтению мусорных указателей `pNext` / `sGridNo`, зацикливанию обхода связного списка и полному зависанию (а в части случаев — к искажению состояния мира и вложенному вызову `TrashWorld()`).

```mermaid
flowchart TD
    A["TrashWorld() -> RemoveCorpses()"] --> B["RemoveCorpse(corpse_1) на тайле G"]
    B --> C["Шаг 1: DeleteAniTile(corpse_1.pAniTile)"]
    C --> D["RemoveStructFromLevelNode() -> MemFree(Struct_1)"]
    D --> E["Шаг 2 (старый код): FindLastStructure(G, STRUCTURE_CORPSE)"]
    E --> F{"Есть ли в тайле G второй труп?"}
    F -- "Нет" --> G["Возврат NULL -> безопасный выход по CHECKF"]
    F -- "Да (corpse_2)" --> H["Находит Struct_2 и вызывает MemFree(Struct_2)"]
    H --> I["corpse_2.pLevelNode->pStructureData становится висячим указателем"]
    I --> J["Позже: RemoveCorpse(corpse_2) -> DeleteAniTile()"]
    J --> K["DeleteStructureFromWorld(dangling Struct_2)"]
    K --> L["Обход повреждённого списка в FindBaseStructure / FindStructureByID -> зависание"]
```

---

## 3. Архитектура исправления и защита от регрессий

Исправление реализовано как многоуровневая защита: устранена первопричина двойного удаления в `RemoveCorpse()`, добавлены инварианты валидации структур и защиты от зацикливания связных списков, введены блокировки повторного входа (reentrancy guards) и усилена подсистема отладочного логирования.

### 3.1. Устранение двойного удаления в `Tactical/Rotting Corpses.cpp`

В `RemoveCorpse()` порядок освобождения ресурсов инвертирован и сделан явным: структура трупа удаляется **строго по собственному указателю** из `pAniTile->pLevelNode->pStructureData`, после чего указатель немедленно обнуляется до вызова `DeleteAniTile()`.

```cpp
// travnik: структуру трупа удаляем по указателю из его level node и обнуляем ссылку,
// иначе DeleteAniTile удаляет её повторно (висячий указатель) и обход списка структур зависает
ANITILE* pAniTile = gRottingCorpse[iCorpseID].pAniTile;
LEVELNODE* pCorpseLevelNode = (pAniTile != NULL) ? pAniTile->pLevelNode : NULL;
BOOLEAN fStructureRemoved = FALSE;

if (pCorpseLevelNode != NULL && pCorpseLevelNode->pStructureData != NULL)
{
    fStructureRemoved = DeleteStructureFromWorld(pCorpseLevelNode->pStructureData);
    pCorpseLevelNode->pStructureData = NULL;
}

DeleteAniTile(pAniTile);
FreeCorpsePalettes(&(gRottingCorpse[iCorpseID]));

// remove corpse structure from world when removing corpse (by Asdow)
// travnik: если структура не была привязана к level node, ищем corpse-структуру в тайле, как раньше
if (!fStructureRemoved)
{
    const auto sGridNo = gRottingCorpse[iCorpseID].def.sGridNo;
    auto pStructure = FindLastStructure(sGridNo, STRUCTURE_CORPSE);

    if (pStructure != NULL)
    {
        DeleteStructureFromWorld(pStructure);
    }
}
```

**Ключевые инварианты исправления:**

1. **Исключение двойного удаления:** обнуление `pCorpseLevelNode->pStructureData = NULL` гарантирует, что последующий вызов `DeleteAniTile(pAniTile)` → `RemoveStructFromLevelNode()` не попытается удалить структуру повторно.
2. **Изоляция соседних трупов:** удаление выполняется по прямому указателю конкретного трупа, а не поиском по тайлу, поэтому структуры других трупов в том же `sGridNo` никогда не затрагиваются.
3. **Запасной путь (fallback) для «отвязанных» структур:** блок `if (!fStructureRemoved)` сохранён исключительно для случаев, когда corpse-структура пришла из карты как обычный статический тайл без привязки к `pAniTile->pLevelNode`, и дополнительно защищён проверкой `pStructure != NULL` (в лог при срабатывании пишется `RemoveCorpse: deleting loose structure`).

### 3.2. Защита от повторного входа (Reentrancy Guards) и контроль загрузки сектора

Чтобы исключить каскадное повреждение глобального состояния мира при сбоях или повторных вызовах UI/стратегической карты, добавлены следующие барьеры:

| Файл | Механизм защиты | Назначение |
|---|---|---|
| `TileEngine/worlddef.cpp` | Статический счётчик глубины в `TrashWorld()` | Блокирует вложенный вызов очистки мира (`TrashWorld: nested call ignored`). Счётчик гарантированно декрементируется на всех путях выхода, включая ранний `if (!gfWorldLoaded)`. |
| `TileEngine/worlddef.cpp` | Валидация размера файла карты в `LoadWorld()` | Файл нулевого размера или превышающий `MAP_FILE_SIZE_LIMIT` (32 МБ) отклоняется до выделения/чтения буферов, предотвращая зависание или падение на повреждённых `.DAT`-файлах. |
| `Strategic/strategicmap.cpp` | RAII-флаг `gfInSetCurrentWorldSector` в `SetCurrentWorldSector()` | Предотвращает рекурсивный вход в процедуру смены сектора (`SetCurrentWorldSector: recursive call ignored`). |
| `Strategic/strategicmap.cpp` | `AssertAllSoldiersPlacedInSector(sMapX, sMapY, bMapZ)` | Заменяет два безусловных цикла assert'ов: проверяет непомещённых бойцов только для **текущего загружаемого сектора**; бойцы других секторов с остаточным `bInSector = 1` пишутся в лог (`DIAG: sector X,Y,Z loaded, but these soldiers still have bInSector=1 from another sector:`), не прерывая загрузку. |
| `Strategic/strategicmap.cpp` | `SectorHasUnplacedPlayerMercs()` + проверка `gfWorldLoaded` | На «быстром» пути входа в уже загруженный сектор принудительно запускает полную перезагрузку, если среди наёмников в этом секторе остались неразмещённые бойцы. |
| `Strategic/Map Screen Interface Bottom.cpp` | Локальный перенос `gbExitingMapScreenToWhere` в `HandleExitsFromMapScreen()` | Значение флага выхода сразу переносится в локальную переменную, а глобальная переменная сбрасывается в `-1` **до** выполнения перехода, исключая повторную обработку одного и того же выхода с экрана карты. |

### 3.3. Защита от зацикливания связных списков и битых указателей

В подсистеме тайлов добавлены предохранители, преобразующие потенциальное бесконечное зависание при повреждении структур данных в диагностируемый контролируемый выход:

* **`TileEngine/structure.cpp`:**
  * В `FindStructureByID()` добавлена проверка границ карты `TileIsOutOfBounds(sGridNo)` и ограничение числа итераций обхода списка константой `MAX_STRUCTURE_SEARCH_STEPS` (при превышении выводится `FindStructureByID: structure list looks cyclic, aborting`).
  * В `FindLastStructure()` добавлено аналогичное ограничение обхода списка.
  * В `DeleteStructureFromWorld()` выполняется проверка валидности `sGridNo` базовой структуры: если координата выходит за пределы карты (признак мусорного/освобождённого указателя), удаление безопасно пропускается с записью `DeleteStructureFromWorld: invalid structure grid, skipped`.
* **`TileEngine/Tile Animation.cpp` и `TileEngine/worldman.cpp`:**
  * Ограничение обхода связных списков анимированных тайлов (`MAX_ANI_TILE_SEARCH_STEPS`) и узлов уровня (`MAX_LEVEL_NODE_SEARCH_STEPS`). При подозрении на цикл обход прерывается с диагностическим предупреждением `... LOOKS CYCLIC, aborting search`.

### 3.4. Инфраструктура диагностики и аудит вызовов `TrashWorld()`

Для ускорения расследования подобных дефектов в `Debug`-сборках расширена подсистема диагностики (`Standard Gaming Platform/DEBUG.cpp`, `DEBUG.H`, `debug_win_util.cpp`):

* `_FailMessage()` дублирует все срабатывания assert'ов в файл `Profiles\assert.log` (с тиком, исходным файлом, строкой, именем функции и текстом), так как ранее информация терялась при закрытии диалогового окна.
* Исправлено форматирование текста assert'а: спецификатор `%S` с кириллическими строками во `_snprintf`/`vsprintf` возвращал `-1`, полностью уничтожая сообщение; описание переведено на сборку через `std::ostringstream` и `GetNameS()`.
* Добавлена единая функция `LogAssertDiagnostic(const char*)` для записи диагностических маркеров в `Profiles\assert.log`.
* В конфигурации `_DEBUG` включена трассировка стека (`ENABLE_STACK_TRACE`) с выводом в `Profiles\stack_trace.log`.
* Перед всеми точками вызова `TrashWorld()` добавлены компактные метки источника (`TrashWorld call: ...`) для отслеживания потенциальных вложенных вызовов:

| Файл | Метка источника вызова |
|---|---|
| `SaveLoadGame.cpp` | `LoadSavedGame` |
| `Strategic/Game Init.cpp` | `InitGame` |
| `Strategic/Meanwhile.cpp` | `Meanwhile done fade out` |
| `Strategic/strategicmap.cpp` | `CheckAndHandleUnloadingOfCurrentWorld`, `... autoresolve` |
| `TileEngine/worlddef.cpp` | `DeinitializeWorld`, `NewWorld` |

Тяжёлые пошаговые метки по каждому отдельному трупу/структуре/ani-tile (которые на секторе с 87 трупами генерировали ~390 КБ лога и замедляли загрузку) были удалены после фикса. В коде оставлены только компактные события жизненного цикла и детекторы аномалий:

| Сообщение в `Profiles\assert.log` | Интерпретация |
|---|---|
| `TrashWorld: begin depth=N` / `TrashWorld: end` | Границы очистки мира; в норме `depth` всегда равен `1` |
| `TrashWorld: nested call ignored` | Зафиксирован и подавлен вложенный вызов очистки мира |
| `... LOOKS CYCLIC, aborting search` | Обнаружен зацикленный связный список `ANITILE` / `LEVELNODE` / `STRUCTURE` |
| `FindStructureByID: structure list looks cyclic, aborting` | Обнаружен цикл при поиске структуры по идентификатору |
| `DeleteStructureFromWorld: invalid structure grid, skipped` | Попытка удалить структуру с невалидной координатой (признак висячего указателя) |
| `RemoveCorpse: deleting loose structure` | Сработал запасной путь удаления непривязанной corpse-структуры |
| `SetCurrentWorldSector: recursive call ignored` | Подавлен рекурсивный вызов смены сектора |
| `EnterSector: ...` / `LoadWorld: ...` / `PrepareLoadedSector: begin` | Ключевые этапы загрузки сектора |

### 3.5. Безопасность для существующих сохранений

Исправление полностью обратно совместимо со старыми файлами сохранений:

* Бинарный формат сохранений, структуры `ROTTING_CORPSE`, `STRUCTURE`, `LEVELNODE` и временные файлы секторов не изменялись.
* Ошибка возникала **исключительно в рантайме** на этапе уничтожения объектов в памяти при выгрузке старого сектора (`TrashWorld()` → `RemoveCorpses()`).
* Сохранения, сделанные до фикса (в том числе проблемный сейв в секторе **I8** с наложенными трупами на одном тайле), корректно загружаются и позволяют свободно переходить в другие сектора без зависаний и утечек памяти: для привязанных трупов срабатывает основной путь через `pCorpseLevelNode->pStructureData`, а для любых «отвязанных» статических структур трупов сохранён защищённый запасной путь `FindLastStructure()`.

---

## 4. Верификация и смежные замечания

### Результаты тестирования

| Проверка | Результат |
|---|---|
| Сборка `Debug` (`ja2_VS2022.sln`, Win32) | Успешно, без ошибок |
| Сборка `Release` (`ja2_VS2022.sln`, Win32) | Успешно, без ошибок |
| Сейв **I8** → вход **I9** (диагностическая сборка) | Загрузка завершилась штатно (`TrashWorld: end` → `LoadWorld: finished ok` → `EnterSector: completed`) |
| Цикл переходов **I8 → I9 → I8 → I9** (финальная сборка) | Все переходы успешны, assert'ов и вложенных `TrashWorld()` нет |
| Производительность очистки мира (`I9`) | `TrashWorld()` занимает **≈ 60 мс** (`[33.49]` → `[33.55]`); размер `Profiles\assert.log` составляет **≈ 6 КБ** на сессию |

Фрагмент контрольного лога успешного входа в **I9** после исправления:

```text
[33.46] EnterSector: sector=9,9,0 map=I9.DAT exists=1 placeholder=0
[33.46] LoadWorld: begin file=I9.DAT force=-
[33.49] TrashWorld: begin depth=1
[33.55] TrashWorld: end
[33.84] LoadWorld: finished ok
[35.32] EnterSector: completed
```

### Известная смежная запись в логе (вне рамок исправления)

В `Profiles\DebugMessage.txt` может периодически встречаться сообщение:

```text
SynchronizeItemTempFile()  Error!  Reported 0, should be 252
```

Это отдельная давняя проблема синхронизации временного файла предметов в `Tactical/World Items.cpp`. Она не связана с двойным удалением структур трупов, не вызывает зависания загрузки сектора и не нарушает работоспособность игры; её устранение вынесено за рамки данного исправления.

---

## См. также

* [8. Разработка — архитектура кода и техническая документация](Разработка)
* [Реестр ключевых технических исправлений и оптимизаций движка](Реестр-технических-исправлений-и-оптимизаций)
* [Door Interrupt Fixes (CDoorInterruptHandler)](Door-Interrupt-Fixes)
* [Огонь, дым, газ, перетаскивание и физика тел](Огонь-дым-газ-и-физика-тел)
