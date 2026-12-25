# Pixel Grand Prix

A top-down, pixel-art Formula racing game in a single HTML file. No libraries, no image files, no build step: the cars, tracks, font and sound effects are all generated in code.

## Play

**[Play it in your browser](https://kaganksgl.github.io/formula-game/)** on desktop or mobile.

To run it locally, download or clone the repository and open `index.html` in a modern browser.

```sh
git clone https://github.com/kaganksgl/formula-game.git
```

Pick a track, a car and 3 or 5 laps, then press **Race**. The six cars differ only in livery and all handle the same. You start last on the grid.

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

## Features

- Six cars to choose from; the AI drives the other five
- AI opponents with their own top speed, cornering skill and racing line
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
| Car handling: speed, grip, braking | `CAR` |
| AI difficulty: `top` is straight-line speed, `skill` is cornering speed | `AI_TRAITS` |
| Car liveries and driver names | `DRIVERS` |
| Track layouts: corner points as `[x, y, radius]` | `TRACKS` |

Mild rubber-banding keeps races close. It is the `band` value in `aiInput()`.

## License

[MIT](LICENSE)
