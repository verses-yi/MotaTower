# Tales of Theo: Mota Tower

**Full-game design proposal · Floors 0–32 · Not implemented**

An original tower puzzle RPG. Theo spends keys, HP, gold and experience to make it up the tower. A fight or a door should open up a specific decision later. Returning downstairs should make a room more affordable or accessible, not simply extend walking time.

- **Act I, Floors 0–13:** Recover the wizard’s staff from Stone-Eater and open Floor 14.
- **Act II, Floors 14–24:** Rescue the wizard’s cats and face the Bell-Eater. Wick introduces rescues on the critical path; the other six provide optional benefits.
- **Act III, Floors 25–32:** Collect Fire, Water, Earth, and Wind in any order, open the four-seal door, and rescue the princess.

## Route diagrams

### The wizard’s staff

Learn the cost of a fight. Then use that knowledge to build a route to the first boss.

```text
0–1      The Potion Gallery
    ↓
2–3      The Toll Hall
    ↓
4–6      The old waterworks
    ↓
7–9      The guarded galleries
    ↓
10–12    The high tower
    ↓
13       Stone-Eater
```

- **First purchase: one budget, three uses:** 18 gold buys +2 Attack, +2 Defense, or +20 HP at Floor 3. Fixed price.
- **Return: FLOOR 3 → FLOOR 1:** Attack makes the Armored Golem affordable. Defense makes the Bat Gallery cheaper. Either route helps the climb.
- **Return: FLOOR 4 → FLOOR 2:** The floodgate lever opens the workshop you saw earlier. Come back for its shield or coins; neither is required.
- **Rare keys buy choices:** Use red on a memorable vault now or save it for later. No required stair is behind a red lock. Gold keys are only for gold chests.

### The wizard’s seven cats

Rescue routes that pay off immediately. Only the first cat is on the required route.

```text
14       Lantern Landing
    ↓
15–17    The flooded cloister
    ↓
18–20    The sluice and the forge
    ↓
21–23    The high kennels
    ↓
24       The Bell-Eater
    ↓
24 → 25  The four sockets
```

- **Wick  /  F14:** Turn on the shelter and add it to fast travel.
- **Miso & Poppy  /  F16–17:** +25 HP immediately; 12 gold from a hidden cache.
- **Dew & Cinder  /  F18, F20:** +2 Defense from Dew’s dry-room cache; +2 Attack from Cinder’s forge.
- **Bramble & Moon  /  F22–23:** One blue key from Bramble’s vault; reveal the lower-cost approach to the final wing with Moon.

### The four elemental seals

Four branches in any order. Each element changes another branch as well as filling a socket.

```text
25       The seal hub
    ↓
26 / 27  Fire and Water
    ↓
28 / 29  Earth and Wind
    ↓
30       The Resonance Hall
    ↓
31       The seal approach
    ↓
32       The Hollow Crown
```

- **First-time path always exists:** Element-created shortcuts are conveniences. No branch can require its own element or another element to be completed.
- **Pick an order that fits your build:** Defense makes Water’s repeated small hits cheaper. Attack makes Earth’s armored guardians less costly.
- **Return: FLOOR 25 ↔ FOUR BRANCHES:** Recover each element, return to the hub, and choose which new shortcut to exploit.
- **Win condition:** All four elements and the final boss. Seven-cat rescue is a completion goal, not a surprise requirement.

## Floor-by-floor design

| Floor | Room | Route and decision | Rewards and checks |
|---:|---|---|---|
| 0 | Wizard’s landing | Keep the current room and dialogue. The wizard gives one green key, then the stair opens. | Seed: G1. Theo starts at 56 HP, 4 ATK, 1 DEF. |
| 1 | Potion Gallery | Side-entry stair. Pick up the book, then fight the Rust Skeleton for gold or spend green to go around it. Both paths meet at a slime. | 10 foes target. G3 / B2 / R0. Leave the armored vault and bat room visible. |
| 2 | Flooded Workshop | A quiet outer lane reaches the stair. Show the trapped workshop through a grate; the control is above. | 4 foes target. G3 / B1 / R0. Place a 5-gold cache on the clear lane. |
| 3 | Lantern Toll | A switchback of two Cave Bats and a slime brings you to the fixed-price shrine. Short side rooms are optional. | 8 foes target. G3 / B1 / R0. First 18-gold purchase is reachable without full clearing. |
| 4 | Lockkeeper’s Loft | Fight the gatekeeper or use a green bypass. The lever visibly opens the Floor 2 workshop. Place the first red key beyond the shared merge. | 9 foes target. G2 / B1 / R1. A side Attack jewel helps Defense-first players. |
| 5 | Key Market | Merchant sells green or blue keys. The blue shortcut saves fights; the longer side earns more coins and XP. | 7 foes target. G2 / B1 / R0. Red keys are not sold yet. |
| 6 | Iron Causeway | A blue door skips the tougher guard. A green-key branch provides a cheaper combat alternative; it has a green key on its approach. | 8 foes target. G2 / B0 / R0. The guard route funds the next shop. |
| 7 | The Red Vault | First real red-key decision: spend it for an Attack cache or pass a medium threat and keep it. Optional trainer sells one stat or a level bundle for XP. | 7 foes target. G2 / B1 / R0. Red vault A: Attack +2. |
| 8 | Ambush Hall | Two corridors: a series of small counters favors Defense, one armored foe favors Attack. A green detour gives extra potions. | 9 foes target. G2 / B0 / R0. No rare key required. |
| 9 | Waystone Court | Cross the long outer lane or spend a blue key to hurry through. Unlock travel to visited landings and find the second red key outside the vault. | 6 foes target. G2 / B1 / R1. Red vault B: Defense +2 and two health drops. |
| 10 | The Twin Stairs | An upper ledge or a lower loop connects to the same landing. Take a blue-key shortcut or pay HP crossing the long hall. | 8 foes target. G2 / B0 / R0. Save one blue key if you want the Floor 12 cache. |
| 11 | Watchfire Terrace | Easy stair lane, guarded rewards off it. Fixed-price 30-gold shrine: +25 HP, +2 Attack, or +2 Defense. One optional spare red key sold for 36 gold. | 6 foes target. G2 / B1 / R0. No compulsory shopping. |
| 12 | Antechamber | Reach the exit through a green-and-fight lane or spend blue to bypass it. Red vault offers a large potion reserve, not a required stat check. | 8 foes target. G1 / B0 / R0. Red vault C: 30 HP plus a gold chest key. |
| 13 | Stone-Eater’s Den | Foyer potions, one final guard, then Stone-Eater. Recover the staff, take the return shortcut, and restore the sword at Floor 0. | Foyer 2 foes plus boss. No key on the boss tile. Full chapter payoff. |
| 14 | Lantern Landing | Rescue Wick in a short first rescue. A green-key gate or weak fight both reach him. Establish the wizard’s shelter. | 1 cat. The shelter connects to the visited-landings list. |
| 15 | Flooded Cloister | Side-by-side causeways: a long low-risk walk or a blue shortcut over the flooded room. Put healing where it is visible from both paths. | First Stage II HP drain; spend blue or save it for Floor 16. |
| 16 | The Pantry | Miso’s cage lies behind a narrow combat room. Can walk around the pantry to the stair without entering. | 1 optional cat; +25 HP. Defense makes the pantry’s repeated attacks cheaper. |
| 17 | Bell Alcove | Two bell pads, pressed from opposite sides of a central wall, open Poppy’s cage. A straight stair lane stays open. | 1 optional cat; 12 gold. A geometry puzzle, not another guard room. |
| 18 | Sunken Kennels | See Dew behind a grate on first pass. A dry ledge takes you upstairs even when the cage is flooded. | 1 optional cat to revisit. Don’t hide the reason the cage is unreachable. |
| 19 | Sluiceworks | Turn the sluice while crossing the floor. Walk back one level to reach Dew and take the dry-room plate, or keep climbing. | Dew gives +2 Defense when rescued. No rare key or extra currency. |
| 20 | The Old Forge | Reach Cinder’s hearth through a blue shortcut or a two-fight approach. The stair itself has a separate route. | 1 optional cat; +2 Attack. Saving a blue key has a visible payoff. |
| 21 | The High Shelter | Quiet prep floor with a gold shrine, spare ordinary keys, and a waystone. Post the boss’s main threat here. | Reset the pace. Shopping is optional; provide health in an optional side room. |
| 22 | Thorn Kennels | Bramble’s vault has a red shortcut and a longer flank with a stronger guard. The stair is on the outer track. | 1 optional cat; one blue key, useful upstairs. No rescue needs an irrecoverable red key. |
| 23 | Moonwalk Corridor | A passage with strong guards protects Moon. Alternative edge path gets Theo to the boss approach without the rescue. | 1 optional cat. Moon reveals a short side stair that bypasses one Floor 24 foyer guard. |
| 24 | Bell-Eater’s Court | Two-phase monster: armor first and repeated weak hits second. A small item room before the boss lets you prepare or backtrack. | No cat-count gate. Victory reveals the four-element requirement and opens F25. |
| 25 | The Four-Socket Hall | Central waystone and four branch stairs. Every branch can be started before any element is collected. | Return here after each element; show the four sockets filling one by one. |
| 26 | Ember Kiln | Fire: time the moving heat lane or take a longer safe path, then defeat the Kiln Warden. Water later cools the short lane. | Fire melts the ice bypass on 27. No Water needed to get Fire. |
| 27 | Glasswater Cistern | Water: route around screens of small, frequent-hitting enemies. Fire later melts a short ice gate. | Water cools the heat lane on 26. No Fire needed to get Water. |
| 28 | The Root Vault | Earth: defeat an armored foe or take a longer switch corridor around it. Wind later clears a shorter tunnel. | Earth creates a bridge on 29. No Wind needed to get Earth. |
| 29 | Windglass Bridges | Wind: use side steps and switches to avoid a riskier arena. Earth later provides footing across a direct gap. | Wind clears the dust bypass on 28. No Earth needed to get Wind. |
| 30 | Resonance Hall | Two elements open a side passage to optional supplies, a last shrine, and a waystone. | Preparation only. This floor is never required to collect the remaining elements. |
| 31 | The Four-Seal Approach | All four elements open the princess’s door. One visible guard and a safe landing precede the final floor. | Don’t spend another color key here. Return downstairs remains available. |
| 32 | The Hollow Crown | Fight the final monster, free the princess, and return to the shelter. Epilogue reflects which cats Theo saved. | Three-condition finish: all four elements, final boss down, talk to the princess. |

## Economy and first-pass balance

- **Keys:** Green is common, blue is scarce, red is rare. Floors 1–13 propose 26 loose green, 9 blue and 2 red, plus the opening green and one optional red sale. Three red vaults compete for two free red keys. Gold keys are for gold chests, never ordinary doors. No stair or required cat needs a red key.
- **First shrine:** Starting stats are 56 HP, 4 Attack and 1 Defense. Floor 1 slime pays 3 gold, Floor 2 cache pays 5, and Floor 3’s two bats and slime pay 11. That’s 19 gold for a fixed 18-gold choice of +2 Attack, +2 Defense, or +20 HP. Ordinary fights give gold and XP, not HP directly. Potions add HP without a cap.
- **Early return:** Armor Golem: 8 HP, 8 Attack, 4 Defense. At Attack 4 you cannot hurt it; at Attack 6/Defense 1 it costs 21 HP. Its prizes are a blue key and +15 HP. Three Cave Bats cost 12 HP total at Defense 1 and 6 at Defense 3; their gallery holds 20 HP, gold and a green key.
- **Boss tuning target:** Stone-Eater starts at 48 HP, 16 Attack, 5 Defense. Predicted cost is 658 HP at 6 Attack/2 Defense, 63 HP at 11/7, and 66 HP at 9/10. These are paper checks, not claims about a tested build.
- **Map and UI rules:** 11×11 playable interior, 13×13 with outer walls. Doors sit in wall openings. Stair arrivals must land on a safe adjacent tile. Enemy badges show predicted HP loss; raw HP, stats, rewards and breakpoints belong in the Monster Book.
- **Acceptance tests:** Attack-first, Defense-first, HP-first, no-red, key-saving, and early key-spending routes. Complete Act II with only Wick rescued. Check all 24 elemental orders for circular locks. Record health, resources, available return rooms and time at each boss. Proposed first-play pacing: Act I 25–40 min; Act II 30–45 min; Act III 20–35 min.

This is a design reference only. It does not change the playable game.
