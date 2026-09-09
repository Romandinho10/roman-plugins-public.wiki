# G Gauntlet

Completes the Gauntlet and the Corrupted Gauntlet end to end — gathering, crafting, and killing the Hunllef.

## What it does

- Gathers resources inside the maze: ore, fish, herbs, linum and shards.
- Crafts armour and weapons from what it finds.
- Fights the Crystalline or Corrupted Hunllef, switching styles against its prayers.
- Optionally hops to another world in the same region between runs.
- Posts to Discord when an enhanced crystal weapon seed drops.

## Before you start

- *Song of the Elves*.
- 70+ in the relevant combat skills is the practical floor for Corrupted.

## Setup

1. Set **Mode** to Crystalline or Corrupted.
2. Set **Food** to how many pieces of paddlefish to cook per run.
3. Leave **Armor** and **T3 weapons** on unless you know why you are turning them off.

## Settings

| Setting | Default | What it does |
|---|---|---|
| **Mode** | Corrupted | Mode |
| **Food** | `16` | Food per run |
| **Potions** | `0` | Potions per run |
| **Armor** | `true` | Craft armor |
| **T3 weapons** | `true` | Craft perfected weapons |
| **Runs to hop** | `0` | Hop to another world in the same region after this many completions (0 = disabled) |
| **Webhook** | *(blank)* | Discord webhook to notify on enhanced loot (blank = off) |
| **Only flick when low** | `false` | Keep prayers on normally; flick only below 12 prayer with no potions left |
| **Don't switch styles** | `false` | Never change the attack style; leave whatever is selected in the combat tab |
| **Debug logging** | `false` | Log what the bot decides each tick, so stalls are visible in the client log |

## Notes

**Mode** is the only setting you must get right. *Corrupted* is the harder, more rewarding version; *Crystalline* is the normal one.

**Food** is paddlefish cooked per run. Sixteen is a sensible default; raise it if you are dying, lower it to spend less time fishing.

**Armor** and **T3 weapons** control how much of the run is spent crafting. Turning them off makes runs faster but the Hunllef much harder, which is only worth it at very high levels.

**Runs to hop** changes world after that many completions, staying in the same region. Set it to `0` to stay put.

**Only flick when low** keeps prayers on normally and drops to flicking only below 12 prayer with no potions left. Off by default, which means it flicks throughout.

**Don't switch styles** stops the plugin touching the attack style at all, including the swaps it normally makes against the Hunllef's prayers. Leave it off unless you are managing style yourself.

**Debug logging** writes the decision it makes every tick to the client log. Turn it on only when something is stalling and you want to see why.
