# G Trekking

Runs Temple Trekking routes, handling the random events along the way and claiming rewards at the end.

## What it does

- Runs treks end to end, dealing with whichever events the route throws up.
- Uses protection prayers against trek monsters, either normally or by flicking.
- Eats and drinks energy restores on the way.
- Claims a reward of your choice from reward tokens, or banks the tokens instead.
- Equips and upgrades a melee weapon as your levels rise.
- Stops on a skill target, or once every trek skill reaches a base level.

## Before you start

- Access to Temple Trekking.
- Food and an energy restore in the bank, or coins to buy them.
- **Banked planks** only helps if you actually have planks banked; otherwise bridge events are chopped the slow way.

## Setup

1. Set **Food** and **Energy potion**, or leave both on their defaults.
2. Set **Prayer** to how you want protection prayers handled.
3. Pick a **Reward**, or turn on **Bank reward tokens** to save them for later.
4. Set a stop condition — either **Stop skill** plus **Stop level**, or **Stop base level**.

## Settings

### Trekking

| Setting | Default | What it does |
|---|---|---|
| **Food** | Auto | Food to bank for and eat |
| **Energy potion** | Stamina potion | Energy restore to bring and drink during treks |
| **Prayer** | Flick | How to use protection prayers against trek monsters |
| **Banked planks** | `false` | Bring planks so bridge events skip the chopping |
| **Reward** | Experience tome | Reward to claim from reward tokens |
| **Bank reward tokens** | `false` | Bank reward tokens instead of claiming them *(only shown when **Reward** is on)* |
| **Stop skill** | None | Stop once this skill reaches the stop level |
| **Stop level** | `99` | Level to stop the stop skill at *(only shown when **Stop skill** is on)* |
| **Stop base level** | `0` | Stop once every trek skill reaches this level (0 to disable) |
| **Progressive/Auto weapon** | `true` | Equip the best usable melee weapon, buying an upgrade when needed |

## Notes

**Prayer** has three modes:

- *None* — no protection prayers at all.
- *Normal* — turns the prayer on and leaves it on.
- *Flick* — flicks it each tick, so it costs almost no prayer points. The default.

**Stop skill** and **Stop base level** are separate conditions and you can use either. Stop skill watches one skill and stops at **Stop level**; Stop base level waits until *every* trek skill has reached the level you set. Leave Stop base level at `0` to disable it.

**Reward** picks what the reward tokens are spent on — experience tomes, bowstrings, herbs, lobsters, coal and iron ore, silver bars, pure essence or watermelon seeds.
