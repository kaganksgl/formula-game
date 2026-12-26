# Pixel Grand Prix

A top-down, pixel-art Formula racing game in a single HTML file. No libraries, no image files, no build step: the cars, tracks, font and sound effects are all generated in code.

## Play

**[Play it in your browser](https://kaganksgl.github.io/formula-game/)** on desktop or mobile.

To run it locally, download or clone the repository and open `index.html` in a modern browser.

``sh
git clone https://github.com/kaganksgl/formula-game.git
``

Pick a track, a car, 3 or 5 laps and a difficulty, then press **Race**. You start last on the grid.

| Difficulty | Rivals |
| --- | --- |
| Easy | Slower on the straights and in corners, and the leaders ease off if you fall behind |
| Normal | Use their car's full top speed, and still ease off a little |
| Hard | Corner closer to the limit and never wait for you |

No rival ever has a higher top speed than you would in the same car, apart from a nudge of up to 1% to catch up when you pull ahead of them.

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

Eight circuits follow the real layouts, corner for corner, built from surveyed map coordinates.

| Track | Character | Quick lap |
| --- | --- | --- |
| Monza | High speed: long straights broken by chicanes, then the Parabolica | about 42 s |
| Monaco | Tight streets: walls all round, the hairpin, the harbour front | about 38 s |
| Silverstone | Balanced: Maggotts and Becketts, long straights, slow Vale | about 43 s |
| Spa | Long and flowing: Eau Rouge, the Kemmel straight, deep forest | about 48 s |
| Interlagos | Twisty infield: the Senna S and a long climb home, run anticlockwise | about 36 s |
| Zandvoort | Seaside dunes: Tarzan and one bend after another | about 36 s |
| Austin | Esses and hairpins: steep first corner, long back straight, anticlockwise | about 41 s |
| Spielberg | Short and quick: few corners, big braking | about 34 s |

A few liberties make them raceable: the roads are far wider than scale, laps take about half as long as in real life, and some maps are turned a quarter. The tightest corners are opened slightly, most of all Monaco's hairpin.

Circuit data: [bacinger/f1-circuits](https://github.com/bacinger/f1-circuits), MIT License. See [THIRD_PARTY.md](THIRD_PARTY.md).

## Cars

The grid has one car and driver from each of the 11 teams in the 2026 Formula 1 season, painted after their 2026 liveries. The cars are not equal, so your choice matters as much as the difficulty setting: a Mercedes is among the quickest, and a podium in a Cadillac is an achievement.

| Team | Driver | Engine | Speed | Grip |
| --- | --- | --- | --- | --- |
| Mercedes | Kimi Antonelli | Mercedes | 9.5 | 9.7 |
| Ferrari | Charles Leclerc | Ferrari | 8.0 | 9.9 |
| Red Bull | Max Verstappen | Red Bull Ford | 9.2 | 9.1 |
| McLaren | Lando Norris | Mercedes | 8.5 | 9.5 |
| Alpine | Pierre Gasly | Mercedes | 9.9 | 7.4 |
| Racing Bulls | Liam Lawson | Red Bull Ford | 8.9 | 7.5 |
| Audi | Nico Hülkenberg | Audi | 7.4 | 7.7 |
| Haas | Oliver Bearman | Ferrari | 7.1 | 6.8 |
| Williams | Carlos Sainz | Mercedes | 7.6 | 5.9 |
| Aston Martin | Fernando Alonso | Honda | 5.8 | 5.5 |
| Cadillac | Sergio Pérez | Ferrari | 6.5 | 4.8 |

Ratings are out of 10. They are this game's own grades, loosely based on the 2026 season. All eleven AI drivers are equally skilled, so the differences come from the cars.

This is an unofficial, non-commercial fan project. It is not affiliated with or endorsed by Formula 1, or by any team, driver or circuit. Names belong to their owners, and no logos are used.

## Features

- Eleven cars with their own speed and grip; the AI drives the ten you don't pick, from a new grid order each race
- AI opponents that plan their overtakes, leave room alongside and brake for the car ahead, each with their own racing line and reactions
- Arcade handling with a light drift; grass and gravel slow you down, kerbs only rattle
- Soft collisions with cars and barriers, plus sparks, tyre smoke, dust and skid marks
- Live position, lap counter, timer, speedometer and minimap
- Podium ceremony for the top three, with trophies, champagne and confetti (click, tap or press Enter to skip)
- Final standings with finish times and your best lap, with the fastest lap of the race in purple
- Engine, tyre and collision sounds synthesised with the Web Audio API
- Scales to desktop, portrait and landscape screens in whole pixels, so the art stays crisp

## Tweaking

Everything lives in the script inside `index.html`, which starts with a table of contents.

| To change | Edit |
| --- | --- |
| Handling shared by all cars: speed, grip, braking | `CAR` |
| Each car's team, driver, `speed`, `grip` and pixel-art livery | `DRIVERS` |
| How much each rating point is worth | `RATING` |
| Easy, Normal and Hard | `LEVELS` |
| Each AI driver's pace: `top` is straight-line speed, `skill` is cornering speed | `ai` in `DRIVERS` |
| Track layouts: centre lines as x, y pairs, plus road width | `TRACKS` |

Mild rubber-banding keeps races close. It is the `band` value in `aiInput()`.

## License

[MIT](LICENSE)
