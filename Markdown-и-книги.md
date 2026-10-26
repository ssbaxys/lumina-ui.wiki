> Многострочный текст в Markdown, книги и подсветка кода.

```java
new Markdown(text)
        .onLink(url -> ...)                        // клик по ссылке
        .onTaskToggle((item, done) -> ...);        // клик по задаче «- [ ]»
Markdown.bound(signal);                            // текст из сигнала
```

Поддерживается:
- заголовки `#` и подчёркиванием;
- `**жирный**`, `*курсив*`, `~~зачёркнутый~~`, `++подчёркнутый++`, `==выделение==`, `` `код` ``;
- блоки кода, цитаты;
- вложенные маркированные и нумерованные списки, задачи;
- таблицы с выравниванием;
- ссылки и автоссылки;
- разделители, экранирование;
- иконки `![](item:minecraft:diamond)` и `![](texture:minecraft:textures/block/stone.png)`;
- подсветка блоков кода с языком: java, json, css, html и другие (см. «Данные, формы и книги»).

Текст переносится по ширине. Разбор выполняется один раз при смене текста, раскладка — при смене ширины.
Цвета берутся из стиля темы.

## Книга (`markdown.Book`)

Markdown, разбитый на страницы: разрыв — строка `<!-- page -->` или `\newpage`; что не влезло, само переносится на
следующую страницу (длинные абзацы режутся по словам).

```java
new Book(text);                                              // как книга Minecraft: текстура, «Страница 1 из 5», стрелки
new Book(text).look(Book.Look.MODERN).tableOfContents(true)  // разворот на карточке темы + оглавление первой страницей
        .width(Dim.px(340)).height(Dim.px(220));
book.page().set(4); book.next(); book.previous(); book.goTo(0); book.pageCount(); book.toc();
```

Листается стрелками, колесом, ←/→, PageUp/PageDown, Home/End, с анимацией переворота листа и звуком
`item.book.page_turn` (`sound(false)`, `flipDuration(0.3f)`). Оглавление собирается из заголовков `#` и `##`
(`tocLevel(3)`), его пункты — ссылки. Ссылки `[текст](#page:5)` и `[текст](#название-главы)` листают книгу,
остальные уходят в `onLink`. `spread(false)` — современная книга в одну страницу. Стили: `book` и `book.vanilla`.

## Подсветка кода (`markdown.SyntaxHighlighter`)

Блоки кода в `Markdown` и `Book` с языком подсвечиваются: `java`, `kotlin`, `javascript`/`js`/`ts`, `json`, `css`,
`html`/`xml`/`svg`. Разбор идёт один раз при раскладке, многострочные комментарии и текстовые блоки учитываются.
Цвета подбираются под тему (светлый или тёмный текст, акцент в ключевых словах); задать свои — токенами темы:

```java
theme.set(SyntaxHighlighter.STRING_COLOR, 0xFF98C379).set(SyntaxHighlighter.KEYWORD_COLOR, 0xFFC678DD);
SyntaxHighlighter.register((line, state, out) -> { out.span(0, line.length(), SyntaxHighlighter.COMMENT); return 0; },
        "mylang");                                     // свой язык: размечает строку, возвращает состояние
SyntaxHighlighter.highlight("java", code);             // куски строк с видами лексем
```

Пример всего раздела — страница витрины `DataToolsPage`.

---

← [[Формы|Формы]] · [[Главная|Home]] · [[Инвентарь и слоты|Инвентарь-и-слоты]] →
