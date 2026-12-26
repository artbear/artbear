# Мои правила для BSL Language Server

На 26 декабря 2026 года я написал **28 правил**. Из них **25** вошли в [основную ветку проекта](https://github.com/1c-syntax/bsl-language-server/tree/develop/docs/diagnostics), ещё **3** предложил в [открытых PR](https://github.com/1c-syntax/bsl-language-server/pulls?q=is%3Apr+is%3Aopen+author%3Aartbear). Доработки существующих правил в этот подсчёт не включал.

## Три правила в открытых PR

| Что находит правило | Мой PR |
| --- | --- |
| Параметр запроса, которому не задали значение | [#1882](https://github.com/1c-syntax/bsl-language-server/pull/1882) |
| Значение переменной, которое теряется до первого чтения | [#2814](https://github.com/1c-syntax/bsl-language-server/pull/2814) |
| Отключение всех проверок модуля комментарием `// BSLLS-off` | [#3075](https://github.com/1c-syntax/bsl-language-server/pull/3075) |

## 25 правил в проекте

### Безопасность и доступ к ресурсам

| Правило | Мой PR |
| --- | --- |
| [Отключение безопасного режима](https://1c-syntax.github.io/bsl-language-server/diagnostics/DisableSafeMode/) | [#3109](https://github.com/1c-syntax/bsl-language-server/pull/3109) |
| [Переход в привилегированный режим](https://1c-syntax.github.io/bsl-language-server/diagnostics/SetPrivilegedMode/) | [#3004](https://github.com/1c-syntax/bsl-language-server/pull/3004) |
| [Вызовы методов привилегированных модулей](https://1c-syntax.github.io/bsl-language-server/diagnostics/PrivilegedModuleMethodCall/) | [#3172](https://github.com/1c-syntax/bsl-language-server/pull/3172) |
| [Доступ к файловой системе](https://1c-syntax.github.io/bsl-language-server/diagnostics/FileSystemAccess/) | [#3117](https://github.com/1c-syntax/bsl-language-server/pull/3117) |
| [Запуск внешних приложений](https://1c-syntax.github.io/bsl-language-server/diagnostics/ExternalAppStarting/) | [#3115](https://github.com/1c-syntax/bsl-language-server/pull/3115) |
| [Обращения к интернет-ресурсам](https://1c-syntax.github.io/bsl-language-server/diagnostics/InternetAccess/) | [#3084](https://github.com/1c-syntax/bsl-language-server/pull/3084) |
| [Модули, защищённые паролем](https://1c-syntax.github.io/bsl-language-server/diagnostics/ProtectedModule/) | [#3081](https://github.com/1c-syntax/bsl-language-server/pull/3081) |

Для `ProtectedModule` я [написал первую версию](https://github.com/1c-syntax/bsl-language-server/commit/0d5c79b78865a39301aca624de1adc812a7d370e). После доработки она вошла в проект через [#3408](https://github.com/1c-syntax/bsl-language-server/pull/3408).

### Запросы

| Правило | Мой PR |
| --- | --- |
| [Обращение к несуществующим метаданным в запросе](https://1c-syntax.github.io/bsl-language-server/diagnostics/QueryToMissingMetadata/) | [#1823](https://github.com/1c-syntax/bsl-language-server/pull/1823) |
| [Поля присоединённых таблиц без проверки на `NULL`](https://1c-syntax.github.io/bsl-language-server/diagnostics/FieldsFromJoinsWithoutIsNull/) | [#1650](https://github.com/1c-syntax/bsl-language-server/pull/1650) |
| [Условие `ИЛИ` в секции `ГДЕ`](https://1c-syntax.github.io/bsl-language-server/diagnostics/LogicalOrInTheWhereSectionOfQuery/) | [#1562](https://github.com/1c-syntax/bsl-language-server/pull/1562) |
| [Обращение к виртуальной таблице без параметров](https://1c-syntax.github.io/bsl-language-server/diagnostics/VirtualTableCallWithoutParameters/) | [#1556](https://github.com/1c-syntax/bsl-language-server/pull/1556) |

### Метаданные, формы и обработчики

| Правило | Мой PR |
| --- | --- |
| [Запрет незаполненных значений у измерений регистров](https://1c-syntax.github.io/bsl-language-server/diagnostics/DenyIncompleteValues/) | [#2976](https://github.com/1c-syntax/bsl-language-server/pull/2976) |
| [Поля формы без пути к данным](https://1c-syntax.github.io/bsl-language-server/diagnostics/WrongDataPathForFormElements/) | [#1831](https://github.com/1c-syntax/bsl-language-server/pull/1831) |
| [Проверка обработчика регламентного задания](https://1c-syntax.github.io/bsl-language-server/diagnostics/ScheduledJobHandler/) | [#2862](https://github.com/1c-syntax/bsl-language-server/pull/2862) |
| [Ошибки в настройке обработчика метода HTTP-сервиса](https://1c-syntax.github.io/bsl-language-server/diagnostics/WrongHttpServiceHandler/) | [#1792](https://github.com/1c-syntax/bsl-language-server/pull/1792) |
| [Ошибки в настройке обработчика операции веб-сервиса](https://1c-syntax.github.io/bsl-language-server/diagnostics/WrongWebServiceHandler/) | [#1792](https://github.com/1c-syntax/bsl-language-server/pull/1792) |

### Код на встроенном языке

| Правило | Мой PR |
| --- | --- |
| [Вызов отсутствующего или недоступного метода общего модуля](https://1c-syntax.github.io/bsl-language-server/diagnostics/MissingCommonModuleMethod/) | [#2827](https://github.com/1c-syntax/bsl-language-server/pull/2827) |
| [Передача параметров между клиентом и сервером](https://1c-syntax.github.io/bsl-language-server/diagnostics/TransferringParametersBetweenClientAndServer/) | [#2854](https://github.com/1c-syntax/bsl-language-server/pull/2854) |
| [Перезапись параметров метода](https://1c-syntax.github.io/bsl-language-server/diagnostics/RewriteMethodParameter/) | [#2810](https://github.com/1c-syntax/bsl-language-server/pull/2810) |
| [Повторное добавление значения в коллекцию](https://1c-syntax.github.io/bsl-language-server/diagnostics/DuplicatedInsertionIntoCollection/) | [#2789](https://github.com/1c-syntax/bsl-language-server/pull/2789) |
| [Код после асинхронного вызова](https://1c-syntax.github.io/bsl-language-server/diagnostics/CodeAfterAsyncCall/) | [#1791](https://github.com/1c-syntax/bsl-language-server/pull/1791) |
| [Данные, которые забыли удалить из временного хранилища](https://1c-syntax.github.io/bsl-language-server/diagnostics/MissingTempStorageDeletion/) | [#1578](https://github.com/1c-syntax/bsl-language-server/pull/1578) |
| [Ошибки при записи в журнал регистрации](https://1c-syntax.github.io/bsl-language-server/diagnostics/UsageWriteLogEvent/) | [#1574](https://github.com/1c-syntax/bsl-language-server/pull/1574) |
| [Ошибки при вызове `СтрШаблон`](https://1c-syntax.github.io/bsl-language-server/diagnostics/IncorrectUseOfStrTemplate/) | [#1567](https://github.com/1c-syntax/bsl-language-server/pull/1567) |
| [Несколько пустых строк подряд](https://1c-syntax.github.io/bsl-language-server/diagnostics/ConsecutiveEmptyLines/) | [#1030](https://github.com/1c-syntax/bsl-language-server/pull/1030) |
