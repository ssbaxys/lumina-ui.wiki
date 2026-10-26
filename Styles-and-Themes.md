> Widget styles, states, themes and tokens.

**On this page:** [Style properties](#style-properties) · [Themes and tokens](#themes-and-tokens) · [Smooth theme changes and auto-switching (theme.ThemeTransition, theme.ThemeSchedule)](#smooth-theme-changes-and-auto-switching-themethemetransition-themethemeschedule) · [Theme as CSS (markup.ThemeCss)](#theme-as-css-markupthemecss) · [Theme editor (widget.ThemeEditor)](#theme-editor-widgetthemeeditor)

A style is a set of typed properties (`StyleKey`) plus variants for states. The theme stores styles per class, and a
widget's inline style is applied on top.

```java
button.style(s -> s
        .set(Styles.BACKGROUND, Brush.vertical(0xFF3A7BFF, 0xFF2456C8))
        .set(Styles.RADIUS, Radii.all(8))
        .set(Styles.SHADOW, Shadow.of(2, 8, 0x80000000))
        .hovered(h -> h.set(Styles.SCALE, 1.05f).set(Styles.GLOW, Shadow.of(0, 10, 0x805B8CFF)))
        .pressed(p -> p.set(Styles.SCALE, 0.97f))
        .set(Styles.TRANSITION, Transition.of(0.2f, Easing.OUT_CUBIC)));
```

Themes: `Theme.dark()`, `Theme.light()`, `ModernTheme.dark(accent)`, `ModernTheme.light()`,
`AccessibleThemes.highContrastDark()`. Pass a theme to `new UiRoot(content, theme)` or switch it at runtime with
`root.setTheme(...)` (smoothly with `ThemeTransition`).

Tokens recolor the whole UI in one line:

```java
Theme theme = ModernTheme.dark();
theme.set(Tokens.ACCENT, 0xFFF0506E);   // accent color
theme.set(Tokens.CORNER, 4f);           // corner radius
theme.set(Tokens.MOTION, 0f);           // turn off transition animations
theme.edit("button", b -> b.set(Styles.BORDER_WIDTH, 1f));   // extend a class style
```

## Style properties

Extra keys in `Styles`:

| Key | What it does |
|---|---|
| `BORDER_BRUSH` | Gradient border (overrides `BORDER_COLOR`) |
| `GLOW` | Glow (a shadow with additive blending) |
| `OUTLINE` | An outline outside the element with a gap: `new Outline(width, gap, color)` |
| `FOREGROUND` | A brush drawn over the children (dimming, highlight) |
| `TRANSLATE_X`, `TRANSLATE_Y` | Offset without affecting layout |
| `SCALE_X`, `SCALE_Y` | Per-axis scale (combined with `SCALE`) |
| `FONT_SCALE` | Text scale; inherited and affects layout |
| `BLEND` | Blend mode of the element and its children |

## Themes and tokens

A theme stores class styles and **token** values (`ThemeVar`). Styles refer to tokens instead of numbers:

```java
theme.put("card", Style.builder()
        .bind(Styles.BORDER_COLOR, Tokens.ACCENT)                                   // as is
        .bind(Styles.RADIUS, Tokens.CORNER, Radii::all)                              // with a conversion
        .fromTheme(Styles.BACKGROUND, t -> Brush.vertical(t.get(Tokens.SURFACE), t.get(Tokens.SURFACE_ALT)))
        .build());

theme.set(Tokens.ACCENT, 0xFFF0506E);   // the whole UI smoothly changes color
theme.set(Tokens.CORNER, 4f);           // all corners get smaller
theme.set(Tokens.MOTION, 0f);           // turn off transition animations (or 2f for half speed)
```

Built-in tokens: `ACCENT`, `TEXT`, `SURFACE`, `SURFACE_ALT`, `BORDER`, `SHADOW`, `WELL`, `CORNER`, `MOTION`.
Create your own like this: `ThemeVar.of("brand", Integer.class, 0xFF00FF00)`.

More:
- Several classes separated by spaces: `styleClass("button danger pill")`. Classes are applied in order.
- `theme.edit("button", b -> ...)` extends a class style, and `theme.copy()` makes an independent copy of a theme.
- Each property can have its own transition:
  `Transition.of(0.2f).key(Styles.SCALE, 0.5f, Easing.OUT_ELASTIC).key(Styles.RADIUS, 0.3f, Easing.OUT_CUBIC, 0.4f).instant(Styles.BORDER_WIDTH)`.

## Smooth theme changes and auto-switching (`theme.ThemeTransition`, `theme.ThemeSchedule`)

`ThemeTransition.to(root, target, 0.8f)` gives the root a working copy and smoothly moves the tokens to the target
theme (colors blend in OKLAB). With reduced motion the change is instant.

`ThemeSchedule` picks a theme by time of day (ticks 0–24000) or by biome and switches it smoothly:

```java
ThemeSchedule.byWorldTime()
        .at(0f, Theme.light())
        .at(12500f, Theme.dark())
        .blend(1000f)              // blending before each switch
        .build()
        .transition(1.2f)
        .attach(root);             // Subscription; close() stops it

ThemeSchedule.byWorldBiome()
        .when("minecraft:desert", desertTheme)
        .when(ThemeSchedule.contains("snow"), snowTheme)
        .otherwise(Theme.dark())
        .build()
        .decorate(t -> SoundTheme.SOFT.applyTo(t))  // applied on top of each chosen theme
        .attach(root);
```

Time and biome come from `platform.WorldInfo`: `timeOfDay()` uses `Platform.dayTime()` (world time in game) and the
system clock without a world; `biome()` uses `Platform.biomeId()`. For tests and examples you can pass your own
sources: `ThemeSchedule.byTime(() -> slider.value().peek())`.

## Theme as CSS (`markup.ThemeCss`)

`ThemeCss.export(theme, "dark")` writes a theme as CSS relative to a base theme: `:root` holds all tokens
(`--accent`, `--surface`, `--motion`...) and `--lumina-base: dark`, followed by class rules. For classes that exist
in the base, only values set as numbers and different from the base are written; token bindings (`bind`) stay in the
base and follow the tokens again after loading. Classes missing from the base are saved in full (bindings as
computed values). States are `:hover`, `:active`, `:focus`, `:disabled`, `:checked`, modifiers are `button.primary`.
Whatever CSS can't express (custom state bits, non-standard values) goes into the file as a comment.

```java
String css = ThemeCss.export(theme, "dark");
Theme back = ThemeCss.load(css);          // base from --lumina-base, then the rules
ThemeCss.save("my-theme", theme, "dark"); // <dataDirectory>/themes/my-theme.css
Theme mine = ThemeCss.loadFile("my-theme");
List<String> all = ThemeCss.savedThemes();
```

Bases: `dark`, `light`, `modern-dark`, `modern-light`, `high-contrast-dark`, `high-contrast-light`; your own with
`ThemeCss.registerBase(name, factory)`. `export(theme)` without a base name compares against the dark theme and
doesn't write a base. Limitation: the order of variants within one class comes from the CSS when loading, so rare
state combinations (hover+focus on overlapping variants) may resolve differently than in the original theme.
Files are read and written via `Platform.readFile/writeFile` inside `Platform.dataDirectory()`
(`config/luminaui` by default); absolute paths and `..` are rejected. Prefer Latin file names.

## Theme editor (`widget.ThemeEditor`)

Accent, text and surface colors, corner radius and animation speed; it changes its root's theme immediately.
Buttons: Export (file `fileName(...)` + clipboard), Import, From clipboard, Reset.

```java
new ThemeEditor().fileName("my-theme.css").baseName("dark").onLoad(t -> ...);
```

---

← [[Layout|Layout]] · [[English home|English]] · [[Colors and Gradients|Colors-and-Gradients]] →
