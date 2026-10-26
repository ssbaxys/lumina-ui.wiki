> Entities, items and structures in 3D, block maps and world preview.

**On this page:** [Entities and items in 3D (preview.EntityView, preview.ItemView)](#entities-and-items-in-3d-previewentityview-previewitemview) · [3D structures](#3d-structures) · [Block maps](#block-maps)

## Entities and items in 3D (`preview.EntityView`, `preview.ItemView`)

`EntityView` draws a mob or the player the way the game does in the inventory screen: the model is fitted into the
widget feet down, rotates with the mouse with inertia, can spin by itself, zooms with the wheel (`zoomable(false)`
to not interfere with page scrolling), and with `followMouse(true)` looks at the cursor. The entity is created on
the client, one per type and appearance, so it is visible only in a world (empty in the main menu). `ItemView` is a
large 3D item: blocks are solid, everything else looks like a dropped item; a backend without rotation draws a flat
icon.

```java
new EntityView("minecraft:zombie").equip("mainhand", "minecraft:iron_sword").baby(true).autoRotate(true).size(64, 80);
EntityView.player().followMouse(true).size(110, 150);          // you, in your armor
new EntityView("minecraft:creeper").camera(-25, 10).zoom(1.5f); // yaw > 0 faces left, pitch > 0 is from above
new ItemView(Stack.of("minecraft:diamond_sword").withGlint(true)).autoRotate(40f).size(72, 72);
```

The common base is `SpinView`: `yaw/pitch/camera`, `pitchRange`, `autoRotate`, `zoom`, `interactive`, `zoomable`.
For your own widgets, `Canvas` has:

| Method | What it draws |
|---|---|
| `drawItem(id, x, y, size, glint)` | an item with enchantment glint |
| `drawItem3d(id, x, y, size, yaw, pitch, glint)` | a 3D item rotated around its center |
| `drawEntity(type, x, y, size, yaw, pitch, options)` | an entity fitted into a square; `Canvas.PLAYER` is the player |
| `drawPlayer(x, y, size, yaw, pitch, options)` | the same as `drawEntity(Canvas.PLAYER, …)` |

`EntityOptions`: head pose (`look(yaw, pitch)`), baby (`baby`) and equipment (`equip("head", id)`; slots are
`mainhand offhand head chest legs feet`). By default these `Canvas` methods draw nothing (or a flat icon), so a
custom backend doesn't have to support them.

In markup: the `<slot>`, `<entity>`, `<player>`, `<item-view>` tags (see [[HTML and CSS|HTML-and-CSS]]). An example of all
of it together is the `ItemsPage` page in the test mod.

## 3D structures

`BlockStructure` is a sparse 3D grid of blocks (y up), and `BlockModel` draws it: 45°/30° isometric by default,
`perspective(0.45f)` for real perspective (far is smaller than near), mouse rotation with inertia, wheel zoom,
auto-rotation. The model is fitted by its bounding sphere, so it keeps its size while rotating. Only exposed faces
are drawn (glass, leaves, water, fire and torches don't hide their neighbors), sorted far to near by face center,
with shading as in the game; top and bottom come from `_top`/`_bottom`/`_end` (`BlockTextures.top/bottom`). A face
without a texture is filled with a color derived from the block id.

```java
BlockStructure house = BlockStructure.fromLayers(Map.of('P', "minecraft:oak_planks", 'G', "minecraft:glass"),
        "PPP", "PPP",      // bottom layer: a line is a row along z, a character is x
        "---",
        "PGP", "P.P");     // next layer; '.' is air
house.fill(0, 2, 0, 2, 2, 1, "minecraft:spruce_planks");
BlockStructure wall = BlockStructure.extrude(blockMap, 3);   // 2D map → 3D
BlockModel model = new BlockModel(house).autoRotate(true).size(200, 200);
model.camera(30, 20).cutAbove(1).perspective(0.45f);         // camera angle, layer cut, perspective
BlockModel.drawBlockIcon(canvas, "minecraft:tnt", x, y, 16, time);  // a single isometric block
```

In markup: the `<structure>` tag (see [[HTML and CSS|HTML-and-CSS]]).

### Sharing structures as text

`encode()` turns a structure into a single string, like a schematic: format, size, corner, palette and blocks by
layer with run lengths (`3A` is three of the first palette block in a row, `.` is air, after 52 different blocks
`_Ab`). `BlockStructure.decode(text)` turns it back; spaces and line breaks inside the blocks don't matter, so the
string can be pasted from chat. `normalized()` moves the structure to (0, 0, 0).

```java
String text = house.encode();   // "lumina:1;3x2x2;0,0,0;minecraft:stone,minecraft:glass;4AB2A"
BlockStructure copy = BlockStructure.decode(text);
```

### World preview (`widget.StructurePreview`)

A 3D view of the blocks around the player: a box `radius` to the sides and `below`/`above` layers from the feet
(at most 48 per axis), read from the client world in chunks over several frames (`blocks.WorldCapture`, 8192 blocks
per frame by default, layer by layer from the bottom up). Air is not stored, unloaded chunks keep their previous
blocks and are re-read a second later, and only changes are written into the structure, so the model is rebuilt
only when the world really changed. On top there is a player marker with a view arrow. It is a `BlockModel`, so mouse
rotation, the wheel and `perspective(...)` work as usual; the model is fitted to the box (`frame`), not to the
blocks, and doesn't jump while the snapshot is still loading.

```java
StructurePreview preview = new StructurePreview()
        .radius(10).height(5, 9)          // 21×15×21 around the player
        .fallback(new DemoWorld(7))       // no world (main menu): a made-up world, the player walks in a circle
        .follow(true)                     // the box follows the player (moves every 2 blocks)
        .refreshInterval(2f)              // re-read every 2 s; 0 means only refresh()
        .onRefresh(() -> status.text("blocks: " + preview.structure().size()));
preview.perspective(0.4f).size(380, 250);
preview.peel(3);                          // remove the top 3 layers
preview.cutAtPlayer(true);                // cut at the player's head to look under the roof
preview.refresh();                        // re-read now and center the box on the player
String shared = preview.snapshot().encode();   // snapshot from the box corner as a string
```

The world comes from `Platform.worldBlocks()`, a `blocks.WorldBlocks` object (`blockAt(x, y, z)` → id, `null` is
air, `WorldBlocks.UNLOADED` means the chunk is not loaded; player position and rotation). The loaders read
`ClientLevel.getBlockState`, cache the id per block state and don't touch unloaded chunks (`hasChunk`). Your own
source: `source(() -> myWorld)`. A one-off snapshot without frames: `Platform.captureWorld(x0, y0, z0, x1, y1, z1)`
(structure from the minimum corner, also up to 48 per axis) or `WorldCapture.capture(world, ...)`.

In markup: the `<world-preview>` tag (see [[HTML and CSS|HTML-and-CSS]]).

## Block maps

`BlockMap` draws a 2D map (side view) made of game blocks. The texture is picked by block id from the game resources
(with resource packs): `minecraft:tnt` → `block/tnt_side`, `minecraft:water` → `block/water_still` tinted blue,
leaves and grass are tinted as in plains. Water, lava and fire animate at the speed from `.png.mcmeta`.

```java
BlockMap map = BlockMap.of(16,
        "....T....",
        "GGGGGGWWG",
        "DDDDDDDDD")
    .key('G', "minecraft:grass_block").key('D', "minecraft:dirt")
    .key('W', "minecraft:water").key('T', "minecraft:tnt");
map.set(4, 0, "minecraft:fire");          // place; null removes
map.fill(0, 2, 8, 2, "minecraft:stone");  // fill a rectangle
map.editable(brush).grid(true);           // editor: LMB places the brush block, RMB breaks
map.onChange((x, y, id) -> save());
String[] rows = map.toRows();             // back to rows + map.keyMap() for saving
```

A custom block look: `BlockTextures.register("mymod:crystal", TextureRef.of("mymod:textures/block/crystal.png"), 0xFFFFFFFF)`.
A block without a texture is drawn as its item icon. In markup: the `<blocks>` tag (see [[HTML and CSS|HTML-and-CSS]]).

---

← [[Container Screens|Container-Screens]] · [[English home|English]] · [[HUD Overlay|HUD-Overlay]] →
