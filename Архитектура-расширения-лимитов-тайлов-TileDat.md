[← 8. Разработка](Разработка) | [На главную](Home) | [Руководство для мододелов →](Расширенные-лимиты-тайлов-и-тайлсетов)

# Архитектура расширения лимитов тайлов (`TileDat`, `tiledef` и `MapEditor`)

Документ описывает инженерное устройство расширения ёмкости слотов мировых тайлов в **Ja2+AI** (коммит `57a66fb`), числовые инварианты тайловой базы данных, исправленные дефекты legacy-кода и редактора карт, а также правила безопасного дальнейшего расширения `TileDat`.

> **Для мододелов и картостроителей:** практический справочник новых лимитов по категориям, правила подготовки `.sti`/`.jsd` и совместимость карт см. в [Расширенные лимиты тайлов и тайлсетов](Расширенные-лимиты-тайлов-и-тайлсетов).

---

## 1. Устройство тайловой базы данных JA2 1.13

В тайловом движке (`TileEngine/`) каждый загруженный тайл имеет два представления:
1. **Логическая пара `(uiType, usSubIndex)`:**
   - `uiType` — индекс из перечисления `TileTypeDefines` (`0 .. NUMBEROFTILETYPES - 1`, сейчас `170` значений, из них `0 .. 150` — базовые слоты `JA2SET.DAT`, `151 .. 167` — `P4ITEMS .. P20ITEMS`, `168 .. 169` — `FORTIFICATION_SANDBAG` и `FORTIFICATION_CONCERTINA`).
   - `usSubIndex` — 1-based номер подкадра внутри `.sti`-файла данного слота (`1 .. gNumTilesPerType[uiType]`).
2. **Плоский runtime-индекс `usIndex` (`UINT16`):**
   - Вычисляется в `CreateTileDatabase()` (`TileEngine/tiledef.cpp`) как `gTileTypeStartIndex[uiType] + (usSubIndex - 1)` и адресует элементы глобальных массивов `gTileDatabase[NUMBEROFTILES]` и `gSmTileDB[NUMBEROFTILES]` (обзорная карта `TAB` в `TileEngine/overhead map.cpp`).

### Почему расширение `gNumTilesPerType[]` не ломает карты и сохранения

- **`TileEngine/worlddef.cpp` (`SaveWorld` / `LoadWorld`):** файлы карт `.dat` сохраняют именно пары `(ubType, subIndex)`:
  - слой **Object** (`DEBRIS*`, `ROADPIECES`, `ANOTHERDEBRIS`, `DEBRIS2MISC`): `UINT8 ubType` + `UINT16 usTypeSubIndex`;
  - слои **Land, Struct, Shadow, Roof, OnRoof**: `UINT8 ubType` + **`UINT8 ubSubIndex`** (жёсткий потолок `255`!).
- **`TileEngine/SaveLoadMap.cpp`:** временные файлы модификаций сектора внутри сохранений (`m_*.dat`) также хранят `(usImageType, usSubImageIndex)` и восстанавливают `usIndex` через `GetTileIndexFromTypeSubIndex()`.
- Поскольку порядок значений `TileTypeDefines` не меняется, а ёмкости `gNumTilesPerType[uiType]` только монотонно увеличиваются, существующие карты и сохранения полностью совместимы.

```mermaid
flowchart LR
    DAT["Карта .dat / сейв m_*.dat<br/>(ubType, ubSubIndex)"] --> RESOLVE["GetTileIndexFromTypeSubIndex()<br/>gTileTypeStartIndex[ubType] + (sub - 1)"]
    TD["TileDat.h / TileDat.cpp<br/>gNumTilesPerType[uiType]"] --> BUILD["CreateTileDatabase() / overhead map<br/>построение gTileDatabase & gSmTileDB"]
    FORT["FortificationTiles<br/>FORTIFICATION_SANDBAG (+10)<br/>FORTIFICATION_CONCERTINA (+10)"] --> BUILD
    BUILD --> RESOLVE
    RESOLVE --> DB["gTileDatabase[usIndex]<br/>usIndex < NO_TILE (64000)"]
```

---

## 2. Внесённые изменения (`Tier 1`, ISO C++03, 5 файлов)

Изменения реализованы напрямую в legacy-файлах (без `#ifdef`-ветвлений и без создания новых `.h`/`.cpp`), чтобы единый `ja2+AI.exe` и `MapEditor` всегда работали с одинаковой таблицей тайлов:

| Файл | Суть изменений |
| :--- | :--- |
| `TileEngine/TileDat.h` | Добавлены замыкающие константы `TileDefines` для 47 категорий мировых тайлов (**+5 664** слота). Исправлены два бага из эталонного патча Legion 2 (`THIRDFULLSTRUCT200 = THIRDFULLSTRUCT2 + 198` вместо ошибочного `SECONDFULLSTRUCT2 + 198`; `FIRST/SECONDLARGEEXPDEBRIS[SHADOW]100 = ...10 + 90` вместо `+ 80`), а 4 категории `VEHICLE*` ограничены значением `255` вместо `500`. |
| `TileEngine/TileDat.cpp` | 1) Обновлены 47 записей в `gNumTilesPerType[]`.<br/>2) В `SetSpecificDatabaseValues()` жёсткие диапазоны `uiDatabaseElem <= SECONDFULLSTRUCT12` и `uiDatabaseElem <= FIRSTCLIFFSHADOW17` заменены проверками по `usType` (`FIRSTFULLSTRUCT || SECONDFULLSTRUCT` и `FIRSTCLIFFHANG || FIRSTCLIFF || FIRSTCLIFFSHADOW`).<br/>3) В `SetNumberOfTiles()` добавлены защитные `Assert(FIRSTSWITCHES21 < 32767)` и `Assert(giNumberOfTiles < NO_TILE)`. |
| `TileEngine/tiledef.h` | Повышен лимит `MAX_ANIMATED_TILES` с `200` до **`512`**, чтобы расширенный `ANIOSTRUCT` (до 200 тайлов) в сумме с анимированной водой и переключателями не срывал `Assert(gusNumAnimatedTiles < MAX_ANIMATED_TILES)` в `tiledef.cpp:741`. |
| `TileEngine/tiledef.cpp` | В конце `CreateTileDatabase()` (после добавления `FortificationTiles`) добавлен `Assert(gTileDatabaseSize < NO_TILE)`. |
| `Editor/selectwin.cpp` | 1) `OSTRUCTS_NUMELEMENTS` пересчитан по формуле `((120 + 2) / 3) * 2 + 1 = 81` вместо прежних `23` (устранено переполнение буфера `OStructs[]` поверх соседних глобальных массивов при 120-слотовых `FIRSTFULLSTRUCT`/`SECONDFULLSTRUCT`).<br/>2) В `InitJA2SelectionWindow()` добавлено ограничение `usETRLEObjects <= gNumTilesPerType[...]` и проверка границы `iCount3 < (OSTRUCTS_NUMELEMENTS - 1)`.<br/>3) В `BuildDisplayWindow()` ветка `DISPLAY_ALL_OBJECTS` ограничивает `usMaxObjects` по `gNumTilesPerType[uiObjIndx]` (с защитой от пустого `VObject` `usMaxObjects == 0`). |

### Полный перечень 47 расширенных слотов

| Группа слотов | Кол-во типов | Было | Стало | Формула в `TileDat.h` | Прирост |
| :--- | :---: | :---: | :---: | :--- | ---: |
| `FIRSTOSTRUCT`..`EIGHTOSTRUCT` + `FIRSTSHADOW`..`EIGHTSHADOW` | 16 | 12 | 120 | `<X>120 = <X>12 + 108` | +1 728 |
| `FIRSTFULLSTRUCT`, `SECONDFULLSTRUCT` + shadows | 4 | 12 | 120 | `<X>120 = <X>12 + 108` | +432 |
| `THIRDFULLSTRUCT`, `FOURTHFULLSTRUCT` + shadows | 4 | 2 | 200 | `<X>200 = <X>2 + 198` | +792 |
| `ANOTHERDEBRIS`, `DEBRISROCKS`..`DEBRISMISC`, `DEBRIS2MISC` | 8 | 10 | 100 | `<X>100 = <X>10 + 90` | +720 |
| `ANIOSTRUCT` | 1 | 20 | 200 | `ANIOSTRUCT200 = ANIOSTRUCT20 + 180` | +180 |
| `FIRSTVEHICLE`, `SECONDVEHICLE` + shadows | 4 | 12 | 255 | `<X>255 = <X>12 + 243` | +972 |
| `FIRSTDEBRISSTRUCT`, `SECONDDEBRISSTRUCT` + shadows | 4 | 10 | 100 | `<X>100 = <X>10 + 90` | +360 |
| `FIRSTEXPLDEBRIS`, `SECONDEXPLDEBRIS` | 2 | 40 | 100 | `<X>100 = <X>40 + 60` | +120 |
| `FIRSTLARGEEXPDEBRIS`, `SECONDLARGEEXPDEBRIS` + shadows | 4 | 10 | 100 | `<X>100 = <X>10 + 90` | +360 |
| **Итого** | **47** | | | | **+5 664** |

---

## 3. Жёсткие числовые инварианты и бюджет индексов

При любых правках `TileDat.h` / `TileDat.cpp` должны одновременно соблюдаться **четыре критических предела**:

1. **Потолок `UINT8 ubSubIndex <= 255` для всех не-Object слоёв карты (`worlddef.cpp:3121, 3158, 3180, 3196, 3212`):**
   Любая категория, размещаемая на слоях `Land`, `Struct`, `Shadow`, `Roof` или `OnRoof` (включая `FIRSTVEHICLE`/`SECONDVEHICLE`), не может сохранять подкадры `> 255` в `.dat`. Именно поэтому лимит транспорта в **Ja2+AI** ограничен `255` вместо `500` из Legion 2.
2. **Потолок `INT16 sBuddyNum <= 32 767` (`tiledef.h:116`, `TileDat.cpp:96, 141`):**
   Таблицы `gForwardShadowBuddys[]`, `gReverseShadowBuddys[]` и поле `TILE_ELEMENT::sBuddyNum` имеют знаковый тип `INT16` (`-1` означает отсутствие теневого двойника). Все мировые тайлы, участвующие в парах «структура ↔ тень», должны укладываться ниже `32 767`.
   - Текущее значение `FIRSTSWITCHES21` (конец всех сохраняемых мировых тайлов): **`8 141`** (запас `+24 626`).
   - Все 26 пар в `gForwardShadowBuddys` и `gReverseShadowBuddys` обязаны иметь строго одинаковый размер в `gNumTilesPerType[]` на обоих концах пары.
3. **Потолок сентинела `NO_TILE = 64 000` (`tiledef.h:10`, `ERASE_TILE = 65 000`):**
   `LEVELNODE::usIndex`, `gTileDatabaseSize` и `gTileTypeStartIndex[]` имеют тип `UINT16`, причём значения `64 000` и `65 000` зарезервированы под сентинелы `NO_TILE` и `ERASE_TILE`.
   Формула общего числа активных тайлов (с учётом `FortificationTiles::ReserveTileDatabaseCapacity()`, добавляющей `+20` слотов):
   `total = P4ITEM1 + (ubNumPItems - 3) * 5000 + 20`.

| Режим / мод | `NUM_P_ITEMS` | `giNumberOfTiles` (+20 fort.) | Запас до `NO_TILE` (`64 000`) |
| :--- | :---: | ---: | ---: |
| Ванильная 1.13 (`Data-1.13`, `AIM`, `AV`, `IoV`) | `3` | `28 539` | `+35 461` |
| Legion 2 (`Data-Legion2`) | `4` | `33 539` | `+30 461` |
| AFS (`Data-AFS`) | `6` | `43 539` | `+20 461` |
| SDO (`Data-SDO`) | `7` | `48 539` | `+15 461` |
| Максимум `gNumTilesPerType` в `TileDat.cpp` (`P10ITEMS`) | `10` | `63 539` | `+461` |

4. **Неизменность `FIRSTCLIFF` / `FIRSTCLIFFSHADOW` (`17`) и `TileTypeDefines` (`170`):**
   - `Editor/edit_sys.cpp:722-726` при вставке `FIRSTCLIFF` безусловно добавляет `FIRSTCLIFFHANG + usUseIndex`, а `CliffOffsetData[]` / `CliffRaiseData[]` (`edit_sys.cpp:1204-1304`) содержат ровно 17 описаний. При аудите всех 287 карт и 70 тайлсетов `Data-Legion2` ни один тайл скалы не превышает 17.
   - `InitEngineTilesets()` (`TileEngine/WorldDat.cpp:85`) строго сверяет `giNumberOfTileTypes` с заголовком `BINARYDATA\JA2SET.DAT`.

---

## 4. Взаимодействие с `Feature/FortificationTiles/`

Подсистема `FortificationTiles` (`FORTIFICATION_ANYWHERE = TRUE`) полностью ортогональна расширению `TileDat`:
- Типы `FORTIFICATION_SANDBAG` (`168`) и `FORTIFICATION_CONCERTINA` (`169`) объявлены в самом конце `TileTypeDefines` после `P20ITEMS` и не затрагивают слоты `JA2SET.DAT`.
- `CreateTileDatabase()` (`tiledef.cpp:806-809`) и `overhead map.cpp` динамически дописывают оба типа в конец `gTileDatabase` / `gSmTileDB` по текущему `gTileDatabaseSize`, не используя `sBuddyNum` (теней-двойников у них нет, поэтому индексы `> 32 767` безопасны).
- Новый `Assert(gTileDatabaseSize < NO_TILE)` в `tiledef.cpp:811` выполняется **после** добавления укреплений, проверяя суммарный размер базы целиком.

---

## 5. Верификация и чек-лист при будущих расширениях

Для коммита `57a66fb` выполнены и пройдены все проверки:
- **Аудит enum и симметрии:** `sum(gNumTilesPerType[:P4ITEMS]) == P4ITEM1 == 28 519` (`+5 664`), все 26 пар `gForwardShadowBuddys`/`gReverseShadowBuddys` симметричны и `< 32 767`, `NUMBEROFTILETYPES == 170` без сдвига, `NUM_P_ITEMS = 10` + 20 укреплений = `63 539 < 64 000`.
- **Сборка:** `ja2_build.py --all --configs Debug MapEditor` — 0 ошибок в `Debug|Win32` и `MapEditor|Win32`.
- **Статический анализ:** `ja2_static_analyze.py --diff HEAD --diff-lines-only` — 0 замечаний Cppcheck и clang-tidy.
- **ABI сохранений:** `ja2_build.py --layout TacticalStatusType GAME_OPTIONS SOLDIERTYPE MERCPROFILESTRUCT --compare-ref HEAD` — раскладка всех 4 структур побайтово идентична `HEAD`.

Если в будущем потребуется расширять дополнительные категории (например, `NINTHOSTRUCT`/`TENTHOSTRUCT` или `ISTRUCT`), обязательно проверяйте:
1. Остаётся ли `P4ITEM1 + (NUM_P_ITEMS - 3) * 5000 + 20 < 64 000` для максимального поддерживаемого `NUM_P_ITEMS` (сейчас запас при `NUM_P_ITEMS = 10` составляет всего `461` слот).
2. Не превышает ли новый лимит `255` для любых не-Object слоёв карты.
3. Не завязаны ли на старый верхний enum-лимит проверки в `SetSpecificDatabaseValues()` или фиксированные массивы в `Editor/selectwin.cpp` и `Editor/edit_sys.cpp`.

---

[← 8. Разработка](Разработка) | [На главную](Home) | [Руководство для мододелов →](Расширенные-лимиты-тайлов-и-тайлсетов)
