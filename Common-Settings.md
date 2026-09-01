# Common settings

Every plugin inherits these two sections. They sit at the bottom of the config panel, below the plugin's own settings, and they behave identically everywhere.

## Other

Framework behaviour — how the bot banks, whether it logs, and what it does about membership.

| Setting | Default | What it does |
|---|---|---|
| **High ping** | `false` | Pause a couple of ticks after every bank withdrawal so slow connections can settle |
| **Logging** | `false` | Attach a log console to the bottom of the client |
| **Hide overlays** | `false` | Hide the plugin's overlays |
| **Bank speed** | `Fast` | How many banking actions to perform per tick — Slow (2), Medium (3) or Fast (4) |
| **Renew membership** | `true` | Redeem or buy a bond when membership is about to run out |
| **Trips to restock** | `20` | How many trips worth of supplies the restocker buys at once |

**Bank speed** is the one worth knowing about. It caps how many banking actions happen per tick — Slow is 2, Medium is 3, Fast is 4. Lower it if your connection struggles and withdrawals come out garbled; **High ping** goes further and pauses for a couple of ticks after every withdrawal.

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
