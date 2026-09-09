# G ToA

Runs the Tombs of Amascut from the lobby to the loot room — invocations, puzzles, all four path bosses and the Wardens.

## What it does

- Sets the invocation board to the preset you choose, then starts the raid.
- Solves all four puzzle rooms: Het's obelisk, the Scabaras puzzles, the Apmeken baboons and the Crondis water puzzle.
- Fights all four path bosses: Akkha, Ba-Ba, Kephri and Zebak.
- Fights both Warden phases and loots the chest.
- Banks for its own supplies between raids, decants potions, and charges what needs charging.
- Hands unique drops to a mule and sells the common loot on the Grand Exchange.
- Stops after a set number of raids.

## Before you start

**Three loadouts are required.** The plugin will not run without them:

| Loadout | What goes in it |
|---|---|
| **Melee loadout** | Your melee set. This is also the set worn out of the bank. |
| **Ranged loadout** | Your ranged set. |
| **Magic loadout** | Your magic set. |

Everything else is optional and falls back to one of those three.

You also need:

- Supplies either in the bank or enough coins to purchase them — brews, restores and combat potions.
- Fairy rings unlocked and a Dramen or Lunar staff, or the plugin brings a Nardah teleport instead.

## Setup

1. Build and save your three required loadouts in the **G Loadouts** panel. Name them something short.
2. Enter those names into **Melee loadout**, **Ranged loadout** and **Magic loadout**.
3. Pick a **Raid level** preset.
4. Set your supply counts — **Combat potions** and **Ranging potions** — and leave **Auto fill brews/restores** on unless you want fixed counts.
5. Optionally fill in spec loadouts for the bosses you want to spec.

## Raid levels

**Raid level** sets the invocation board before the raid starts.

| Preset | Notes |
|---|---|
| Entry (20) | Double Trouble only. |
| Normal (150) | |
| Expert (300) | |
| Expert (335) | The baseline the other expert presets are built from. |
| Expert (385) | |
| Expert (400) | |
| Expert (435) | |
| Expert (470 - Auto) | The 485 preset without More Overlords — noticeably faster Kephri. No Dehydration: normal healing, no keris needed. |
| Expert (485 - Auto) | The 515 preset without Dehydration — normal healing, no keris needed. |
| Expert (500 - Auto - D) | The 515 preset without More Overlords — noticeably faster Kephri. Dehydration is on: requires a Keris partisan of the sun — see below. |
| Expert (515 - Auto - D) | The full Dehydration preset. Requires a Keris partisan of the sun — see below. |

Going from 300 to 435 restores Hardcore and Aerial Assault, then adds Walk the Path and Pathmaster. The last two raise every path's level, which makes all four path bosses tankier and their mechanics faster.

### What each preset turns on

The **base set** used by every expert preset is these 24:

Hardcore, Deadly Prayers, On a Diet, Lively Larvae, More Overlords, Blowing Mud, Aerial Assault, Not Just a Head, Arterial Spray, Blood Thinners, Upset Stomach, Double Trouble, Stay Vigilant, Feeling Special, Mind the Gap, Gotta Have Faith, Jungle Japes, Shaking Things Up, Ancient Haste, Acceleration, Penetration, Overclocked, Overclocked 2, Insanity.

| Preset | Invocations |
|---|---|
| Entry (20) | Double Trouble only |
| Normal (150) | Hardcore, On a Diet, Lively Larvae, More Overlords, Aerial Assault, Not Just a Head, Arterial Spray, Double Trouble, Mind the Gap, Gotta Have Faith, Jungle Japes, Shaking Things Up |
| Expert (300) | Base set **without** Hardcore and Aerial Assault. Feeling Special stays on deliberately — Akkha's memory replay runs faster with it, and that is the timing the plugin's memory skip is built for. |
| Expert (335) | Base set |
| Expert (385) | Base + Walk the Path |
| Expert (400) | Base + Walk the Path + Pathseeker |
| Expert (435) | Base + Walk the Path + Pathmaster |
| Expert (470 - Auto) | Base **without** More Overlords + No Help Needed, Boulderdash, Keep Back, Walk the Path, Pathfinder |
| Expert (485 - Auto) | Base + No Help Needed, Boulderdash, Keep Back, Walk the Path, Pathfinder |
| Expert (500 - Auto - D) | Base **without** More Overlords + No Help Needed, Dehydration, Boulderdash, Keep Back, Walk the Path, Pathfinder |
| Expert (515 - Auto - D) | Base + No Help Needed, Dehydration, Boulderdash, Keep Back, Walk the Path, Pathfinder |

**Medic!** is never enabled — the OSRS wiki flags it as bad for solo play (scarab swarms attack you throughout the Kephri fight and heal her). More Overlords and Double Trouble stay on: the plugin handles the extra shield-phase scarab and Akkha's doubled specials mechanically, so they are cheap raid levels for it even though the OSRS wiki advises solo players against them.

**The four top presets pair up.** 470 and 485 are the keris-free boards; 500 and 515 are the same boards with **Dehydration** added (the "- D" in the name). Within each pair the only difference is **More Overlords**: 485 and 515 have it, 470 and 500 drop it for a noticeably faster Kephri.

If you own a **Keris partisan of the sun**, it is carried on every preset as an emergency heal — the plugin specs with it when health or run energy gets critical.

**The Dehydration presets (500 and 515)** disable healing potions, so the plugin banks extra restores instead of brews, claims the power bundle from the helpful spirit, and brings a **Keris partisan of the sun** along automatically for its emergency special. If you do not own one but have a **Keris partisan** and a **Jewel of the sun** in the bank, the plugin withdraws them and attaches the jewel to create it. With neither available, it drops to the matching non-Dehydration board — 515 runs as 485 and 500 as 470 — until a keris or jewel shows up in the bank, then returns to the full preset. You can also pick Expert (470 - Auto) or Expert (485 - Auto) directly to run those boards permanently — normal brews and food work there. Under Dehydration most special attacks are withheld — only defence reduction, the Ba-Ba spec and the whack weapon stay enabled.

### Supported invocations

These are the invocations the plugin has logic for — every preset is built from this set:

- **Attempts:** Try Again, Persistence, Softcore Run, Hardcore Run — any of these; they only govern how many attempts you get.
- **Helpful Spirit:** Need Some Help?, Need Less Help?, No Help Needed.
- **Paths:** Walk the Path, Pathseeker, Pathfinder, Pathmaster — all boss logic is path-level aware.
- **Restoration:** On a Diet, Overly Draining, and Dehydration (bring a Keris partisan of the sun).
- **Kephri:** Lively Larvae, More Overlords, Blowing Mud, Aerial Assault, and Medic! (handled via a wider dung ring, but the OSRS wiki advises against it solo — the presets never enable it).
- **Zebak:** Not Just a Head, Arterial Spray, Blood Thinners, Upset Stomach.
- **Akkha:** Double Trouble, Keep Back, Stay Vigilant, Feeling Special.
- **Ba-Ba:** Mind the Gap, Gotta Have Faith, Jungle Japes, Shaking Things Up, Boulderdash.
- **Wardens:** Ancient Haste, Acceleration, Penetration, Overclocked, Overclocked 2, Insanity.
- **Prayer:** Deadly Prayers.

**Not supported:** Quiet Prayers (the plugin does not compensate for weakened protection prayers) and the whole time-limit family — Walk for It, Jog for It, Run for It, Sprint for It (the plugin has no awareness of the raid timer).

## Settings

### Raid

| Setting | Default | What it does |
|---|---|---|
| **Raid level** | Expert (470 - Auto) | Invocation preset to set before starting; Entry sets Double Trouble only |
| **Start BaBa** | `true` | Do the paths in the order Ba-Ba, Kephri, Akkha, Zebak; off uses Zebak, Kephri, Akkha, Ba-Ba |
| **Stop after** | `0` | Stop once this many raids are completed (0 = never stop) |
| **Raids to hop** | `0` | Hop to another world in the lobby after this many raids (0 = disabled) |
| **Flick prayers** | `true` | Flick prayers each tick instead of leaving them on |
| **Don't switch styles** | `false` | Never change the attack style; leave whatever is selected in the combat tab |
| **Mage Zebak (Shadow)** | `false` | Use the magic loadout on Zebak instead of the ranged loadout |
| **Force main weapon on boulders** | `false` | Use the ranged loadout on Ba-Ba's boulders instead of the fast ranged loadout |
| **Force 2nd power bundle** | `false` | Always claim the power bundle for the second supply bundle instead of life |

### Loadouts

| Setting | Default | What it does |
|---|---|---|
| **Melee loadout *** | *(blank)* | Required. Saved equipment loadout to fight melee-style with, and the set worn out of the bank |
| **Ranged loadout *** | *(blank)* | Required. Saved equipment loadout to fight ranged-style with |
| **Magic loadout *** | *(blank)* | Required. Saved equipment loadout to fight magic-style with |
| **Stab loadout** | *(blank)* | Optional. Saved loadout for stab attacks; falls back to the melee loadout |
| **Fast ranged loadout** | *(blank)* | Optional. Saved loadout for fast ranged attacks; falls back to the ranged loadout |
| **Blowpipe dart** | Dragon | Dart the blowpipe is loaded with when it needs charging |
| **Warden core loadout** | *(blank)* | Optional. Saved loadout with a fast melee weapon for the Warden core; falls back to the melee loadout |

### Specs

| Setting | Default | What it does |
|---|---|---|
| **Kephri spec loadout** | *(blank)* | Optional. Saved loadout holding the spec weapon to use on Kephri; falls back to the stab loadout |
| **Defence reduction loadout** | *(blank)* | Optional. Saved loadout holding a defence-draining spec weapon; used before the boss spec when set |
| **Warden P1 spec loadout** | *(blank)* | Optional. Saved loadout holding the spec weapon for the obelisk; falls back to the melee loadout |
| **Warden P2 spec loadout** | *(blank)* | Optional. Saved loadout holding the spec weapon for the exposed core; falls back to the melee loadout |
| **Warden P3 spec loadout** | *(blank)* | Optional. Saved loadout holding the spec weapon for the final phase; falls back to the melee loadout |
| **Core whack loadout** | *(blank)* | Optional. Saved loadout holding the big-hit weapon that finishes the Warden core; falls back to the melee loadout |

### Supplies

| Setting | Default | What it does |
|---|---|---|
| **Heart** | None | Magic-boosting heart carried into the raid and used whenever magic is needed |
| **Sanfew serums** | `true` | Carry sanfew serums instead of super restores |
| **Combat potions** | `2` | Super combat potions carried into the raid; 0 takes none |
| **Ranging potions** | `1` | Ranging potions carried into the raid; 0 takes none |
| **Auto fill brews/restores** | `true` | Fill the remaining inventory slots with brews and restores automatically |
| **Brews** | `8` | Saradomin brews carried into the raid *(only shown when **Auto fill brews/restores** is off)* |
| **Restores** | `3` | Super restores or sanfew serums carried into the raid *(only shown when **Auto fill brews/restores** is off)* |
| **Pickaxe from bank** | `true` | Deposit the best owned pickaxe in the lobby cavity so the Het statue hands it out |

## Notes

### Loadout fallbacks

Every optional loadout falls back to a required one if you leave it blank, so you can set as few or as many as you like:

| Optional loadout | Falls back to |
|---|---|
| Stab loadout | Melee loadout |
| Fast ranged loadout | Ranged loadout |
| Warden core loadout | Melee loadout |
| Kephri spec loadout | Stab loadout |
| Warden P1 / P2 / P3 spec loadouts | Melee loadout |
| Core whack loadout | Melee loadout |

**Defence reduction loadout** is also special: rather than replacing a boss spec, it is used *before* one. Put a defence-draining weapon in it — a Bandos godsword or dragon warhammer — and the plugin drains first, then specs.

### Supplies

**Sanfew serums** swaps super restores for sanfew serums, and is on by default.

**Auto fill brews/restores** fills whatever inventory space is left after gear, potions and travel items with brews and restores at roughly three brews per restore (one per restore with a keris partisan of the sun). Turn it off to set **Brews** and **Restores** by hand.

**Combat potions** and **Ranging potions** are counts, not toggles — set either to `0` to bring none.

**Heart** carries an imbued or saturated heart and uses it whenever magic is needed.

**Pickaxe from bank** drops your best pickaxe into the lobby cavity so the Het statue hands it back inside the raid, saving an inventory slot.

### Getting there

With fairy rings unlocked and a Dramen or Lunar staff owned, the staff is worn to the raid. Without either, one Nardah teleport scroll is carried instead and restocked in bulk like any other consumable.

### Loot

Purples — Tumeken's shadow, Osmumten's fang, Lightbearer, Elidinis' ward, the Masori pieces, the thread, breach, eye, jewel and the fang ornament kit — are handed to the mule when [muling](Common-Settings#muling) is enabled. Common loot — runes, seeds, ores, coal and uncut gems — is sold on the Grand Exchange on later bank visits. Anything your loadouts use is kept first: a fang in your melee loadout stays, a second one goes.

### Prayers

**Flick prayers** flicks each tick rather than leaving prayers on. It is on by default and saves a large amount of prayer over a raid.
