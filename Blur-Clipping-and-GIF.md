> Backdrop blur, exact rounded clipping and animated images.

**On this page:** [Backdrop blur (backdrop-blur)](#backdrop-blur-backdrop-blur) · [Exact rounded clipping (clip-rounded)](#exact-rounded-clipping-clip-rounded) · [Animated GIF (render.Gif, widget.AnimatedImage)](#animated-gif-rendergif-widgetanimatedimage)

## Backdrop blur (`backdrop-blur`)

`Styles.BACKDROP_BLUR` (radius in pixels, animatable) blurs what is already drawn under the element; the background,
border and children are drawn on top, so a translucent background gives a "glass" look.

```java
card.style(b -> b
        .set(Styles.BACKDROP_BLUR, 8f)
        .set(Styles.BACKGROUND, Brush.solid(0x30FFFFFF))
        .set(Styles.RADIUS, Radii.all(12)));
```

```css
.glass { backdrop-blur: 8; }                 /* or */
.glass { backdrop-filter: blur(8px); }       /* none turns it off */
```

Canvas: `Canvas.drawBackdropBlur(x, y, w, h, radii, radius)` and `supportsBackdropBlur()`. A backend that can copy
the frame overrides the `AbstractCanvas` hook `captureBackdrop(radius)`, a blurred copy of the whole frame (UV (0,0)
is the top-left of the screen); the core cuts the element's shape out of it. In game the frame is copied into its own
buffer and blurred with the vanilla `minecraft:shaders/post/blur.json` chain (in 1.21.1 the radius is passed to the
shader, in 1.20.1 it is fixed in the chain file). If copying isn't available or something fails, a frosted fallback
`Canvas.frostedFallback` is drawn: a light vertical gradient whose opacity grows with the radius, and a highlight on
top. Nothing breaks, in tests or on other backends.

## Exact rounded clipping (`clip-rounded`)

`Styles.CLIP_ROUNDED` together with `Styles.RADIUS` clips children to the rounded shape instead of a rectangle. It
works on any element that clips its children (`setClipChildren(true)`), including `ScrollPanel`; on `Image` the same
property turns on an exact mask instead of slicing the texture into strips.

```java
new ScrollPanel(list).style(b -> b.set(Styles.RADIUS, Radii.all(14)).set(Styles.CLIP_ROUNDED, true));
```

Canvas: `clipRoundRect(x, y, w, h, radii)`; by default it is a plain `clipRect`, and `supportsRoundClip()` says
whether an exact mask is available. `AbstractCanvas` does it without a stencil: before the children it takes a copy
of the frame (`captureSnapshot(slot)`), and on the matching `restore()` it repaints the four corners outside the arc
from it with triangle fans. At most `snapshotSlots()` rounded clips can be open at once (8 in game); deeper ones fall
back to rectangular clipping. The cost is one frame copy per such element per frame.

## Animated GIF (`render.Gif`, `widget.AnimatedImage`)

For multi-frame GIFs, `Images.fromBytes/fromFile/fromResource` return an `AnimatedTexture`: frames are read by
`javax.imageio` (respecting frame disposal), each frame is uploaded via `Platform.createTexture` under the key
`<key>/<number>`. Delays come from the file (0–10 ms count as 100 ms, like in browsers), the loop count from the
NETSCAPE block (no block means one pass). A regular `Image` plays such a texture by itself. `AnimatedImage` gives
control:

```java
AnimatedImage gif = AnimatedImage.resource("mymod:textures/gui/loading.gif")
        .size(48, 48)
        .loop(AnimatedImage.Loop.FOREVER)   // AS_FILE as in the file, ONCE a single pass
        .speed(1.5f)
        .onFrame(i -> ...);
gif.pause(); gif.seek(0); gif.play();
```

`Gif.encode(frames, delayMs, loopCount)` builds a GIF from `Images.Pixels` (handy for tests and images drawn by
code), `Gif.decode(bytes)` returns frames without uploading textures. Limits: at most 512 frames and a reasonable
total pixel count.

**Video is not supported.** The core has no video decoder (`javax.imageio` can't do it), and FFmpeg/JavaCV means
tens of megabytes of native libraries per platform, which is too heavy for a UI library. Save a short animation as
a GIF or a set of frames instead.

---

← [[Effects|Effects]] · [[English home|English]] · [[HTML and CSS|HTML-and-CSS]] →
