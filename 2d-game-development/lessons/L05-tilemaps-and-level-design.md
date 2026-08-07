# L05 — Building Big Worlds Out of Small Squares

> **The tilemap is your game's memory-efficient city planner**: instead of drawing every building individually, you stamp a small catalog of reusable tiles onto a grid to assemble limitless worlds at minimal cost.

**Tier:** Intermediate  ·  **Lesson handle:** Author a small level in a tile editor (or engine tilemap), render it, and convert freely between a world pixel position and its grid cell.

---

## Intuition

Picture a classic mosaic floor. The artist didn't paint a custom piece of stone for every square centimeter — they cut a few hundred distinct tile shapes, then arranged and rearranged those shapes across the floor until the whole room was covered. The catalog of shapes is small. The finished floor can be enormous. Every square in the mosaic is just an index into that catalog: "position (4, 2) uses tile number 7."

Tilemaps work exactly the same way. You have a **tileset** — a single image chopped into a grid of small squares — and a **tilemap** — a 2D array where each cell stores a number saying which tile from the sheet goes there. The renderer reads the array, looks up the matching region in the tileset image, and blits it to screen at the right pixel position. That's the whole trick.

This design was born from hardware scarcity. In the 1980s, dedicated graphics chips on consoles like the NES and Game Boy could render background layers by hardware in this exact format because loading one small sheet and indexing into it cost almost nothing. Modern hardware has relaxed those constraints enormously, but the tilemap pattern survives and thrives because it remains genuinely efficient, supremely approachable for level designers, and naturally separable: you can change art without touching gameplay, or change collision rules without touching art.

A good mental image for the rest of this lesson: the tileset is your set of LEGO brick types. The tilemap is the instruction sheet saying which brick goes where. The rendered world is the finished model.

---

## What's Actually Happening

### The Tileset: One Image, Many Tiles

A tileset is typically a single PNG — sometimes called a **sprite sheet** or **tile sheet** — divided into a uniform grid. If each tile is 16×16 pixels and your sheet is 256×128 pixels, you get a 16×8 grid of 128 distinct tiles, numbered (conventionally) left-to-right, top-to-bottom starting at index 0 or 1 depending on the tool.

When the renderer needs to draw tile 23, it calculates:

```
column = 23 % sheet_width_in_tiles   // e.g. 23 % 16 = 7
row    = 23 / sheet_width_in_tiles   // e.g. 23 / 16 = 1  (integer division)
```

Then it copies the rectangle `(column * tile_width, row * tile_height, tile_width, tile_height)` from the sheet image onto the screen at the right position. This is just a rectangle blit, one of the cheapest GPU operations imaginable.

Because you're sampling a sub-region of one texture, the GPU's texture cache works efficiently — a whole level worth of background tiles may be rendered with a single texture bind, and modern batching can push tens of thousands of tiles per frame without breaking a sweat.

### The Tilemap: A 2D Array with Extra Metadata

At its core the tilemap is just this:

```
int tiles[ROWS][COLS];
```

Each integer is a tile index. Index 0 might mean "empty/air." Index 1 might mean "grass." Index 47 might mean "lava." The map is as large as you need — a 200×100 tilemap at 16×16 pixels per tile covers 3200×1600 pixels, more than big enough for a classic platformer level.

In practice, modern tools and engines store more than just the tile index per cell. A cell can also hold:

- **Flip flags** — render the tile mirrored horizontally, vertically, or rotated. A single symmetric tile can look like four variants for free.
- **Animation frames** — "this cell cycles through tiles 5, 6, 7 over 0.4 seconds."
- **User data / properties** — arbitrary key-value pairs the game logic reads ("damage_per_second": 10 for lava tiles).

### Tile Layers: Separating Visual and Logical Concerns

One of the smartest things you can do with a tilemap is split it into multiple stacked layers:

**Background layer** — purely decorative tiles that the player walks in front of. Clouds, distant mountains, wall murals. No collision. Rendered first (furthest from camera).

**Collision / gameplay layer** — the tiles that the physics and movement systems care about. Often kept as simple opaque blocks: solid or not solid. The art can match or be invisible in the editor, but this layer is the authoritative source of truth for "can the player be here."

**Foreground layer** — tiles that render in front of the player. Tree canopies, cave ceilings, interior awnings. Creates depth without 3D geometry.

**Object layer** — not tiles at all, but a list of named points or shapes placed in the same coordinate space. "Enemy spawn at (320, 80)." "Checkpoint at (640, 144)." "Chest at (256, 112) with item_id=42." This is how level designers communicate to the game where to put dynamic entities without hardcoding anything in source.

Separating concerns this way lets an artist redesign the visual layer without accidentally breaking collision, and lets a game programmer tweak the collision geometry without touching art.

```mermaid
graph TD
    BG["Background Layer<br/>(decorative, no collision)"] --> COL["Collision Layer<br/>(solid/not-solid, authoritative)"]
    COL --> PLAYER["Player Sprite<br/>(drawn between the layers)"]
    PLAYER --> FG["Foreground Layer<br/>(renders in front, e.g. tree canopy)"]
    OBJ["Object Layer<br/>(spawn points, triggers — not tiles)"] -.->|"read by game logic, never rendered as tiles"| PLAYER
```

**Draw order and gameplay authority are separate concerns — collision only ever comes from the collision layer, regardless of what's visually on top.**

### World Coordinates vs. Grid Coordinates

This is the conversion every tilemap user needs to have completely internalized.

**Grid coordinates** (also called tile coordinates or cell coordinates) identify a cell by its column and row. They are integers. `(col=3, row=2)` means the fourth column from the left, third row from the top.

**World coordinates** (also called pixel coordinates or world-space positions) are what your game engine actually uses to position things. They are continuous floating-point numbers. `(x=52.7, y=33.0)` means 52.7 pixels to the right and 33 pixels down from the world origin.

The conversion is dead simple, but you will mess it up under pressure if you haven't practiced it. Let `T` be tile size in pixels:

```
// World position → grid cell (floor division rounds toward top-left)
col = floor(world_x / T)
row = floor(world_y / T)

// Grid cell → world position of tile's top-left corner
world_x = col * T
world_y = row * T

// Grid cell → world position of tile's center
world_x = col * T + T / 2
world_y = row * T + T / 2
```

The critical operation is `floor` (not `round`, not `truncate`). At `world_x = 31.9` with `T = 32`, you're still in column 0 — you haven't crossed the boundary into column 1 yet. Floor gets this right; round would give you column 1 too early.

```mermaid
flowchart LR
    W["World Position (x, y)<br/>continuous float"] -->|"floor(x / T), floor(y / T)"| G["Grid Cell (col, row)<br/>integer"]
    G -->|"col * T, row * T"| WTL["World Position<br/>(tile's top-left corner)"]
    G -->|"col*T + T/2, row*T + T/2"| WC["World Position<br/>(tile's center)"]
```

**World→grid always floors (never rounds); grid→world is exact multiplication back, with an optional +T/2 to land on the tile's center instead of its corner.**

This conversion appears constantly: when the physics engine checks "which tile is the player standing on," when a pathfinding algorithm builds a grid, when a projectile checks "did I hit a solid tile," when a camera clamps to level bounds.

### Tile Size: The Hidden Design Parameter

Tile size is chosen once early in a project and almost never changed — changing it later requires redoing all your art and maps. The choice affects everything:

- **16×16 px** — classic console aesthetic, very chunky, works at low resolutions; collision granularity is coarse
- **32×32 px** — the modern indie sweet spot; gives enough detail for clean pixel art, fine enough for decent platformer collision
- **48×48 or 64×64 px** — used in top-down RPGs with large characters; collision granularity generous
- **Mixed sizes** — some engines (Godot, Unity) support placing tiles that are multiples of the base tile size; a rock that's 2×2 tiles gets a single tile ID

Smaller tiles give you finer geometry but cost more cells (and more draw calls if you're not batching). Bigger tiles feel faster to fill with content but can make collision feel blocky. Most 2D action games land at 16×16 or 32×32.

### The Tiled Editor

Tiled (mapeditor.org) is the de facto standard external tilemap editor. It is free, open-source, and produces output that most 2D engines can import directly or via plugins. Understanding Tiled is useful even if your engine has its own built-in tilemap tools, because the concepts map one-to-one.

In Tiled:

- You create a **Map** with a chosen tile size and layer count.
- You import one or more **Tilesets** from image files.
- You paint **Tile Layers** by picking tiles from the tileset palette and clicking or dragging on the canvas.
- You add **Object Layers** and place rectangles, points, polygons, or ellipses with arbitrary property bags.
- You can assign **Custom Properties** to tiles in the tileset (e.g., `solid: true`, `damage: 5`), which are inherited wherever that tile appears.
- You export to **TMX** (XML) or **JSON** format.

Engine-side, a TMX/JSON loader parses the file and hands your game a data structure you can query: "give me tile at (col, row) in layer 'collision'," "give me all objects named 'enemy_spawn'."

Godot, Phaser, libGDX, and many other frameworks ship TMX loaders out of the box. Unity historically lacked one (using its own Tilemap system instead), but Tiled JSON can be parsed manually or through community packages.

### Autotiling and Terrain Rules

Hand-placing every tile in a large level is tedious and error-prone. "Autotiling" (called **Terrain** in Tiled 1.x, and present in Godot's TileSet as Terrain Sets) solves this by looking at a tile's neighbors and choosing the correct variant automatically.

The classic example is a ground tile: the top-left corner piece, top-right corner piece, straight-top edge, interior fill, bottom edge, and so on. A naïve tileset has separate tiles for each variant. You paint the "ground" terrain, and the autotiler picks the right variant based on which adjacent cells are also ground. This turns what would be twenty minutes of fiddly edge work into a smooth drag across the canvas.

Autotiling typically uses a **bitmask** approach: each of the 8 neighbors is a bit (1 if same terrain, 0 if different). Some systems use only the 4 cardinal neighbors (16 combinations), some use all 8 (256 combinations). The tileset must be authored to cover all the combinations you'll actually use — usually a subset of the full 256.

You don't need to implement autotiling yourself at this stage. Know that it exists, understand why it helps, and use your editor's built-in version.

### Chunking: Tilemaps at Scale

A flat 2D array works perfectly for a level that fits in memory — say, 200×100 tiles is only 20,000 integers, trivially small. But open-world or procedurally generated games may have maps that are millions of tiles wide. Storing the entire thing as a flat array is impractical.

The solution is **chunking**: divide the world into fixed-size chunks (e.g., 16×16 or 32×32 tiles), store each chunk independently, and only load/render chunks near the camera. Chunks farther than a threshold get evicted from memory and saved to disk or regenerated on demand.

At this rung you don't need to implement chunking. But you should know it exists and why: if you find yourself wanting a level bigger than a few hundred tiles in any direction, chunking is the mechanism that makes it feasible without blowing your memory budget.

### Level Data Formats: TMX and JSON

**TMX** is Tiled's native XML format. It is verbose but human-readable. A tile layer stores its data as a comma-separated list of tile IDs (or base64-encoded, optionally gzip-compressed for large maps). Object layers store each object as an XML element with x, y, width, height, and property children.

**JSON** is Tiled's alternative export. Structurally identical to TMX but in JSON syntax, making it trivial to parse in JavaScript (Phaser's native format), Python, or any language with a JSON library. Most modern engines prefer JSON imports.

Both formats include:
- Map-level metadata (width, height in tiles, tile size, orientation)
- An ordered array of layers, each tagged with its type (tilelayer or objectgroup)
- Tile layer data: a flat array of tile GIDs (global IDs that account for multiple tilesets)
- Object layer data: an array of objects with position, size, name, type, and properties

A minimal JSON tilemap looks roughly like:

```json
{
  "width": 20, "height": 10,
  "tilewidth": 32, "tileheight": 32,
  "layers": [
    {
      "name": "background",
      "type": "tilelayer",
      "data": [1, 1, 2, 1, 0, 0, ...]
    },
    {
      "name": "collision",
      "type": "tilelayer",
      "data": [0, 0, 0, 0, 3, 3, ...]
    },
    {
      "name": "spawns",
      "type": "objectgroup",
      "objects": [
        { "name": "player_start", "x": 64, "y": 192, "width": 0, "height": 0 }
      ]
    }
  ],
  "tilesets": [
    { "firstgid": 1, "source": "dungeon.tsx" }
  ]
}
```

The `firstgid` field is important when multiple tilesets are used: tile IDs are globally unique across all tilesets in the map, and `firstgid` tells the loader where each tileset's IDs begin.

### Engine-Native Tilemap Tools

If you're working in Godot, Unity, or GameMaker, those engines expose their own tilemap systems rather than requiring an external editor (though Tiled export remains an option).

**Godot 4's TileMap node** is mature and feature-rich. You assign a `TileSet` resource containing your tile images and collision shapes, then paint onto a `TileMap` node in the editor. Layers are handled inside the single TileMap node. Godot's physics engine reads collision shapes directly from TileSet — no separate collision layer painting needed, because each tile can carry its own collision polygon. The coordinate APIs are: `TileMap.local_to_map(local_pos)` and `TileMap.map_to_local(cell_coords)`, where "local" means the TileMap node's local coordinate space.

**Unity's Tilemap system** (introduced 2017, improved steadily since) works through a `Tilemap` component on a `Grid` GameObject. You paint with `Tile` assets in the Tile Palette window. Collision is handled by `TilemapCollider2D` and `CompositeCollider2D` components that read each tile's collision shape. The scripting API uses `Tilemap.WorldToCell(worldPos)` and `Tilemap.CellToWorld(cellPos)`.

**Phaser 3** (browser JavaScript) has `StaticTilemapLayer` and `DynamicTilemapLayer`. It can parse Tiled JSON directly with `this.make.tilemap({ key: 'level' })`, then `tilemap.addTilesetImage(...)` and `tilemap.createLayer(...)`. Collision is enabled per-tile-index with `layer.setCollisionByProperty({ collides: true })` or by tile index range.

The API names differ across engines, but the underlying model is identical everywhere. Master the model; the APIs are just vocabulary.

---

## The Workflow (copy this)

Follow these steps every time you author a new tilemap level. Adjust the tool names to match your engine or editor.

**1. Decide your tile size before touching anything else.**
Pick 16×16, 32×32, or 48×48 px. Write it down. This number propagates everywhere — your tileset image must be cut on that grid, your physics collision shapes must align to it, your coordinate math uses it as `T`. Changing it later is expensive.

**2. Assemble or download a tileset image.**
For learning, grab a free tileset from itch.io or opengameart.org (check licenses). Confirm the sheet is on a clean grid matching your tile size with no gaps between tiles (some sheets have 1-px padding — your tool needs to know this). Import it into your editor.

**3. Create the map with appropriate dimensions.**
A good first practice level is 30–40 tiles wide by 15–20 tiles tall. Big enough to feel like a real space, small enough to fill quickly. Set the map width/height in tiles, confirm the tile size matches step 1.

**4. Create three layers (minimum): Background, Collision, Spawns.**
Name them clearly. You will thank yourself when you have ten layers and need to find the right one.

**5. Paint the background layer first.**
Fill in sky/floor/walls with purely visual tiles. Don't worry about collision yet. Get the space reading as a coherent place.

**6. Paint the collision layer.**
Switch to the collision layer. Mark every cell the player cannot enter. Keep a consistent visual indicator — many workflows use a single solid tile tinted red or magenta for collision, invisible in the final game. Every solid visual tile in the background that should stop movement needs a corresponding collision mark here. This is one of the most error-prone steps; do it methodically, row by row.

**7. Add the foreground layer (optional).**
If your level has anything that should render in front of the player (overhanging branches, roof interiors), paint it now.

**8. Place spawns in the object layer.**
Add a point object named `player_start` at the intended start position. Add any enemy spawns, collectibles, checkpoints. Give each object a meaningful name and type — your game code will look them up by name.

**9. Export to TMX or JSON.**
Save alongside your project assets. Commit both the map file and the tileset image together — they reference each other by relative path.

**10. Load and render in your engine.**
Verify the visual result first. Then enable collision on the collision layer. Then spawn entities from the object layer. Test each layer independently before combining.

**11. Do the coordinate math by hand once.**
Pick a point your player will reach in the level — say, they're standing at world position `(x=150, y=300)` with tile size `T=32`. Calculate the grid cell: `col = floor(150 / 32) = 4`, `row = floor(300 / 32) = 9`. Confirm by looking at the level: does that position make sense as column 4, row 9? Reverse it: what world position is the top-left corner of cell `(4, 9)`? `(128, 288)`. This sanity check costs two minutes and will save you an hour of debugging later.

---

## Produce the Artifact

Here is exactly what you need to build to complete this lesson. This is your self-check. If you can do all of this confidently, you own Rung 5.

### Part A: Author the Level

Using Tiled (or your engine's built-in tilemap editor), create a level with the following minimum spec:

- Tile size: 32×32 px
- Map size: at least 25 tiles wide, 15 tiles tall
- Three layers: one background tile layer, one collision tile layer, one object layer
- The level must be walkable: a clear floor the player can stand on, at least one elevated platform reachable by jumping, at least one hazard zone or pit
- Object layer must have at least: a `player_start` point, one `enemy_spawn` point, one `goal` or `exit` point
- Export to JSON

Your level does not need to be pretty. The goal is functional structure, not art.

### Part B: Render It

Load the JSON into your game (or engine editor) and render all tile layers. The background should be visible. Verify that your layer order is correct: background renders behind where the player will stand.

If you're using Phaser, the key steps are:
```javascript
// Inside create():
const map = this.make.tilemap({ key: 'level1' }); // preloaded JSON
const tiles = map.addTilesetImage('dungeon', 'dungeon-tiles'); // tileset name in JSON, texture key
const bg = map.createLayer('Background', tiles, 0, 0);
const collision = map.createLayer('Collision', tiles, 0, 0);
collision.setCollisionByProperty({ collides: true }); // requires tile property set in Tiled
```

If you're using Godot, import your tileset as a `TileSet` resource, create a `TileMap` node, add your layers inside it, and use the built-in tile painter.

### Part C: Convert Coordinates

In your running game (or in a simple test script), do both conversions:

**World → Grid:** When the player's world position is, say, `(x=224, y=160)` with `T=32`:
```
col = floor(224 / 32) = 7
row = floor(160 / 32) = 5
```
Print this to console when the player moves and verify visually that the numbers match where they are on the map.

**Grid → World:** Given grid cell `(col=3, row=8)`, the tile's top-left corner is at world `(96, 256)`, and its center is at `(112, 272)`. Place a debug marker sprite at the center of that cell and confirm it sits on the correct tile.

**Bonus:** Write a helper function (or verify your engine's built-in one) that takes a world position and returns the tile index from the collision layer at that position. This is the fundamental building block for collision detection, which you'll use constantly in the next lesson.

```python
# Pseudocode (adapt to your language/engine)
def get_tile_at_world(tilemap, world_x, world_y, tile_size, layer_name):
    col = int(world_x // tile_size)
    row = int(world_y // tile_size)
    return tilemap.get_tile(layer_name, col, row)  # returns tile ID or None
```

---

## Pitfalls

**1. Painting collision on the background layer (or forgetting it entirely).**
You open the editor, paint a beautiful level on the background layer, then realize the player falls through everything. You added collision tiles on the wrong layer, or you never made a collision layer at all.
*Fix:* Always create the collision layer before you paint a single tile. Lock the background layer (most editors support layer locking) while you work on collision. Establish the habit before it causes a bug.

**2. Off-by-one in the world-to-grid conversion.**
Using `round()` instead of `floor()` means a position at 31.9 pixels (which is clearly still in tile 0) gets rounded to tile 1. Subtle physics bugs — "the player is being pushed out of a wall that barely touches them" — often trace back here.
*Fix:* Always use floor division for world→grid. Double-check your language's integer division behavior: in Python `//` floors; in C `int(a/b)` truncates toward zero (same as floor for positive numbers, different for negative). If your world origin is at the top-left and all coordinates are positive, truncation equals floor, so you're fine. If coordinates can go negative (player falls below y=0), be explicit about floor.

**3. Mixed tile size assumptions.**
The tileset image was designed at 16×16, but you told the editor it's 32×32. Every tile renders at the wrong position, pulled from the wrong region of the sheet.
*Fix:* Confirm tile size against the actual tileset image before creating the map. `image_width / sheet_columns_count = tile_width`. This number must match your map's tile size exactly.

**4. Tileset padding and spacing mismatch.**
Some tilesets have a 1-pixel or 2-pixel border around each tile to prevent texture bleeding. If you tell the editor there's no padding when there is (or vice versa), you see thin slices of neighboring tiles bleeding into rendered cells.
*Fix:* In Tiled: check the tileset's Spacing and Margin settings when you import. In Unity: check the Sprite Editor's slice settings. Tilesets from reputable sources (Kenney, LimeZu) document their padding in the readme. Always verify by zooming in on tile edges.

**5. Object layer coordinates not matching world coordinates.**
You place a spawn point at `(x=200, y=100)` in Tiled and your player spawns at the wrong place. The mismatch is usually because the engine's world origin is different from Tiled's (Tiled: top-left origin; some engines: bottom-left origin), or because you forgot to account for the TileMap node's world position offset.
*Fix:* Check your engine's coordinate system (Y-up vs Y-down). If using Phaser with a top-left origin, Tiled's coordinates are correct as-is. If using a Y-up engine, you may need to flip: `world_y = map_height_in_pixels - tiled_y`. Add a single known spawn point and print its position in-game; adjust the formula until it matches.

**6. Forgetting to set tile properties for collision detection.**
You create a Collision layer, paint tiles on it, but the physics engine ignores them because you never marked those tile IDs as "collides: true" in the tileset editor.
*Fix:* In Tiled, select a tile in the tileset panel, open its Properties, add a custom boolean property `collides` set to `true`. Do this for every tile you use in the collision layer. In your engine code, filter by that property: `layer.setCollisionByProperty({ collides: true })` (Phaser example). Alternatively, use a collision tileset with actual collision shapes (Godot's approach) rather than property-based filtering.

**7. Rendering layers in the wrong order.**
The foreground layer renders behind the player, or the background renders on top of everything.
*Fix:* Layer order in your engine corresponds to draw order. Background must be added/rendered first; foreground last. In Phaser, layers added earlier are drawn first (behind). In Godot, TileMap layers within one node have explicit z-index ordering. Verify by temporarily hiding each layer one at a time.

**8. Huge maps causing performance problems from naive full-map rendering.**
You make a 500×500 tile map and the game stutters even with no game logic running.
*Fix:* Enable culling — only render tiles that are inside the camera viewport. Every mature tilemap system does this by default; if yours doesn't, add it. Calculate the range of visible columns and rows from the camera's world-space rectangle, and only issue draw calls for tiles in that range. At 32px per tile, a 1280×720 viewport shows at most 41×24 = ~1000 tiles at once, regardless of total map size.

---

## Terms Used

- **Tileset** — A single image file divided into a uniform grid of equal-sized tiles. Each tile has an index (ID). The tileset is the "catalog" of available pieces.

- **Tilemap** — A 2D array where each cell holds a tile ID referencing the tileset. The tilemap is the "instruction sheet" describing which tile goes where.

- **Tile** — One cell of the tilemap, referencing one sub-image from the tileset. Typically a small square (16×16, 32×32, etc.) of pixel art.

- **Tile size (T)** — The width and height of a single tile in pixels. Assumed square in most 2D games. Used in every coordinate conversion.

- **Tile layer** — One pass of tile data across the full map. A level typically has at least a background layer (visual), a collision layer (gameplay), and optionally a foreground layer (renders in front of player).

- **Object layer** — A layer containing discrete positioned objects (points, rectangles, polygons) rather than a grid of tiles. Used for spawn points, triggers, item placements, and other entity-related data.

- **Collision layer** — A tile layer whose contents are read by the physics/movement system to determine what the player (and other entities) can or cannot pass through. May be identical to the visual layer or kept separate.

- **Foreground layer** — A tile layer rendered in front of the player sprite, creating a sense of depth (e.g., tree canopy tiles the player moves under).

- **Background layer** — The rearmost tile layer. The player renders in front of it.

- **Grid coordinates (cell coordinates)** — Integer (col, row) identifying a cell in the tilemap grid. The top-left cell is typically (0, 0).

- **World coordinates (pixel coordinates)** — Continuous floating-point (x, y) position in the game's 2D world space. Used by the physics engine, camera, and entity positions.

- **World-to-grid conversion** — Computing `col = floor(world_x / T)`, `row = floor(world_y / T)`. Turns a pixel position into a tile cell.

- **Grid-to-world conversion** — Computing `world_x = col * T`, `world_y = row * T` (top-left corner of cell), or `+ T/2` for center.

- **Tiled** — A widely-used free and open-source external tilemap editor (mapeditor.org). Exports TMX (XML) and JSON formats. The reference tool for understanding tilemap concepts across engines.

- **TMX** — Tiled Map XML. The native file format of the Tiled editor. Stores map metadata, layer data, and tileset references.

- **GID (Global tile ID)** — In Tiled's format, a GID uniquely identifies a tile across all tilesets in the map. Each tileset has a `firstgid` offset; tile ID within the tileset = GID − firstgid.

- **Autotiling / Terrain rules** — A system that automatically chooses the correct tile variant (corner, edge, interior, etc.) based on the type of neighboring cells. Dramatically speeds up painting natural-looking terrain.

- **Bitmask** — In autotiling, a bit pattern encoding which neighbors are the same terrain type. Used to index into a lookup table of tile variants.

- **Chunking** — Dividing a large tilemap into fixed-size rectangular chunks that can be independently loaded, unloaded, and rendered. Essential for very large or procedurally generated worlds.

- **Spawn point** — A named position (typically in the object layer) where a game entity is created at runtime: player start, enemy start, item location.

- **Texture bleeding** — A rendering artifact where adjacent tiles in the tileset image bleed into each other at the edges due to texture filtering or sub-pixel rounding. Prevented by padding tiles in the sheet or by clamping UV coordinates.

- **Tile properties** — Arbitrary key-value metadata attached to a tile type in the tileset. Read at runtime to drive behavior (e.g., `collides: true`, `damage: 5`, `is_ladder: true`).

- **Sprite sheet / tile sheet** — Informal synonyms for a tileset image. "Sprite sheet" is slightly broader (can contain animation frames and character sprites, not just map tiles).

- **Culling (tilemap)** — Skipping draw calls for tiles outside the camera's visible rectangle. Essential for performance on large maps.

---

## Going Deeper

Before moving to the next lesson, practice these exercises. They will make the collision and physics rung feel natural instead of overwhelming.

**Exercise 1: Debug overlay.** Add a debug mode that draws a colored rectangle over every solid tile in the collision layer. This is indispensable during development and teaches you to think of the collision layer as a distinct data set from the visual layer.

**Exercise 2: Tile query.** Write a function that, given a world-space rectangle (like a character's bounding box), returns a list of all tile cells that overlap it. This is exactly what a physics engine will use for broad-phase collision detection.

**Exercise 3: Object layer parsing.** Load the object layer from your JSON, read every object named `enemy_spawn`, and print their world positions. Then place a placeholder sprite at each position. This is the pattern your game will use to spawn all entities.

**Exercise 4: Multi-room levels.** Create two small maps that share the same tileset and think about how a "door" object in one map would reference the destination in another. You don't need to implement the transition — just design the data model.

**Exercise 5: Autotiling.** If your tool supports it (Tiled Terrain, Godot Terrain), create a tileset with proper terrain rules and paint a level in a fraction of the time it would take manually. Feel the productivity difference.

**Good resources:** The Tiled documentation (mapeditor.org/documentation.html) is clear and thorough. The Phaser 3 tilemap examples (phaser.io/examples) cover most common patterns in runnable code. Godot's official TileMap tutorial covers the 4.x API with practical exercises.

---

You now have a level that exists in two forms simultaneously: the grid of tile indices that the data layer stores, and the continuous pixel space that the physics engine operates in. You can convert freely between them. This dual view — grid for data, world-space for simulation — is the foundation of almost everything in the next rung.

When your player moves across this level (which you wired up in L04 with delta-time movement), they're sweeping a bounding box through world space. The next rung, **L06: Collision and Physics**, asks: when that bounding box overlaps a solid tile, what do you do about it? You'll use the world-to-grid conversion you practiced here to check which tiles a character overlaps, and then apply resolution forces or positional corrections to keep the character out of the wall. The tilemap is no longer just a pretty background — it becomes the authoritative geometry of the world. Everything that moves has to negotiate with it.
