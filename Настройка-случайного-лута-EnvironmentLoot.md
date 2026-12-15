[← 7. Модификация игры](Модификация-игры) | [На главную](Home)

# Настройка случайного лута на картах (EnvironmentLoot.xml и containerloot.lua)

Система процедурного наполнения контейнеров и объектов окружения (**Container Loot**, автор: **travnik**) полностью вынесена в редактируемые файлы данных и скрипты. Авторы сборок и модификаций могут менять состав лута, привязку профилей к тайлам, шансы пустых контейнеров, вероятности замков и ловушек, а также переносить конфигурацию на собственный набор `Items.xml` без перекомпиляции игры.

Игровое описание механики см. в статье [Случайный лут в контейнерах и тайниках](Случайный-лут-в-контейнерах-и-тайниках), а внутреннюю C++-архитектуру — в [Архитектуре генерации случайного лута](Container-Loot-Architecture).

---

## 1. Расположение файлов и правила VFS

Система использует три группы файлов конфигурации:

| Файл | Назначение | Когда перечитывается |
| :--- | :--- | :--- |
| `TableData\Loot\EnvironmentLoot.xml` | Все профили объектов, селекторы тайлов, общие пулы типов (`LOOT_TYPES`), настройки замков/ловушек (`CONTAINER_SECURITY`, `SECTOR_SECURITY`) | Кэшируется при загрузке — после правок нужен **перезапуск игры** |
| `Scripts\containerloot.lua` | Логика расчета уровня (tier), выбора профиля/пула, размещения, денег и безопасности | Выполняется заново при генерации нового сектора (уже посещенные сектора не перегенерируются) |
| `Ja2_Options.INI` (секция `[Tactical container loot]`) | Главный переключатель `ENABLE_CONTAINER_LOOT`, отладочные `AUDIT_LOG` и `ALLOW_VISITED_SECTORS` (все `FALSE` по умолчанию), глобальные балансные коэффициенты и лимит спавна на сектор | Читается при старте игры — нужен **перезапуск игры** |

### Готовые конфигурации для разных модов в поставке Ja2+AI
Поскольку ID предметов в `Items.xml` у разных модов различаются, в поставке **Ja2+AI** уже подготовлены адаптированные копии `EnvironmentLoot.xml` для 6 популярных наборов данных:

- `Data\TableData\Loot\EnvironmentLoot.xml` (базовый набор)
- `Data-1.13\TableData\Loot\EnvironmentLoot.xml` (стандартный 1.13)
- `Data-AFS\TableData\Loot\EnvironmentLoot.xml` (AFS)
- `Data-AIM\TableData\Loot\EnvironmentLoot.xml` (AIMNAS)
- `Data-BRAINMOD\TableData\Loot\EnvironmentLoot.xml` (Brainmod / Animas)
- `Data-SDO\TableData\Loot\EnvironmentLoot.xml` (SDO — мастер-конфигурация)

> [!IMPORTANT]
> **Учитывайте приоритет слоев VFS:** проверьте активный профиль `VFS_CONFIG_INI` в `Ja2.ini` (подробнее см. [7. Модификация игры — архитектура ресурсов и VFS](Модификация-игры)). Если в папке вашего мода или в `Data-User\` лежит более приоритетная копия `EnvironmentLoot.xml` или `containerloot.lua`, игра прочитает именно ее. Никогда не копируйте `EnvironmentLoot.xml` от одного мода (например, `Data-SDO`) в другой мод (например, `Data-AFS` или `Data-1.13`) без пересчета ID предметов под его `Items.xml`!

---

## 2. Общая структура `EnvironmentLoot.xml`

Корневой элемент `<ENVIRONMENT_LOOT version="1">` содержит четыре логических блока:

```xml
<?xml version="1.0" encoding="utf-8"?>
<ENVIRONMENT_LOOT version="1">
    <CONTAINER_SECURITY>
        <!-- Профили вероятностей замков и ловушек -->
    </CONTAINER_SECURITY>

    <SECTOR_SECURITY>
        <!-- Бонусы к замкам и ловушкам по тегам сектора -->
    </SECTOR_SECURITY>

    <LOOT_TYPES>
        <!-- Переиспользуемые тематические пулы предметов -->
    </LOOT_TYPES>

    <!-- Профили контейнеров и объектов окружения -->
    <LOOT_PROFILE id="..." ...>
        ...
    </LOOT_PROFILE>
</ENVIRONMENT_LOOT>
```

Если файл `EnvironmentLoot.xml` не найден или содержит синтаксическую ошибку XML, генерация лута в секторе просто не запускается.

---

## 3. Настройка профилей контейнеров (`<LOOT_PROFILE>`)

Каждый блок `<LOOT_PROFILE>` описывает определенную категорию объектов на карте (оружейные ящики, шкафы, кассы, холодильники, бочки, медкабинеты и т.д.):

```xml
<LOOT_PROFILE
    id="weapon_crate"
    name="Weapon Crate"
    priority="10"
    maxSites="0"
    sectorTypes="sam,military,prison,airport,palace"
    fallbackProfile="crate"
    minTier="0"
    maxTier="10"
    coolnessBonus="1"
    security="high_value"
    enabled="true">

    <TILES>
        <TILE image="wp_stuf1" />
        <TILE tileset="31" usIndex="2302" />
    </TILES>

    <KINDS>
        <KIND value="container" />
    </KINDS>

    <EMPTY_CHANCE>0</EMPTY_CHANCE>
    <ROLLS min="1" max="3" />

    <PLACEMENTS>
        <PLACEMENT type="open" weight="100" />
        <PLACEMENT type="hidden" weight="100" />
    </PLACEMENTS>

    <ITEM_POOL>
        <TYPE id="assault_rifles_only" weight="2" />
        <ITEM id="215" weight="40" min="1" max="1" statusMin="50" statusMax="100" />
    </ITEM_POOL>
</LOOT_PROFILE>
```

### 3.1. Атрибуты `<LOOT_PROFILE>`

| Атрибут | Назначение | По умолчанию |
| :--- | :--- | :---: |
| `id` | Уникальный строковый идентификатор профиля | *обязателен* |
| `name` | Читаемое название профиля (для логов и отладки) | значение `id` |
| `priority` | Порядок обработки объектов (меньше — обрабатывается раньше) и дополнительный критерий выбора при совпадении селекторов | `100` |
| `maxSites` | Максимальное число сработавших объектов этого профиля в одном секторе (`0` — без ограничения) | `0` |
| `sectorTypes` | Список разрешенных типов/тегов секторов через запятую; пустое значение — разрешен везде | пусто |
| `fallbackProfile` | ID резервного профиля, если текущий не подходит по сектору/tier или его пул оказался пуст | пусто |
| `minTier`, `maxTier` | Допустимый диапазон уровня сектора (tier) для профиля | `0`..`10` |
| `coolnessBonus` | Сдвиг максимально допустимой крутизны (`ubCoolness`) предметов для данного профиля | `0` |
| `security` | ID профиля защиты из блока `<CONTAINER_SECURITY>` | `default` |
| `enabled` | `false` полностью исключает профиль из поиска и из цепочек `fallbackProfile` | `true` |

### 3.2. Селекторы `<TILES>` и `<KINDS>` и приоритет выбора
Объекту на карте профиль подбирается в три этапа:
1. Точное совпадение `tileset` + `usIndex` в `<TILES><TILE ... /></TILES>`.
2. Совпадение по имени спрайта `image` (имя файла `.sti` без пути и расширения), с опциональным уточнением номера кадра `frame` и типа `kind` (`container`, `prop`, `vehicle`, `nature`, `ground`, `body`).
3. Резервное совпадение по обобщенному типу `<KINDS><KIND value="container" /></KINDS>`, если ни один точный тайл или спрайт не подошел.

Внутри одного этапа приоритет определяется так: сначала более узкая специализация по `sectorTypes`, затем более конкретный селектор (`image` + `frame` + `kind`), затем меньший `priority`, и при полном равенстве побеждает профиль, расположенный **выше в XML-файле**.

### 3.3. Доступные типы и теги секторов (`sectorTypes`)
- **Основные типы секторов:** `unknown`, `wilderness`, `farm`, `forest`, `swamp`, `coast`, `desert`, `town`, `sam`, `mine`, `military`, `prison`, `hospital`, `airport`, `industrial`, `underground`, `lawless`, `palace`.
- **Дополнительные теги секторов:** `agricultural`, `rural`, `wealthy`, `traffic`.
- Подземные секторы всегда получают тип `underground` и **не наследуют** наземные теги `town`, `sam`, `mine`, `airport`. Чтобы профиль работал под землей, явно укажите `underground` в `sectorTypes` или оставьте `sectorTypes` пустым.

### 3.4. `<EMPTY_CHANCE>`, `<ROLLS>` и `<PLACEMENTS>`
- `<EMPTY_CHANCE>` (`0..100`) — базовый процент пустых контейнеров. Для отключения профиля не ставьте `100`, используйте `enabled="false"`.
- `<ROLLS min="1" max="3" />` — число бросков по пулу (ограничено сверху значением `12` записей на один контейнер; максимум `10` копий одного ID предмета в одной стопке).
- `<PLACEMENTS>` — допустимые способы размещения с относительными весами (`weight`):
  - `open` — внутри закрытого открывающегося контейнера;
  - `hidden` — скрытый тайник (обыск «красной рукой») для неоткрываемых объектов, машин, бочек и природы (для открывающихся контейнеров запрещен, кроме особых профилей, у которых указан только `hidden`, например `alcohol_cache`);
  - `surface` — на поверхности стола/прилавка;
  - `corpse` — зарезервировано на будущее (пока не спавнится).

---

## 4. Пулы предметов: `<ITEM_POOL>` и `<LOOT_TYPES>`

### 4.1. Записи внутри `<ITEM_POOL>`

```xml
<ITEM_POOL>
    <MONEY weight="100" min="10" max="100" enabled="true" />

    <ITEM id="215" weight="40" min="1" max="1"
          statusMin="50" statusMax="100"
          sectorTypes="sam,military"
          minTier="2" maxTier="8"
          enabled="true" />

    <RANDOM_ITEM class="3" weight="20" min="1" max="1"
                 statusMin="50" statusMax="100"
                 enabled="true" />

    <TYPE id="base_medical_supplies" weight="2" enabled="true" />
</ITEM_POOL>
```

| Тег | Назначение | Особенности |
| :--- | :--- | :--- |
| `<ITEM id="...">` | Конкретный предмет по ID из `Items.xml` | Нелегальные для режима игры предметы, ключи, переключатели и невыпадаемые предметы отфильтровываются автоматически. |
| `<MONEY>` | Наличные деньги | Работает **только** внутри `<ITEM_POOL>` профиля (не внутри `<LOOT_TYPE>`). Сумма масштабируется прогрессом до потолка `10 000` долл. |
| `<RANDOM_ITEM class="...">` | Генератор случайного предмета из `RandomItem.xml` | См. [Генераторы случайных предметов](Генераторы-случайных-предметов). Проверяется наличие валидных кандидатов по `maxCoolness`. |
| `<TYPE id="...">` или `<ITEM type="...">` | Ссылка на общий пул из `<LOOT_TYPES>` | Итоговый вес каждого предмета из типа: `вес_ссылки * вес_записи_в_LOOT_TYPE`. Ограничения `minTier`/`maxTier` берутся как пересечение профиля, типа и записи. |

Общие атрибуты для всех записей: `weight` (по умолчанию `1`; записи с `weight="0"` отбрасываются — для временного отключения используйте `enabled="false"`), `min`/`max` (количество или сумма, по умолчанию `1`), `statusMin`/`statusMax` (состояние в %, по умолчанию `100`), `sectorTypes`, `minTier`/`maxTier` (`0..10`), `enabled` (`true`/`false`).

### 4.2. Общие пулы `<LOOT_TYPES>`
Блок `<LOOT_TYPES>` позволяет вынести повторяющиеся категории (например, `base_medical_supplies`, `sidearms_only`, `smg_only`, `assault_rifles_only`, `sniper_rifles_only`, `ammo_only`) в одно место и переиспользовать их во множестве профилей:

```xml
<LOOT_TYPES>
    <LOOT_TYPE id="base_medical_supplies"
               sectorTypes="town,hospital,military,prison,airport,palace"
               minTier="0" maxTier="10">
        <ITEM id="201" weight="200" min="1" max="1" statusMin="20" statusMax="100" minTier="2" />
        <ITEM id="236" weight="200" min="1" max="1" statusMin="100" statusMax="100" />
    </LOOT_TYPE>
</LOOT_TYPES>
```

---

## 5. Настройка замков и ловушек (`<CONTAINER_SECURITY>` и `<SECTOR_SECURITY>`)

Защита применяется только к закрытым открывающимся контейнерам, в которые реально попал хотя бы один предмет (и на которых нет замка от автора карты).

```xml
<CONTAINER_SECURITY>
    <SECURITY_PROFILE id="high_value"
        lockChanceMin="20" lockChanceMax="25"
        trapChanceMin="20" trapChanceMax="30"
        lockChanceCap="40" trapChanceCap="35"
        lockProgressWeight="0.10" lockCoolnessWeight="10.0"
        trapProgressWeight="0.10" trapCoolnessWeight="10.0"
        trapLevelMin="3" trapLevelMax="6"
        trapLevelProgressWeight="0.02" trapLevelCoolnessWeight="2.0"
        lockId="5">
        <TRAP_TYPES>
            <TRAP_TYPE id="EXPLOSION" weight="40" />
            <TRAP_TYPE id="SILENT_ALARM" weight="30" />
            <TRAP_TYPE id="SUPER_ELECTRIC" weight="30" />
        </TRAP_TYPES>
    </SECURITY_PROFILE>
</CONTAINER_SECURITY>

<SECTOR_SECURITY>
    <TAG name="sam" lockBonus="15" trapBonus="20" trapLevelBonus="1" />
    <TAG name="military" lockBonus="8" trapBonus="10" trapLevelBonus="0" />
    <TAG name="wealthy" lockBonus="5" trapBonus="5" trapLevelBonus="0" />
    <TAG name="underground" lockBonus="5" trapBonus="5" trapLevelBonus="0" />
    <TAG name="mine" lockBonus="3" trapBonus="3" trapLevelBonus="0" />
</SECTOR_SECURITY>
```

### 5.1. Формулы расчета шансов и уровня ловушки
Где `coolnessNorm = min(20, sectorCoolness) / 20` (от `0` до `1`):
- **Шанс запертого контейнера без ловушки:**
  `lockChance = clamp(random(lockChanceMin, lockChanceMax) + progress * lockProgressWeight + coolnessNorm * lockCoolnessWeight + сумма(lockBonus), 0, lockChanceCap)`
- **Шанс запертого контейнера с ловушкой:**
  `trapChance = clamp(random(trapChanceMin, trapChanceMax) + progress * trapProgressWeight + coolnessNorm * trapCoolnessWeight + сумма(trapBonus), 0, trapChanceCap)`
- Если `lockChance + trapChance > 100`, оба шанса пропорционально сжимаются до суммы `100`. Исход решается **одним броском** `1..100`: сначала проверяется «заперт + ловушка», затем «заперт без ловушки», иначе контейнер остается открытым.
- **Уровень ловушки (`1..10`):**
  `trapLevel = clamp(random(trapLevelMin, trapLevelMax) + floor(progress * trapLevelProgressWeight) + floor(coolnessNorm * trapLevelCoolnessWeight) + сумма(trapLevelBonus), 1, 10)`
- **Допустимые типы `<TRAP_TYPE id="...">`:** `EXPLOSION`, `ELECTRIC`, `SIREN`, `SILENT_ALARM`, `BROTHEL_SIREN`, `SUPER_ELECTRIC`. Если блок `<TRAP_TYPES>` пуст, по умолчанию добавляется `EXPLOSION`.

### 5.2. Пресеты сложности замков (`lockId="0..11"`)
Атрибут `lockId` задает **не прямой ID из `Locks.xml`**, а номер одного из **12 монотонных механических пресетов** (от самого простого `0` к самому сложному `11`). Для всех пресетов принудительно выставляется механический тип замка (без ключ-карт и электронных отмычек), а ключи к ним не работают и не спавнятся:

| `lockId` | Базовый шаблон `Locks.xml` | Сложность отмычки (fallback) | Сложность лома (fallback) |
| :---: | :---: | :---: | :---: |
| `0` | `0` | `10` | `25` |
| `1` | `1` | `15` | `56` |
| `2` | `3` | `17` | `45` |
| `3` | `4` | `24` | `58` |
| `4` | `6` | `30` | `75` |
| `5` *(по умолч. для `high_value`)* | `14` | `36` | `75` |
| `6` | `7` | `40` | `70` |
| `7` | `5` | `50` | `80` |
| `8` | `13` | `60` | `100` |
| `9` | `12` | `65` | `65` |
| `10` | `10` | `75` | `80` |
| `11` | `8` | `80` | `80` |

> [!NOTE]
> Встроенный редактор карт ограничен ID замков до `239`, поскольку диапазон `240..251` зарезервирован системой под процедурные замки контейнеров. При перемещении ящика доставки Бобби Рэя на пользовательской карте обязательно обновите его координаты в `ShippingDestinations.xml`, чтобы система случайного лута не затронула эту клетку.

---

## 6. Скрипт `Data\Scripts\containerloot.lua`

Балансные правки рекомендуется вносить в `EnvironmentLoot.xml` и `Ja2_Options.INI`, а `containerloot.lua` трогать только при необходимости изменить формулы расчета или отладить конкретный профиль.

Ключевые функции скрипта:
- `GenerateSectorLoot(ctx)` — главная точка входа, вызываемая движком при первом входе в сектор; обходит найденные объекты, контролирует лимиты `maxSites` и возвращает массив записей плана.
- `computeTier(ctx)` и `computeMaxCoolness(tier, profile)` — расчет уровня сектора и допустимой крутизны предметов.
- `seedLootRandom(ctx)`, `lootRandomInt`, `lootRandomUnit` — детерминированный генератор случайных чисел от зерна кампании и координат сектора.
- `buildPool`, `makeLootForProfile`, `choosePlacement`, `buildSecurity` — сборка взвешенного пула, броски пустоты/количества, выбор размещения и расчет замков/ловушек.

Для быстрой проверки одного конкретного профиля в `containerloot.lua` предусмотрен временный отладочный фильтр (перед публикацией мода обязательно верните `false`):

```lua
local DEBUG_FILTER_ENABLED = false
local DEBUG_ONLY_SUBTYPES = {
    cash_register = true,
}
```

---

## 7. Карта стандартных профилей и перенос на другие моды

В стандартной поставке **Ja2+AI** настроено **19 базовых профилей**:

| Профиль | `priority` | `maxSites` | Секторы (`sectorTypes`) | `fallbackProfile` | `security` |
| :--- | :---: | :---: | :--- | :--- | :--- |
| `cash_register` | `0` | `0` | `town` | `generic` | `default` |
| `weapon_crate` | `10` | `0` | `sam,military,prison,airport,palace` | `crate` | `high_value` |
| `alcohol_cache` | `20` | `0` | `lawless,town,underground` | `barrel` | `high_value` |
| `barrel` | `30` | `0` | везде | — | `default` |
| `fridge` | `40` | `0` | `town,farm,hospital,military,airport,prison,palace,lawless` | `generic` | `default` |
| `medical_cabinet` | `50` | `0` | `town,hospital,military,prison,airport,palace` | `cabinet` | `high_value` |
| `medical_crate` | `55` | `0` | `town,hospital,military,prison,airport,palace` | `crate` | `high_value` |
| `locker` | `60` | `0` | `town,military,prison,airport,hospital,sam,palace` | `crate` | `high_value` |
| `toolbox` | `65` | `0` | `town,mine,military,sam,airport,prison,farm` | `crate` | `high_value` |
| `cabinet` | `70` | `0` | `town,farm,hospital,military,airport,prison,palace,lawless` | `generic` | `default` |
| `crate` | `75` | `0` | везде | — | `default` |
| `table` | `80` | `0` | `town,farm,hospital,military,airport,prison,palace,lawless` | `generic` | `default` |
| `vending_machine` | `85` | `0` | `town,airport,military,prison,hospital,sam,lawless` | `generic` | `default` |
| `shop_fixture` | `86` | `0` | `town,airport,military,prison,palace` | `cabinet` | `default` |
| `vehicle` | `90` | `0` | везде | — | `default` |
| `debris` | `100` | `16` | везде | — | `default` |
| `soda_can` | `105` | `0` | `town,airport,military,prison,hospital,sam,lawless` | `generic` | `default` |
| `nature` | `110` | `8` | `wilderness,farm,mine` | `debris` | `default` |
| `generic` | `120` | `0` | везде | — | `default` |

### Автоматическая адаптация `EnvironmentLoot.xml` под другие моды
В репозитории проекта доступен Python-генератор `docs\loot\generate_mod_environment_loot.py` (и отчет сопоставления `docs\loot\mod_loot_mapping_report.md`). Скрипт берет мастер-конфигурацию `Data-SDO\TableData\Loot\EnvironmentLoot.xml` и переносит профили, веса и структуру на `Items.xml` других модов (`Data`, `Data-1.13`, `Data-AFS`, `Data-AIM`, `Data-BRAINMOD`), подбирая соответствующие ID предметов по названиям:

```powershell
python docs\loot\generate_mod_environment_loot.py --game-root <ПУТЬ_К_ПАПКЕ_ИГРЫ> --sync
```

При синхронизации с флагом `--sync` существующие файлы в папке игры предварительно сохраняются рядом с суффиксом `.bak-<timestamp>`.

---

## 8. Практические рецепты и проверка правок

1. **Отключить профиль целиком:** задайте `<LOOT_PROFILE id="shop_fixture" enabled="false">` (вместо `EMPTY_CHANCE=100`).
2. **Временно убрать один предмет из пула:** добавьте `enabled="false"` в нужный тег `<ITEM ... />`.
3. **Сделать контейнеры чаще пустыми без правки XML:** увеличьте `LOOT_EMPTY_CHANCE_SCALE` в секции `[Tactical container loot]` файла `Ja2_Options.INI` (например, до `1.5`).
4. **Усилить охрану на базах ПВО:** увеличьте `lockBonus`, `trapBonus`, `trapLevelBonus` у тега `<TAG name="sam" ... />` в `<SECTOR_SECURITY>` (помня, что итог ограничен потолками `lockChanceCap` и `trapChanceCap` в `<SECURITY_PROFILE>`).
5. **Проверка синтаксиса XML перед запуском игры (PowerShell):**
   ```powershell
   $xml = New-Object System.Xml.XmlDocument
   $xml.Load((Resolve-Path 'Data\TableData\Loot\EnvironmentLoot.xml'))
   ```
6. **Перезапуск игры обязателен:** `EnvironmentLoot.xml` и `Ja2_Options.INI` кэшируются при запуске; проверять изменения нужно при входе в новый (ранее не посещенный) сектор.

---

[← 7. Модификация игры](Модификация-игры) | [Модификация XML-таблиц и ресурсов](Модификация-XML-таблиц-и-ресурсов) | [Скриптинг на Lua 5.1.5](Скриптинг-Lua-руководство-мододела) | [На главную](Home)
