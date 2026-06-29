# AimLab — Reflex Trainer

A browser-based aim training game built with vanilla HTML, CSS, and JavaScript. No frameworks, no dependencies, no build step — just open `index.html` and play.


## Features

**Gameplay**
- 4 targets active simultaneously, each on its own independent timer
- Targets flash green on hit, grey out when the window closes
- Clicking a greyed target carries no penalty
- Combo system — hit within 500ms of your last shot to chain
- Smaller targets award more points; combos add a flat bonus per streak
- Difficulty ramps every 10 seconds (Easy → Medium → Hard), shrinking targets and tightening the expire window

**Stats tracked**
- Score and all-time high score (persisted via localStorage)
- Hits, misses, total shots, accuracy
- Average and best reaction time
- Current combo and highest combo of the session

**Visual feedback**
- Draining arc ring shows how long each target has left
- Particle burst on hit
- Floating `+score` popup (turns gold on combo ≥ 3)
- Red ripple on miss
- Full game over screen with session summary

## How to run

Download `index.html` and open it in any modern browser. That's it.

```
open index.html
```

No server required. Tested in Chrome, Firefox, and Safari.


## Controls

| Input | Action |
|---|---|
| Left click | Shoot |
| Click active target | Hit |
| Click grey target | No effect |
| Click open arena | Miss (resets combo) |


## Scoring

| Condition | Points |
| Large target hit | ~20 pts |
| Small target hit | up to 150 pts |
| Each combo chain | +5 pts per streak level |

Score is weighted by target size within the current difficulty tier — the smallest target at Hard difficulty is worth the most.



## Difficulty tiers

| Tier | Active from | Target size | Expire window |
|---|---|---|---|
| Easy | 0s | 52 – 90px | 2.4s |
| Medium | 10s | 40 – 72px | 1.8s |
| Hard | 20s | 30 – 56px | 1.3s |uilt with

Pure HTML · CSS · JavaScript — no libraries, no bundler, no runtime dependencies.
