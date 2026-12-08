# Stage 1 walkthrough and route QA

## Main route: conserve health, collect required keys

1. **Floor 0:** take the broken sword and blue key, speak to the guide, climb to Floor 1.
2. **Floor 1:** take the two safe corridor potions and blue key. Leave the blue-door nook and the armored skeleton's visible four-potion gallery for a return. Climb.
3. **Floor 2:** take the west blue key, spend one blue key on the required blue door, and collect the red key and Ruby Whetstone. The red-door guard and gold chest are optional. The Floor 2 chest can be opened on a return with Floor 3's gold key.
4. **Floor 3:** take the red key and climb. The red-key potion pocket and blue-key side room are optional; spending red here still leaves Floor 3's main red key for Floor 4.
5. **Floor 4:** after the required red door, take the two green keys. The direct northern corridor has a Stone Golem: preview its cost before fighting. Its current first-arrival cost is 42 HP at Attack 5 / Defense 1. Either take that HP trade or spend one green key on the east shortcut, which avoids the golem and offers healing plus the Ruby Whetstone and Steel Reinforcement Plate. Keep one green key for Floor 5.
6. **Floor 5:** spend green to open the required climb. Take the green key and whetstone; the blue potion door and green-key bat gallery are optional.
7. **Floor 6:** spend red at the required door, take the blue and green keys, then use green on the main door. The eastern slime guards two potions; it is a one-way reward spur.
8. **Floor 7:** spend blue at the required door; collect its green key before choosing whether to spend it on the western armored-skeleton cache. The upper main corridor supplies red/blue/green keys and armor.
9. **Floor 8:** spend red at the required door. Take the blue key before the optional blue-door skeleton gallery; the main route supplies another blue key and a green key.
10. **Floor 9:** spend blue and red at the two required doors. The western green-door Stone Golem guards a dead-end potion and gold-key cache. The main route supplies replacements for the two regular keys.
11. **Floor 10:** spend blue and red. Its green-door skeleton gallery is optional; the main line supplies blue, red, and green keys.
12. **Floor 11:** spend blue and collect the gold key. Its green-door strong-skeleton room guards a chest, blue potion, and red potion. The main line's extra blue key opens Floor 12's optional blue door.
13. **Floor 12:** spend red to reach the boss stair. The blue-door Stone Golem guards a gold key, chest, and blue potion. These rewards are optional; no chest reward is needed for the boss.
14. **Floor 13:** take the red and blue healing on the approach, inspect the boss preview, then confirm the fight. Collect the dropped fragment, use the open shortcut, and speak with the guide to restore the sword. Floor 13 has no upward route.

## Distinct viable choices

- **Key-saving / HP route:** skip the Floor 4 green shortcut, fight the golem for the previewed 42 HP, carry both green keys forward, and choose which later green-locked cache to open. Main-route pickups still supply the attacks, defense, and healing needed for the boss.
- **Shortcut / upgrade route:** spend one of Floor 4's two green keys to bypass the golem safely and collect the branch's whetstone and plate; carry the other key to Floor 5. This lowers HP loss and improves later combat while giving up a future green-cache choice.
- Optional blue or red locks can consume a key that would otherwise open another optional room. The required key path remains available: Floor 2's blue key is before its required blue door; Floor 3's red key is beyond its optional red door; Floor 4 supplies a second red key for Floor 6; Floor 6 supplies blue before Floor 7; Floors 7–10 place each required next-color key on the main route before climbing. Gold keys are only for the three chests and are balanced one-for-one.

## Guarded points of interest

| Floor | Visible return point | Reward behind the gate/guard |
| --- | --- | --- |
| 1 | Armored skeleton at the Potion Gallery | Four red/blue potions; first arrival cannot pierce its armor |
| 2 | Red door and strong skeleton | Two potions and a second key; Floor 2 gold chest is a backtrack reward |
| 3 | Red and blue key doors | Separate potion pockets; red spend is offset by the main-route red key |
| 4 | Green shortcut vs direct Stone Golem | Safe shortcut plus whetstone/plate, or preserve keys and pay HP |
| 5 | Blue door; green door and bat | Potions in two distinct side pockets |
| 6 | Eastern slime spur | Two potions; no required key or stair behind it |
| 7 | Green door and armored skeleton | Four-item dead-end cache including three healing potions |
| 8 | Blue door and strong skeleton | Two potions; a second blue key stays on the main route |
| 9 | Green door and Stone Golem | Potions and a gold key in a dead-end cache |
| 10 | Green door and strong skeleton | Potion pair in the guarded spur |
| 11 | Green door and strong skeleton | Gold chest, blue/red potions; gold key is on the main route |
| 12 | Blue door and Stone Golem | Gold chest and blue potion; no required item is hidden here |

## Test record

Automated browser checks on the actual local editor completed two full runs. The conservative route skipped all chests and side stashes, fought the Floor 4 golem for 42 HP at Attack 5 / Defense 1, arrived at the boss at 194 HP / Attack 8 / Defense 4, took a previewed 154 HP boss hit-cost, and finished with 48 HP. The safer return route spent one green key on Floor 4’s upgrade branch, backtracked to open the Floor 2 gold chest once, reached the boss at 240 HP / Attack 9 / Defense 6, paid 108 HP, and finished at 132 HP. Both took the fragment shortcut to the guide and restored the sword (+2 Attack). The browser also verified both red and blue potions at 240/240 are consumed for 0 HP, an imported legacy door defaults to blue art/behavior, and a blue key does not open or get consumed by a red door.

The companion deterministic search followed actual seeded map/object rules: movement through corridors, stairs/backtracking, pickup timing and one-time masks, all four key counts, matching door spending, chests, enemy HP costs/defeats, stat upgrades, potions capped at 240, boss, fragment, and guide restoration. Canonical states included floor/tile, stats, keys, exact picked/opened/defeated masks, and story flags. For otherwise-identical canonical states only, higher HP dominated lower HP. It processed 2,998,201 states from 2,999,999 generated, pruned/deduplicated 3,685,191 transitions, reached Floor 13, and found 22,521 winning terminal states before hitting the 3,000,000-state cap with 1,799 queued. In that searched subset, winning states ranged from 48 HP / Attack 10 / Defense 4 to 240 HP / Attack 12 / Defense 7. This is not an exhaustive result: the frontier remains and the five-million-state attempt exceeded Node’s roughly 2 GB heap. The search excludes the UI confirmation/animation layer and only models successful game actions; it does not prove every remaining choice is safe. No required lock was found to strand either browser route; deliberately taking lethal or underpowered fights is blocked by the game. The strongest and weakest winning states are from the capped subset, not global extrema.

Stage duration has not been measured with human players; 45–75 minutes remains an estimate. A human playtest should check how often optional rooms are noticed, whether the one-tile maps feel too repetitive, and whether the boss pressure is satisfying after varied pickup choices.
