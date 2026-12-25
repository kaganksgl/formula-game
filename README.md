# Pixel Grand Prix

A top-down, pixel-art Formula racing game in a single HTML file. No libraries, no image files, no build step: the cars, tracks, font and sound effects are all generated in code.

## Play

**[Play it in your browser](https://kaganksgl.github.io/formula-game/)** on desktop or mobile.

To run it locally, download or clone the repository and open `index.html` in a modern browser.

```sh
git clone https://github.com/kaganksgl/formula-game.git
```

Pick a track, a car and 3 or 5 laps, then press **Race**. You start last on the grid.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Steer | `A` / `D` or `←` / `→` | Arrow buttons, bottom left |
| Accelerate | `W` or `↑` | Gas pedal |
| Brake / reverse | `S` or `↓` | Brake pedal |
| Pause | `P` or `Esc` | Pause button |
| Sound on / off | `M` | Speaker button |

Touch controls appear automatically on touch screens.

## Tracks

| Track | Character |
| --- | --- |
| Royal Park | High speed: long straights, chicanes and wide sweepers |
| Port Azure | Tight streets: narrow, walled in, with a hairpin |
| Airfield GP | Balanced: fast straights and flowing S-curves |

## Cars

The grid has one car and driver from each of the 11 teams in the 2026 Formula 1 season, painted after their 2026 liveries. Each car trades top speed against grip, so the best pick depends on the track: speed pays at Royal Park, grip at Port Azure, and Airfield GP suits them all.

Ratings run from 1 (lowest on the grid) to 11 (highest). They are balanced for the game and do not reflect the real cars.

| Team | Driver | Speed | Grip |
| --- | --- | --- | --- |
| Mercedes | Kimi Antonelli | 11 | 1 |
| Williams | Carlos Sainz | 10 | 2 |
| Ferrari | Charles Leclerc | 9 | 3 |
| Cadillac | Sergio Pérez | 8 | 4 |
| Alpine | Pierre Gasly | 7 | 5 |
| Audi | Nico Hülkenberg | 6 | 6 |
| McLaren | Lando Norris | 5 | 7 |
| Haas | Oliver Bearman | 4 | 8 |
| Red Bull | Max Verstappen | 3 | 9 |
| Racing Bulls | Liam Lawson | 2 | 10 |
| Aston Martin | Fernando Alonso | 1 | 11 |

This is an unofficial, non-commercial fan project. It is not affiliated with or endorsed by Formula 1, or by any team or driver. Names belong to their owners, and no logos are used.

## Features

- Eleven cars with their own speed and grip; the AI drives the ten you don't pick, from a new grid order each race
- AI opponents with their own cornering skill, racing line and reactions
- Arcade handling with a light drift; grass and gravel slow you down, kerbs only rattle
- Soft collisions with cars and barriers, plus sparks, tyre smoke, dust and skid marks
- Live position, lap counter, timer, speedometer and minimap
- Final standings with finish times and your best lap
- Engine, tyre and collision sounds synthesised with the Web Audio API
- Scales to desktop, portrait and landscape screens in whole pixels, so the art stays crisp

## Tweaking

Everything lives in the script inside `index.html`, which starts with a table of contents.

| To change | Edit |
| --- | --- |
| Handling shared by all cars: speed, grip, braking | `CAR` |
| Each car's team, driver, `speed`, `grip` and pixel-art livery | `DRIVERS` |
| AI difficulty: `top` is straight-line speed, `skill` is cornering speed | `ai` in `DRIVERS` |
| Track layouts: corner points as `[x, y, radius]` | `TRACKS` |

Mild rubber-banding keeps races close. It is the `band` value in `aiInput()`.

## License

[MIT](LICENSE)
