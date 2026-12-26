![Медведь с ноутбуком под созвездием в форме веток Git](artbear.svg)

# Артур Аюханов

Я технический директор [Инфостарта](https://infostart.ru/lab/about/) и разработчик инструментов для 1С и OneScript. Автоматизирую тестирование с 2003 года.

## От ревью до правила

Зачем печатной форме отключать безопасный режим, если она только читает данные из базы? Во время [ревью более 1500 решений](https://infostart.ru/1c/articles/2085824/) я не раз задавал этот вопрос.

Чтобы находить такие места автоматически, я [добавил в BSL Language Server](https://github.com/1c-syntax/bsl-language-server/pull/3109) диагностику [`DisableSafeMode`](https://1c-syntax.github.io/bsl-language-server/diagnostics/DisableSafeMode/).

## Инструменты

- **[vanessa-runner](https://github.com/vanessa-opensource/vanessa-runner)** собирает конфигурацию, обновляет базу и запускает тесты в CI.
- **[Vanessa-ADD](https://github.com/vanessa-opensource/add)** проверяет, открываются ли формы 1С, и выполняет сценарии на Gherkin.
- **[1BDD](https://github.com/artbear/1bdd)** запускает тесты для OneScript. Вот [как проверить вывод команды и код возврата](https://github.com/artbear/1bdd/blob/develop/features/lib/ВыполнениеКоманд.feature).
- **[Плагин для BB](https://github.com/artbear/bb-plugin-cursor-hermes-ai)** пишет сообщения к коммитам с помощью Cursor или Hermes AI.

[Мой доклад о DevOps в 1С](https://www.youtube.com/watch?v=BkKlYIDYB9U) · [Подборка инструментов awesome-1c](https://github.com/artbear/awesome-1c)
