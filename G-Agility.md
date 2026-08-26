# G Agility

Trains Agility on rooftop courses, picking up marks of grace and banking for food as it goes.

## What it does

- Runs the rooftop course you choose, or picks the best one you have the level for.
- Picks up marks of grace on the way past.
- Banks for food when it runs out and eats at the threshold you set.
- Optionally alchs while running, so the course time is not wasted.
- Optionally spends marks of grace on graceful, then on amylase packs once the set is complete.
- Stops at a target Agility level.

## Before you start

- The Agility level for the course you pick. **Auto** avoids this by choosing the best course you have unlocked.
- **Canifis** additionally needs *Priest in Peril*.
- **Ape Atoll** needs a greegree. The plugin withdraws the greegree and a royal seed pod if you start away from the island and own one.

## Setup

1. Set **Course**, or leave it on Auto.
2. Set **Food** and **Food quantity**. Set the quantity to `0` if you would rather not eat at all.
3. Set **Target level** if you want it to stop on its own.
4. If you want to alch while running, turn on **Alchemy** and put the item's id in **Alch id**.

## Settings

### Training

| Setting | Default | What it does |
|---|---|---|
| **Course** | Auto | Rooftop course to run (Auto = best unlocked; Canifis needs Priest in Peril) |
| **Target level** | `99` | Stop once Agility reaches this (0 = never stop) |
| **Pick up marks** | `true` | Pick up marks of grace on the course |
| **Spend marks** | Graceful then amylase | Spend marks of grace at Grace in the Rogues' Den |
| **Summer pie boost** | `false` | Keep a summer pie boost up so higher courses unlock sooner |
| **Pie quantity** | `4` | Summer pies to withdraw per bank visit *(only shown when **Summer pie boost** is on)* |
| **Spend marks at** | `0` | Total marks of grace before buying amylase packs (0 = never buy) |
| **Spend termites at** | `0` | Termites before buying amylase packs (0 = never spend) |
| **Sell amylase at** | `1000` | Amylase crystals before selling them on the Grand Exchange (0 = never sell) |

### Supplies

| Setting | Default | What it does |
|---|---|---|
| **Food** | Lobster | Food to bank for and eat |
| **Food quantity** | `4` | Food to withdraw per bank visit (0 = no food) |
| **Eat at** | `20` | Eat when hitpoints fall to this |
| **Alchemy** | `false` | Alch items while running the course |
| **Alch id** | `0` | Item id to alch while training *(only shown when **Alchemy** is on)* |
| **Alch quantity** | `100` | Alch items and nature runes to withdraw per bank visit *(only shown when **Alchemy** is on)* |

## Notes

**Spend marks** controls what happens to marks of grace:

- *Keep* banks them.
- *Buy graceful* buys the graceful set and then stops.
- *Graceful then amylase* buys the set first, then keeps buying amylase packs.

**Spend marks at** and **Spend termites at** are thresholds for buying amylase packs — the plugin waits until you have that many banked before making a trip. **Sell amylase at** puts the crystals on the Grand Exchange once they stack up.

**Summer pie boost** raises your Agility by 5 so a higher course unlocks sooner. It costs a pie per boost, and **Pie quantity** decides how many come out of the bank each trip.
