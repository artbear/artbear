![Медведь с ноутбуком под созвездием в форме веток Git](artbear.svg)

# Артур Аюханов

Я технический директор [Инфостарта](https://infostart.ru/lab/about/) и разработчик инструментов для 1С и OneScript. Автоматизирую тестирование с 2003 года.

## Статический анализ кода 1С

Для [BSL Language Server](https://github.com/1c-syntax/bsl-language-server) я написал **[28 правил](BSL-LS.md)**. Из них **25** уже вошли в проект, ещё **3** — в открытых PR.

Зачем печатной форме отключать безопасный режим, если она только читает данные из базы? Во время [ревью более 1500 решений](https://infostart.ru/1c/articles/2085824/) я не раз задавал этот вопрос. Чтобы находить такие вызовы автоматически, я [написал правило `DisableSafeMode`](https://github.com/1c-syntax/bsl-language-server/pull/3109).

[Мои открытые PR в BSL LS](https://github.com/1c-syntax/bsl-language-server/pulls?q=is%3Apr+is%3Aopen+author%3Aartbear) · [Закрытые PR](https://github.com/1c-syntax/bsl-language-server/pulls?q=is%3Apr+is%3Aclosed+author%3Aartbear)

## Инструменты для 1С и OneScript

- **[vanessa-runner](https://github.com/vanessa-opensource/vanessa-runner)** собирает конфигурацию, обновляет базу и запускает тесты в CI.
- **[Vanessa-ADD](https://github.com/vanessa-opensource/add)** проверяет, открываются ли формы 1С, и выполняет сценарии на Gherkin.
- **[1BDD](https://github.com/artbear/1bdd)** запускает тесты для OneScript. Вот [как проверить вывод команды и код возврата](https://github.com/artbear/1bdd/blob/develop/features/lib/ВыполнениеКоманд.feature).

[Мой доклад о DevOps в 1С](https://www.youtube.com/watch?v=BkKlYIDYB9U) · [Подборка инструментов awesome-1c](https://github.com/artbear/awesome-1c)

## BB и ИИ-агенты

Активно развиваю агентную разработку на базе [BB](https://github.com/get-bb/bb). Написал [Ctrl+Send](https://github.com/artbear/bb-plugin-ctrl-enter-send "Ctrl+Enter Send"), [Thread Activity](https://github.com/artbear/bb-plugin-thread-activity), [Archive Save](https://github.com/artbear/bb-plugin-archive-save) и ещё несколько плагинов.

[Открытые репозитории моих плагинов для BB](https://github.com/artbear?tab=repositories&q=bb-plugin-&type=source)
