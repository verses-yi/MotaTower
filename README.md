# Tales of Theo: Mota Tower

Open `index.html` to play the Stage 1 opening on Floor 0. The local game includes native-size placeholders and works without a build step. If your browser blocks local storage for `file://`, browser autosave is available when served locally:

```sh
python3 -m http.server 8002
```

Then open `http://localhost:8002/`. Existing browser drafts are kept. **Load Stage 1 (Floors 0–13)** appears only when the saved draft does not contain all Stage 1 floors; it asks before replacing that draft. Export a JSON backup first if you need to preserve a different project.

## Play and edit

- Move with arrows/WASD, the direction pad, or an adjacent tile tap. Tap an enemy to read its damage estimate; confirm by stepping toward it again. Red potions heal 8 and blue potions heal 16, up to 240 HP. They are consumed on pickup even when Theo is at full HP.
- Blue, red, and green keys open only matching doors. A door consumes one matching key; failed attempts consume none. Gold keys open chests only. Opened doors and chests, defeated enemies, and pickups persist during the current run as you use stairs.
- **Edit Floor** opens the current floor in the saved draft. Play and preview use separate copies. **Preview draft** tests the draft; **Back to Edit** discards preview actions. **Back to Play** resumes the paused run. **Start new run from draft** is an explicit restart.
- In Edit, use **Select / move** to drag or tap an object and its destination. Stair links, wall and floor atlas cells, item variants, Undo, autosave, JSON import/export, and validation remain available.

## Stage 1 route and balance notes

The playable slice ends after the Floor 13 Stone-Eating Lizard drops the sword fragment. Floors 1–12 carry visible optional reward branches; red and blue potions heal immediately (8 and 16 HP) with a 240 HP cap, and a potion on full HP is consumed for 0 healing. An unlocked shortcut returns Theo to the guide; only the guide restores the broken sword and raises Attack by 2. The intended first-boss route is documented in [DEMO-WALKTHROUGH.md](DEMO-WALKTHROUGH.md), including key budgets and guarded return points. Its 45–75 minute duration is a design estimate, not a measured playtest.

Keys are balanced against locks in the Stage 1 starter: Blue 10 keys / 10 doors, Red 8 / 8, Green 8 / 8, Gold 3 keys / 3 chests. Optional locks and chests are separate decisions; skipping one leaves its key available for a later choice. The walkthrough calls out where spending an optional key changes a later return option.

## Item and placeholder art

The included floor atlas (`assets/floor-atlas-data.js`) contains the exact 40-tile 16×16 floor sheet. The project also supports local 16×16 PNG item atlases through `assets/items-data.js` (`globalThis.MOTA_ITEM_ATLASES`) or per-sheet **Load PNG** pickers. Optional served files are `assets/{potions,book,keys,swords,doors,chests}.png`. The user-uploaded wall sheet stays private; load it with the **Walls atlas** picker when testing it locally.

Temporary placeholders to replace with supplied 16×16 sheets: `floor.png`, `wall.png`, `theo.png`, `guide.png`, `broken-sword.png`, `stairs-up.png`, `stairs-down.png`, `door-yellow.png`, `key-yellow.png`, `potion.png`, `shield.png`, `sword.png`, `slime.png`, `bat.png`, `skeleton.png`, `strong-skeleton.png`, `stone-golem.png`, `stone-eating-lizard.png`, `ruby-whetstone.png`, `steel-plate.png`, `sword-fragment.png`, `return-shortcut.png`, and `chest.png`. The lizard is displayed at 2× native size while occupying one map cell.
