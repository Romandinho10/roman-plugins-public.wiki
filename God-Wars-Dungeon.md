# God Wars Dungeon

## What it does

- Stocks the trip from the bank, buying anything missing and decanting potions that have piled up.
- Travels to the dungeon — Trollheim teleport, up the mountain, into the entrance, down the rope, through to the encampment.
- Handles the dungeon's one-off obstacles on its own: the first-time conversation with the Knight, tying ropes, and the Armadyl grapple shortcut.
- Prays through the thrower trolls and ice wolves on the mountain, and drops prayers again the moment they are out of range.
- Builds killcount on the faction's minions until the door opens.
- Fights the general on a fixed route, flicking overhead prayers against it and its bodyguards.
- Places, repairs, picks up and reclaims a cannon on the methods that use one.
- Loots the room by value with uniques first, alchs what is worth alching, and casts bones to peaches for more food.
- Hops away from a busy room, and bails out if someone crashes the kill.
- Prays at the faction altar and picks up the pet if you get one while waiting for a respawn.
- Recharges chargeable weapons, and collects from Death after a death.
- Teleports out when supplies run down, or when a break is due, picking the cannon back up first.
- Hands unique drops to a mule and sells the rest of the loot on the Grand Exchange.

## Before you start

**A boss loadout is required.** Nothing runs without one. Everything else falls back.

You also need:

- **God Equipment for protection**. For bandos the plugin checks all four to use the central dungeon area; without the full set it performs killcount in the encampment.
- **An escape teleport you own.** The default is a Varrock teleport tablet, and tablets are withdrawn for you.
- **A way back to Trollheim** — runes, a stony basalt, a chipped tablet or a Ghommal's hilt.
- **Coins**, if anything in your loadout is not already in the bank. See [Loadouts](Loadouts) for how buying and restocking works.

Ropes are withdrawn automatically whenever the dungeon entrance rope, or either Saradomin rope, is still missing.

If your house has a jewellery box or a mounted glory, the plugin will use it as a hop to Edgeville and restore prayer at the pool or altar on the way through.

## Setup

1. Build and save a boss loadout in the **G Loadouts** panel, and enter its name into **Boss loadout**.
2. Pick a **Kill method**. This chooses the route through the boss room as well as the style, so it has to match the gear in your loadout.
3. Set **Food** and **Ranging potions**.
4. Set your **Escape** and **Teleport** to methods you actually own.
5. Start at or near a bank.

## Settings

Every one of the four plugins has these four sections. Extras that only one boss has are marked, and listed again in that boss's section.

### Boss

| Setting | Default | What it does |
|---|---|---|
| **Kill method** | *(per boss)* | Route and style to kill the boss with |

### Loadouts

| Setting | Default | What it does                                                          |
|---|---|-----------------------------------------------------------------------|
| **Boss loadout *** | *(blank)* | Required. Saved equipment loadout to fight the boss with              |
| **Minion loadout** | *(blank)* | Saved loadout to kill minions with; uses the boss loadout if empty    |
| **Killcount loadout** | *(blank)* | Saved loadout to build killcount with; uses the boss loadout if empty |
| **Rune pouch** | None | Which rune pouch to carry, if any |
| **Blowpipe dart** | Amethyst dart | Darts to recharge the blowpipe with |
| **Escape** | Varrock (Tablet) | How to escape when health runs low |
| **Teleport** | Runes | How to get back to the dungeon entrance; a Ghommal's hilt is carried and also lowers the killcount needed for the boss room |
| **Chinchompas** *(Armadyl)* | None | Chinchompas to stock for the chins method                             |
| **Blood spell** *(Armadyl, Zamorak)* | None | Ancient blood spell to heal with during the fight                     |

### Minions & killcount

| Setting | Default | What it does |
|---|---|---|
| **Longrange kc** | `false` | Use the longrange attack style while building killcount |
| **Don't switch styles** | `false` | Never change the attack style; leave whatever is selected in the combat tab |

### Supplies

| Setting | Default | What it does |
|---|---|---|
| **Food** | Cooked karambwan | Food to fill the remaining inventory space with |
| **Ranging potions** | `6` | How many ranging potions to bring (0-20) |
| **Bones to peaches** | Tablet | How to cast bones to peaches, if at all |
| **Leave for ranging potions** | `false` | Return to the bank when out of ranging potions |
| **Antipoisons** *(Zamorak)* | `0` | How many antipoison potions to bring |
| **Antipoison type** *(Zamorak)* | Antidote++ | Which antipoison potion to bring |

Everything below the plugin's own settings — **Other** and **Webhooks** — is documented in [common settings](Common-Settings).

---

# The bosses

## G Bandos

Kills **General Graardor**. Killcount comes from goblins, hobgoblins and jogres.

| Method | Cannon | Built for |
|---|---|---|
| **6:0** *(default)* | no | A crossbow. The simpler of the two. |
| **9:0** | required | A bow of Faerdhinen. Places a cannon and uses cannon clicks in place of some steps. |

**6:0** walks to the first rotation tile the moment Graardor spawns and opens the rotation from there; it never attacks from the reset tile.

**9:0** needs a cannon. A base is withdrawn if you do not own one, set up on a fixed tile at the start of the kill, repaired when it breaks, and picked up before you leave. On the opening rotation it holds for the first couple of bow attacks before it starts moving.

**Killcount** is built in the **central area** rather than the encampment — Bandos is the only one of the four that prefers it — but only while the full four-god set is worn. Without it, it clears the encampment the long way.

## G Saradomin

Kills **Commander Zilyana**. Killcount comes from Saradomin priests, Knights of Saradomin and spiritual warriors — the last of those needs **68 Slayer**, and without it you are left with priests and knights only.

| Method | Cannon | Built for |
|---|---|---|
| **Bowfa** *(default)* | no | A bow of Faerdhinen. |
| **Crossbow** | no | A crossbow. A longer route around the same room. |

Neither uses a cannon. Both handle attack style the same way: past 7 tiles it switches to longrange, inside that it goes back to rapid, and it attacks from the reset tile before it starts moving again.

Both of the Saradomin ropes are checked separately from the dungeon entrance rope, and any missing one is withdrawn and tied on the way through.

## G Zamorak

Kills **K'ril Tsutsaroth**. Killcount comes from imps and bloodvelds — bloodvelds need **50 Slayer**.

| Method | Cannon | Built for |
|---|---|---|
| **Crossbow** *(default)* | no | A crossbow. |
| **Bowfa** | required | A bow of Faerdhinen, with a cannon and cannon clicks. |

Zamorak has two settings the other bosses do not:

| Setting | Default | What it does |
|---|---|---|
| **Antipoisons** | `0` | How many antipoison potions to bring |
| **Antipoison type** | Antidote++ | Which antipoison potion to bring |
| **Blood spell** | None | Blood burst or blood barrage, cast on stacked minions to heal during the fight |

Choosing a blood spell repacks the rune pouch with blood, death and soul or chaos runes instead of the teleport and alching runes.

## G Armadyl

Kills **Kree'arra**. Killcount comes from aviansie. This is the odd one of the four: it does not walk a rotation.

| Method | Cannon | What it does |
|---|---|---|
| **Walk under** *(default)* | no | Stands underneath Kree'arra, stepping back under after each attack. |
| **Chins** | no | Stands on the reset tile and throws chinchompas at a bodyguard stacked with the boss. |

**Walk under** alternates: attack on cooldown, then walk back under the centre of Kree'arra so the ranged and magic bodyguards cannot hit you.

**Chins** waits for a bodyguard to stack within 3 tiles of Kree'arra and throws chinchompas at the pile, switching back to your boss loadout when nothing is stacked. It eats at 69 hitpoints and holds its attack for a few ticks after eating so it does not waste one. **It needs a chinchompa type set, or it has nothing to throw.**

Armadyl has two settings the other bosses do not:

| Setting | Default | What it does |
|---|---|---|
| **Chinchompas** | None | Grey, red or black. 300 are withdrawn per trip on the chins method |
| **Blood spell** | None | Blood burst or blood barrage, cast on stacked minions to heal during the fight |

---

# How it works

## Loadout fallbacks

Only the boss loadout is required. The other two fall back to it, so set them only if you want to fight minions or build killcount in different gear:

| Optional loadout | Falls back to |
|---|---|
| Minion loadout | Boss loadout |
| Killcount loadout | Boss loadout |

## Getting there

Nothing about the trip in needs setting up by hand:

- **The Knight.** On a fresh account the guard at the dungeon entrance has to be spoken to before he will let you past. The plugin does that conversation the first time and never again.
- **Ropes.** Any hole or rock still needing a rope is tied as you reach it, and the rope for it was already withdrawn at the bank. That covers the dungeon entrance and both of the ropes on the Saradomin route.

## Kill methods

A kill method is a route, not just a weapon. Each one is a fixed sequence of tiles the plugin walks and attacks from, built around a specific weapon and attack speed. Picking a method that does not match the gear in your boss loadout makes the rotation drift out of time, and you take hits for it.

Two methods place a cannon — **Bandos 9:0** and **Zamorak Bowfa**. Those routes replace some steps with a click on the cannon to hold position on the attack cycle. The cannon is set up at the start of the kill, repaired when it breaks, and picked back up before the trip ends. If it is ever lost, the plugin walks to Nulodion and asks for a new one before the next trip.

## Killcount

| Plugin | Counts | Requires |
|---|---|---|
| **G Armadyl** | Aviansie | |
| **G Bandos** | Goblin, Hobgoblin, Jogre | |
| **G Saradomin** | Saradomin priest, Knight of Saradomin, Spiritual warrior | 68 Slayer for spiritual warriors |
| **G Zamorak** | Imp, Bloodveld | 50 Slayer for bloodvelds |

Minions already dying are skipped, and it moves on to the next target rather than waiting.

Picking a **Ghommal's hilt** as the Teleport also lowers how much killcount is needed before it enters:

| Teleport | Killcount |
|---|---|
| Runes, basalt, tablet, hilt 1 or hilt 2 | 40 |
| Hilt 3 | 35 |
| Hilt 4 | 30 |
| Hilt 5 | 25 |
| Hilt 6 | 15 |

## Loot and muling

Every drop the plugin picks up is either kept, sold or muled:

- **Uniques** — armour pieces, hilts, godsword shards, Bandos boots, the Saradomin sword and light, the steam battlestaff, Zamorakian spear, staff of the dead and Armadyl crossbow — go to the mule when [muling](Common-Settings#muling) is enabled. Frozen key pieces are untradeable and stay in the bank.
- **Everything else on the faction's loot table** — rune gear, dragon med helms and spears, shield halves, seeds, grimy herbs, ores, logs, runes, adamant platebodies, summer pies, wine of zamorak — is sold on the Grand Exchange on later bank visits, whether or not muling is on.

Anything your loadouts need is kept before that: one of each piece of gear in any loadout, and loadout quantities of consumables multiplied by **Trips to restock**.

## Breaks

A break due from the Break Handler cannot start inside the dungeon. The plugin finishes the current kill, teleports out with the emergency teleport (picking the cannon up first), takes the break at the bank, and travels back afterwards.

## Ironman support

Ironman accounts are detected automatically — there is nothing to turn on — and four things change:

- **Runes.** Earth and air runes are withdrawn instead of dust runes, since dust runes cannot be bought.
- **Loot.** Items only an ironman would want are picked up as well: cosmic runes and limpwurt roots at Bandos, unicorn horns at Zamorak. Everyone else walks past them.
- **Alching.** Items that are useful for ironmen are kept rather than being burned for coins.
- **The boss room.** Ironmen are always in their own instance, so the room is never treated as busy, there is no world hopping, and it always enters on the private-instance starting tile.

Anything a loadout asks for is still bought when it is missing — on an ironman that means the items have to already be in your bank.

## See also

- [Loadouts](Loadouts) — the shared gear system, and how buying and restocking work
- [Common settings](Common-Settings) — banking behaviour and Discord webhooks
