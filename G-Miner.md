# G Miner

Mines ore at any of around seventy sites, either power-mining it or banking it.

## What it does

- Mines the ore you choose at the site you choose, or works both out from your level and location.
- Power-mines (drops the ore) or banks it, depending on **Drop ore**.
- Uses tick manipulation to hold a faster mining cycle.
- Hops worlds when someone else starts mining the same rocks.
- Optionally sells banked ore on the Grand Exchange.
- Stops at a target Mining level.

## Before you start

- The Mining level for the ore you want, and any access requirements for the site.
- Several sites are free-to-play; they are marked `F2P ONLY` in the site list.
- Mining Guild sites need 60 Mining. Amethyst needs 92.

## Setup

1. Set **Ore** and **Site**, or leave both on Auto.
2. Decide whether to **Drop ore** (power-mine) or leave it off to bank.
3. Pick a **Tick manipulation** filler, or set it to None.
4. Set **Target level** if you want it to stop on its own.

## Settings

### Mining

| Setting | Default | What it does |
|---|---|---|
| **Ore** | Auto | Ore to mine (Auto = best for your level at a reachable site) |
| **Site** | Auto | Where to mine (Auto = nearest site you meet the requirements for) |
| **Drop ore** | `true` | Power mine instead of banking |
| **Tick manipulation** | Teak logs | Filler action between mining actions to hold a 3-tick cycle |
| **Hop when crashed** | `true` | Hop worlds when another player is mining the same rocks |
| **Target level** | `0` | Stop once Mining reaches this (0 = never stop) |
| **Sell ore amount** | `0` | Banked ore before selling it on the Grand Exchange (0 = never sell) |

## Notes

**Auto** for both Ore and Site means "the best ore I can mine, at the nearest site I meet the requirements for". Setting one and leaving the other on Auto works fine — pick the ore you want and let it find the site, or pick the site and let it choose the ore.

**Tick manipulation** performs a filler action between mining actions to hold a 3-tick cycle, which is faster than mining alone. The options are guam tar, teak logs and mahogany logs.

**Hop when crashed** watches for another player mining your rocks and moves to a different world rather than competing.
