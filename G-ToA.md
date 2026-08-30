# G ToA

Runs the Tombs of Amascut from the lobby to the loot room — invocations, puzzles, all four path bosses and the Wardens.

## What it does

- Sets the invocation board to the preset you choose, then starts the raid.
- Solves all four puzzle rooms: Het's obelisk, the Scabaras puzzles, the Apmeken baboons and the Crondis water puzzle.
- Fights all four path bosses: Akkha, Ba-Ba, Kephri and Zebak.
- Fights both Warden phases and loots the chest.
- Banks for its own supplies between raids, decants potions, and charges what needs charging.
- Optionally summons greater thralls.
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

- Supplies either in the bank or enough coins to purchase them — food, restores, and combat potions.
- **Thralls** additionally need 76 Magic.

## Setup

1. Build and save your three required loadouts in the **G Loadouts** panel. Name them something short.
2. Enter those names into **Melee loadout**, **Ranged loadout** and **Magic loadout**.
3. Pick a **Raid level** preset.
4. Set your supply counts — **Combat potions**, **Ranging potions**, and whether you want divine potions and sanfew serums.
5. Optionally fill in spec loadouts for the bosses you want to spec.

## Raid levels

**Raid level** sets the invocation board before the raid starts.

| Preset | Notes |
|---|---|
| Manual | Leaves the board exactly as you left it. Use this if you set invocations by hand. |
| Entry (0) | Clears everything. |
| Normal (150) | |
| Expert (300) | |
| Expert (335) | The default, and the baseline the other expert presets are built from. |
| Expert (395) | |
| Expert (400) | |
| Expert (425) | |
| Expert (435) | |
| Expert (545) | |

There is deliberately no 450 preset. At that level the presets would have to include **Dehydration**, which blocks Saradomin brews, and the plugin's supply handling relies on them.

Going from 300 to 435 adds four invocations: Stay Vigilant and Feeling Special (both Akkha-only), plus Walk the Path and Pathmaster. The last two raise every path's level, which makes all four path bosses tankier and their mechanics faster.

### What each preset turns on

The **base set** used by every expert preset is these 24:

Hardcore, Deadly Prayers, On a Diet, Lively Larvae, More Overlords, Blowing Mud, Aerial Assault, Not Just a Head, Arterial Spray, Blood Thinners, Upset Stomach, Double Trouble, Stay Vigilant, Feeling Special, Mind the Gap, Gotta Have Faith, Jungle Japes, Shaking Things Up, Ancient Haste, Acceleration, Penetration, Overclocked, Overclocked 2, Insanity.

| Preset | Invocations |
|---|---|
| Manual | *(none — the board is left alone)* |
| Entry (0) | *(board cleared)* |
| Below 150 | Double Trouble only |
| Normal (150) | Hardcore, On a Diet, Lively Larvae, More Overlords, Aerial Assault, Not Just a Head, Arterial Spray, Double Trouble, Mind the Gap, Gotta Have Faith, Jungle Japes, Shaking Things Up |
| Expert (300) | Base set **without** Stay Vigilant and Feeling Special |
| Expert (335) | Base set |
| Expert (395) | Base + Walk the Path |
| Expert (400) | Base + Walk the Path + Pathseeker |
| Expert (425) | Base + Walk the Path + Pathfinder |
| Expert (435) | Base + Walk the Path + Pathmaster |
| Expert (545) | Base + No Help Needed, Dehydration, Medic!, Boulderdash, Keep Back, Walk for It, Walk the Path, Pathfinder, Try Again |

**Overly Draining is never enabled by any preset.** It makes every special attack cost the full 100%, and the plugin accounts for that when deciding whether it can afford a spec — but if you see it active, you either set it by hand or you are on **Manual**.

## Settings

### Raid

| Setting | Default | What it does |
|---|---|---|
| **Raid level** | Expert (335) | Invocation preset to set before starting; Manual leaves the board alone, Entry clears everything |
| **Stop after** | `0` | Stop once this many raids are completed (0 = never stop) |
| **Flick prayers** | `true` | Flick prayers each tick instead of leaving them on |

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
| **Akkha spec loadout** | *(blank)* | Optional. Saved loadout holding the spec weapon to use on Akkha; falls back to the melee loadout |
| **Kephri spec loadout** | *(blank)* | Optional. Saved loadout holding the spec weapon to use on Kephri; falls back to the stab loadout |
| **Ba-Ba spec loadout** | *(blank)* | Optional. Saved loadout holding the spec weapon to use on Ba-Ba; falls back to the melee loadout |
| **Zebak spec loadout** | *(blank)* | Optional. Saved loadout holding the spec weapon to use on Zebak; must be usable at range |
| **Defence reduction loadout** | *(blank)* | Optional. Saved loadout holding a defence-draining spec weapon; used before the boss spec when set |
| **Warden P1 spec loadout** | *(blank)* | Optional. Saved loadout holding the spec weapon for the obelisk; falls back to the melee loadout |
| **Warden P2 spec loadout** | *(blank)* | Optional. Saved loadout holding the spec weapon for the exposed core; falls back to the melee loadout |
| **Warden P3 spec loadout** | *(blank)* | Optional. Saved loadout holding the spec weapon for the final phase; falls back to the melee loadout |
| **Core whack loadout** | *(blank)* | Optional. Saved loadout holding the big-hit weapon that finishes the Warden core; falls back to the melee loadout |

### Supplies

| Setting | Default | What it does |
|---|---|---|
| **Divine potions** | `false` | Carry divine super combat and divine ranging potions instead of the regular versions |
| **Heart** | None | Magic-boosting heart carried into the raid and used whenever magic is needed |
| **Sanfew serums** | `true` | Carry sanfew serums instead of super restores |
| **Thralls** | `false` | Summon greater thralls with the Book of the dead; needs 76 Magic and the Arceuus spellbook |
| **Rune pouch** | Rune pouch | Pouch carried for thrall runes; fill it with fire, blood and cosmic runes yourself *(only shown when **Thralls** is on)* |
| **Combat potions** | `2` | Super combat potions carried into the raid; 0 takes none |
| **Ranging potions** | `1` | Ranging potions carried into the raid; 0 takes none |

## Notes

### Loadout fallbacks

Every optional loadout falls back to a required one if you leave it blank, so you can set as few or as many as you like:

| Optional loadout | Falls back to |
|---|---|
| Stab loadout | Melee loadout |
| Fast ranged loadout | Ranged loadout |
| Warden core loadout | Melee loadout |
| Akkha spec loadout | Melee loadout |
| Kephri spec loadout | Stab loadout |
| Ba-Ba spec loadout | Melee loadout |
| Warden P1 / P2 / P3 spec loadouts | Melee loadout |
| Core whack loadout | Melee loadout |

**Zebak spec loadout** is the exception — it has no fallback, and whatever you put in it must be usable at range. Leave it blank to skip specs at Zebak entirely.

**Defence reduction loadout** is also special: rather than replacing a boss spec, it is used *before* one. Put a defence-draining weapon in it — a Bandos godsword or dragon warhammer — and the plugin drains first, then specs.

### Supplies

**Divine potions** swaps super combat and ranging for their divine versions. **Sanfew serums** swaps super restores for sanfew serums, and is on by default.

**Combat potions** and **Ranging potions** are counts, not toggles — set either to `0` to bring none.

**Heart** carries an imbued or saturated heart and uses it whenever magic is needed.

### Prayers

**Flick prayers** flicks each tick rather than leaving prayers on. It is on by default and saves a large amount of prayer over a raid.
