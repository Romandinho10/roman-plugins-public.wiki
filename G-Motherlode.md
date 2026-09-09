# G Motherlode

Mines pay-dirt at the Motherlode Mine, empties the sack, and spends golden nuggets on the unlocks and upgrades you want.

## What it does

- Mines ore veins, deposits pay-dirt into the hopper, and collects from the sack.
- Clears rockfalls in the way.
- Repairs the broken water wheel struts so the sack keeps filling.
- Unlocks the upper level, the upper hopper and the bigger sack, then buys the coal bag, gem bag and prospector kit, all with golden nuggets.
- Sells the ore and uncut gems it banks on the Grand Exchange.
- Stops at a target Mining level.

## Before you start

- 30 Mining to enter the Motherlode Mine.
- 72 Mining if you want the upper level.

## Setup

1. Set **Mining spot**, or leave it on Auto.
2. Turn on whichever unlocks and purchases you want — the three unlocks and prospector are on by default.
3. Set **Target level** if you want it to stop on its own.

## Settings

### Motherlode

| Setting | Default | What it does |
|---|---|---|
| **Mining spot** | Auto | Which lower level vein cluster to mine (Auto = nearest) |
| **Unlock upper level** | `true` | Spend 100 golden nuggets on restricted mine access |
| **Unlock upper hopper** | `true` | Spend 50 golden nuggets on the restricted hopper (needs the upper level) |
| **Unlock bigger sack** | `true` | Spend 200 golden nuggets on the bigger sack |
| **Buy coal bag** | `false` | Spend 100 golden nuggets on the coal bag |
| **Buy prospector** | `true` | Spend 180 golden nuggets on the prospector kit |
| **Buy gem bag** | `false` | Spend 100 golden nuggets on the gem bag |
| **Repair struts** | `true` | Fix the broken water wheel struts so the sack keeps filling |
| **Target level** | `0` | Stop once Mining reaches this (0 = never stop) |

## Notes

Nugget costs, so you know what you are committing to:

| Purchase | Cost |
|---|---|
| Upper level | 100 nuggets |
| Upper hopper | 50 nuggets (upper level first) |
| Bigger sack | 200 nuggets |
| Coal bag | 100 nuggets |
| Gem bag | 100 nuggets |
| Prospector kit | 180 nuggets |

Purchases happen in the order listed, from the top down, each one as soon as enough nuggets are banked. The upper level needs 72 Mining; the plugin mines downstairs until then.

Once the upper level is unlocked the plugin mines there, using the upper hopper when it has been unlocked too.

**Repair struts** is worth leaving on. When a strut breaks the sack stops filling, and the trip is wasted until it is fixed.

The ore and uncut gems you collect from the sack are banked and then sold on the Grand Exchange on later bank visits. Golden nuggets are never sold.
