> Размытие фона, точная скруглённая обрезка и анимированные картинки.

**На этой странице:** [Размытие фона (backdrop-blur)](#размытие-фона-backdrop-blur) · [Точная скруглённая обрезка (clip-rounded)](#точная-скруглённая-обрезка-clip-rounded) · [Анимированный GIF (render.Gif, widget.AnimatedImage)](#анимированный-gif-rendergif-widgetanimatedimage)

## Размытие фона (`backdrop-blur`)

`Styles.BACKDROP_BLUR` (радиус в пикселях, анимируется) размывает то, что уже нарисовано под элементом;
поверх рисуются фон, рамка и дети, поэтому полупрозрачный фон даёт «стекло».

```java
card.style(b -> b
        .set(Styles.BACKDROP_BLUR, 8f)
        .set(Styles.BACKGROUND, Brush.solid(0x30FFFFFF))
        .set(Styles.RADIUS, Radii.all(12)));
```

```css
.glass { backdrop-blur: 8; }                 /* или */
.glass { backdrop-filter: blur(8px); }       /* none — выключить */
```

Холст: `Canvas.drawBackdropBlur(x, y, w, h, radii, radius)` и `supportsBackdropBlur()`. Бэкенд, который
умеет копировать кадр, переопределяет у `AbstractCanvas` хук `captureBackdrop(radius)` — размытая копия всего
кадра (UV (0,0) — левый верхний угол экрана); ядро вырезает из неё фигуру элемента. В игре кадр копируется
в свой буфер и размывается ванильной цепочкой `minecraft:shaders/post/blur.json` (в 1.21.1 радиус передаётся
в шейдер, в 1.20.1 он фиксирован в файле цепочки). Если копирования нет или что-то сломалось, рисуется матовая
подложка `Canvas.frostedFallback`: светлый вертикальный градиент, прозрачность которого растёт с радиусом,
и блик сверху. Ничего не ломается и в тестах, и на чужих бэкендах.

## Точная скруглённая обрезка (`clip-rounded`)

`Styles.CLIP_ROUNDED` вместе с `Styles.RADIUS` обрезает детей по скруглению, а не по прямоугольнику. Работает
у любого элемента, который обрезает детей (`setClipChildren(true)`), в том числе у `ScrollPanel`; у `Image`
то же свойство включает точную маску вместо нарезки текстуры полосами.

```java
new ScrollPanel(list).style(b -> b.set(Styles.RADIUS, Radii.all(14)).set(Styles.CLIP_ROUNDED, true));
```

Холст: `clipRoundRect(x, y, w, h, radii)`; по умолчанию — обычный `clipRect`, `supportsRoundClip()` говорит,
есть ли точная маска. `AbstractCanvas` делает её без трафарета: перед детьми снимает копию кадра
(`captureSnapshot(slot)`), а на парном `restore()` закрашивает из неё четыре угла за дугой веерами
треугольников. Одновременно открыто не больше `snapshotSlots()` скруглённых клипов (в игре — 8); глубже —
прямоугольная обрезка. Цена — одна копия кадра на каждый такой элемент в кадре.

## Анимированный GIF (`render.Gif`, `widget.AnimatedImage`)

`Images.fromBytes/fromFile/fromResource` для GIF из нескольких кадров возвращают `AnimatedTexture`: кадры
читает `javax.imageio` (с учётом способов смены кадра), каждый кадр загружается через
`Platform.createTexture` под ключом `<ключ>/<номер>`. Задержки берутся из файла (0–10 мс считаются как 100 мс,
как в браузерах), число повторов — из блока NETSCAPE (нет блока — один проход). Обычный `Image` проигрывает
такую текстуру сам. `AnimatedImage` даёт управление:

```java
AnimatedImage gif = AnimatedImage.resource("mymod:textures/gui/loading.gif")
        .size(48, 48)
        .loop(AnimatedImage.Loop.FOREVER)   // AS_FILE — как в файле, ONCE — один раз
        .speed(1.5f)
        .onFrame(i -> ...);
gif.pause(); gif.seek(0); gif.play();
```

`Gif.encode(frames, delayMs, loopCount)` собирает GIF из `Images.Pixels` (удобно для тестов и картинок,
нарисованных кодом), `Gif.decode(bytes)` отдаёт кадры без загрузки текстур. Ограничения: не больше 512 кадров
и разумного общего числа пикселей.

**Видео не поддерживается.** В ядре нет декодера видео (`javax.imageio` его не умеет), а FFmpeg/JavaCV —
это десятки мегабайт нативных библиотек под каждую платформу, что для библиотеки интерфейса слишком тяжело.
Короткую анимацию лучше сохранить GIF-ом или набором кадров.

---

← [[Эффекты|Эффекты]] · [[Главная|Home]] · [[HTML и CSS|HTML-и-CSS]] →
