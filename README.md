# 🦆 Rubber Duck Catch

A gentle, tap-to-catch game made for a 7-year-old. Rubber ducks bob across the water and you tap them to scoop them up with a net. Nobody shoots anything and you can't lose. You catch as many ducks as you can in 60 seconds.

**▶ Play it here: https://gjinich.github.io/my-first-prototype/**

It's built for iPhone Safari in portrait mode, and it also works with a mouse in any desktop browser.

## How to play

1. **Pick a player.** Tap your player card on the start screen. Tap **+** to add a new player: give them a name and choose a duck avatar (colour and hat). To edit or delete a player, press and hold their card.
2. **Press ▶** to start a round.
3. **Tap the ducks** before they float away. Each catch adds to your 🦆 counter, and the ⏱ bar shows how much time is left.
   - 🟡 Yellow duck: **1 point**
   - 🩷 Tiny pink duck: **2 points** (it's small and quick)
   - ✨ Golden duck: **3 points** (it's rare)
4. **When the round ends** you see your score, and a ⭐ if you beat your best. Tap **↻** to play again or **👥** to switch players.

Missed ducks just float off the screen. There are no lives and no penalties. Ducks show up a little more often as the round goes on, but the game stays easy.

Each player's best score is saved in the browser on that device (`localStorage`), so it's still there next time.

## Running it locally

The whole game is one file, `index.html`: plain HTML, CSS and JavaScript with no build step and no dependencies. Open it in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then go to http://localhost:8000.

## How I built it with Claude Code and GitHub

I made this project with [Claude Code](https://claude.com/claude-code) and didn't write the code by hand. Each step was a short conversation, and each one ended up as a pull request on GitHub:

1. **Plan first.** I described the game I wanted: something like a duck-hunting game, but kind, simple and easy to play on a phone for a young kid. Claude wrote [`PLAN.md`](PLAN.md), which covers the gameplay, the special ducks, the touch details for small fingers, and the limits (no frameworks, no build step). I merged it as PR #1.
2. **Build the game.** Working from the plan, Claude built the full game as a single `index.html`. The ducks are SVG drawn in code, so there are no image files. I merged it as PR #2.
3. **Add player profiles.** Next I asked for players with duck avatars and their own best scores. Claude added that, and it went in as PR #3.
4. **Publish.** GitHub Pages serves the `main` branch from the repo root. Every merged PR goes live at the link above with nothing extra to deploy.

The pattern was the same every time: I described what I wanted in plain words, Claude made the change on its own branch and opened a pull request, I tried it out, and then I merged it. GitHub kept the history and handled the hosting.
