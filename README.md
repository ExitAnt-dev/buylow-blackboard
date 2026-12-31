# Buylow Blackboard

Deploy this automated trading bot to **your own Render account** as a background worker. The bot runs from a prebuilt Docker image;
this repository contains **only the Render Blueprint (`render.yaml`)** — no source code.

**Buylow Blackboard** runs three strategies in one bot on one account, with the rules of the TanQuant backtest engine on the exchange's
own candles (daily, 4-hour or 1-hour — chosen in the bot):

- 🐢📈 **Larry Turtle** — the Turtle + Larry Connors RSI2 merge (also Turtle only or Connors only)
- 📐 **R-R** — the Fibonacci ladder of TanQuant's “R-R + Larry Turtle (combo)” screen (long)
- 🧩 **DCA** — the split buying of TanQuant's “Larry Turtle DCA (merge)” screen (long)

Run any one alone, any two, or all three on the same account. In the bot choose **🧩 Pick strategies (Larry Turtle · R-R · DCA)**, or copy a
TanQuant result with **“Copy bot setup”** from the combo or merge screen, paste it into the bot, and switch strategies on or off later under
**🔧 Change Settings → 🧩 Strategies on/off** (to run R-R or DCA without Larry Turtle, switch Larry Turtle off there). The shares of the account are
set in the same place: with Larry Turtle on, R-R and DCA each take 10–90% and Larry Turtle the rest; with it off, R-R and DCA split 100%.

### TanQuant standalone setups

Start with an empty setup and no pending orders. Paste the entire message including the version line and `#END`.

- **Fibo R-R** — send `/fibo` after the bot identifies the symbols. This opens the separate R-R wizard. Confirm each group separately. To return to the combined strategy menu, use `/integrated` after clearing the R-R configuration and resolving orders and positions. Only one engine can run at a time.
- **USA DCA** — review the up/down buy and take-profit percentages, the vault and the quarter-cut switch per asset before starting. With quarter cut off, insufficient cash skips the buy. This import supports TanQuant's single daily purchase. Custom split schedules are declined.

A paste alone never starts new orders. One-way venues cannot hold simultaneous opposing positions in the same contract.

## Deploy to Render

1. Open <https://render.com/deploy?repo=https://github.com/ExitAnt-dev/buylow-blackboard> and sign in to Render.
2. Render reads `render.yaml` and proposes **one background worker in Singapore** (the Render region closest to Blackboard's servers in Tokyo) with a
   **1 GB persistent disk** mounted at `/data` (settings, books and positions survive restarts and redeploys).
3. Enter the environment variables listed below. They are marked `sync: false`, so Render asks you for them on the deploy screen
   and stores them **only in your own Render account**.
4. Click **Deploy Blueprint** and wait for the first deploy to finish.
5. Open Telegram (or Discord) and send **`/start`** to your bot to begin setup.

## Before you deploy

[Blackboard](https://blackboard.fi) is a terminal over two venues, and each has **its own wallet**:

| What you trade | Venue | Funds needed in |
|---|---|---|
| Coins (BTC, ETH, SOL …) | Aster | your Aster balance in Blackboard |
| Stocks · indices · gold · silver | Hyperliquid (HIP-3 `xyz`) | your Hyperliquid balance in Blackboard |

The bot cannot move money between the two: fund the one your symbols use, and if you mix coins and stocks, fund both. The bot tells you when a wallet is
short for the symbols you chose.

In the Blackboard app, in this order:

1. **Apply for API access** — <https://app.blackboard.fi/me/api-access>. Access is opened account by account; until then there is no API key screen.
2. Register an **authenticator app (2FA)** and accept the API terms.
3. **Deposit.** Hyperliquid needs a first deposit of at least 5 USDC before its trading permission can be created.
4. Open the order screen of one market per venue you use and **approve the builder fee** (Blackboard's own trading fee) when it asks. For stocks and gold,
   also turn on the **unified account** and agree to the HIP-3 market notice.
5. **Settings → API keys → create a key:**
   - scopes: **`read`** plus **`trade:aster`** (coins) and/or **`trade:hyperliquid`** (stocks · gold). A key can never withdraw money.
   - expiry: **90 days** is the longest Blackboard allows, and a key cannot be extended. The bot reminds you every day from 7 days before the end.
   - maximum leverage: at least the leverage you will use in the bot. Leave the amount, open-order, market and IP limits **empty** — they also apply to the
     orders that close a position, and a key's limits cannot be changed later (you would have to create a new key).
   - copy the key ID (`bbt_…`) and the secret — the secret is shown **once** — and confirm in the app that you saved it, otherwise the key stays unusable.

**When a key ends** the bot cannot trade or close positions; only the stop orders already on the exchange keep working. Create the new key first, replace both
values in Render → Environment, and restart the service. Saved settings and positions continue.

Blackboard does not serve US persons or sanctioned regions, and its API licence is for personal, non-commercial use — read its terms before you start.

## Environment variables

| Variable | What to enter |
|---|---|
| `BLACKBOARD_API_KEY` | The key ID (`bbt_…`) |
| `BLACKBOARD_API_SECRET` | The secret of the same key |
| `TELEGRAM_BOT_TOKEN` | Bot token issued by [@BotFather](https://t.me/BotFather) |
| `TELEGRAM_CHAT_ID` | Your own Telegram chat ID — the bot ignores every other sender |

### Using Discord instead of Telegram

Put a **Discord bot token** in `TELEGRAM_BOT_TOKEN` and **your own Discord user ID** in `TELEGRAM_CHAT_ID` — the variable names stay the same. The bot
recognises the kind of token by itself; the messages, menus and buttons are the same as on Telegram.

1. <https://discord.com/developers/applications> → **New Application** → **Bot** → **Reset Token**, and copy the token into `TELEGRAM_BOT_TOKEN`.
2. Create a private Discord server of your own and add the bot to it: `https://discord.com/oauth2/authorize?client_id=<Application ID>&scope=bot+applications.commands&permissions=0`
   (Discord lets a bot write to you only while you share a server with it).
3. Discord → User Settings → Advanced → **Developer Mode** on, then right-click your name → **Copy User ID** into `TELEGRAM_CHAT_ID`.
4. Start the service and open the direct message from the bot — type `/start`.

Only that user, and only in the direct message with the bot, can control it. Everyone else and every server channel is ignored. Never share the bot token.

Nothing else to configure: the exchange, trading mode and state-file location are built into the image.

## One position per symbol

Both venues behind Blackboard keep **one position per market** on an account (one-way). All strategies of this bot trade that one account — exchange
sub-accounts are not used — so the bot makes sure two strategies or two directions never fight over one position:

- R-R and DCA buy **long only**. A symbol runs long *or* short: the “Both” direction is not offered, and the Turtle + Connors merge is long only.
  R-R and DCA can be added only while every Larry Turtle line runs long — the bot says why otherwise.
- A setting that would open the opposite side of a position the bot holds — in the wizard, in a pasted setup text or under 🔧 Change Settings — is
  refused with the reason and what you can do instead (keep the direction, change it after the position closes, or remove the symbol with
  “➖ Remove symbol” — the bot lets go and the position stays on the exchange).
- While trading, an entry is skipped (and you are told once) whenever the same symbol holds the opposite side, in the bot's books or on the exchange.
- Strategies on the same symbol and side share that one exchange position. The bot keeps each strategy's quantity in its own books and closes only
  that quantity; after a restart it reconciles the books with the exchange position. A quantity it did not open is left alone and reported, and
  Connors entries wait until it is gone.
- **Do not trade the same symbol by hand or with another bot on this account** — the exchange would merge it into the bot's position.

## Your keys

- The key is read from your own Render environment, held in memory only, and used only to sign requests to Blackboard's API. It is never logged, stored on the
  disk or sent anywhere else. **The bot never asks for a key in the chat** — a message asking for one is not from the bot.
- There is no membership or referral check: the bot talks only to Blackboard, the public price and fear-index sources, and your chat app.

## Important

- **Keep the instance count at 1.** Two instances cause a Telegram `getUpdates` conflict.
- Render **background workers have no free plan** — choose Starter or higher.
- **The bot trades live from the first start; Blackboard has no test network.** Begin with a small allocation and watch one full cycle on your account before
  scaling up.
- The smallest order is 10 USD on Hyperliquid markets; on Aster each market has its own minimum. The bot shows it during setup.
- **Vault = the bot's books only.** Blackboard's API cannot move funds, so the stored share stays in your trading wallet and counts as margin.
- **A restart continues by itself.** With saved settings the bot resumes trading after every restart or redeploy without asking; to stop it,
  suspend the service in Render.

⚠️ Futures trading carries a very high risk of loss. Backtest results do not guarantee future returns.

---

Blueprint spec: <https://render.com/docs/blueprint-spec> · Prebuilt images: <https://render.com/docs/deploying-an-image>
