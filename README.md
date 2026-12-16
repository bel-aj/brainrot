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

Visualizers: cmatrix, asciiquarium, pipes.sh, cbonsai, tty-clock, nyancat, sl, fortune + cowsay.

## License

MIT
