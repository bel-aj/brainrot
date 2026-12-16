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
| `contrib` | Your GitHub contribution graph, as fire (uses `gh` if you're logged in, otherwise demo data). |
| `ticker` | A fake startup stock market plus real local weather from wttr.in. Set `BRAINROT_LOCATION=city`, or `BRAINROT_WEATHER=off` to skip the weather request. |
| `boom` | A night skyline with chain explosions, shockwave rings, screen shake, debris and fireworks. |
| `hyper` | A hyperspace jump: star streaks, a colour tunnel, a flash, then arrival at a procedurally generated planet. |
| `walkaway` | A silhouette in sunglasses walks away from a huge explosion in slow motion, with subtitles. |
| `press` | A satisfying hydraulic press crushing cubes, cakes, phones and roadmaps. |
| `bounce` | A bouncing logo going for the corner. Confetti when it hits. |
| `finale` | Classic film endings: a black-and-white foggy runway farewell and a technicolor sunset, each ending on THE END. |
| `arch` | Fake system design diagrams that draw themselves, then run live traffic. Services catch fire, get fixed, and the whole thing gets scrapped for v2. |
| `escape` | Balls bounce inside spinning rings, each with a gap. Every escape shatters a ring and adds a ball. |
| `plinko` | A startup Galton board. Watch the bell curve of outcomes (IPO, PIVOT, ZOMBIE...) build up. |
| `sort` | Sorting algorithms visualized, each with a job at the company (bogo sort is roadmap planning). |
| `spin` | Chunky extruded 3D text spinning like a 90s screensaver: SHIP IT, LGTM, ZERO BUGS. |
| `race` | A marble race between departments (INTERN, CTO, LEGAL, QA...), with a live leaderboard and a running win tally. |
| `slots` | A slot machine for startup ideas ("a DAO for grandmas but serverless"). Sometimes it gets FUNDED. |
| `agent` | An autonomous coding agent, unsupervised, solving tasks in the worst possible way, with a live token bill. |
| `launch` | Countdown, ignition, liftoff, staging, space. One in four launches ends in rapid unscheduled disassembly. |
| `lofi` | A rainy night window: city lights, drops sliding down the glass, laptop glow, a steaming mug, occasional lightning. |
| `galaxy` | A spiral galaxy turning around a black hole, with differential rotation so the arms wind up. |
| `stack` | The block-stacking game playing itself: slices fall off, perfects combo, the tower climbs until it doesn't. |
| `cut` | Kinetic sand cutting ASMR: the knife comes down and each slice crumbles into a pile. |
| `dominoes` | A long domino run snaking down the screen, then a wave that stands them all back up. |
| `bingo` | Meeting buzzword bingo, stamped live from the all-hands transcript. |
| `aquarium` | A tank of little startup fish. Every so often THE ACQUIRER swims through and eats a few. |
| `flock` | A starling murmuration at sunset. A hawk sometimes cuts through and the flock ripples around it. |
| `pendulum` | A pendulum wave: each one slightly slower than the last, drifting through patterns and realigning every 60 seconds. |
| `friday` | A live progress bar for the work week, Monday 9am to Friday 5pm, in your local time. |
| `deps` | Installing dependencies. All of them. Forever. With deprecation warnings and an existential vulnerability. |


## License

MIT
