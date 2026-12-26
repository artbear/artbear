# Мой вклад в BSL Language Server

К 26 декабря 2026 года я написал с нуля **28 правил** и [доработал 40 правил других авторов](#доработки-правил-других-авторов). В [основную ветку проекта](https://github.com/1c-syntax/bsl-language-server/tree/develop/docs/diagnostics) вошли **25** моих правил и изменения к **20** существующим.

**Мои PR** · [Всего 93](https://github.com/1c-syntax/bsl-language-server/pulls?q=is%3Apr+author%3Aartbear) · [Открыто 9](https://github.com/1c-syntax/bsl-language-server/pulls?q=is%3Apr+is%3Aopen+author%3Aartbear) · [Закрыто 84](https://github.com/1c-syntax/bsl-language-server/pulls?q=is%3Apr+is%3Aclosed+author%3Aartbear)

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

## Доработки правил других авторов

В своих PR я менял код, быстрые исправления или уровень важности **40 правил**. Каждое правило учитывал один раз, даже если дорабатывал его в нескольких PR. Правки только в документации, тестах и текстах сообщений в подсчёт не включал.

### Изменения приняты для 20 правил

- Расширил поиск магических чисел и дат в аргументах методов в [MagicNumber](https://github.com/1c-syntax/bsl-language-server/pull/3210) и [MagicDate](https://github.com/1c-syntax/bsl-language-server/pull/3207).
- Добавил проверку вызовов `НайтиПоНомеру` в [UsingFindElementByString](https://github.com/1c-syntax/bsl-language-server/pull/3192), поиск запрещённых слов в комментариях в [BadWords](https://github.com/1c-syntax/bsl-language-server/pull/3190) и проверку модулей объектов в [UnusedLocalMethod](https://github.com/1c-syntax/bsl-language-server/pull/3112).
- Исправил ложные срабатывания [IncorrectLineBreak](https://github.com/1c-syntax/bsl-language-server/pull/2860) и [RefOveruse](https://github.com/1c-syntax/bsl-language-server/pull/2825). В последнем также исправил [проверку табличных частей](https://github.com/1c-syntax/bsl-language-server/pull/2808) и [сбой при совпадении псевдонимов](https://github.com/1c-syntax/bsl-language-server/pull/2822).
- Изменил важность с Critical на Major в [UsingLikeInQuery](https://github.com/1c-syntax/bsl-language-server/pull/1783) и [IncorrectUseLikeInQuery](https://github.com/1c-syntax/bsl-language-server/pull/1785).
- Ускорил обработку строк в [UsingHardcodePath и UsingHardcodeSecretInformation](https://github.com/1c-syntax/bsl-language-server/pull/1569) и [UsingHardcodeNetworkAddress](https://github.com/1c-syntax/bsl-language-server/pull/1565).
- Оптимизировал [IsInRoleMethod](https://github.com/1c-syntax/bsl-language-server/pull/1261), [MissingSpace](https://github.com/1c-syntax/bsl-language-server/pull/1199), [InvalidCharacterInFile](https://github.com/1c-syntax/bsl-language-server/pull/1082) и [UsingServiceTag](https://github.com/1c-syntax/bsl-language-server/pull/1042).
- Доработал обработку директив компиляции в [FormDataToValue и SeveralCompilerDirectives](https://github.com/1c-syntax/bsl-language-server/pull/1198).
- Уточнил проверку условий в [UnsafeSafeModeMethodCall](https://github.com/1c-syntax/bsl-language-server/pull/1155) и исправил регулярное выражение в [TimeoutsInExternalResources](https://github.com/1c-syntax/bsl-language-server/pull/1094).

### Ещё 3 правила в открытых PR

- [ServerCallsInFormEvents](https://github.com/1c-syntax/bsl-language-server/pull/5059) — учёт контекстных серверных вызовов в событиях формы.
- [UnusedLocalVariable](https://github.com/1c-syntax/bsl-language-server/pull/5027) — поиск неиспользуемых переменных в модулях форм, объектов и наборов записей.
- [UsingObjectNotAvailableUnix](https://github.com/1c-syntax/bsl-language-server/pull/5010) — проверка вызовов `GetCOMObject`.

В [PR #5011](https://github.com/1c-syntax/bsl-language-server/pull/5011) я предложил ещё одну доработку `UsingFindElementByString`. Это правило уже учтено среди 20 выше.

### Для 17 правил PR закрыты без слияния

- [#1054](https://github.com/1c-syntax/bsl-language-server/pull/1054) — вынес общую логику быстрых исправлений. Из 11 правил в этом PR 9 учитываю здесь — `CanonicalSpellingKeywords`, `CommentedCode`, `DeprecatedTypeManagedForm`, `EmptyRegion`, `EmptyStatement`, `OneStatementPerLine`, `SemicolonPresence`, `SpaceAtStartComment` и `UsingThisForm`.
- [#2826](https://github.com/1c-syntax/bsl-language-server/pull/2826) — адаптировал к изменениям в mdclasses 5 правил других авторов — `ForbiddenMetadataName`, `MetadataObjectNameLength`, `RedundantAccessToObject`, `SameMetadataObjectAndChildNames` и `ServerSideExportFormMethod`.
- [#1564](https://github.com/1c-syntax/bsl-language-server/pull/1564) — добавил кеширование в `DeprecatedMethodCall`.
- [#1447](https://github.com/1c-syntax/bsl-language-server/pull/1447) — добавил исключение для метода БСП в `MissingTemporaryFileDeletion`.
- [#1117](https://github.com/1c-syntax/bsl-language-server/pull/1117) — изменил обработку директив компиляции в `UsingSynchronousCalls`.
