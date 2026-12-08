# Mota Tower stage-one sprites

Replace the individual transparent PNG at the same path to revise the art. All cells
are 16×16 except `stone_eating_lizard.png` (32×32). The boss art spans two tiles
visually, but its position and combat footprint still use one tile. Sprite PNGs
load directly when opening index.html from disk or over HTTP. If a PNG is unavailable,
the game retains its existing icon fallback. Sprite changes do not affect combat,
progression, or saved floor layouts.
