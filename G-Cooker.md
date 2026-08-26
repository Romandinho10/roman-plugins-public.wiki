# G Cooker

Cooks raw food at a range, banking between loads.

## What it does

- Withdraws raw food, cooks it at the nearest range, banks the produce.
- Picks the best raw food for your level, or the best you have in the bank if you are an ironman.
- Uses tick manipulation to cook faster than one item per cook cycle.
- Optionally sells the cooked food on the Grand Exchange once enough is banked.
- Stops at a target Cooking level.

## Before you start

- Raw food in the bank, or coins to buy it.
- Auto falls back to Hosidius if you do not have those.

## Setup

1. Set **Food**, or leave it on Auto.
2. Set **Location**, or leave it on Auto.
3. Choose a **Tick method** — see below.
4. Set **Target level** if you want it to stop on its own.

## Settings

### Cooking

| Setting | Default | What it does |
|---|---|---|
| **Food** | Auto | Raw food to cook (Auto = best for your level, or best in stock for ironmen) |
| **Location** | Auto | Where to cook and bank (Auto = Rogues' Den) |
| **Tick method** | Drop (2t) | Tick manipulation while cooking |
| **Sell cooked amount** | `0` | Banked cooked food before selling it on the Grand Exchange (0 = never sell) |
| **Target level** | `0` | Stop once Cooking reaches this (0 = never stop) |

## Notes

**Tick method** decides how aggressively it cooks:

- *None (4t)* — plain cooking, one item at a time.
- *Drop (2t)* — drops an item between cooks to hold a two-tick cycle. The default, and safe with any food.
- *Karambwan (1t)* — one-tick karambwans. Only useful when you are cooking karambwans, and needs the raw supply to keep up.

**Location** picks where it cooks *and* where it banks; the two are always next to each other at every supported location.
