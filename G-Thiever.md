# G Thiever

Pickpockets NPCs and steals from stalls, progressing to better targets as your Thieving level rises.

## What it does

- Steals from the target you choose, or works up through the best target you can use.
- Eats when stunned damage brings you low.
- Keeps a dodgy necklace equipped and restocks them as they break.
- Casts Shadow Veil to cut failure rates, when you can.
- Stops at a target Thieving level.

## Before you start

- The Thieving level for the target. **Auto** avoids this by progressing on its own.
- **Shadow Veil** needs *A Kingdom Divided* and the Arceuus spellbook. The plugin skips it if you cannot cast it.
- Dodgy necklaces need to be affordable; they break constantly.
- Food in the bank, or coins to buy it.

## Setup

1. Set **Target**, or leave it on Auto.
2. Set **Food** and **Eat at**. Jug of wine is the default because it heals well and is cheap.
3. Set **Target level** if you want it to stop on its own.

## Settings

### Thieving

| Setting | Default | What it does |
|---|---|---|
| **Target** | Auto | What to steal from; Auto progresses to the best target you can use |
| **Food** | Jug of wine | Food to bank for and eat |
| **Eat at** | `7` | Eat food at or below this many hitpoints |
| **Dodgy necklaces** | `true` | Wear dodgy necklaces while pickpocketing, restocking as needed |
| **Shadow Veil** | `true` | Cast Shadow Veil while pickpocketing when A Kingdom Divided is done |
| **Target level** | `0` | Stop at this Thieving level (0 to never stop) |

## Notes

**Target** covers both pickpocketing and stalls: Man, Baker's stall, Silk stall, Fruit stall, Master Farmer, Bandit, Wealthy citizen, Knight of Ardougne and Menaphite Thug. *Auto* moves you up the list as your level allows.

**Eat at** defaults to `7`, which is low on purpose — pickpocketing damage comes in small stun hits rather than big ones, so eating early wastes food.

**Dodgy necklaces** are worth leaving on for the higher targets. Each one absorbs a number of stuns before crumbling, and the plugin buys replacements as needed.
