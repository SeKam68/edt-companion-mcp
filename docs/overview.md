# edt-companion-mcp — обзор

**HTTP MCP-сервер внутри 1C:EDT.** OSGi-bundle, JDK-builtin `HttpServer` на `127.0.0.1:6868`, JSON-RPC 2.0 + MCP-protocol. 50 инструментов: метаданные, BSL-навигация и безопасная запись (`contentHash`/`expectedHash`, `batch`, `copyMethods`, автооткат), рефакторинг-search, валидация форм (`validate_form_model`) и модулей (индексная группировка в `get_validation_errors`), быстрые исправления проверок, редактирование форм/реквизитов/прав/СКД/XDTO, обслуживание расширений (`adoptStatus`, `adoptUpdate`, `setExtensionObjectMapping`), headless обновление ИБ с наблюдением за длинной работой через `job`, запуск и **отладка** yaxunit-тестов (вкл. `setErrorBreakpoint`), профилирование, офлайн-описание проверок EDT, чтение журнала регистрации, PNG-скриншоты форм (`showElement`, `refresh`) и табличных макетов (`get_template_screenshot`), контроль модальных диалогов (`edt_dialog`). Опциональный PII-фильтр результатов.

## Для кого

1С-разработчик внутри 1C:EDT, который хочет, чтобы AI-агент (Claude Code, Cursor, любой MCP-клиент) видел **всё**, что видит сам EDT — типизированную метамодель, derived data, debug API, форму как структуру FormItem-дерева, не XML.

## Что умеет коротко

- **Чтение** метаданных и BSL: объекты конфигурации, формы с extInfo и handler'ами, СКД, XDTO, predefined items, права ролей, подсистемы, defined types. См. [llm-guide.md](llm-guide.md).
- **Поиск** через BM cross-reference index — `find_object_references` теперь workspace-wide, покрывает composite types (`<types>CatalogRef.X</types>` через UUID-scan), child URIs (`Right.objectAttribute` через `Catalog.X.StandardAttribute.Y`), ссылки в роле через path-fallback.
- **Запись**: единый диспетчер `edit_metadata` с 90 операциями. Создание/удаление любых top-объектов, реквизиты, ТЧ, формы (через EDT `IFormGenerator` — тот же путь, что мастер «Добавить форму»), элементы форм, обработчики событий **с авто-генерацией BSL-заглушек** в нужной директиве, права, подписки, defined types, XDTO-схемы, предопределённые элементы каталогов и планов, командный интерфейс и начальная страница (`get/setCommandInterface`, `get/setHomePageWorkArea`), макеты (`getTemplateInfo`, `addTemplateDrawing`, `ColumnsArea`, `columnsSet`). `removeObject` синхронно чистит и `.mdo`, и папку объекта на диске.
- **Заимствование и обслуживание расширений** через EDT `IModelObjectAdopter`: `adoptObject`, `adoptChild`, `adoptModule`, `adoptStatus`, `adoptUpdate`, `setExtensionObjectMapping`, `addExtensionMethodInterceptor`, `extensionDiff`.
- **Headless обновление ИБ** (`sync_database`) — без модального диалога «Обновить конфигурацию?», тот же `IApplicationManager.update` что EDT, плюс resolve `ACTIVE_SHELL` через `Display.syncExec`.
- **YAxUnit-цикл**: `run_yaxunit` + `get_yaxunit_report` как отдельные tools — фоновый процесс не прерывается HTTP-таймаутом MCP-клиента, агент стартует тест в `wait_seconds=0` и потом отдельно ждёт отчёт. Авто-`sync_database` перед launch'ем подавляет модалку. Нормализация имени расширения (EDT-проект → `Configuration.name`).
- **Отладка** через стандартный Eclipse Debug API: BP с условием/hitCount, `getState`/`getVariables`/`evaluate`, `stepOver`/`stepInto`/`stepReturn`/`resume`/`suspend`/`terminate`. То же ядро, что использует UI EDT — yaxunit-target виден.
- **Диагностика и визуализация**: `validate_form_model` — мгновенная проверка модели управляемой формы и `Form.form`; `get_check_description` — офлайн-описание проверки EDT-валидации по `checkId` (стандарты 1С, код наружу не уходит); `get_event_log` — чтение журнала регистрации файловой ИБ (ошибки рантайма после `run_yaxunit`, без запуска базы); `get_form_screenshot` (`showElement`, `refresh`) — PNG-рендер формы из WYSIWYG-редактора; `get_template_screenshot` — PNG-рендер табличных макетов (`SpreadsheetDocument`); `edt_dialog` — просмотр и безопасное нажатие кнопок модальных диалогов EDT; `refresh_workspace` — подхват внешних изменений диска (после `git checkout` через shell).
- **Конфигурации на обычных формах**: EDT неуправляемую форму в модель не поднимает — и раскладка, и модуль лежат в бинарном `Form.oform`. Модули читаются, ищутся и правятся (текст извлекается из контейнера и записывается обратно, с запретом менять состав процедур — обработчики привязаны по имени в раскладке), а инструменты, которые такие формы не покрывают, говорят об этом блоком `coverage` вместо молчаливого нуля. На конфигурации эпохи 8.2 это половина кода. Цикл работы — [ordinary-forms.md](ordinary-forms.md).
- **Защита ПДн**: опциональный output-фильтр — перед отправкой агенту содержимое прогоняется через набор правил, персональные данные заменяются на маску/коррелируемый псевдоним (включается флагом в настройках плагина).

## Что характеризует подход

- **Видит несохранённые правки EDT** через `IBmTransaction` read/readonly — открытый редактор с грязным буфером отдаёт актуальный AST/BM-граф, а не диск.
- **Не пишет XML руками.** `edit_metadata` идёт через `MdClassFactory` + `IBmTransaction.attachTopObject` + `IModelObjectFactory.fillDefaultReferences`, формы — через `IFormGenerator` + `IFormFieldGenerator`, права — `RightsFactory` + donor-pattern. `IBmModelManager.forceExport` синхронно пишет `.mdo`.
- **Поддерживает Extension- и External-проекты**: `withProject`/`withProjectWritable` API в `MetadataAccess` принимает `IConfigurationProject`, `IExtensionProject` и `IExternalObjectProject`. Операции `edit_metadata` работают над конфигурациями и расширениями (примитивные типы в реквизитах расширения резолвятся через базовый проект), а макеты, СКД и обзорные инструменты поддерживают и проекты внешних обработок/отчётов (`ExternalObjectProject`).
- **Workspace-wide find_object_references**: сканирует все открытые cf+cfe-проекты, dedupe по `projectName::sourceUri::feature`, каждая ссылка несёт `projectName`+`filePath`.
- **Замечания от пользователей пишутся в `feedback/`** прямо в репо и закрываются точечными правками — см. историю в `git log feedback/`.

## Полный AI-цикл

```
get_validation_errors        // что плохо
  → edit_metadata             // правка метаданных
  → write Module.bsl          // (правит сам агент через свои file-tools)
  → rebuild_project           // компиляция + проверка
  → sync_database             // обновить ИБ headless
  → run_yaxunit               // запуск тестов в фоне
  → get_yaxunit_report        // ждём отчёт без HTTP-таймаута
  → addBreakpoint + ...       // отладка по найденным проблемам
  → терминальный коммит
```

Каждый шаг не блокирует agent-loop модальными диалогами EDT/1С-Платформы.

## Установка

См. [README.md](../README.md) → разделы «Установка» и «Подключение AI-агента». Подключается в `.mcp.json` проекта как `http://127.0.0.1:6868/mcp` — запись делает кнопка на странице настроек плагина, вручную порт переносить не нужно. Health: `curl http://127.0.0.1:6868/health` → `{"status":"ok","tools":50,"workspace":"…","projects":[…]}` — поля `workspace` / `projects` называют, какой именно EDT отвечает на порту.

## Когда не подходит

- **Headless / CI / удалённая разработка без открытого EDT** — сервер живёт внутри Eclipse-процесса, без UI нет `ACTIVE_SHELL` для `IApplicationManager.update`.
- **Отладка curl→HTTP-сервиса основной конфы** — платформенный лимит 1С (rphost видит модули только расширений), не наша проблема.
- **Активное редактирование BSL-кода методов** — мы умеем читать модули, искать в коде, находить ссылки, добавлять заглушки обработчиков, дописывать процедуры из EventSubscription/Form handlers. **Тело уже существующего метода** — пишет сам агент через свои file-tools или другой MCP (Edit/Write на `.bsl`).
