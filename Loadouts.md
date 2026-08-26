# Loadouts

A **loadout** is a saved set of equipment and inventory items, stored under a name. Plugins use loadouts to know what to wear and what to withdraw, so banking is consistent and you are never guessing what the bot will take.

Loadouts are managed in the **G Loadouts** side panel, which is installed with the plugins.

## Do I need to set one up?

If the plugin asks for one, then you need to.

## Creating a loadout

1. Open the **G Loadouts** panel.
2. Wear the gear and carry the inventory you want to save.
3. Type a name into the **Loadout name** field.
4. Press **Save worn** to capture what you are currently wearing.

The name you give it is what you type into a plugin's config field later, so keep them short and obvious — `melee`, `ranged`, `bgs`.

## Editing a loadout

Click any slot in the panel to change it:

- **Double-click** a slot to set the item in it.
- **Clear** empties a slot.
- **Del** removes the loadout.
- **Copy** duplicates the selected loadout under a new name — useful for making a spec variant of a set you already have.

## Stack sizes

Stackable items — runes, arrows, darts, teleport tabs — carry a **Minimum** and **Maximum** quantity as well as the item itself. Right-click a stackable slot and choose **Edit stack size** to set them.

- **Minimum** is the point at which the plugin decides you need more.
- **Maximum** is how many it withdraws.

This is what stops a plugin from restocking ammunition every single trip, or from taking a full stack when a handful will do.

## Buying and restocking

You do not need to stock your bank before starting. Anything a loadout asks for is bought for you:

- **Missing items are purchased.** If a loadout item is not in your bank, the plugin buys it rather than refusing to start.
- **Consumables are restocked when they run out.** Food, potions, runes and ammunition are re-bought mid-session without stopping the trip.

All you need to supply is the coins.

### Buying in bulk

Consumables are not bought one trip at a time. **Trips to restock** in [common settings](Common-Settings) decides how many trips' worth are bought at once — 20 by default, so a restock run covers a long stretch before it has to shop again.

This is where the **Minimum** stack size matters: it is the level at which an item counts as run out and triggers a restock.

### Items bought as notes

A rune pouch and a looting bag cannot be bought directly. The plugin buys the promissory note for them instead and redeems it, which happens on its own and needs nothing from you.

## Where loadouts are stored

Loadouts are saved as files in the `g-loadouts` folder inside your RuneLite directory. They persist across updates, and you can back them up or copy them between installs by copying that folder.
