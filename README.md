# Aurora Vale — Open World Courier

Original offline browser open-world game built for make.fun “Make the best open world game” ($175, entries close 2026-12-27 08:00 Asia/Shanghai).

Open `game/index.html` in a desktop browser. Cross a 3200×2200 vale on foot or by rover, follow the golden quest route on the minimap/full map (M), visit Ember Port, Glasswood, Sunspire, Mirror Lake and Aurora Gate, light all five sky beacons, and gather the 14 aurora shards scattered across the vale. WASD/arrows move, Shift sprints, E enters/leaves the rover, R restarts.

No network requests, no external assets; all art is drawn in code on canvas.

`vendor/makefun-game.ts` is copied unchanged from the kit; `main.ts` copies `game/` and `screenshots/` to the output directory and writes `dossier.json`. Screenshots are real renders of the game in a headless Chromium browser.
