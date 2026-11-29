# Moon Ski — design and progress notes

SkiFree-style downhill game in the retro-space suite (Hexoplanet, Comet Blast, Wormhole, Moon Juice).
An astronaut skis down a frozen moon. The run is endless until 2,000 m, when a moon yeti appears,
catches the skier, eats them, burps, and spits out the bones.

## Files

- `index.html` — the whole game. Single file, no build step, no libraries. Chewy loads from Google Fonts.
- `favicon.svg` — icon source. `favicon.ico`, `icon-32.png`, `icon-192.png`, `apple-touch-icon.png` were rendered from the SVG.
- `NOTES.md` — this file.

Deploy by copying everything except `NOTES.md` to the Pages subfolder.

## Controls

- Touch: hold and slide to steer. The skier aims at the finger. A finger level with or above the skier turns the skis sideways and stops. A short tap (under 220 ms, under 8 px of movement) jumps. A second finger also jumps. A tap in the air flips.
- A held finger starts steering after 120 ms or 8 px of movement, so taps do not twitch the heading.
- The vertical finger distance is halved in the aim calculation (`aim`). A thumb resting near the bottom edge still reaches about 40° of turn.
- Desktop: the mouse steers without a button held and a click jumps. Arrow keys step the heading by 22.5°, the ski angles of the original. Space or up jumps, F toggles turbo, M mutes, Enter starts.

## Tuning values

World units are CSS pixels at zoom 1. All constants sit at the top of the script.

- 16 px per metre (`PXM`). Top speed 330 px/s, about 21 m/s. Turbo 480 px/s. 2,000 m takes roughly 100 s of clean skiing.
- Speed target is `top × (0.3 + 0.7 cos(heading))`. Headings past 83° stop the skier.
- Jump launch 235, gravity 700: peak height 39, air time 0.67 s. A flip takes 0.55 s. Landing with more than 0.08 s of flip left is a crash.
- Ramp launch is `300 + 0.35 × speed`. At top speed that allows two flips.
- Style: 50 per landed flip, plus 10 for any ramp landing.
- Clearance heights: rock 12, crystal 34, tall crystal 64. A plain jump clears rocks and small crystals. Tall crystals need a ramp.
- A crash lasts 1.0 s, followed by 1.0 s of immunity. The obstacle just hit is ignored until another one is hit.

## Course generation

- Grid of 90 px cells (`CELL`). Each cell holds at most one obstacle, chosen by a hash of the cell coordinates and the run seed (`cellObject`). The course is endless in every direction and stable when the skier doubles back.
- Base shares of cells: crystal 10%, tall crystal 3.5%, rock 5%, mogul 6%, ramp 2.8%.
- Obstacle shares scale by `0.85 + distance / 3000`, capped at 1.5. Ramps do not scale.
- The first three rows are empty.
- Saucer sledders cross the slope after 120 m. Up to 4 at once, spawned every 2.5 to 5.5 s.

## Easy mode

- Obstacle shares are multiplied by 0.45. Ramps are unchanged.
- At most 1 saucer, spawned every 6 to 9 s.
- The yeti is unchanged.
- Best distance is stored separately for each mode.

## Yeti

- Original design: lime, shaggy, three eyes, two magenta horns. Not a copy of the SkiFree sprite.
- Spawns off-screen to one side when distance reaches 2,000 m (`MONSTER_AT`).
- Runs at 1.08 × normal top speed, so only turbo outruns him. After 12 s his speed grows by 14 px/s each second. Every run ends with the skier eaten.
- Catches within 24 px unless the skier is more than 45 px in the air.
- Meal timeline in seconds after the catch: lift 0 to 0.35, chomp to 1.6, burp to 2.1, five bones and the helmet spat out from 2.1, victory dance from 2.8, game-over panel at 3.4.
- The game-over panel sits low and fades in from 38% of the screen height, so the dance and the bones stay visible.

## Departures from the original

- The yeti cannot be outrun indefinitely.
- No turbo on touch.
- The run starts pointed downhill, not stopped sideways.
- No slalom or freestyle courses. Free run only.

## Storage and audio

- localStorage keys: `moonski_best`, `moonski_best_easy`, `moonski_mute`, `moonski_easy`. All access is wrapped in try/catch.
- Sound is WebAudio synthesis. The context is created on the first tap, as iOS requires. The mute toggle persists.

## Testing

- Checked in headless Chrome at 390 × 760 with Playwright: start, jump, flip, chase, meal, bones, game over, no script errors. The test script is not in the repo.
- `window.YON` exposes `state()` and `setDist(m)` for testing. `YON.setDist(1995)` in the console skips to the yeti. The hooks are inert during play.
- Not yet tested on a real iPhone. Touch feel and audio are unverified there.

## Progress log

- 2026-11-27 — First build: free run, obstacles, ramps, flips, saucers, yeti. Added bone spitting and easy mode. Named Moon Ski (working title was "Yeti or Not"). Icon set rendered.
