# GrossGeo SDK Stub

[![NuGet](https://img.shields.io/nuget/v/GrossGeo.SDK.Stub.svg)](https://www.nuget.org/packages/GrossGeo.SDK.Stub)
[![License](https://img.shields.io/badge/license-Proprietary-red.svg)](LICENSE)

Легковесный SDK (~25 KB) для лицензирования AutoCAD-плагинов через платформу GrossGeo.
Поддерживает планы, features, лимиты, concurrent-сессии и офлайн-режим.

> ⚠️ **Уведомление об устаревшей секции (2026-09-21, DOC-111, вслед за DOC-033 от 2026-05-08):**
> раздел «Манифест продукта (`product-manifest.json`)» ниже описывает legacy-формат до
> BC-PR2/BC-PR3 (2026-05-06). Текущая модель — два отдельных файла:
> - **`plans-manifest.json`** — импорт планов и фич на существующий продукт через Developer Panel.
> - **`release-manifest.json`** — метаданные релиза, лежит **внутри bundle** и читается сервером
>   при upload.
>
> `plans-manifest.json` разрабатывается в репозитории студии и загружается через Developer Panel;
> `release-manifest.json` формируется и кладётся внутрь `.bundle` при подготовке релиза. Оба
> формата — с примерами по каждому тарифному сценарию — смотрите в `plans-manifest.json` и
> `release-manifest.json` внутри любого из [samples](samples/) (например, `samples/TestProduct.Free/`
> для простого случая, `samples/TestProduct.Subscription/` — для планов с триалом).
> Справочник методов и свойств ниже (`API Reference`) в рамках этой же правки (DOC-111) сверен с
> кодом и дополнен — устаревшим не является.

---

## Требования

| Компонент | Подробности |
|-----------|-------------|
| **GrossGeo User Panel** | Установлен и запущен. [Скачать](https://grossgeotech.ru/download) |
| **AutoCAD 2019–2024** | .NET Framework 4.8 |
| **AutoCAD 2025–2026** | .NET 8.0 |

> SDK общается с User Panel через Named Pipe IPC.
> User Panel должен быть запущен — без него SDK работает в офлайн-режиме из кэша. Срок подписывает платформа: у Concurrent офлайна нет, у подписки на пользователя — до 7 суток, у остальных — до 30, и не дальше срока самой лицензии.

---

## Установка

```xml
<PackageReference Include="GrossGeo.SDK.Stub" Version="2.4.0" />
```

> Версия закрепляется точно, а не диапазоном. `2.*` разрешается в любую версию ветки 2 —
> в том числе в 2.1.0, где обфускация ломала разбор типов и продукт видел лицензию как
> `Free`/`Invalid`. Снятие версии с витрины этого не лечит: unlist не удаляет пакет, и уже
> объявленный диапазон продолжает его тянуть.

Все необходимые типы (`PlanTier`, `BillingModel`, `LicenseMode`, `LicenseCheckStatus`) включены в пакет.

**Поддерживаемые TFM:**
- `net48` — AutoCAD 2019–2024
- `net8.0-windows` — AutoCAD 2025–2026
- `net10.0-windows` — AutoCAD 2027

> **Для AutoCAD 2027 требуется сборка под `net10.0-windows`; `net8` не поддерживается.**
> Замер 23.09.2026 показал, что сборка под `net8` физически ЗАГРУЖАЕТСЯ в AutoCAD 2027 —
> вывод «значит поддерживается» был неверен: по данным Autodesk сборка под `net8` не совместима
> с AutoCAD 2027 и требует пересборки под `net10.0-windows`. Дело не в хосте .NET 10 как таковом
> — на AutoCAD 2026.1.2 и 2025 U1.4, тоже на хосте .NET 10, `net8`-сборки грузятся штатно.
> Обещание из более раннего текста снято этим же выпуском SDK.

Сам пакет SDK собран под `net48` и `net8.0-windows`; из проекта под `net10.0-windows` он
подключается штатно — отдельной сборки под .NET 10 не требуется.

---

## Быстрый старт

### 1. Получите Product Key

Установите Developer Panel ([grossgeotech.ru/download](https://grossgeotech.ru/download)), войдите учётной записью разработчика, создайте продукт и получите ключ формата `GG-XXXX-XXXX-XXXX-XXXX`.

### 2. Инициализация

```csharp
using GrossGeo.SDK;
using GrossGeo.Contracts.Licensing;

public class MyPlugin : IExtensionApplication
{
    private const string ProductKey = "GG-XXXX-XXXX-XXXX-XXXX";

    /// <summary>
    /// Доступ к лицензии через computed property.
    /// ProductLicenseAccessor — лёгкий stateless-объект,
    /// читает данные из внутреннего кэша SDK при каждом обращении.
    /// </summary>
    private static ProductLicenseAccessor License => GrossGeoLicense.ForProduct(ProductKey);

    public void Initialize()
    {
        Task.Run(async () =>
        {
            var result = await GrossGeoLicense.Initialize(new LicenseOptions
            {
                ProductKey = ProductKey,
                PluginVersion = "1.0.0"
            });

            if (result.IsValid)
            {
                // result.PlanTier  — уровень плана (Free, Pro, ProPlus)
                // result.BillingModel — модель оплаты (Subscription, Perpetual)
                // result.ExpiresAt — дата истечения лицензии; у подписки в окне продления — конец окна, а не
                //   конец оплаченного периода (см. «Срок подписки в окне продления»). Право определяет result.IsValid.
            }
        });
    }

    public void Terminate()
    {
        GrossGeoLicense.Shutdown(ProductKey);
    }
}
```

> **Почему computed property?** `ProductLicenseAccessor` — stateless-объект (~24 байта), который при каждом обращении читает актуальные данные лицензии из внутреннего кэша SDK. Нет необходимости сохранять его в поле — это устраняет проблемы с таймингом асинхронной инициализации в AutoCAD.

### 3. Защита команды

```csharp
[CommandMethod("MYCOMMAND")]
public void MyCommand()
{
    // Инициализация идёт в фоне (иначе загрузка AutoCAD встанет), и команду можно
    // запустить раньше, чем она закончится. Дождитесь — иначе получите отказ,
    // неотличимый от «лицензии нет», и покажете «купите» вместо «подождите».
    var ready = GrossGeoLicense.WaitUntilReady(TimeSpan.FromSeconds(10));
    if (ready.Status == LicenseCheckStatus.Unknown)
    {
        ShowMessage(ready.Message);   // «спросить не удалось», а не «прав нет»
        return;
    }

    License.Protect(
        action: () => DoWork(),
        onBlocked: reason => ShowMessage(reason?.Status == LicenseCheckStatus.NetworkError
            ? $"Проверить лицензию не удалось: {reason.Message}"
            : "Требуется лицензия")
    );
}
```

> **Дождаться инициализации — обязательная половина приёма.** `Initialize` в фоне — верно;
> спрашивать о правах, не дождавшись, — нет. `WaitUntilReady` для обычных команд,
> `await WhenReadyAsync(...)` для `async`-обработчиков. Оба по истечении срока отдают
> `Status = Unknown` и `ErrorCode = NOT_CHECKED` — **явное «не спрашивали», а не отказ**.
>
> **Забыли вызвать `Initialize` вовсе (не просто не дождались, а не позвали).** Без `Initialize`
> `Protect`, `Check` и `WaitUntilReady` отвечают `Status = Unknown`, `ErrorCode = NOT_CHECKED` —
> «не спрашивали», а не отказ. Явная проверка без `Initialize` — `CheckAsync` или `RefreshAsync`,
> статические и у аксессора — с 2.2.0 отвечает `Status = NetworkError`,
> `ErrorCode = NOT_INITIALIZED`, а не `Blocked`: SDK не смог спросить, а не «прав нет»
> (отдельного значения `Unavailable` в `LicenseCheckStatus` нет — это тот же статус, что и у
> сетевого отказа, потому что предмет тот же: «не смогли проверить»). Этот ответ запоминается,
> и следующий `Protect` передаст его в `onBlocked`. В обоих случаях `IsValid = false` и
> `onBlocked` вызывается — решение о вызове коллбэка смотрит на `IsValid`, не на `Status`.
> Если ваш обработчик различает причины (как в примере выше), этот случай попадёт в ветку
> `Unknown` или `NetworkError` наравне с настоящими «не смогли проверить».

---

## Защита кода

### Три способа проверки лицензии

```csharp
// 1. С fallback, знающим ПРИЧИНУ отказа
License.Protect(
    action: () => DoWork(),
    onBlocked: reason =>
    {
        // «Спросить не удалось» — не «прав нет». Панель не запущена, канал молчит, бюджет
        // исчерпан: право не отозвано, звать покупать нельзя.
        if (reason?.Status == LicenseCheckStatus.NetworkError)
        {
            ShowMessage($"Проверить лицензию не удалось: {reason.Message}");
            return;
        }

        ShowUpgradeDialog();
    }
);

// 1a. Прежняя форма — без причины. Она осталась и работает, но обработчик в ней
// НЕ МОЖЕТ отличить неподнятую панель от отсутствия лицензии и потому неизбежно
// говорит одно и то же в обоих случаях.
License.Protect(
    action: () => DoWork(),
    onBlocked: () => ShowUpgradeDialog()
);

// 2. С исключением LicenseException
License.ProtectOrThrow(() => DoWork());

// 3. Ручная проверка
if (License.IsValid)
{
    DoWork();
}
```

### Проверка уровня плана

```csharp
// Тариф сравнивают ТОЧНЫМ равенством и только при известном вердикте: при отсутствии вердикта
// PlanTier = Unknown (255) — это «ответа нет», а не тариф, и сравнение по порядку (>=, >) с ним
// ложно истинно.
if (License.IsValid && License.PlanTier != PlanTier.Unknown
    && (License.PlanTier == PlanTier.Pro
        || License.PlanTier == PlanTier.ProPlus
        || License.PlanTier == PlanTier.Enterprise))
{
    EnableAdvancedTools();
}

if (License.BillingModel == BillingModel.Perpetual)
{
    ShowPerpetualBadge();
}
```

---

## Feature Guards

Фичи позволяют гибко управлять функционалом плагина через Developer Portal.

```csharp
// Проверка наличия фичи
if (License.HasFeature("advanced-export"))
{
    ShowExportMenu();
}

// Guard с fallback
License.RequireFeature("batch-processing",
    action: () => ProcessBatch(),
    onMissing: () => ShowUpgradeDialog()
);

// Guard с исключением FeatureNotAvailableException
License.RequireFeatureOrThrow("batch-processing", () => ProcessBatch());
```

---

## Feature Limits

Ограничивайте количественные параметры по планам:

```csharp
// Проверка лимита
var limit = License.GetFeatureLimit("batch-export", "maxPerCall");
if (limit.HasValue && objects.Count > limit.Value)
{
    ShowMessage($"Лимит: {limit.Value} объектов. Выбрано: {objects.Count}");
    ShowUpgradePrompt();
    return;
}

// Проверка одной строкой (true = не превышен)
if (!License.CheckLimit("batch-export", "maxPerCall", objects.Count))
{
    ShowUpgradePrompt("Превышен лимит объектов");
    return;
}

// С исключением LimitExceededException — только статический вход (у ProductLicenseAccessor такого
// метода нет); бросает и при недействительной лицензии (Limit = 0)
GrossGeoLicense.RequireLimitOrThrow("batch-export", "maxPerCall", objects.Count);
```

---

## Feature Key Material

> Начиная с SDK **2.2.0** (SDK, серверная и панельная части выпущены — панели с `1.0.2637.18001`,
> 18.09.2026). Для фичей, чья ценность в самих данных продукта (таблицы, шаблоны, коэффициенты),
> платформа может отдавать не просто «да/нет», а секрет, которым вы шифруете эти данные при сборке
> и расшифровываете на машине пользователя. Секрет заводится через Developer API (не в Developer Portal:
> экрана для этого нет; маршруты и скоупы — в руководстве разработчика SDK) и привязан к паре
> `(featureCode, kid)` — `kid` придумываете сами, для ротации без поломки уже выпущенных релизов.

```csharp
// Синхронно, из уже полученного вердикта
if (License.TryGetFeatureKey("advanced-templates", "2026-09", out byte[]? material))
{
    var decrypted = DecryptTemplates(EncryptedTemplatesBytes, material);
    // material — копия при каждом вызове, можно безопасно обнулить после использования
}
else
{
    switch (License.GetFeatureKeyAvailability("advanced-templates", "2026-09"))
    {
        case FeatureKeyAvailability.PanelUnavailable:
            ShowMessage("Откройте GrossGeo User Panel"); break;
        case FeatureKeyAvailability.NotEntitled:
            ShowUpgradePrompt(); break;
        case FeatureKeyAvailability.OfflineExpired:
            ShowMessage("Восстановите подключение к User Panel"); break;
        // KidNotIssued — обновите продукт; Denied — текст из LastResult; Unknown — ещё проверяется
    }
}

// Асинхронно — дождаться готовности продукта перед первым обращением
var lookup = await License.GetFeatureKeyAsync(
    "advanced-templates", "2026-09", TimeSpan.FromSeconds(10));
if (lookup.Found)
    DecryptTemplates(EncryptedTemplatesBytes, lookup.Material);
```

> **`PanelUnavailable` ≠ «лицензии нет».** SDK может подтверждать лицензию из собственного
> офлайн-кэша несколько дней, но материал в этом кэше никогда не хранится (панель — единственный
> его источник). Без хотя бы недавнего живого ответа панели `GetFeatureKeyAvailability` вернёт
> `PanelUnavailable`, даже когда `License.IsValid == true`. Различайте эти два сообщения в UI.

---

## Usage Tracking (v3)

Для лимитов `MaxPerDay` / `MaxPerMonth` необходим серверный подсчёт использования.

```csharp
// Проверка дневного лимита перед выполнением
var dailyUsage = await License.GetCurrentUsageAsync("export-batch", "maxPerDay");
var dailyLimit = License.GetFeatureLimit("export-batch", "maxPerDay");
if (dailyLimit.HasValue && dailyUsage + objects.Count > dailyLimit.Value)
{
    ShowMessage($"Дневной лимит: {dailyLimit.Value}, использовано: {dailyUsage}");
    ShowUpgradePrompt();
    return;
}

// Выполняем операцию
ExportObjects(objects);

// Инкремент после успешного выполнения
var result = await License.IncrementUsageAsync("export-batch", "maxPerDay", objects.Count);
if (!result.IsSuccess)
{
    // Обработка ошибки (лимит превышен или проблема сети)
}
```

### UsageResult

| Свойство | Тип | Описание |
|----------|-----|----------|
| `IsSuccess` | `bool` | Успешна ли операция |
| `CurrentUsage` | `int` | Текущее значение usage |
| `Limit` | `int?` | Значение лимита (null = безлимитно при `IsSuccess` или `LimitExceeded`; при ошибке не заполнено) |
| `Remaining` | `int?` | Оставшийся quota |
| `ErrorCode` | `string?` | Код ошибки |
| `ErrorMessage` | `string?` | Сообщение об ошибке |

---

## Счётчики команд и соглашения (2.4.0)

Два локальных API: не бросают исключений, не ходят в сеть и в канал лицензии, `Initialize` и
лицензия не нужны; net48 и net8 — один публичный API. Отправляет данные на платформу User Panel.
Это не лимиты `MaxPerDay`/`MaxPerMonth` из раздела выше — те считает сервер лицензий.

### Счётчики команд (`GrossGeo.SDK.Telemetry`)

Анонимные суточные итоги выполнения команд продукта: в отчёте нет участника, машины и IP.
Без согласия участника на диск ничего не пишется — ответ `NotConsented`.

```csharp
using GrossGeo.SDK.Telemetry;

var usage = GrossGeoUsage.For("<ключ продукта>"); // один репортёр на ключ

// по таймеру раз в 10–15 минут: итог за сутки в этом процессе (заменяет прежний)
var result = usage.SubmitTotals(DateTime.Today, "1.2.0", new Dictionary<string, long> { ["GGT_OPEN"] = 3 });
// result.Outcome: Stored | NotConsented | Invalid | Failed; result.SkippedCommands
```

`AddCounts` — то же, но прибавляет к прежнему итогу (если ваш счётчик обнуляется при снятии).
Документация: руководство `grossgeo-sdk-2.4-guide.md` в публичном репозитории [Grossgeo-Platform-SDK](https://github.com/2805028/Grossgeo-Platform-SDK), раздел «Счётчики команд».

### Соглашения и согласие (`GrossGeo.SDK.Legal`)

```csharp
using GrossGeo.SDK.Legal;

var legal = GrossGeoAgreements.For("<ключ продукта>");

var state = legal.GetState("product-usage-terms", textSha256); // 64 hex в нижнем регистре
if (state.Acceptance != AgreementAcceptance.Accepted)
{
    // показать окно соглашения; по согласию участника:
    legal.Accept("product-usage-terms", textSha256, "Условия использования", telemetryConsent: true);
}

legal.SetTelemetryConsent(false);                    // отзыв действует сразу и без сети
legal.Changed += (s, e) => { /* e.Kind: TelemetryConsentChanged | AcceptanceChanged */ };
```

Решения копятся в местной очереди и отправляются панелью — окно соглашения работает без сети.
Документация: руководство `grossgeo-sdk-2.4-guide.md` в публичном репозитории [Grossgeo-Platform-SDK](https://github.com/2805028/Grossgeo-Platform-SDK), раздел «Соглашения и согласие».

---

## Concurrent Sessions

Для лицензий с плавающими слотами (`LicenseMode.Concurrent`):

```csharp
// Получение сессии при запуске
var session = await GrossGeoLicense.AcquireSessionAsync(
    clientInfo: Environment.MachineName);

if (!session.IsSuccess)
{
    // IsRetrying = true — отказ временный: SDK повторит сам и поднимет SessionAcquired
    ShowMessage($"Сессию не получили: {session.ErrorMessage}");
    return;
}

// Heartbeat отправляется автоматически

// Подписка на потерю сессии. Событие приходит с ФОНОВОГО потока (таймер heartbeat):
// API AutoCAD (Editor, окна) — только через главный поток: Control (WinForms) или Dispatcher (WPF),
// запомненный синхронно в Initialize (см. RunOnMainThread в Samples/TestProduct.Concurrent и
// в руководстве разработчика, раздел 5, шаг 3).
// Исключение обработчика SDK пишет в журнал и AutoCAD не роняет (с 2.2.3, LGC-1350).
GrossGeoLicense.SessionExpired += (s, e) =>
    RunOnMainThread(() => ShowMessage($"Сессия потеряна: {e.Message}"));

// Освобождение при завершении. Shutdown сам освобождает место Concurrent-сессии и ждёт панель
// не дольше 2 с; ReleaseSessionAsync().Wait() здесь не нужен — он держал выход AutoCAD до 20 с,
// а на .NET Framework при зависшей панели без конца (LGC-1351; с 2.2.5 обмен ограничен и там).
public void Terminate()
{
    GrossGeoLicense.Shutdown();
}
```

---

## Офлайн-режим (Graceful Degradation)

SDK автоматически кэширует результат лицензии (DPAPI). При недоступности User Panel:

| Ситуация | Поведение |
|----------|-----------|
| User Panel доступен | Полная проверка → результат кэшируется |
| User Panel недоступен, кэш не истёк | Работа из подписанного офлайн-кэша, `IsOfflineMode = true`. Срок подписывает платформа для этой лицензии: у Concurrent офлайна нет, у подписки на пользователя — до 7 суток, у остальных — до 30, и не дальше срока самой лицензии. `IsInGracePeriod` при этом остаётся `false` |
| User Panel недоступен, кэш истёк | У продукта нет бесплатного тарифа — `IsValid = false`, `CACHE_EXPIRED`. Есть — до подписанного срока мягкой посадки `IsValid = true` с бесплатным тарифом, `IsOfflineMode = true`, `ExpiresAt` и `DaysRemaining` равны `null` |

```csharp
if (License.IsOfflineMode)
{
    // Оставшиеся дни офлайна SDK кладёт в Message
    ShowWarning(License.LastResult?.Message);
}
```

---

## Проверка обновлений

```csharp
var update = await GrossGeoLicense.CheckForUpdatesAsync();
if (update.HasUpdate)
{
    ShowMessage($"Доступна версия {update.AvailableVersion}!\n{update.Changelog}");
}
```

`update.Completeness` (`UpdateCheckCompleteness`, с 2.2.0) говорит, насколько полон был опрос установленных продуктов, а не только был ли он. Отсутствие обновления при `Completeness != Complete` и `!= NothingInstalled` (например, `Partial` или `AllFailed`) — это «опрос не закончен», а не «обновлений нет»; показывать такое как «всё актуально» нельзя.

---

## Deep-link: старт Trial из плагина

Для кнопки «Попробовать бесплатно» — открывает User Panel на карточке продукта последнего `Initialize` в процессе (по его `LicenseOptions.ProductKey`; при нескольких GrossGeo-продуктах в одном AutoCAD это не обязательно вызывающий продукт — варианта через `ForProduct` у навигации нет) и просит показать подтверждение старта trial. **Лицензию не активирует сама** — только открывает панель; сам trial стартует в панели, и только с подтверждением пользователя и если сервер это разрешает (`CanStartTrial=true`). Если User Panel не запущен — SDK пытается его запустить, так же как при проверке лицензии. Вызовы сессий, учёта использования и проверки обновлений панель не запускают.

```csharp
[CommandMethod("MY_TRIAL_BUTTON")]
public async void OnTrialButtonClick()
{
    await GrossGeoLicense.RequestTrialAsync();
}
```

Для открытия карточки продукта без trial (например по кнопке «Подробнее») — `OpenProductPageAsync`:

```csharp
await GrossGeoLicense.OpenProductPageAsync();              // просто открыть карточку продукта
await GrossGeoLicense.OpenProductPageAsync("purchase");    // сразу на блоке покупки
```

> **Версия User Panel.** Открытие карточки без диалога и секции `purchase`/`reviews` работают с User Panel новее 1.0.2643 (`LGC-1425`). На более старых панелях `OpenProductPageAsync()` показывает диалог старта пробного периода, а секции игнорируются — ответ панели SDK не читает, ошибка продукту не возвращается.

Эквивалент через `grossgeo://` URI-протокол (например для кнопок вне AutoCAD-контекста) описан в руководстве по deep-link'ам — файл `grossgeo-sdk-deeplinks-guide.md` в документации этого репозитория.

---

## LicenseOptions

```csharp
new LicenseOptions
{
    ProductKey = "GG-XXXX-XXXX-XXXX-XXXX",  // Обязательно
    PluginVersion = "1.0.0",                 // Передаётся при проверке лицензии (диагностика) и проверке обновлений
    IpcTimeoutSeconds = 10,                  // Таймаут IPC (по умолчанию 10)
    GracePeriodDays = 7,                     // Срок офлайна для ответов без подписанного срока (по умолчанию 7)
    CheckForUpdatesOnInit = true,            // Проверка обновлений при старте
    CacheDirectory = null,                   // Путь к кэшу (null = по умолчанию)
    Logger = null                            // ILicenseLogger для диагностики
}
```

---

## API Reference

### Enums (GrossGeo.Contracts)

#### PlanTier

| Значение | Описание |
|----------|----------|
| `Free` (0) | Бесплатный план |
| `Pro` (1) | Основной коммерческий план |
| `ProPlus` (2) | Расширенный план |
| ~~`Maintenance` (10)~~ | ~~Право на обновления~~ — **deprecated** в v3 (Maintenance как атрибут Perpetual-плана: `MaintenanceYearlyPrice`) |
| `Enterprise` (99) | Индивидуальный контракт (зарезервирован) |
| `Unknown` (255) | Ответа нет (не спрашивали, панель не ответила, отказ) — это не тариф. **Сравнение порядка (`>=`, `>`) с `Unknown` истинно — всегда проверяйте `IsValid`** |

#### BillingModel

| Значение | Описание |
|----------|----------|
| `Free` (0) | Бесплатно |
| `Subscription` (1) | Подписка |
| `Perpetual` (2) | Бессрочная лицензия |
| ~~`Contract` (3)~~ | ~~Индивидуальный контракт~~ — **deprecated** в v3 |
| `Unknown` (255) | Ответа нет — это не модель оплаты |

#### LicenseMode

| Значение | Описание |
|----------|----------|
| `User` (0) | Привязка к пользователю (seat) |
| `Machine` (1) | Привязка к машине (fingerprint) |
| `Concurrent` (2) | Плавающие лицензии (пул сессий) |
| `Unknown` (255) | Ответа нет — это не режим лицензирования |

#### FeatureKeyAvailability

Начиная с 2.2.0 (см. [Feature Key Material](#feature-key-material)).

| Значение | Описание | Что сказать пользователю |
|----------|----------|---------------------------|
| `Unknown` (0) | Проверка лицензии ещё не завершилась | «лицензия проверяется» |
| `Available` (1) | Материал получен, срок не истёк | — |
| `NotEntitled` (2) | Вердикт получен, но возможности нет в плане | «не входит в ваш план» |
| `KidNotIssued` (3) | Возможность есть, но этот `kid` платформа не выдавала | «обновите продукт» |
| `PanelUnavailable` (4) | User Panel не отвечает, вердикт из офлайн-запаса SDK | «откройте User Panel» |
| `OfflineExpired` (5) | Материал был, но истёк срок офлайн-работы без связи с панелью | «восстановите подключение» |
| `Denied` (6) | Лицензия окончательно отклонена | текст из `LastResult`/`LicenseResult` |

### GrossGeoLicense — свойства

| Свойство | Тип | Описание |
|----------|-----|----------|
| `IsInitialized` | `bool` | SDK инициализирован |
| `HasActiveSession` | `bool` | Есть concurrent-сессия |
| `SessionToken` | `string?` | Токен активной concurrent-сессии |
| `SessionExpiresAt` | `DateTime?` | Срок действия сессии |

### ProductLicenseAccessor — свойства

Получается через `GrossGeoLicense.ForProduct(productKey)`. Рекомендуется использовать как computed property:

```csharp
private static ProductLicenseAccessor License => GrossGeoLicense.ForProduct(ProductKey);
```

| Свойство | Тип | Описание |
|----------|-----|----------|
| `IsValid` | `bool` | Лицензия валидна |
| `PlanTier` | `PlanTier` | Уровень плана |
| `BillingModel` | `BillingModel` | Модель оплаты |
| `LicenseMode` | `LicenseMode` | Режим лицензирования |
| `ExpiresAt` | `DateTime?` | Дата истечения; в окне продления подписки — конец окна, а не конец оплаченного периода (см. «Срок подписки в окне продления»); право определяет `IsValid` |
| `DaysRemaining` | `int?` | Дней до `ExpiresAt` (окончания срока лицензии) — считается на момент проверки, в том числе без сети (с 2.2.5) |
| `IsInGracePeriod` | `bool` | В SDK 2.2.x не выставляется (всегда `false`); ответ из кэша определяйте по `IsOfflineMode` |
| `IsOfflineMode` | `bool` | Работа из кэша |
| `Features` | `IReadOnlyList<string>` | Список доступных features |
| `FeatureLimits` | `IReadOnlyDictionary<string, int>?` | Лимиты фичей |
| `HasActiveSession` | `bool` | Есть concurrent-сессия |
| `SessionToken` | `string?` | Токен активной concurrent-сессии этого продукта |
| `SessionExpiresAt` | `DateTime?` | Срок действия сессии |
| `LastResult` | `LicenseResult?` | Последний результат проверки |

> **`DaysRemaining` — дни до окончания срока лицензии, а не признак права.** При `IsValid = false` число может быть
> положительным (например, место не назначено или машина не привязана). Действует ли лицензия, решает только
> `IsValid`.

#### Срок подписки в окне продления

Подписку продлевает автосписание, и проходит оно не в ту же секунду, когда кончается оплаченный период. Чтобы
пользователь не терял право на время продления, у действующей подписки, не отменённой на конец периода (у подписки
на пул — для продуктов его текущего состава), сервер примерно за последний час периода переносит срок лицензии на
24 часа после конца периода — это окно продления. В это время `ExpiresAt` и `DaysRemaining` считают до конца окна, а не
до конца оплаченного периода. Не переносится срок, который администратор сократил раньше конца периода или продлил
дальше конца окна; срок, поставленный администратором внутри окна, сервер переставляет как обычный.

Когда продление решено:

- оплата продления прошла — вперёд, до конца нового периода;
- оплата не прошла и началась льгота по оплате — вперёд, до конца льготы;
- подписку отменили на конец периода — назад, к концу оплаченного периода;
- продлить нельзя (продукт снят с продажи, продлевать нечего) — подписка закрывается, и право кончается сразу, не
  дожидаясь конца окна.

Если к концу окна продление всё ещё не решено (например, платёж ждёт подтверждения 3-D Secure), право по этой подписке
заканчивается вместе с окном и может вернуться позже — когда платёж пройдёт или, если его отклонят, на время льготы
по оплате. Конец окна не окончателен: перепроверяйте `IsValid`.

Если у учётной записи на продукт несколько действующих лицензий со сроком (кроме базовой бесплатной — в том числе
пробная и выданная администратором), `ExpiresAt` и `DaysRemaining` показывают самый ранний из их сроков — даже если
право даёт другая из них.

Поэтому право решайте по `IsValid`: не сравнивайте `ExpiresAt` с текущим временем сами и не показывайте его как
«оплачено до».

### GrossGeoLicense — методы

| Метод | Описание |
|-------|----------|
| `Initialize(LicenseOptions)` | Async-инициализация |
| `Initialize(string productKey)` | Упрощённая инициализация |
| `InitializeSync(LicenseOptions)` | Синхронная инициализация: ждёт первый вердикт не дольше 5 с, иначе `NOT_CHECKED` и позже `LicenseRefreshed` |
| `WaitUntilReady(TimeSpan timeout)` | Синхронно дождаться результата первой проверки (не дольше `timeout`) |
| `WhenReadyAsync(TimeSpan timeout, CancellationToken)` | Асинхронно дождаться результата первой проверки |
| `ForProduct(string productKey)` | Получить `ProductLicenseAccessor` для продукта |
| `Shutdown()` | Завершение работы (все продукты) |
| `Shutdown(string productKey)` | Завершение работы (конкретный продукт) |
| `AcquireSessionAsync(string?, CancellationToken)` | Получить concurrent-сессию |
| `ReleaseSessionAsync(CancellationToken)` | Освободить сессию — не сообщает, подтвердил ли шлюз освобождение |
| `ReleaseSessionWithResultAsync(CancellationToken)` | 2.2.0: то же, но с признаком результата (`SessionReleaseResult.IsSuccess`/`ErrorCode`) |
| `SendSessionHeartbeatAsync()` | Отправить heartbeat |
| `SessionExpired` (event) | Событие потери concurrent-сессии |
| `CheckForUpdatesAsync(CancellationToken)` | Проверка обновлений |
| `ClearLocalCache()` | Очистить кэш |
| `InvalidateCacheAsync(string? productKey, CancellationToken)` | Сбросить кэш конкретного продукта (или активного, если `productKey` не задан) |
| `CheckAndUpdateCacheVersion(long serverCacheVersion)` | Сверить версию кэша с сервером; `true`, если кэш очищен из-за расхождения версий |
| `LicenseRefreshed` (event) | Событие обновления данных лицензии |
| `IncrementUsageAsync(string, string, int, CancellationToken)` | v3: Инкремент usage (featureCode, limitCode, count) для текущего продукта |
| `GetCurrentUsageAsync(string, string, CancellationToken)` | v3: Текущий usage (featureCode, limitCode) для текущего продукта; при любом отказе возвращает 0 — неотличимо от «израсходовано 0» |
| `RequestTrialAsync(CancellationToken)` | Открыть панель на карточке продукта и запросить старт trial (с подтверждением; лицензию не активирует сама) |
| `OpenProductPageAsync(string?, CancellationToken)` | Открыть панель на карточке продукта, опционально на секции (`purchase`, `reviews`) |
| `Check()` | Быстрая проверка (из памяти), для текущего продукта |
| `HasFeatureAsync(string, CancellationToken)` | Асинхронная проверка фичи, для текущего продукта |

### ProductLicenseAccessor — методы

| Метод | Описание |
|-------|----------|
| `WaitUntilReady(TimeSpan timeout)` | Синхронно дождаться результата первой проверки этого продукта |
| `WhenReadyAsync(TimeSpan timeout, CancellationToken)` | Асинхронно дождаться результата первой проверки этого продукта |
| `Check()` | Быстрая проверка (из памяти) |
| `CheckAsync(CancellationToken)` | Полная проверка (запрос к User Panel); не чаще 10 раз в минуту на процесс, сверх этого отдаётся прошлый результат без запроса |
| `RefreshAsync(CancellationToken)` | Принудительное обновление |
| `Protect(Action, Action?)` | Защита блока с fallback |
| `ProtectOrThrow(Action)` | Защита с исключением |
| `HasFeature(string)` | Проверка фичи |
| `RequireFeature(string, Action, Action?)` | Фича с fallback |
| `RequireFeatureOrThrow(string, Action)` | Фича с исключением |
| `GetFeatureLimit(string, string)` | Получить лимит |
| `CheckLimit(string, string, int)` | Проверить лимит |
| `RequireLimit(string, string, int, Action, Action?)` | Лимит с fallback |
| `IncrementUsageAsync(string, string, int, CancellationToken)` | v3: Инкремент usage для MaxPerDay/MaxPerMonth |
| `GetCurrentUsageAsync(string, string, CancellationToken)` | v3: Текущий usage для MaxPerDay/MaxPerMonth |
| `TryGetFeatureKey(string featureCode, string kid, out byte[]? material)` | 2.2.0: Ключевой материал возможности, синхронно из памяти |
| `GetFeatureKeyAvailability(string featureCode, string kid)` | 2.2.0: Причина отсутствия материала, см. `FeatureKeyAvailability` |
| `GetFeatureKeyAsync(string featureCode, string kid, TimeSpan timeout, CancellationToken)` | 2.2.0: Дожидается готовности продукта, затем отвечает как `TryGetFeatureKey` |
| `AcquireSessionAsync(string?, CancellationToken)` | Получить concurrent-сессию ЭТОГО продукта |
| `ReleaseSessionAsync(CancellationToken)` | Освободить сессию ЭТОГО продукта |
| `ReleaseSessionWithResultAsync(CancellationToken)` | 2.2.0: Освободить Concurrent-сессию ЭТОГО продукта, с признаком результата |
| `SendSessionHeartbeatAsync(CancellationToken)` | Отправить heartbeat для сессии ЭТОГО продукта |

### Guards (вспомогательные классы)

```csharp
// LicenseGuard — обёртка над лицензией
LicenseGuard.Protect(() => DoWork(), () => ShowFallback());
LicenseGuard.OrThrow(() => DoWork());

// FeatureGuard — обёртка над фичами
FeatureGuard.Has("export");
FeatureGuard.Require("export", () => DoExport(), () => ShowUpgrade());
FeatureGuard.OrThrow("export", () => DoExport());
```

### Исключения

| Исключение | Ключевые свойства | Когда выбрасывается |
|------------|-------------------|---------------------|
| `LicenseException` | `Status` | `ProtectOrThrow` при невалидной лицензии |
| `FeatureNotAvailableException` | `FeatureCode` | `FeatureGuard.OrThrow` при отсутствии фичи |
| `LimitExceededException` | `FeatureCode`, `LimitCode`, `Limit`, `ActualValue` | `RequireLimitOrThrow` при превышении лимита |

### LicenseResult

| Свойство | Тип | Описание |
|----------|-----|----------|
| `IsValid` | `bool` | Лицензия валидна |
| `Status` | `LicenseCheckStatus` | Статус проверки |
| `PlanTier` | `PlanTier` | Уровень плана |
| `BillingModel` | `BillingModel` | Модель оплаты |
| `LicenseMode` | `LicenseMode` | Режим лицензирования |
| `LicenseId` | `Guid?` | ID лицензии |
| `ExpiresAt` | `DateTime?` | Дата истечения; в окне продления подписки — конец окна, а не конец оплаченного периода (см. «Срок подписки в окне продления»); право определяет `IsValid` |
| `Features` | `IReadOnlyList<string>` | Доступные features |
| `FeatureLimits` | `IReadOnlyDictionary<string, int>?` | Лимиты фичей |
| `Message` | `string` | Сообщение для пользователя |
| `IsInGracePeriod` | `bool` | В SDK 2.2.x не выставляется (всегда `false`); ответ из кэша определяйте по `IsOfflineMode` |
| `IsOfflineMode` | `bool` | Офлайн-режим |

---

## Манифест продукта (product-manifest.json)

При создании продукта на платформе GrossGeo разработчик описывает его через `product-manifest.json`. Этот файл определяет метаданные продукта, тарифные планы, фичи, лимиты и релизы.

> **Примечание:** `PackageContents.xml` для AutoCAD Autoloader генерируется платформой автоматически при установке — создавать его вручную не нужно.

### Минимальный манифест (бесплатный продукт)

```json
{
  "product": {
    "name": "My Plugin",
    "slug": "my-plugin",
    "shortDescription": "Краткое описание плагина",
    "fullDescription": "Полное описание плагина для страницы в каталоге",
    "licensingMode": "GrossGeo",
    "trialDays": 0,
    "tags": ["autocad", "tools"]
  },

  "plans": [
    {
      "code": "free",
      "name": "Free",
      "displayName": "Бесплатный",
      "tier": "Free",
      "billingModel": "Free",
      "licenseMode": "Machine",
      "monthlyPrice": 0,
      "yearlyPrice": 0,
      "oneTimePrice": null,
      "currency": "RUB",
      "maxSeats": 1,
      "maxConcurrentSessions": null,
      "trialDays": 0,
      "trialBindingMode": null,
      "isActive": true
    }
  ],

  "features": [
    {
      "code": "basic",
      "name": "Базовый функционал",
      "description": "Основные инструменты",
      "isDefault": true
    }
  ],

  "planFeatures": {
    "free": ["basic"]
  },

  "featureLimits": {},

  "releases": [
    {
      "version": "1.0.0",
      "channel": "Stable",
      "changelog": "Первый релиз",
      "distributionType": "Bundle",
      "postInstallAction": "RequireRestart",
      "netloadDllPath": "Contents/MyPlugin.dll",
      "minAutoCADVersion": "R25.0",
      "maxAutoCADVersion": "R25.1",
      "targetPlatforms": ["AutoCAD", "Civil3D"],
      "supportedOS": ["Win64"],
      "loadOnStartup": true,
      "fixtureFile": "fixtures/MyPlugin.v1.0.0.bundle.zip"
    }
  ]
}
```

### Структура манифеста

#### `product` — метаданные продукта

| Поле | Тип | Обязательно | Описание |
|------|-----|:-----------:|----------|
| `name` | `string` | ✅ | Название продукта |
| `slug` | `string` | ✅ | URL-идентификатор (латиница, дефисы) |
| `shortDescription` | `string` | ✅ | Краткое описание (1-2 предложения) |
| `fullDescription` | `string` | ✅ | Полное описание для каталога |
| `licensingMode` | `string` | ✅ | Режим лицензирования (см. ниже) |
| `trialDays` | `int` | ✅ | Длительность trial-периода (0 = без trial) |
| `tags` | `string[]` | — | Теги для поиска в каталоге |
| `externalPurchaseUrl` | `string?` | — | URL покупки (для ExternalOnly) |
| `externalDownloadUrl` | `string?` | — | URL скачивания (для ExternalOnly) |
| `externalLicenseInstructions` | `string?` | — | Инструкция активации (для ExternalOnly) |

**`licensingMode`:**

| Значение | Описание |
|----------|----------|
| `GrossGeo` | Лицензирование через платформу (SDK + планы + фичи) |
| `ExternalOnly` | Каталог и аналитика через GrossGeo, лицензирование — на стороне разработчика |

#### `plans[]` — тарифные планы

| Поле | Тип | Описание |
|------|-----|----------|
| `code` | `string` | Уникальный код плана (латиница, дефисы) |
| `name` | `string` | Системное имя |
| `displayName` | `string` | Отображаемое имя |
| `tier` | `string` | Уровень: `Free`, `Pro`, `ProPlus`, `Enterprise` |
| `billingModel` | `string` | Модель: `Free`, `Subscription`, `Perpetual` |
| `billingPeriod` | `string?` | **Deprecated в v3** — период на Order/Subscription, не на плане |
| `licenseMode` | `string` | Режим: `User`, `Machine`, `Concurrent` |
| `monthlyPrice` | `decimal?` | Цена за месяц |
| `yearlyPrice` | `decimal?` | Цена за год |
| `oneTimePrice` | `decimal?` | Разовая цена (Perpetual) |
| `currency` | `string` | Валюта (`RUB`, `USD`) |
| `maxSeats` | `int` | Количество рабочих мест |
| `maxConcurrentSessions` | `int?` | Макс. одновременных сессий (для Concurrent) |
| `trialDays` | `int` | Trial для этого плана (0 = без trial) |
| `trialBindingMode` | `string?` | Привязка trial: `Account`, `AccountAndMachine` |
| `requiresPlanCode` | `string?` | **Deprecated в v3** — Maintenance через `maintenanceYearlyPrice` |
| `maintenanceYearlyPrice` | `decimal?` | v3: Годовая цена Maintenance (только для Perpetual) |
| `description` | `string?` | v3: Короткое описание плана |
| `highlights` | `string[]?` | v3: Маркетинговые буллеты для pricing table |
| `isActive` | `bool` | Активен ли план |

#### `features[]` — фичи продукта

| Поле | Тип | Описание |
|------|-----|----------|
| `code` | `string` | Уникальный код фичи |
| `name` | `string` | Название |
| `description` | `string` | Описание |
| `isDefault` | `bool` | Включена в план по умолчанию |

#### `planFeatures` — привязка фичей к планам

```json
{
  "free": ["basic-tools", "simple-export"],
  "pro": ["basic-tools", "simple-export", "advanced-tools", "batch"]
}
```

Ключ — `code` плана, значение — массив `code` фичей.

#### `featureLimits` — количественные ограничения

Ключ формата `{planCode}.{featureCode}`, значение — массив лимитов или `null` (без ограничений):

```json
{
  "free.simple-export": [
    {
      "limitCode": "maxObjects",
      "limitType": "MaxPerCall",
      "limitValue": 5
    },
    {
      "limitCode": "maxFileSize",
      "limitType": "MaxSize",
      "limitValue": 10485760
    }
  ],
  "pro.simple-export": null
}
```

**Типы лимитов (`limitType`):**

| Тип | Описание | Пример |
|-----|----------|--------|
| `MaxPerCall` | Максимум за одну операцию | 5 объектов в экспорте |
| `MaxPerSession` | Максимум за сессию | 50 операций |
| `MaxPerDay` | Максимум за день (сброс в 00:00 UTC) | 100 экспортов/день |
| `MaxPerMonth` | Максимум за месяц (сброс 1-го числа) | 500 экспортов/мес |
| `MaxSize` | Максимальный размер (байты) | 10 MB |

#### `releases[]` — релизы продукта

| Поле | Тип | Описание |
|------|-----|----------|
| `version` | `string` | Версия (SemVer) |
| `channel` | `string` | Канал: `Stable`, `Beta`, `Alpha` |
| `changelog` | `string` | Описание изменений |
| `distributionType` | `string` | Тип: `Bundle` (Autoloader) или `Installer` (EXE) |
| `postInstallAction` | `string` | Действие: `RequireRestart`, `None` |
| `netloadDllPath` | `string?` | Путь к DLL внутри bundle (для `Bundle`) |
| `minAutoCADVersion` | `string` | Мин. серия AutoCAD. **Обязана быть достижима вашей нагрузкой:** сборка под `net8` не грузится в AutoCAD 2024 и старше — там .NET Framework. Для `net8`-продукта нижняя граница `R25.0` (2025); `R24.3` (2024) и ниже честны только при наличии сборки под `net48` |
| `maxAutoCADVersion` | `string?` | Макс. серия AutoCAD — **потолок вашего продукта**; для `net8` — `R25.1` (2026), для `net10` — `R26.0` (2027); серии вне полосы рантайма (`net8` с `R26.x`) сервер отвергает, см. врезку ниже |
| `targetPlatforms` | `string[]` | Платформы Autodesk: `AutoCAD`, `Civil3D`, `Map3D`, `Architecture`, `Mechanical`, `Electrical`, `MEP`, `Plant3D`; `AutoCAD*` — AutoCAD и любой продукт на его основе (хранится как есть, в `PackageContents.xml` панель пишет развёрнутый список). Регистр не важен; `Civil` → `Civil3D` |
| `supportedOS` | `string[]` | ОС: `Win64` |

> **Про `maxAutoCADVersion`: это ПОТОЛОК вашего продукта, и объявляете его вы.** Значение
> доезжает до AutoCAD как `SeriesMax` в манифесте бандла, и AutoCAD отсекает по нему **строго**:
> замер 03.09.2026 на одной машине — один бандл, различалась одна строка, с `R25.0` продукта в
> AutoCAD 2026 нет, с `R25.1` есть. Поставите `R25.0` — продукт **не загрузится на 2026**, и
> узнаете вы об этом не от нас.
>
> **Путей до `SeriesMax` два, и потолком ваше значение остаётся на обоих.** Если вы указали
> `netloadDllPath` или `targetRuntimes`, панель пишет ваше значение в `SeriesMax` **дословно**.
> Если не указали — она сама разбирает нагрузку по таргетам (`net48` → `R23.0–R24.3`,
> `net8` → `R25.0–R25.9`, `net10` → `R26.0–R26.9`) и **пересекает** свой диапазон с вашим, беря
> меньшее. Дословная запись — путь большинства: она срабатывает всякий раз, когда `netloadDllPath`
> задан; объявленное в `targetRuntimes` панель при этом тоже обрезает по полосе рантайма.
>
> **Верное значение зависит от рантайма вашей сборки.** Для `net8` — `R25.1`, это AutoCAD 2026:
> цель сборки для 2025–2026, дальше неё `net8` не идёт. **Для AutoCAD 2027 требуется сборка под
> `net10.0-windows`; `net8` не поддерживается** — она физически ЗАГРУЖАЕТСЯ в процесс 2027, но
> по данным Autodesk не совместима с AutoCAD 2027 — нужна пересборка под `net10.0-windows`
> (несовместимость с самим AutoCAD 2027, не с .NET 10 как таковым: на AutoCAD 2026.1.2 и 2025
> U1.4, тоже на хосте .NET 10, net8-сборки грузятся штатно). Ранняя редакция этого текста
> читала «загружается» как «поддерживается» и была неверна. Для `net10` — `R26.0`, это
> AutoCAD 2027. Какая серия окажется у следующей версии AutoCAD, мы не выводим формулой —
> пару «серия → год» назначает Autodesk (см. `AutoCadSeries`), поэтому и вы не угадывайте: когда
> она станет известна, значение обновится в этой документации.
>
> Пример релиза продукта, собранного под AutoCAD 2027 (`net10.0-windows`):
>
> ```json
> {
>   "version": "2.0.0",
>   "distributionType": "Bundle",
>   "netloadDllPath": "Contents/MyPlugin.dll",
>   "minAutoCADVersion": "R26.0",
>   "maxAutoCADVersion": "R26.0",
>   "targetPlatforms": ["AutoCAD", "Civil3D"],
>   "supportedOS": ["Win64"]
> }
> ```

| `loadOnStartup` | `bool` | Загружать при старте AutoCAD |
| `fixtureFile` | `string` | Путь к `.bundle.zip` файлу |

### Примеры сценариев

#### Подписка с trial

```json
{
  "product": {
    "name": "GeoExport Pro",
    "slug": "geoexport-pro",
    "licensingMode": "GrossGeo",
    "trialDays": 14,
    ...
  },
  "plans": [
    {
      "code": "pro",
      "tier": "Pro",
      "billingModel": "Subscription",
      "licenseMode": "User",
      "monthlyPrice": 990,
      "yearlyPrice": 9900,
      "trialDays": 14,
      "trialBindingMode": "Account",
      "description": "Полный набор инструментов",
      "highlights": ["Безлимитный экспорт", "Приоритетная поддержка"],
      ...
    }
  ]
}
```

#### Perpetual + Maintenance

```json
{
  "plans": [
    {
      "code": "pro",
      "tier": "Pro",
      "billingModel": "Perpetual",
      "licenseMode": "Machine",
      "oneTimePrice": 9990,
      "maintenanceYearlyPrice": 2990,
      "description": "Бессрочная лицензия",
      "highlights": ["Покупка навсегда", "Обновления с Maintenance"]
    }
  ]
}
```

#### Concurrent (плавающие лицензии)

```json
{
  "plans": [
    {
      "code": "team",
      "tier": "ProPlus",
      "billingModel": "Subscription",
      "licenseMode": "Concurrent",
      "maxSeats": 10,
      "maxConcurrentSessions": 10,
      ...
    }
  ]
}
```

#### Freemium (Free + Pro с лимитами)

```json
{
  "plans": [
    { "code": "free", "tier": "Free", "billingModel": "Free", ... },
    { "code": "pro", "tier": "Pro", "billingModel": "Subscription", ... }
  ],
  "planFeatures": {
    "free": ["basic-tools", "export"],
    "pro": ["basic-tools", "export", "advanced", "batch"]
  },
  "featureLimits": {
    "free.export": [{ "limitCode": "maxObjects", "limitType": "MaxPerCall", "limitValue": 5 }],
    "pro.export": null
  }
}
```

#### Внешнее лицензирование (ExternalOnly)

```json
{
  "product": {
    "name": "My External Plugin",
    "licensingMode": "ExternalOnly",
    "externalPurchaseUrl": "https://example.com/buy",
    "externalDownloadUrl": "https://example.com/download",
    "externalLicenseInstructions": "Получите ключ на сайте и введите в настройках плагина",
    ...
  },
  "plans": [],
  "features": [],
  "planFeatures": {},
  "featureLimits": {}
}
```

### Полные примеры

Все примеры `product-manifest.json` доступны в каталоге [`samples/`](https://github.com/2805028/Grossgeo-Platform-SDK/tree/main/samples):

| Пример | Сценарий |
|--------|----------|
| `TestProduct.Free` | Бесплатный продукт |
| `TestProduct.Licensed` | Perpetual + Maintenance |
| `TestProduct.Subscription` | Подписка с trial |
| `TestProduct.Freemium` | Free + Pro с Feature Limits |
| `TestProduct.Concurrent` | Плавающие лицензии (Concurrent) |
| `TestProduct.Analytics` | Внешнее лицензирование (ExternalOnly) |
| `TestProduct.Installer` | Installer-дистрибуция (MSI/EXE) |

---

## Примеры плагинов

| Пример | Описание |
|--------|----------|
| [`TestProduct.Free`](https://github.com/2805028/Grossgeo-Platform-SDK/tree/main/samples/TestProduct.Free) | Бесплатный плагин без лицензии |
| [`TestProduct.Licensed`](https://github.com/2805028/Grossgeo-Platform-SDK/tree/main/samples/TestProduct.Licensed) | Базовое лицензирование |
| [`TestProduct.Subscription`](https://github.com/2805028/Grossgeo-Platform-SDK/tree/main/samples/TestProduct.Subscription) | Подписочная модель |
| [`TestProduct.Freemium`](https://github.com/2805028/Grossgeo-Platform-SDK/tree/main/samples/TestProduct.Freemium) | Free-план + платные фичи |
| [`TestProduct.Concurrent`](https://github.com/2805028/Grossgeo-Platform-SDK/tree/main/samples/TestProduct.Concurrent) | Плавающие лицензии |
| [`TestProduct.Analytics`](https://github.com/2805028/Grossgeo-Platform-SDK/tree/main/samples/TestProduct.Analytics) | Телеметрия и аналитика |
| [`TestProduct.Installer`](https://github.com/2805028/Grossgeo-Platform-SDK/tree/main/samples/TestProduct.Installer) | Installer-дистрибуция (MSI/EXE) |

---

## Поддержка

- Документация: [Grossgeo-Platform-SDK](https://github.com/2805028/Grossgeo-Platform-SDK)
- Developer Panel: [grossgeotech.ru/download](https://grossgeotech.ru/download)
- Вопросы: [GitHub Issues](https://github.com/2805028/Grossgeo-Platform-SDK/issues)

---

## Лицензия

Proprietary. © 2025 GrossGeo. All rights reserved.
