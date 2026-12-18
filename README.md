[![make.fun competition](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/c/best-card-game-20261218-0000)
[![make.fun rank](https://make.fun/badge/best-card-game-20261218-0000/ningchangrun-arch/makefun-card-game-20261218/rank.svg)](https://make.fun/c/best-card-game-20261218-0000)
[![make.fun reward](https://make.fun/badge/best-card-game-20261218-0000/ningchangrun-arch/makefun-card-game-20261218/reward.svg)](https://make.fun/c/best-card-game-20261218-0000)

# Emberfall Duels

A complete, original lane card duel that plays offline in a desktop browser.
Night is falling on the last lighthouse, and its Keeper will not share the
flame. You are the Sparkbearer: build your board across three lanes, spend
your lantern oil wisely, and bring the Keeper's life from 24 to zero before
yours gutters out.

![Mid-duel: both hands, both boards, life totals and oil on the table](screenshots/1-play.jpg)

## How to play

Open `game/index.html` in a desktop browser (no network, no build step), or
serve it locally:

```sh
node serve.ts        # http://localhost:8080
```

- **Play** — click a card in your hand, then a glowing lane. The blue gem is
  the oil cost; the orange badge is attack, the red badge is health. Spells
  (Kindle, Flare Lance, Second Wind) cast with one click.
- **Clash** — press **End Turn** and every ready creature strikes the lane
  opposite it, or the hero standing behind an empty lane. Creatures trade
  damage when they meet head-on; *Swift* creatures strike the turn they arrive.
- **Prevail** — lantern oil refills and grows by one each round (up to 6) and
  you draw a card. The Keeper plays its own hand with the same rules. First
  hero to 0 life loses the light.

Keyboard: `1`–`7` select a card, `Q`/`W`/`E` play it to the left/middle/right
lane, `Space`/`Enter` ends the turn, `Esc` deselects.

## What's inside

- `game/index.html` — the whole game: a 24-card deck per duellist drawn from a
  16-card pool across four suits (ember ♥, tide ♠, stone ♦, gale ♣), arrival
  effects (burn, mend, draw), swift attackers, an AI opponent that blocks
  threatened lanes and spends its oil greedily, title / victory / defeat
  screens, and deterministic screenshot states (`?shot=title|play|win|loss`).
- `main.ts` — Node 22 entry point that copies `game/` and `screenshots/` to
  the output directory and writes `dossier.json` via `vendor/makefun-game.ts`.
- `serve.ts` — tiny static server for local play.
- `screenshots/` — real renders of the game: a mid-duel table, the title
  screen, victory, and defeat.

## License

MIT — see `LICENSE`.
