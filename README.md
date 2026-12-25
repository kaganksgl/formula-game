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

The six liveries are modelled on 2026 Formula 1 cars. Each car trades top speed against grip, so the best pick depends on the track: speed pays at Royal Park, grip at Port Azure, and Airfield GP suits them all.

| Car | Livery inspired by | Speed | Grip |
| --- | --- | --- | --- |
| Sterling | Mercedes | 6 / 6 | 1 / 6 |
| Conti | Ferrari | 5 / 6 | 2 / 6 |
| Duval | Alpine | 4 / 6 | 3 / 6 |
| Van Loo | McLaren | 3 / 6 | 4 / 6 |
| Adler | Red Bull | 2 / 6 | 5 / 6 |
| Ashby | Aston Martin | 1 / 6 | 6 / 6 |

This is an unofficial fan project. It is not affiliated with or endorsed by Formula 1 or any team, and it uses no team names or logos in the game.

## Features

- Six cars with their own speed and grip; the AI drives the five you don't pick, from a new grid order each race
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
| Each car's `speed`, `grip`, name and pixel-art livery | `DRIVERS` |
| AI difficulty: `top` is straight-line speed, `skill` is cornering speed | `ai` in `DRIVERS` |
| Track layouts: corner points as `[x, y, radius]` | `TRACKS` |

Mild rubber-banding keeps races close. It is the `band` value in `aiInput()`.

## License

[MIT](LICENSE)
