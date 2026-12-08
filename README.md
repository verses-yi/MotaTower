# Tales of Theo: Mota Tower — Floor Designer

A self-contained browser floor editor. Open `index.html` directly to use the built-in 16×16 SVG placeholders; no build or install is needed. Browser autosave works when supported by the browser. Use **Export tower** for a portable JSON copy and **Import tower** to restore one.

## Editing

1. Choose a floor from the menu.
2. Choose a tool, then click a grid tile to paint or place an object.
3. Choose **Select / move**, then drag an object to an empty walkable tile. You can also click/tap an object and then click/tap its destination.
4. Select a staircase to edit its destination floor, column, and row; use **Validate tower** to check grid shape, stair links, and the Floor 1 puzzle route.
5. Use **Playtest** to try movement and the linked stairs. Playtest runs on a copy, so it does not change the editor draft. **Undo** reverses the last edit.

The starter has a guide lobby on Floor 0, a one-tile Floor 1 maze (key door, potion, skeleton, shield, and stairs), and a small linked Floor 2 with a sword.

## Optional PNG assets

The page uses 16×16 placeholder tiles when opened as a local file. To load custom PNGs, create an `assets/` folder beside `index.html`, put 16×16 PNGs there using these names, and serve the folder over HTTP. Existing art is optional; absent files keep their placeholders.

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

Then open `http://localhost:8002/`. Replace PNGs while keeping the filenames above; refresh to load updated art. The editor does not modify image files.
