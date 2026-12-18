# Wild Dash

Wild Dash is a dodging game with Lane Hopper movement, Wall Gaps as hazards and Crossing Goal rules. It gets harder as you play, keeps your best score and has sound synthesized in code. Rust, browser window; covered by tests, no extra dependencies.

**Works on:** macOS only. **Edition:** Rust, browser window.

## How it plays

| Part | Choice | What it does |
| --- | --- | --- |
| Movement | Lane Hopper | Hop between fixed lanes |
| Rules | Crossing Goal | Cross to the top again and again |
| Hazards | Wall Gaps | Rows of blocks with gaps to slip through |
| Look | Neon Glow | Glowing vector shapes on a dark board |
| Theme | Ocean Pulse | Accent colour #24F7E7 |

Cross the field to the top, again and again. Every crossing is busier. The field is 13 by 17 cells. The game gets faster with every
level, your best score is kept in the browser, and a game ends when you lose or after at most
625 ticks. Games are deterministic: the same `--seed` always plays out the same way.
All sounds and the music are synthesized by the program at start-up; no audio files are shipped.

## Play

You need [Rust](https://rustup.rs). Then, in this folder:

```bash
cargo run --release
```

Your browser opens the game. Arrow keys or W A S D to move. Hold a key to keep moving. Press `Space` to pause and `M` to
mute. On-screen buttons work too. If the browser does not open, copy the address printed in the
terminal. Press `Ctrl+C` in the terminal to quit.

Options: `--seed N` replays a game, `--port N` fixes the port, `--no-open` only prints the address,
`--smoke` runs a quick self check and prints a JSON summary.

The window listens on `127.0.0.1` only and every request needs a random token printed in the address.

## Development

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
```

## License

MIT, see [LICENSE](LICENSE).
