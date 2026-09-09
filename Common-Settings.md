# Common settings

Every plugin inherits these sections. They sit at the bottom of the config panel, below the plugin's own settings, and they behave identically everywhere.

## Other

Framework behaviour — how the bot banks, whether it logs, and what it does about membership.

| Setting | Default | What it does |
|---|---|---|
| **High ping** | `false` | Pause a couple of ticks after every bank withdrawal so slow connections can settle |
| **Logging** | `false` | Attach a log console to the bottom of the client |
| **Hide overlays** | `false` | Hide the plugin's overlays |
| **Bank speed** | `Fast` | How many banking actions to perform per tick — Slow (2), Medium (3) or Fast (4) |
| **Trips to restock** | `20` | How many trips worth of supplies the restocker buys at once |
| **Renew membership** | `true` | Redeem or buy a bond when membership is about to run out |

**Bank speed** is the one worth knowing about. It caps how many banking actions happen per tick — Slow is 2, Medium is 3, Fast is 4. Lower it if your connection struggles and withdrawals come out garbled; **High ping** goes further and pauses for a couple of ticks after every withdrawal.

**Trips to restock** also decides how much of a consumable is *kept* when loot is sold or muled — see [Loot](#loot) below.

**Renew membership** redeems a bond from your bank when membership is nearly up, and buys one from the Grand Exchange if you have none.

## Webhooks

Reports pushed to a Discord channel. All of them are off by default and all of them need **Webhook URL** filled in first — the individual toggles do nothing on their own.

| Setting | Default | What it does |
|---|---|---|
| **Webhook URL** | *(blank)* | Discord webhook URL for reports (blank = off) |
| **Runtime milestones** | `false` | Report runtime milestones (1h/10h/24h/72h) with a screenshot |
| **Exit report** | `false` | Report when the plugin stops, with a screenshot |
| **Pet drops** | `false` | Report pet drops |
| **Deaths** | `false` | Report player deaths |

To get a URL: in Discord, open **Server Settings → Integrations → Webhooks**, create one, and copy its URL. Anyone with that URL can post to the channel, so treat it as a secret.

Unique loot is always posted as long as a Webhook URL is specified.

Milestone, exit and death reports attach a screenshot of the client at the moment they fire.

## Muling

A worker account can hand gold and valuable drops to a mule account, and ask the mule for gold when it runs low. The mule is a separate account running the **G Mule** plugin — see [Running the mule](#running-the-mule).

| Setting | Default | What it does |
|---|---|---|
| **Enabled** | `false` | Trade gold with a mule over the comms channel |
| **Host** | `127.0.0.1` | Address of the mule comms server; empty uses this machine |
| **Secret** | *(blank)* | Shared secret matching the mule |
| **Mule at** | `0` | Hand gold over once carried coins pass this; 0 disables giving |
| **Keep** | `5,000,000` | Coins to keep after handing the rest to the mule |
| **Receive below** | `1,000,000` | Ask the mule for gold when coins fall under this; 0 disables receiving |
| **Receive amount** | `5,000,000` | How much to ask the mule for |

Everything except **Enabled** is hidden until it is switched on.

### Giving gold

**Mule at** counts coins only — what you carry plus what is in the bank. Once that total reaches **Mule at** plus **Keep**, the worker withdraws everything above **Keep**, hops to the mule's world, walks to it and trades. Anything it currently owes the mule from an earlier loan is added to the keep so it is paid back first.

### Receiving gold

When carried coins fall under **Receive below**, the worker asks for **Receive amount**, capped by what the mule has spare. The loan is remembered and repaid the next time gold is handed over.

### Items

Valuable drops are handed to the mule in the same trip as the gold, and everything else the plugin considers loot is sold on the Grand Exchange — see [Loot](#loot). Item trades need **Enabled** on; selling does not.

### When it triggers

A trade only starts when the worker is somewhere safe: not in an instance, not in combat, not in the wilderness, and not on an ironman. Plugins narrow this further — the God Wars plugins never mule from inside the dungeon, only from the bank. The worker sends its request first and waits for the mule to be logged in before touching its bank, so a mule that is asleep costs nothing but time.

### Host and secret

Workers and mules find each other on a fixed set of ports, so there is no port to configure. The **Host** is the address the mule's machine is reachable on: leave it at `127.0.0.1` when the mule runs on the same computer, or put the mule machine's LAN address in when it does not.

The **Secret** names the channel as well as protecting it. Every worker with the same secret talks to the same mule, and different secrets never see each other, so you can run several mule pairs — A muling to B, C muling to D — side by side by giving each pair its own secret.

Start the mule before its workers.

## Loot

Plugins that produce loot carry a list of what counts as loot, split into two groups:

- **Uniques** are handed to the mule when muling is enabled — Tombs of Amascut purples, God Wars armour, hilts and godsword shards.
- **Everything else on the list** is sold on the Grand Exchange on the next bank visit — runes, seeds, ores, gems, herbs, rune gear. This happens whether or not muling is on.

Nothing outside the list is ever touched. A plugin without a loot list (the skilling plugins, apart from Motherlode) sells nothing this way.

### What is kept

Before anything is sold or muled the plugin works out how much of it the account still needs:

- Anything in the plugin's **inventory loadout** is kept at its loadout quantity multiplied by **Trips to restock**, so blood runes for thralls or a rune pouch's contents are never sold from under you.
- Anything in an **equipment loadout** keeps one, so a Bandos chestplate in your boss loadout stays while a second one goes to the mule.
- Coins, platinum tokens and untradeable items are never sold or muled.

Only the surplus beyond that goes.

## Running the mule

The mule account runs the **G Mule** plugin instead of a worker plugin. It stands in one place, advertises where it is and how much gold it has, and answers trade requests from workers.

| Setting | Default | What it does |
|---|---|---|
| **Host** | `127.0.0.1` | Address the comms server binds to and clients connect to; `127.0.0.1` means the mule and its workers run on this same machine |
| **Secret** | *(blank)* | Shared secret; requests without it are refused |
| **Max per trade** | `0` | Largest amount of coins this mule will hand out in one trade. 0 means no limit |
| **Decline unknown trades** | `true` | Decline trades from players with no pending request |
| **Convert to platinum** | `1,500,000,000` | Convert coins above this into platinum tokens at a bank; 0 disables |
| **Stay logged in** | `false` | Keep the mule logged in while idle instead of logging out until a request arrives |
| **Report trades over** | `0` | Post a webhook after a trade when the mule received at least this many coins (0 posts every trade) |

### Break Handler is required

**The mule needs the Break Handler plugin enabled, with auto-login set up.** With **Stay logged in** off — the default — the mule logs out whenever it has no requests and logs back in when a worker asks for a trade. Logging back in is done by the Break Handler, so on the mule client:

1. Enable the **Break Handler** plugin.
2. Open its side panel and fill in the login: either tick *Use Jagex account* if the mule is a Jagex account launched through the Jagex launcher, or untick it and enter the username and password.
3. Leave the mule sitting at the login screen or logged in; either works.

Without this the mule will log out and never come back. If you would rather not set it up, turn **Stay logged in** on and the mule stays online permanently — it then works without the Break Handler.

The mule never takes random breaks of its own.

### Gold

The mule keeps its gold in its inventory. Coins and platinum tokens found in the bank are withdrawn on its next bank visit, up to a full stack of each, and everything withdrawable is included in what it advertises to workers. Items received from workers are deposited, and coins above **Convert to platinum** are exchanged for tokens so the stack never overflows.

### Starting it

1. Set **Secret** to the same value the workers use.
2. If workers run on other machines, set **Host** to this machine's LAN address.
3. Start G Mule before the worker plugins, standing where you want trades to happen.

## Breaks

Every plugin registers with the **Break Handler** plugin. If you enable it and set break intervals, breaks are taken at a safe moment — never mid-fight, never with the bank open — and the plugin resumes on its own after logging back in.

Some plugins do extra work to reach a safe moment. The God Wars plugins, which spend most of their time inside an instance, teleport out after the current kill when a break is due, take the break, and return afterwards.
