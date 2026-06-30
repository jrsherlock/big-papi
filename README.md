# Big Papi — Red Sox Magic Number Countdown

A live, single-page Boston Red Sox magic-number tracker. For the Red Sox fan who doesn't want to wait until September to start the countdown.

**Live site:** https://jrsherlock.github.io/big-papi/

## What it does

- **Magic Number** — auto-computed from the live AL East standings (`163 − Red Sox wins − chaser losses`). When the Red Sox aren't in first, it flips to a Chase Number with the elimination tragic-number underneath.
- **Live data** from the public [MLB Stats API](https://statsapi.mlb.com), refreshed every 60 seconds.
- **AL East standings** with pace bars and the Red Sox highlighted.
- **Recent results + upcoming games** with W/L badges and a real-time countdown to first pitch on the next game.
- **Daily check-in streak** in the top bar (localStorage) — counts consecutive days you visit, gilds gold at 7+ days.
- **Auto-celebration** — when the page detects a fresh Red Sox win since your last visit, confetti bursts and the Red Sox flag flutters.
- **Click the flag** any time to fly it on demand.
- **Comeback DNA** ([wp-overlay.html](wp-overlay.html)) — a stats panel that breaks down *how* the Red Sox win (comeback wins, walkoffs, one-run wins, extra innings) plus the games that got away (losses while trailing into the 9th).

## Run locally

It's a single self-contained HTML file. Any static server works:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Tech

- Vanilla HTML / CSS / JS — no build step, no dependencies.
- Theme: a Fenway Green Monster manual scoreboard, in Red Sox navy + red.
- Bebas Neue + Inter + JetBrains Mono via Google Fonts.
- Hand-rolled canvas confetti.

## Disclaimer

Not affiliated with the Boston Red Sox or Major League Baseball. Data courtesy of the public MLB Stats API.
