# G Scurrius

Kills Scurrius, the rat king, in melee, magic or ranged — with an optional progression mode that levels you up and buys its own gear.

## What it does

- Fights Scurrius in the style you choose, praying against its attacks and keeping an offensive prayer up.
- Banks between trips for food, restores and combat boosts.
- Loots drops above a value threshold, and alchs the alchable ones during the fight.
- Trades spare Scurrius' spines to Historian Aldo for XP lamps.
- In progression mode, switches style as your levels rise and buys gear upgrades as it goes.

## Before you start

- Enough combat to deal damage and gain XP for it to be worth it.
- Coins in the bank if you want **Progressive gear** to buy upgrades.
- Nothing else — the plugin banks for its own supplies.

## Setup

1. Set **Style** to how you want to fight, or turn on **Progressive styles** to let target levels decide.
2. Set **Food**, **Food quantity** and **Eat at**.
3. Set **Restore potion** and **Restore quantity**.
4. Leave **Boost potion** on Auto unless you want a specific potion.
5. Set **Min loot value** to control what it bothers picking up.

## Settings

### Combat

| Setting | Default | What it does |
|---|---|---|
| **Style** | Melee | Combat style to fight with |
| **Instance** | Public until spine | Which instance to fight in; public until bone weapon |
| **Flick prayers** | `true` | Flick prayers each tick instead of leaving them on |
| **Offensive prayers** | `true` | Keep the best offensive prayer for the chosen style up |
| **Alchemy** | `false` | Alch items during the fight |
| **Alch id** | `0` | Item id to alch during the fight (0 = off) *(only shown when **Alchemy** is on)* |
| **Alch quantity** | `100` | Alch items and nature runes to withdraw per trip *(only shown when **Alchemy** is on)* |
| **Alch loot** | `true` | Alch alchable boss drops during the fight *(only shown when **Alchemy** is on)* |
| **Spec weapon ID** | `0` | Item id of the weapon to special attack the boss with (0 = off) |

### Supplies

| Setting | Default | What it does |
|---|---|---|
| **Food** | Shark | Food to bank for and eat |
| **Food quantity** | `12` | Food to withdraw per trip |
| **Restore potion** | Prayer potion | Which potion to restore prayer with |
| **Restore quantity** | `2` | Restore potions to withdraw per trip |
| **Boost potion** | Auto | Combat boost to drink during the fight (Auto = pick by style) |
| **Boost quantity** | `1` | Boost potions to withdraw per trip |
| **Eat at** | `40` | Eat when hitpoints fall to this |
| **Restore prayer at** | `15` | Drink when prayer points fall to this |
| **Min loot value** | `2000` | Only pick up loot worth at least this much |
| **Bury bones** | `false` | Loot big bones and bury them for prayer xp |

### Progression

| Setting | Default | What it does |
|---|---|---|
| **Progressive styles** | `false` | Pick the style from the target levels below instead of the fixed style |
| **Target Attack** | `60` | Train melee until Attack reaches this (0 = skip) *(only shown when **Progressive styles** is on)* |
| **Target Strength** | `60` | Train melee until Strength reaches this (0 = skip) *(only shown when **Progressive styles** is on)* |
| **Target Defence** | `45` | Train melee until Defence reaches this (0 = skip) *(only shown when **Progressive styles** is on)* |
| **Target Magic** | `50` | Train magic until it reaches this (0 = skip) *(only shown when **Progressive styles** is on)* |
| **Target Ranged** | `50` | Train ranged until it reaches this (0 = skip) *(only shown when **Progressive styles** is on)* |
| **Progressive gear** | `false` | Keep a full gear set for the active style, upgrading and buying as levels allow *(only shown when **Progressive styles** is on)* |
| **Spend spines on lamps** | `true` | Trade spare spines to Historian Aldo for XP lamps |
| **Min spines to trade** | `5` | Only start trading lamps once this many spines are stacked up *(only shown when **Spend spines on lamps** is on)* |

## Notes

### Instances

**Instance** decides where the fight happens:

- *Public until spine* — fights in the public room until you get a Scurrius' spine, then moves to a private instance. This is only faster if you are with multiple people. In public instance, the boss has 1,500 HP while in private only 500.
- *Private* — always private.
- *Public* — always public.

### Progression mode

**Progressive styles** ignores the fixed **Style** setting and picks a style from the target levels instead: it trains melee until Attack, Strength and Defence hit their targets, then magic, then ranged. Set any target to `0` to skip that stage.

**Progressive gear** goes with it — it keeps a full set for whichever style is active, buying upgrades as levels allow. Leave it off if you would rather manage gear yourself.

### Spines and lamps

**Spend spines on lamps** trades spare spines to Historian Aldo for XP lamps. **Min spines to trade** stops it running back and forth for one spine at a time; it waits until that many are stacked up.

### Alching

**Alchemy** with an **Alch id** alchs a specific item during the fight. **Alch loot** is separate and alchs alchable boss drops as they come in — that one is on by default.

**Spec weapon ID** takes the item id of a special attack weapon to use on the boss. Leave it at `0` to never spec.
