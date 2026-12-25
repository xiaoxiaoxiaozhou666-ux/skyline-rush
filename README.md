# Skyline Rush

A 60-second booth mini game built for the **Cloud9 x JetBrains: Sky's The Limit Hackathon 2026** (Category 3: Event Mini Game).

Targets pop up over a neon city skyline — click or tap them before they vanish. Chain hits to raise your combo multiplier (up to ×5), chase golden targets worth 5×, and don't miss: a stray click resets your combo. As the clock runs down, targets shrink and disappear faster. Finish with a rank from *Rookie Climber* to *Skyline Legend*, plus your accuracy and a locally saved best score.

## Play

Open `index.html` in any modern browser — no build step, no dependencies. Works with mouse and touch, sized for a booth screen or a phone.

## How it works

- Single-file HTML/CSS/JavaScript; all artwork is original CSS (skyline, stars, targets), no external assets.
- Difficulty ramps over the 60-second round: target size 74px → 40px, lifetime 1.5s → 0.75s, spawn interval tightens.
- Combo multiplier: +1× every 5 chained hits, capped at ×5; golden targets (8% spawn chance) score 50 base points vs 10.
- Best score persists in `localStorage`.

## Built with

JetBrains WebStorm (development and debugging), vanilla JavaScript, CSS animations, `requestAnimationFrame` game loop.

## License

MIT — see [LICENSE](LICENSE).
