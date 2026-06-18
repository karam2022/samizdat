![SAMIZDAT — smuggle the truth past the checkpoints](https://raw.githubusercontent.com/karam2022/samizdat/main/og.png)

# 📡 SAMIZDAT

A one-tap arcade game: you're a courier smuggling the truth past the regime's
checkpoints. Tap to stay airborne, thread the gaps, deliver as much as you can
before you're caught. Built for **playground.dot** at Web3 Summit and hosted on
a `.dot` domain no censor can take down.

**Play:** tap / click / **SPACEBAR** to fly. Beat your best, then beat the board.

## The scoreboard
Top couriers by `.dot` handle, each clickable to their page. Two modes:
- **Local board** (default) — seeded + your own runs. Works anywhere, demos solo.
- **Live board** (Polkadot **Statement Store**) — real *signed* scores from
  everyone playing, live. Activates inside the Polkadot app. See `Board.live` in
  `index.html`: wire it in the Vite scaffold (or a bundled SDK) and test in the
  host. It's TTL-bound, so it's a board of *recent* couriers — a true all-time
  board needs the leaderboard contract.

## Mod this app (please do)
One self-contained `index.html`, no dependencies, no build step. Good first mods:
- **Re-theme** the courier, city, or checkpoints (the canvas `draw*` functions).
- **Add hazards:** patrol drones, sweeping searchlights, a second lane.
- **Make it teach:** swap the "truth delivered" flashes for real suppressed
  facts you want people to read as they play.
- **Wire the live board** (`Board.live`) so the whole room competes for real.

## Deploy your own to .dot
```bash
gh repo create samizdat --public --source=. --remote=origin --push
curl -fsSL https://raw.githubusercontent.com/paritytech/playground-cli/main/install.sh | bash
export PATH="$HOME/.polkadot/bin:$PATH"
pg login
pg drip
pg decentralize --path . --dot samizdat --playground --moddable
```

Code as law, not censors as law.
