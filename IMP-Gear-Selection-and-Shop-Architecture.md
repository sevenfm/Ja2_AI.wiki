[← 8. Разработка](Разработка) | [На главную](Home)

# Архитектура выбора снаряжения и магазина I.M.P.

Подсистема выбора снаряжения и магазина I.M.P. (**IMP Gear Selection & Shop Assortment**) — инженерный порт механизма из ветки `1dot13/source` (автор Flugente), адаптированный под кодовую базу `Ja2+AI` (`7609+AI`) и расширенный внешним XML-каталогом `IMPShopItems.xml` с автоматической генерацией комплектов по мод-сборкам.

---

## 1. Обзор и назначение подсистемы

### Отличие от классического механизма `IMPItemChoices.xml`

В базовой реализации JA2 1.13 стартовый комплект создаваемого I.M.P.-наёмника формируется автоматически на основании ответов анкеты, характеристик и выбранных черт (наборов из `TableData\IMPItemChoices.xml`). Игрок не контролирует конкретные образцы оружия, брони и разгрузки.

Новая подсистема вводит промежуточный этап после распределения характеристик (`IMP_GEAR_ENTRANCE`), разделяющий поток на два сценария:

1. **Автоматический режим** (`fNewIMPGearMethodUsed = FALSE`) — сохраняет классическую выдачу по `IMPItemChoices.xml`, но дополняет её гарантированной выдачей пистолета из категории `IMP_SIDEARM` (`uiIndex = 52`), исключая ситуации, когда наёмник остаётся без оружия.
2. **Ручной режим (магазин I.M.P.)** (`fNewIMPGearMethodUsed = TRUE`) — открывает экран `IMP_GEAR` с 22 выпадающими списками (`DROPDOWNNR_IMPGEAR_*`) по группам слотов (разгрузка LBE, оружие/боеприпасы, броня/лицевое снаряжение, дополнительные предметы), счётчиками количества `+/−` (`0–9`), контролем бюджета и опциональным расширением ассортимента из `IMPShopItems.xml` или напрямую из `Items.xml`.

### Состав модулей и ресурсов

#### Новые файлы исходного кода

| Файл | Назначение |
|------|------------|
| `Laptop\IMP Gear.h`, `Laptop\IMP Gear.cpp` (~926 строк) | Экран ручного выбора: сборка пула предметов (`CalculatePossibleItems`), раскладка по дропдаунам, кнопки `+/−`, отрисовка превью (`DisplayGear`), хранение выбора (`gIMPGearSelectedItems`), пересчёт стоимости (`IMPGearDisplay`, `GetIMPGearCost`), выдача (`GiveIMPSelectedGear`). |
| `Laptop\IMP Gear Entrance.h`, `Laptop\IMP Gear Entrance.cpp` | Промежуточная страница выбора режима («Автоматически» / «Вручную»), флаг `fNewIMPGearMethodUsed`, предикат `IsIMPGearUsed()`. |
| `Laptop\IMP Shop Assortment.h`, `Laptop\IMP Shop Assortment.cpp` | Структура `IMP_SHOP_ITEM` и синглтон `IMPShopAssortment`: парсинг `IMPShopItems.xml` через Expat, геттеры переопределённой цены/крутости/лимита копий, применение правил к пулу (`ApplyToPool()`). |

#### Изменённые файлы движка

| Файл | Внесённые изменения |
|------|---------------------|
| `Laptop\CharProfile.h`, `Laptop\CharProfile.cpp` | Добавлены страницы `IMP_GEAR_ENTRANCE` и `IMP_GEAR` в enum страниц I.M.P. и во все 4 диспетчера (`HandleCharProfile`, `RenderCharProfile`, `ExitOldIMPMode`, `EnterNewIMPMode`). |
| `Laptop\IMP Attribute Selection.cpp` | В `BtnIMPAttributeFinishCallback` переход после `SetGeneratedCharacterAttributes()` перенаправлен на `IMP_GEAR_ENTRANCE`. |
| `Laptop\IMP Confirm.h`, `Laptop\IMP Confirm.cpp` | Ветвление `GiveItemsToPC()`, `MakeProfileInvItemAnySlot()`, `GetEquippedGearCost()`, сигнатура `iGetProfileCost( BOOLEAN aWithGearCost )`, пересчёт доплаты при загрузке `.dat2`, выдача `IMP_SIDEARM`, допуск оружия в `ItemIsLegal`. |
| `Laptop\IMP MainPage.cpp` | Проверка стартового баланса до создания профиля выполняется без учёта цены снаряжения: `iGetProfileCost( FALSE )`. |
| `Laptop\IMP Text System.cpp` | Отображение итоговой стоимости (профиль + доплата за снаряжение) на странице подтверждения. |
| `Laptop\DropDown.h`, `Laptop\DropDown.cpp` | Расширение API `DropDownBase` и регистрация 22 идентификаторов `DROPDOWNNR_IMPGEAR_*` в `enum definedDropDowns`. |
| `Tactical\Item Types.h` | Добавлен элемент `IMP_SIDEARM` в конец перечисления категорий I.M.P. |
| `Tactical\XML.h` | Константа имени файла `IMPSHOPITEMSXMLFILENAME` (`TableData\Inventory\IMPShopItems.xml`). |
| `Init.cpp` | Необязательная загрузка `IMPShopItems.xml` внутри `LoadExternalGameplayData()` сразу после `IMPItemChoices.xml`. |
| `Utils\Text.h` + `Utils\_*Text.cpp` (8 языков) | Массивы строк `szIMPGearWebSiteText`, `szIMPGearDropDownText`, `szIMPGearDropDownNoneText` (русский локализован; 6 прочих неанглийских файлов помечены `TODO.Translate`). |
| `Laptop\Laptop_VS2013.vcxproj` | Регистрация новых `.h`/`.cpp` файлов в проекте. |

#### Ресурсы и данные

| Путь | Назначение |
|------|------------|
| `GameDirectory\<мод>\TableData\Inventory\IMPShopItems.xml` | Версионируемый исходный XML дополнительного ассортимента для `Data`, `Data-1.13`, `Data-AFS`, `Data-SDO`. |
| `Data-User\Interface\plusminusbuttons.sti` | Графика кнопок `+/−` (отсутствует в базовой поставке 7609; извлечена из upstream `r7529` и размещена в `Data-User` поверх SLF-архивов). Отсутствие файла приводит к сбою `LoadButtonImage`. |
| `LAPTOP\button_2.sti` | Кнопки переходов страниц (штатно находится в `LAPTOP.SLF`). |
| `docs\imp_kits\generate_imp_shop.py` | Python-генератор и валидатор `IMPShopItems.xml` для поддерживаемых модов. |

### Адаптация под кодовую базу `7609+AI` и upstream-коммиты

Перенос выполнен напрямую из `1dot13/source` (старая экспериментальная ветка `feature/gear-imp`, коммит `ca8e95d`, не использовалась). Учтённые расхождения между кодовой базой 2014 года и upstream:

| Расхождение с upstream | Инженерное решение |
|------------------------|--------------------|
| Отсутствует навык `SURVIVAL` (появился в 2015 г.) | Ветка `IMP_SKILL_TRAITS_NEW_SURVIVAL` и категория `IMP_SURVIVAL` исключены из `IMP Gear.cpp`. |
| В `7609+AI` используется `iGetProfileCost()` вместо `GetProfileCost(BOOLEAN, BOOLEAN)` | Сохранено исходное имя `iGetProfileCost( BOOLEAN aWithGearCost )` с параметром по умолчанию и внутренней логикой `CountFilledIMPSlots(-1)`. |
| В `DropDownBase` нет базового класса `WidgetBase` | Недостающие методы добавлены непосредственно в существующий `DropDownBase` без замены модуля. |
| В проекте отключены предкомпилированные заголовки (`NotUsing`) | Все новые `.cpp` используют `#else`-ветку с явным перечнем `#include`, не полагаясь на `Laptop All.h`. |
| Отсутствие `IMP_SIDEARM` в старых XML | Константа добавлена в конец enum; при отсутствии категории в старом `IMPItemChoices.xml` она безопасно остаётся пустой. |
| Отсутствие защиты на пустом списке в `GetSelectedEntryKey()` | Портирована проверка из upstream: пустой список возвращает `-1`. |

Базовые upstream-коммиты `1dot13/source`, вошедшие в реализацию:
- `7558c84bc` — базовая реализация экранов, навигации и текстов;
- `a87e97776` — неиспользуемые слоты не подсвечиваются красным;
- `57f6e41d4` — опциональный фон превью предметов;
- `1d8136aa0` и `46b34e55d` — категория `IMP_SIDEARM` и пропуск оружия через `ItemIsLegal`;
- `200899593` — дедупликация одинаковых предметов, выбранных в нескольких слотах;
- `b988df876` — обязательный учёт перерасхода снаряжения, в том числе при загрузке готового профиля;
- `f53ec6025` — исключение стоимости снаряжения из первичной проверки баланса на главной странице I.M.P.;
- `8c2c0dd71` — отображение доплаты при превышении лимита.

---

## 2. Система бюджетирования и модель очков снаряжения

В проекте необходимо чётко различать **текущую реализованную денежную модель бюджетирования** (`IMP_SHOP_GEAR_BUDGET`) и **спроектированную альтернативную модель очков снаряжения** (`IMP Gear Points`, зафиксированную в архитектурном анализе `docs/analysis_imp_gear_points.md` без внесения изменений в код).

### 2.1. Текущая реализация: денежный бюджет (`IMP_SHOP_GEAR_BUDGET`)

Конфигурация задаётся в `Ja2.ini`, секция `[Recruitment Settings]` (подробнее — в [Справочнике параметров INI](Справочник-параметров-INI)):

| Параметр INI | По умолчанию | Назначение |
|--------------|:------------:|------------|
| `IMP_PROFILE_COST` | `3000` | Базовая стоимость создания профиля I.M.P. |
| `IMP_SHOP_GEAR_BUDGET` | `5000` | Бесплатный бюджет снаряжения в магазине I.M.P.; при значении `0` используется `IMP_PROFILE_COST`. |
| `IMP_SHOP_COOLNESS` | `0` | Режим формирования каталога: `0` — `IMPShopItems.xml`, `1..10` — добор предметов из `Items.xml` с крутостью не выше заданной. |
| `DYNAMIC_IMP_PROFILE_COST` | `FALSE` | Умножает стоимость профиля на количество занятых слотов I.M.P. (`CountFilledIMPSlots(-1)`). |

#### Формулы расчёта

1. **Эффективный бюджет снаряжения** (`GetIMPShopGearBudget()`):

$$
B_{\text{gear}} =
\begin{cases}
\text{IMP\_SHOP\_GEAR\_BUDGET}, & \text{если } \text{IMP\_SHOP\_GEAR\_BUDGET} > 0, \\
\text{IMP\_PROFILE\_COST}, & \text{если } \text{IMP\_SHOP\_GEAR\_BUDGET} = 0.
\end{cases}
$$

2. **Суммарная стоимость выбранного снаряжения** (`gIMPGearCost`, пересчитывается каждый кадр в `IMPGearDisplay()` с дедупликацией предметов между слотами и соблюдением лимита `ubMaxAmount`):

$$
C_{\text{gear}} = \sum_{i \in S} P_{\text{eff}}(i) \cdot \min\bigl(q_i,\; L_{\max}(i)\bigr),
$$

где $S$ — множество уникальных выбранных предметов (`usItem`), $P_{\text{eff}}(i)$ — цена с учётом переопределения `usPrice` в `IMPShopItems.xml` (при `IMP_SHOP_COOLNESS = 0`), $q_i$ — суммарное выбранное количество, $L_{\max}(i)$ — ограничение `ubMaxAmount` (если `> 0`). Лишние копии сверх `ubMaxAmount` не оплачиваются и не выдаются.

3. **Доплата сверх бюджета** (`GetIMPGearCost()`):

$$
C_{\text{extra}} =
\begin{cases}
\max\bigl(0,\; C_{\text{gear}} - B_{\text{gear}}\bigr), & \text{при } \text{IsIMPGearUsed}() = \text{TRUE}, \\
0, & \text{иначе}.
\end{cases}
$$

4. **Итоговая стоимость при создании I.M.P.** (`iGetProfileCost( TRUE )`):

$$
C_{\text{total}} = C_{\text{profile}} + C_{\text{extra}},
$$

где $C_{\text{profile}}$ — базовая цена профиля (`IMP_PROFILE_COST`), при `DYNAMIC_IMP_PROFILE_COST = TRUE` масштабируемая по числу занятых I.M.P.-слотов. Перерасход $C_{\text{extra}}$ прибавляется поверх и не умножается на число слотов.

5. **Пересчёт при загрузке готового профиля из `<nick>.dat2`** (`LoadImpCharacter` в `Laptop\IMP Confirm.cpp`, коммит `b988df876`):

Поскольку стоимость снаряжения не сохраняется в файле профиля, она вычисляется по фактическому содержимому `inv[]` через `GetEquippedGearCost()` (с учётом текущих цен `Items.xml` и переопределений `IMPShopItems.xml`):

```cpp
INT32 iIMPCost = iGetProfileCost( FALSE );
iIMPCost += max( 0, GetEquippedGearCost( &gMercProfiles[iProfileId] )
                  - GetIMPShopGearBudget() );
```

#### Ключевые функции финансового контура

| Функция | Файл | Роль |
|---------|------|------|
| `GetIMPShopGearBudget()` | `Laptop\IMP Gear.cpp` | Возвращает `IMP_SHOP_GEAR_BUDGET` или fallback `IMP_PROFILE_COST`. |
| `IMPGearDisplay()` | `Laptop\IMP Gear.cpp` | Покадрово аккумулирует `gIMPGearCost` с учётом `ubMaxAmount` и дедупликации. |
| `GetIMPGearCost()` | `Laptop\IMP Gear.cpp` | Возвращает перерасход $\max(0, \text{gIMPGearCost} - B_{\text{gear}})$ в ручном режиме. |
| `iGetProfileCost( BOOLEAN aWithGearCost )` | `Laptop\IMP Confirm.cpp` | При `TRUE` включает `GetIMPGearCost()` (создание I.M.P.); при `FALSE` возвращает только цену профиля (проверка баланса в `IMP MainPage.cpp` и база для загрузки `.dat2`). |
| `GetEquippedGearCost( pProfile )` | `Laptop\IMP Confirm.cpp` | Вычисляет стоимость инвентаря профиля ($\sum \text{цена} \times \text{количество}$) при найме/загрузке сохранённого I.M.P. |

#### Поведение бюджета и подтверждения в UI

- В нижней части экрана `IMP_GEAR` постоянно отображается строка `szIMPGearWebSiteText[8]`: `Снаряжение: %d / %d $   Доплата: %d $`. При $C_{\text{extra}} > 0$ сумма доплаты выделяется красным.
- Под описанием наведённого предмета выводится строка `szIMPGearWebSiteText[7]`: `Цена: %d$  Крутость: %d` с фактическими значениями после применения `IMPShopItems.xml`.
- При нажатии `Finish` с доплатой ($C_{\text{extra}} > 0$):
  - если на счёте игрока недостаточно средств на `iGetProfileCost( TRUE )`, выводится `pImpPopUpStrings[3]` (недостаточно денег), выбранное снаряжение сохраняется;
  - при достаточном балансе открывается модальное подтверждение `szIMPGearWebSiteText[9]` с точной суммой перерасхода и итогом к оплате. В строках popup-окна **запрещено** использовать `\n` — рендерер переносит текст по ширине автоматически, а символ `\n` выводится как мусорный глиф. При отказе выбор остаётся неизменным и списание не выполняется.

---

### 2.2. Проектируемая модель: очки снаряжения (`IMP Gear Points`)

Архитектурный анализ перехода на систему очков (`docs/analysis_imp_gear_points.md`) описывает замену денежной доплаты жёстким бюджетом очков экипировки.

#### Мотивация и проблема межмодовой экономики

Цены в различных модах отличаются в 1.5–2 раза (`Data-AFS` существенно дороже `Data-1.13` и `Data-SDO`). При едином глобальном курсе (например, 30 USD за 1 очко при лимите 100 очков) типовой комплект SDO (броня + винтовка + аптечка + LBE) укладывается в ~95–105 очков, тогда как аналогичный набор в AFS требует ~130–140 очков.

#### Целевая схема данных и формулы

| Сущность | Расположение | Назначение |
|----------|--------------|------------|
| `iIMPShopPoints` | `GameSettings` / `Ja2.ini` (`IMP_SHOP_POINTS`) | Бюджет очков наёмника (базовый ориентир — `100`). |
| `iIMPShopMoneyPerPoint` | `GameSettings` / `Ja2.ini` (`IMP_SHOP_MONEY_PER_POINT`) | Глобальный fallback-курс пересчёта цены в очки (например, `32` USD / очко). |
| `<usPoints>` (`UINT16`) | `IMPShopItems.xml` | Явная стоимость предмета в очках для конкретного мода (`0` — использовать fallback-курс). |
| `gIMPGearPoints` | `Laptop\IMP Gear.cpp` | Накопитель потраченных очков (замена `gIMPGearCost` в `IMPGearDisplay()`). |
| `IMPShopAssortment::GetPoints( usItem )` | `Laptop\IMP Shop Assortment.*` | Возвращает явное значение `<usPoints>` или вычисление по курсу. |

Формула расчёта стоимости предмета в очках при отсутствии явного `<usPoints>`:

$$
\text{Points}(i) = \max\!\left(1,\; \left\lceil \frac{P_{\text{eff}}(i)}{\text{iIMPShopMoneyPerPoint}} \right\rceil\right).
$$

Для устранения межмодовой инфляции генератор `docs/imp_kits/generate_imp_shop.py` должен калибровать курс **индивидуально на каждый мод** так, чтобы эталонный набор (бронежилет + шлем + основное оружие + LBE + аптечка) стоил ~80 из 100 очков, записывая результат в `<usPoints>`.

#### Правила целевой модели и ограничения

- **Отказ от денежной доплаты:** игрок платит исключительно `IMP_PROFILE_COST` (с учётом `DYNAMIC_IMP_PROFILE_COST`).
- **Жёсткий лимит:** при `gIMPGearPoints > iIMPShopPoints` кнопка `Finish` блокируется (с динамической перерисовкой состояния кнопки при изменении выбора).
- **Отклонённые альтернативы:** использование одного глобального курса (ломает баланс между AFS и SDO), приравнивание очков к крутости (теряется ценовая дифференциация внутри одного уровня крутости), подсчёт по слотам (уравнивает NVG и аптечку с винтовкой) и нормализация по медиане пула (нестабильна при правках XML).
- **Сохранение совместимости:** очки не пишутся в `.dat2` и сохранения (`SAVE_GAME_VERSION` остаётся `151`); `GetEquippedGearCost()` сохраняется для обратной совместимости/отладки.

#### План поэтапного внедрения и открытые вопросы

| Этап | Объём изменений | Результат |
|:----:|-----------------|-----------|
| 1 | `GameSettings` + `GetPoints()` (fallback), отображение счётчика без блокировки | В UI видно `Очки: N / 100`, расчёт денег прежний. |
| 2 | Убрать gear-составляющую из `iGetProfileCost()`, заблокировать `Finish` при превышении | Очки реально ограничивают выбор. |
| 3 | Парсер `<usPoints>` + расчёт в `generate_imp_shop.py` для 4 модов | Выровненный баланс между модами. |
| 4 | Локализация 8 файлов (`szIMPGearWebSiteText[6..9]`), подсказки, сортировка по очкам | Завершённый UX. |
| 5 | Опциональный флаг `IMP_SHOP_USE_POINTS` (`0` — старая денежная схема) | Безопасный откат и совместимость. |

К открытым архитектурным вопросам до начала реализации отнесены: привязка лимита очков к сложности/бэкграунду/уровню (вместо фиксированных 100), допустимость гибридной денежной доплаты сверх лимита, компенсация снижения денежных трат через корректировку `IMP_PROFILE_COST`, а также отображение денежного эквивалента очков в подсказках.

---

## 3. Архитектура каталога и ассортимента (`IMPShopItems.xml` и `IMP Shop Assortment`)

### 3.1. Загрузка и VFS-приоритеты по модам

Инициализация внешнего ассортимента происходит однократно при запуске игры в `LoadExternalGameplayData()` (`Init.cpp`) непосредственно после загрузки `IMPItemChoices.xml`:

```cpp
strcpy(fileName, directoryName);
strcat(fileName, IMPSHOPITEMSXMLFILENAME);
if (FileExists(fileName))
{
    IMPShopAssortment::Instance().Load(fileName);
}
```

Файл является строго опциональным: его отсутствие или ошибка синтаксического разбора не прерывают запуск игры.

Механизм виртуальной файловой системы (подробнее — в [Модификация игры — обзор архитектуры и VFS](Модификация-игры)) загружает ровно **один** файл `TableData\Inventory\IMPShopItems.xml` из профиля с наивысшим приоритетом. В репозитории исходные файлы хранятся в `GameDirectory\<мод>\TableData\Inventory\IMPShopItems.xml`:

| Папка мода | Конфигурация | Записей | Диапазон цен (USD) | Особенности каталога |
|------------|--------------|--------:|--------------------|----------------------|
| `Data` | `vanilla` | 35 | 50–1602 | Ванильная база без разгрузки LBE (классический инвентарь). |
| `Data-1.13` | `113` | 67 | 20–1760 | Пистолеты, ПП, винтовки, броня, медицина, 18 подсумков LBE. |
| `Data-AFS` | `AR+AFS` | 60 | 20–4150 | Локальные модели AFS (Glock 17 Gen1, Ingram M11 и др.), 17 подсумков LBE. |
| `Data-SDO` | `AR+SDO`, `SDO` | 67 | 40–1500 | 9 видов брони, LBE, 10 поясных подсумков `Belt-*` (`2291–2298`, `2300`, `2302`), камуфляж. |

- В `Data-User` файл `IMPShopItems.xml` **намеренно не размещается**, иначе он перекрывал бы ассортимент всех модов одновременно.
- Моды-архивы без собственного `Items.xml` (`Data-AR*.7z`, `Data-WF*.7z`, `Data-SDO-ru.7z`) наследуют каталог базовой папки. Исключение составляет `Data-DL113.7z`, содержащий собственный `Items.xml` внутри архива: для него отдельный `IMPShopItems.xml` должен добавляться в архив или временно в `Data-User`.

### 3.2. Структура XML и конвейер формирования пула

#### Схема `IMPShopItems.xml`

Корневой элемент `<IMPSHOPITEMS>` содержит глобальный флаг `<fRespectCoolness>` и массив записей `<IMPSHOPITEM>`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<IMPSHOPITEMS>
    <fRespectCoolness>0</fRespectCoolness>

    <IMPSHOPITEM>
        <uiIndex>1</uiIndex>
        <usItem>201</usItem>
        <usPrice>0</usPrice>
        <ubCoolness>1</ubCoolness>
        <ubKit>255</ubKit>
        <ubMaxAmount>2</ubMaxAmount>
        <fForceAvailable>0</fForceAvailable>
        <fRemove>0</fRemove>
        <szComment>1st Aid Kit</szComment>
    </IMPSHOPITEM>
</IMPSHOPITEMS>
```

| Поле | Обяз. | Значение по умолчанию | Семантика |
|------|:-----:|:---------------------:|-----------|
| `fRespectCoolness` (корень) | нет | `0` | `0` — крутость не фильтрует показ; `1` — предмет с `ubCoolness > 0` доступен при прогрессе кампании не ниже `(ubCoolness - 1) * 10` % (крутость 1 доступна со старта). |
| `uiIndex` | нет | — | Номер записи для диагностических сообщений (на логику не влияет). |
| `usItem` | **да** | — | Индекс предмета из `Items.xml`; записи без `usItem` игнорируются. |
| `usPrice` | нет | `0` | Переопределение цены в магазине I.M.P. (`0` — брать из `Items.xml`; сделать предмет бесплатным через XML нельзя). Работает при `IMP_SHOP_COOLNESS = 0`. |
| `ubCoolness` | нет | `0` | Переопределение крутости (`0` — брать из `Items.xml`). Значение `> 0` позволяет пройти проверку даже предметам с `ubCoolness = 0` в `Items.xml`. Работает при `IMP_SHOP_COOLNESS = 0`. |
| `ubKit` | нет | `255` | `uiIndex` категории `IMPItemChoices.xml`; `255` (`KIT_ALWAYS`) — доступен всем, иначе только при активном наборе/трейте. |
| `ubMaxAmount` | нет | `0` | Максимальное число копий предмета в комплекте (`0` — без ограничения). Работает при `IMP_SHOP_COOLNESS = 0`. |
| `fForceAvailable` | нет | `0` | `1` — игнорировать запреты `ItemIsLegal()` (например, Sci-Fi при реалистичном режиме или предметы альтернативной системы инвентаря). |
| `fRemove` | нет | `0` | `1` — удалить предмет из пула, даже если он поступил из `IMPItemChoices.xml`. |
| `szComment` | нет | — | Произвольный комментарий, игрой не читается. |

> [!NOTE]
> Переопределения `usPrice` и `ubCoolness` хранятся изолированно внутри `IMPShopAssortment` и **не модифицируют** глобальный массив `Item[]`. Магазин Бобби Рэя, торговцы и таблицы дропа продолжают использовать значения из `Items.xml`. При дублировании `usItem` в файле применяется последняя запись.

#### Режимы `IMP_SHOP_COOLNESS` и поток `CalculatePossibleItems()`

```mermaid
flowchart TD
    Start["CalculatePossibleItems()"] --> Base["Сбор категорий IMPItemChoices.xml<br/>(0..11 базовые + активные трейты)"]
    Base --> Track["AddItemCategoryToPossibleGear()<br/>формирует pool и activeKits"]
    Track --> Mode{"IMP_SHOP_COOLNESS > 0 ?"}

    Mode -- "Нет (0, по умолчанию)" --> Apply["IMPShopAssortment::ApplyToPool(pool, activeKits)"]
    Apply --> R1["1. fRemove == 1 -> удалить из pool"]
    R1 --> R2["2. ubKit != 255 и нет в activeKits -> пропуск"]
    R2 --> R3["3. usItem валиден, class != 0,<br/>ItemIsLegal(usItem, ubCoolness > 0)<br/>(оружие всегда, прочее при fForceAvailable == 1)"]
    R3 --> R4["4. fRespectCoolness == 1 -> проверка прогресса"]
    R4 --> R5["5. Вставка в std::set pool"]

    Mode -- "Да (1..10)" --> Scan["Обход Items.xml:<br/>ubCoolness <= N, ItemIsLegal,<br/>исключая NotBuyable и деньги<br/>(IMPShopItems.xml не применяется)"]

    R5 --> Strip["Удаление случайных предметов<br/>(Item[].randomitem > 0 или IC_RANDOMITEM)"]
    Scan --> Strip
    Strip --> Dist["DistributePossibleItemsToVectors()<br/>и DistributePossibleItemsOnDropDowns()"]
```

Ключевые особенности фильтрации:
- Активные наборы `activeKits` собираются автоматически внутри `AddItemCategoryToPossibleGear()`: базовые категории `0–11` (`IMP_DEFAULT`, `IMP_RANDOMDEFAULT`, наборы характеристик) активны всегда, а трейтовые — только если соответствующий навык (обычный или экспертный) выбран в анкете.
- В режиме `IMP_SHOP_COOLNESS = 1..10` переопределения `IMPShopItems.xml` (`usPrice`, `ubCoolness`, `ubMaxAmount`, `fRemove`) не действуют; крутость фиксирована параметром INI и не зависит от прогресса кампании.
- Случайные предметы (`IC_RANDOMITEM` и `<randomitem>`, см. [Генераторы случайных предметов](Генераторы-случайных-предметов)) вычищаются из итогового пула в обоих режимах.

### 3.3. Автоматическая генерация комплектов (`docs/imp_kits/generate_imp_shop.py`)

Файлы `IMPShopItems.xml` поддерживаются декларативно с помощью скрипта `docs/imp_kits/generate_imp_shop.py` (Python 3, без внешних зависимостей):

```bash
python docs/imp_kits/generate_imp_shop.py --game-root D:\Projects\JA2_Game
```

- `--game-root` — каталог установленной игры, из которого читаются `TableData\Items\Items.xml` и `TableData\Inventory\IMPItemChoices.xml`.
- `--out-root` — целевой каталог вывода (по умолчанию `<repo>\GameDirectory`).

#### Правила валидации и баланса

Для каждой записи из словаря `MODS` скрипт проверяет:
1. Существование `usItem` в `Items.xml` соответствующего мода.
2. Диапазон `ubCoolness`: строго `1–4` для обычного снаряжения (исключает endgame и неторгуемые предметы с крутостью `0`) и `1–7` для элементов разгрузки LBE (пояса и подсумки).
3. Наличие указанной категории `ubKit` в `IMPItemChoices.xml` мода (если `ubKit != 255`).

При любой ошибке валидации целевой файл мода **не перезаписывается**, а диагностика выводится в консоль. При успехе генерируется XML в кодировке UTF-8 (CRLF) с `fRespectCoolness = 0` и `usPrice = 0`. Поскольку в XML фиксируется `ubCoolness` на момент генерации, после правки крутости в `Items.xml` скрипт необходимо запускать повторно (цены же считываются из `Items.xml` в рантайме).

#### Описание записей в таблице `MODS`

Списки задаются хелпером `e(usItem, ubMaxAmount=1, ubKit=KIT_ALWAYS)`:

- Броня, разгрузка и оружие ограничиваются `ubMaxAmount = 1`, медицина и гранаты — `2`.
- Боеприпасы в каталог вручную не добавляются: подходящие магазины подбираются движком автоматически при выборе оружия.
- Специализированные предметы привязаны к константам трейтов:
  - `KIT_NIGHT_OPS` (`24`) — ПНВ (NVG);
  - `KIT_LOCKPICKING` (`31`) — наборы отмычек;
  - `KIT_CAMOUFLAGE` (`33`) — камуфляжные наборы;
  - `KIT_RADIO_OPERATOR` (`51`) — рация (Vox Operator);
  - `KIT_ALWAYS` (`255`) — доступно всем.

---

## 4. Жизненный цикл экрана, UI и выдача предметов наемнику I.M.P.

### 4.1. Машина состояний Laptop и поток вызовов

В `Laptop\CharProfile.h` определены две новые страницы:

```cpp
enum {
    ...
    IMP_BACKGROUND,
    IMP_PREJUDICE,
    IMP_GEAR_ENTRANCE,   // выбор метода снаряжения
    IMP_GEAR,            // экран ручного выбора

    IMP_NUM_PAGES,
};
```

Обе страницы встроены во все четыре переключателя `Laptop\CharProfile.cpp` (`HandleCharProfile`, `RenderCharProfile`, `ExitOldIMPMode`, `EnterNewIMPMode`).

```mermaid
flowchart TD
    Attr["IMP Attribute Selection<br/>BtnIMPAttributeFinishCallback()"] --> SetAttr["SetGeneratedCharacterAttributes()<br/>iCurrentImpPage = IMP_GEAR_ENTRANCE"]
    SetAttr --> Entr{"IMP_GEAR_ENTRANCE<br/>Выбор метода"}

    Entr -- "Автоматически" --> Auto["fNewIMPGearMethodUsed = FALSE<br/>iCurrentImpPage = IMP_FINISH<br/>iCurrentProfileMode = IMP__FINISH"]
    Entr -- "Вручную" --> Manual["fNewIMPGearMethodUsed = TRUE<br/>iCurrentImpPage = IMP_GEAR"]

    Manual --> GearInit["EnterIMPGear():<br/>CalculatePossibleItems()<br/>DistributePossibleItemsOnDropDowns()"]
    GearInit --> GearLoop["Отрисовка и выбор:<br/>IMPGearDisplay() + DisplayGear()<br/>пересчёт gIMPGearCost"]
    GearLoop --> GearFin["BtnIMPGearFinishCallback():<br/>проверка баланса / popup доплаты<br/>StoreSelectedIMPGear() -> IMP_FINISH"]

    Auto --> Confirm["IMP Confirm (IMP_FINISH)"]
    GearFin --> Confirm

    Confirm --> Give{"GiveItemsToPC():<br/>IsIMPGearUsed() ?"}
    Give -- "TRUE" --> GiveManual["GiveIMPSelectedGear(pProfile)<br/>MakeProfileInvItemAnySlot() по карте"]
    Give -- "FALSE" --> GiveAuto["Классическая выдача<br/>+ GiveIMPRandomItems(IMP_SIDEARM)"]

    GiveManual --> Dist["DistributeInitialGear()<br/>раскладка по слотам/LBE"]
    GiveAuto --> Dist
    Dist --> Pay["AddTransactionToPlayersBook()<br/>списание iGetProfileCost(TRUE)<br/>сброс fNewIMPGearMethodUsed"]
```

Как и в upstream, отдельная промежуточная страница «Finish» после выбора снаряжения пропускается: нажатие `Finish` на `IMP_GEAR` переводит пользователя напрямую на экран финального подтверждения (`IMP_FINISH`) с отображением полной стоимости.

### 4.2. Расширение компонента `DropDown` и компоновка слотов

Для унифицированного управления выпадающими списками в `Laptop\DropDown.h/.cpp` расширен класс `DropDownBase`:

| Метод | Назначение |
|-------|------------|
| `SetNthEntry( UINT8 )` | Выбор n-й записи с проверкой границ диапазона. |
| `HasEntries()` | Проверка наличия доступных элементов в списке. |
| `ClearEntries()` | Очистка содержимого и сброс текущего выбора. |
| `GetX()` / `GetY()` | Получение экранных координат для отрисовки иконки-превью предмета слева от списка (`DisplayGear`). |
| `GetSelectedEntryKey()` | Защита от пустого списка (возвращает `-1` вместо обращения к несуществующему элементу). |

В `enum definedDropDowns` зарегистрированы 22 идентификатора `DROPDOWNNR_IMPGEAR_*` (реализованы через синглтоны `DropDownTemplate<N>`). В `IMP Gear.cpp` они объединены в массив указателей `DropDownBase* pIMPGEARDropDown[]`, что позволяет выполнять инициализацию, обход и сбор выбранных предметов в едином цикле.

#### Распределение 22 слотов по группам

| Группа | Количество | Состав слотов |
|--------|:----------:|---------------|
| LBE (разгрузка) | 5 | Жилет, боевой подсумок, рюкзак, 2 кобуры. |
| Оружие и БК | 5 | Основное оружие, боеприпасы, второе оружие, доп. боеприпасы, оружие ближнего боя. |
| Броня | 5 | Шлем, бронежилет, штаны, 2 слота лицевого снаряжения. |
| Доп. предметы | 7 | 7 произвольных слотов инвентаря. |

Распределение предметов пула по конкретным спискам выполняется штатно по классу предмета внутри `DistributePossibleItemsToVectors()` и `DistributePossibleItemsOnDropDowns()`. В коммите `426a912` распределение расширено: предметы `IC_LBEGEAR` (рация, запасные ранцы/ремни) дополнительно доступны в больших карманах рюкзака (`BIGPOCK4POS..BIGPOCK7POS`), а предметы `IC_FACE` — в карманах рюкзака (`BIGPOCK4POS..BIGPOCK7POS` и `SMALLPOCK24POS..NUM_INV_SLOTS`), что позволяет докупать запасные ПНВ/очки/противогаз сверх двух носимых лицевых слотов.

### 4.3. Хранение выбора, валидация инвентаря и выдача в профиль

- **Хранение в памяти:** выбранные позиции накапливаются в `gIMPGearSelectedItems` (`std::map<UINT16, UINT8>` — пара `usItem → количество`) функцией `StoreSelectedIMPGear()`.
- **Дедупликация и лимиты:** при выборе одного и того же `usItem` в разных слотах дубликаты сводятся (коммит `200899593`), а итоговое количество ограничивается `ubMaxAmount` и диапазоном UI-счётчика (`0–9` на слот).
- **Перенос в профиль:** при подтверждении создания персонажа `GiveItemsToPC()` вызывает `GiveIMPSelectedGear( pProfile )`, который для каждой позиции из `gIMPGearSelectedItems` размещает предметы в профиле через `MakeProfileInvItemAnySlot()`. Затем `DistributeInitialGear()` раскладывает полученные предметы по карманам и слотам разгрузки LBE (совместимо с [Новой системой инвентаря (NIV)](Инвентарь-разгрузки-и-шаблоны-NIV)).
- **Совместимость сохранений и `.dat2`:** структура `MERCPROFILESTRUCT`, формат файлов `.dat2` и версия сохранений `SAVE_GAME_VERSION` (`151`) **не изменяются**. Набор снаряжения сохраняется в профиле исключительно в виде уже выданного инвентаря `gMercProfiles[].inv[]`, а флаг `fNewIMPGearMethodUsed` сбрасывается при выходе с экрана подтверждения.

#### Известные технические ограничения

- Количество предметов в одном слоте ограничено одной цифрой (`0–9`).
- Каждый выпадающий список одновременно отображает максимум 8 строк (`DROPDOWN_REGIONS`); прокрутка остальных записей идёт через стандартный скроллбар.
- При загрузке ранее созданного `.dat2`-профиля доплата рассчитывается через `GetEquippedGearCost()` по **текущим** ценам `Items.xml` / `IMPShopItems.xml` — изменение цен в XML после создания профиля влияет на сумму повторного найма.
- Отсутствие `Data-User\Interface\plusminusbuttons.sti` приводит к критической ошибке при входе на экран `IMP_GEAR`.

---

## 5. См. также

- [Создание персонажа I.M.P., найм и прокачка](Создание-персонажа-IMP-и-найм) — пользовательское описание создания I.M.P. и ручного выбора снаряжения.
- [Модификация XML-таблиц предметов, оружия, карт и персонажей](Модификация-XML-таблиц-и-ресурсов) — руководство по форматам XML для мододелов.
- [Новая система инвентаря (NIV), разгрузки и шаблоны снаряжения](Инвентарь-разгрузки-и-шаблоны-NIV) — архитектура слотов LBE и распределения предметов.
- [Справочник параметров конфигурационных файлов INI](Справочник-параметров-INI) — описание секции `[Recruitment Settings]` в `Ja2.ini`.
- [Модификация игры — обзор архитектуры и VFS](Модификация-игры) — правила приоритета профилей VFS и папок модов.
- [Генераторы случайных предметов и таблицы экипировки](Генераторы-случайных-предметов) — механика `IC_RANDOMITEM` и таблиц экипировки.
- [Реестр ключевых технических исправлений и оптимизаций движка](Реестр-технических-исправлений-и-оптимизаций) — сводный реестр технических изменений движка.
