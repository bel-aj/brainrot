# brainrot

Doomscroll terminal visualizers like reels. One full-screen visualizer at a time,
with a caption, fake like counts and a progress bar. It auto-advances, and you can scroll to skip.

```
brainrot              # reels, 12s each
brainrot -t 6         # 6s per reel
brainrot --grid 6     # split-screen mode, up to 9 panes
brainrot --list       # show reels
```

| Key | Action |
|---|---|
| `j` / `↓` / scroll down | next reel |
| `k` / `↑` / scroll up | previous reel |
| `l` / `space` | like |
| `p` | pause |
| `q` / `Esc` | quit |

## Install

```
brew install bel-aj/tap/brainrot
```

## Notes

- Built on its own private tmux server (`tmux -L brainrot`), so it never touches your tmux config or sessions.
- Only one visualizer runs at a time in reels mode, at low priority (`nice`) and with reduced frame rates.
- Any reel whose program isn't installed is skipped.

## Reels

Built in (`brainrot-reels <name>`, also runnable on their own):

| Reel | What it is |
|---|---|
| `rogue` | A roguelike that plays itself on a 400×200 dungeon. It explores, fights, levels up, dies and starts a new run. Has a minimap. |
| `slack` | An endless fake startup Slack channel, with incidents. |
| `life` | Conway's Game of Life in half-block pixels. Reseeds itself when it stalls. |
| `sand` | Falling sand with water, wood, lightning, fire and smoke. |
| `hack` | A movie hacker terminal. |
| `snake` | Snake that plays itself, and plays it safe. |
| `contrib` | Your GitHub contribution graph, as fire (uses `gh` if you're logged in, otherwise demo data). |
| `ticker` | A fake startup stock market plus real local weather from wttr.in. Set `BRAINROT_LOCATION=city`, or `BRAINROT_WEATHER=off` to skip the weather request. |
| `boom` | A night skyline with chain explosions, shockwave rings, screen shake, debris and fireworks. |
| `hyper` | A hyperspace jump: star streaks, a colour tunnel, a flash, then arrival at a procedurally generated planet. |
| `walkaway` | A silhouette in sunglasses walks away from a huge explosion in slow motion, with subtitles. |
| `runner` | A 3-lane endless runner that plays itself, with a story told in big word-by-word captions. |
| `press` | A satisfying hydraulic press crushing cubes, cakes, phones and roadmaps. |
| `bounce` | A bouncing logo going for the corner. Confetti when it hits. |
| `finale` | Classic film endings: a black-and-white foggy runway farewell and a technicolor sunset, each ending on THE END. |
| `arch` | Fake system design diagrams that draw themselves, then run live traffic. Services catch fire, get fixed, and the whole thing gets scrapped for v2. |

Also cmatrix, asciiquarium, cbonsai, tty-clock, and fortune + cowsay.

## License

MIT
