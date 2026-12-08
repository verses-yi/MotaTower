# Tales of Theo: Mota Tower — Floor Designer

A self-contained browser game and floor editor. Open `index.html` directly to start in Play on Floor 0 with native 16×16 placeholders; no build or install is needed. Browser autosave works when supported by the browser. Use **Export tower** for a portable JSON copy and **Import tower** to restore one.

## Editing

1. Choose a floor from the menu.
2. Choose a tool, then click a grid tile to paint or place an object.
3. Choose **Select / move**, then drag an object to an empty walkable tile. You can also click/tap an object and then click/tap its destination.
4. Select a staircase to edit its destination floor, column, and row; use **Validate tower** to check grid shape, stair links, and the Floor 1 puzzle route.
5. Load the wall sheet (112×96, 7×6 cells) or floor sheet (128×80, 8×5 cells) with the atlas buttons. Choose a swatch, then click or drag across map tiles. Transparent wall cells are omitted; all 40 floor cells are selectable. Wall variants are solid; floor variants stay walkable. Atlas files can be selected while opening the HTML directly.
6. The page opens in **Play** on Floor 0. Find the yellow key and broken sword, then use the stairs to enter Floor 1. Preview an enemy before fighting; tap its tile again to confirm the shown HP trade. The optional cache uses one key for 25 gold.
7. Choose **Edit Floor** to change the current floor draft. **Preview draft** plays a copy; **Back to Edit** discards those preview actions. **Back to Play** resumes the paused run. **Start run from draft** (or **Start new run from draft** in Play) explicitly replaces the run with a fresh copy of the saved draft. Edits autosave and **Undo** reverses the last draft edit.

The starter has a guide lobby on Floor 0, a one-tile Floor 1 maze (blue key, yellow door, potion, skeleton, shield, and stairs), and a small linked Floor 2 with a sword.

## Item atlas sheets

Optional private item art loads from `assets/items-data.js` when it defines `globalThis.MOTA_ITEM_ATLASES` with base64 `potions`, `book`, `keys`, and `swords` sheets. Keep that private file beside the project for direct `index.html` launch; the editor also accepts each PNG from its **Load PNG** picker. Served installs can provide `assets/potions.png`, `assets/book.png`, `assets/keys.png`, and `assets/swords.png`. Without those files, the editor uses native-size placeholders and the variant palettes remain usable.

Each sheet is cropped on exact 16×16 boundaries: potions 64×16 (red, green, blue, yellow), book 16×16, keys 48×32 (blue, red, green, and gold chest key; transparent cells are omitted), and swords 96×16 (broken, iron, steel, gold, diamond, enchanted). Item variants persist with map objects in autosave and JSON exports. Existing red potion healing, broken sword inventory, and the demo key's current door routing remain unchanged; other potion colors and the gold chest key have no new effects or lock behavior.

## Built-in floor atlas

The supplied 40-tile floor atlas is bundled as `assets/floor-atlas-data.js` and loads automatically when `index.html` is opened directly or served over HTTP. It works with the included floor variant indices after reload. You can still use **Load 16×16 floor PNG** to select another atlas; a manual import takes precedence over the built-in atlas for the current session.

## Optional PNG assets

The page uses 16×16 placeholder tiles when opened as a local file. Use **Load 16×16 wall PNG** for a 112×96 (7×6) atlas; fully transparent cells are omitted from the swatch palette. Use **Load 16×16 floor PNG** for a 128×80 (8×5) atlas; all 40 cells appear. Each swatch is a sharp 3× preview of its source cell. The chosen atlas cell index is saved with painted map cells and included in tower JSON; PNG bytes are not embedded in tower JSON. Legacy maps without atlas indices still load.

When serving over HTTP, the editor also looks for an optional `assets/walls.png`; it remains an external local file and is not embedded in the public repository. The bundled floor atlas data is used on both file and HTTP launches. `assets/floors.png` remains a served fallback when the bundled data script is unavailable; use **Load 16×16 floor PNG** to replace the atlas for the current session.

| Tile | Filename |
| --- | --- |
| Floor | `floor.png` |
| Wall | `wall.png` |
| Theo start | `theo.png` |
| Guide | `guide.png` |
| Broken sword | `broken-sword.png` |
| Stairs up/down | `stairs-up.png`, `stairs-down.png` |
| Yellow door/key | `door-yellow.png`, `key-yellow.png` |
| Potion, shield, sword | `potion.png`, `shield.png`, `sword.png` |
| Slime, skeleton | `slime.png`, `skeleton.png` |

For example, from the project folder run:

```sh
python3 -m http.server 8002
```

Then open `http://localhost:8002/`. Add the optional wall and item PNG sheets under `assets/` and refresh. The editor does not modify image files.
