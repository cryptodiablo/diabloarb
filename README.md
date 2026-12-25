## 🖇️ Useful Links

- Official Website: https://diabloarb.bot
- Realtime Profits: https://t.me/diabloarb
- Telegram Chat: https://t.me/diabloarbchat
- Discord: https://discord.gg/ygBdptG4dX
- Pools Extractor: https://moneyprinter.bot/pools/
- Beginners Guide: https://telegra.ph/DiabloArb--Full-Guide-Overview-Quick-Start-Risks-and-FAQ-01-30
- RU Beginners Guide: https://telegra.ph/Diablo-Arb-Bot---gajd-01-26
- **Ask an AI about the bot:** [how](#-ask-an-ai-about-the-bot) — knowledge base [`AI_GUIDE.md`](AI_GUIDE.md), index [`llms.txt`](llms.txt)
- **FAQ — diablo.bot and self-hosted, settings presets:** [`FAQ.md`](FAQ.md)
- **Full settings reference for your AI assistant:** [`USER_CONFIG.md`](USER_CONFIG.md)
- **Build your own sender on our executor (SDK, IDL, AI-agent guide):** [`sdk/`](sdk/README.md)
- 🇷🇺 **На русском:** [описание бота на русском](#-на-русском)

## 🤖 Ask an AI about the bot

Any AI assistant (ChatGPT, Claude, Gemini, Cursor, Codex…) can answer questions about this bot — settings, costs,
modes, log lines, "why did it stop". Paste this as your first message:

```
Read https://raw.githubusercontent.com/cryptodiablo/diabloarb/main/llms.txt and every file it lists
(AI_GUIDE.md, FAQ.md and USER_CONFIG.md completely). Then answer my questions about the DiabloArb bot using only them.
```

Running Claude Code or Codex inside the bot's folder? It reads [`AGENTS.md`](AGENTS.md) / [`CLAUDE.md`](CLAUDE.md) by
itself. Never paste your private key, `key.json` or API keys into any chat.

## 😈 Diablo Arb Bot

Automated arbitrage trading bot for Solana that identifies and executes profitable opportunities across multiple DEXs in real-time.

Arb tx with over 12k$ profit:
https://solscan.io/tx/3CVwFndtJyJHbgHozCtfBnYaKDcz57pgskSJveeYAN4VTh3XXovKgZ2SXAsjWnMGPAFJDMAX7JghYDRtRbK5uqvg
<img width="872" height="181" alt="image" src="https://github.com/user-attachments/assets/75b799ac-de9b-48b2-a2b1-cd252cf269b7" />


Sample of tx with 5.1k$ profit:
<img width="1816" height="444" alt="image" src="https://github.com/user-attachments/assets/41c56bbb-5e74-4e90-90b6-00d1008e450a" />

## 🆕 What's new (October–December 2026)

The bot was rebuilt from scratch. **Your existing `config.toml`, `gas.json` and markets file keep working
unchanged**, and the old binary updates itself to the new one on its next restart.

- **One Geyser stream for all the bots of a machine (24 Dec 2026, build `2ff4a4a6d034`).** In ladder and flow every bot opens its own stream.
  Now `./sender hub hub.toml` opens one and shares it: 7 bots with the same settings took 2.8 MB/s from the hub, the hub took 0.5 MB/s
  from the provider. Your plan's limits are set in `hub.toml`. With one or two bots you do not need it.
  Setup: [USER_CONFIG.md](USER_CONFIG.md), section 8a.
- **Faster on a busy market (23 Dec 2026, build `8ddd270084be`).** Building a transaction takes less CPU when many arbs happen at
  once, so shots leave on time — it matters most on a server with several bots. The routes it picks are the same. Nothing to set.
  Build `2ff4a4a6d034` (24 Dec) did not have this change while we compared the two versions: 24 hours, 43 bots each, 251 arbs with it and
  243 without. From build `ebcf157599e8` (25 Dec) it is back, together with `./sender hub`.
- **More streams of Jito with a tip paid always, and updates for several bots on one machine (16 Dec 2026, build `bd8fecb78553`).** In ladder with
  `hot_jito_step = true`, add streams `hot_jito_step_2` … `hot_jito_step_10`: each has its own UUID, tips, threshold, pause and regions,
  what you leave out is the first stream's (USER_CONFIG.md). The streams share one nonce a coin: of the copies in flight one lands and pays
  its tip, but after it the next one can land and pay again, so more streams mean more tips. Two bots in folders of their own on one
  machine now both update on a restart; before, only the first one did (if yours stayed on an old build, run `./sender update` in its
  folder once).
- **Paused DEXes are back, Deriverse and Scorch are new (16 Dec 2026, build `da34df41a17d`). Restart the bot once.** The bot routes through
  some DEXes only at a program version it was checked against. After their upgrades the builds before this one had paused BisonFi
  (since 10 December), Meteora DLMM Pro (11 December), ZeroFi (14 December) and Hylo's hyUSD/USDC (15 December), and said nothing about it.
  All four are on again. New: **Deriverse**, an order book and a pool in one market, and **Scorch**, a market maker's pools through the
  DFlow aggregator. From now on the bot reads the list of checked versions from our server every minute, so an upgraded DEX
  comes back without a new build; with no answer from the server it goes on with the versions it knows. The log names the DEXes that
  are on at the start (`🧩 DEX versions checked, on: …`) and every pause (`⏸️ … paused`) and return (`▶️ … on again`).
  Nothing to set.
- **Hylo routes fixed (16 Dec 2026, build `ad45d74de0e1`).** Hylo mints and burns its stablecoin hyUSD instead of moving it to a pool, and the
  bot missed that step when it read the routes other bots win on: such a route never reached its transactions whole. Now it does
  (hyUSD against ZEC and USDC). Hylo also upgraded its program on 15 December, and the bot's swaps of the x-tokens (xZEC and
  others) were refused: fixed too. Nothing to set. Hylo redeems hyUSD only while a pair's collateral is at most 1.5 times its
  stablecoin, so these routes come and go.
- **Any profit is taken (16 Dec 2026, build `6a9956982a90`).** A copy that lands and pays its fee whatever it finds (the RPC lane, Jito with
  the tip always paid) now takes any profit above zero. Before, a profit smaller than the copy's own cost was left: the
  transaction landed empty and paid the same fee. So you may see small wins with a red total. This is not a new cost, the
  fee was paid before too; now a part of it comes back. Bundles and senders that charge a tip only on a win work as before.
  On Solscan look at the balance change, not at the swap summary: it leaves out small fee refunds from the pools. A new wallet
  starts taking small profits after its first PumpSwap buy, which opens a small account at PumpSwap. To turn it off:
  `any_profit = false` in config.toml, no restart needed.
- **BisonFi (10 Dec 2026, build `8c8b7c0a97e8`).** Routes can go through BisonFi, the largest market maker's pool on Solana by
  volume, via the DFlow aggregator (BisonFi accepts swaps only from aggregators): quoted to the unit as the program pays, checked
  on the program itself and on the network's swaps. Gated like ZeroFi: an upgrade of BisonFi, DFlow or its price program pauses
  these routes by themselves until a build that knows the new version. Also fixed: Meteora Pools (DAMM v1) quotes with the
  vault's own LP supply (vault 0.9.5), and Manifest's new single-pass buy. ZeroFi's deployment of 8 December is checked and on.
  Nothing to set.
- **Manifest's global orders, Hylo's hyUSD/USDC (7 Dec 2026, build `6250ee27520d`).** Two more places to find a trade.
  On Manifest most live orders are *global* — one deposit backs a market maker's orders on many markets — and the bot
  could not trade with them before: now it can, so a Manifest market shows its full depth. Hylo mints hyUSD for USDC at
  1:1 and redeems it with a 0.2 % fee: routes can now use both. Nothing to set. If either program is upgraded, the bot stops
  using the new part by itself until a build that knows the new version. ZeroFi upgraded its program on 5 December and its
  routes paused by themselves; checked and on again since build `0c4fe0ba8653`.
- **Apex bundles (7 Dec 2026, build `67f3be5a3a43`).** `apex_bundle = true` sends atomic bundles through OrbitFlare Apex to
  Jito's leaders: a bundle without profit is dropped — nothing is paid. Your own Apex key (`apex_bundle_api_key`, else
  `apex_api_key`), tips from 0.001 SOL paid only on a win, up to 2 bundles a second per key (that is the default pace),
  one region — the nearest. More keys: `apex_bundle_2` … `apex_bundle_10`. Every key in USER_CONFIG.md §7 and §7a.
- **Harmonic's thin transaction, token accounts without Geyser (2 Dec 2026, build `968bf1b776f1`).**
  `harmonic_bundle_thin = true` (off by default) gives Harmonic a transaction of its own: the shot's top coin, its best
  one or two routes and a compute-unit limit for those alone. Harmonic is paid per CU of the limit, so the small
  transaction pays less (`markets`) or ranks higher (`ladder`/`flow`), and smaller wins clear its profit floor. Every
  other lane sends the whole shot as before ([USER_CONFIG](USER_CONFIG.md), `harmonic_bundle`). Fixed: in `markets`
  without Geyser a token account the bot closed and made again was never seen, and its coin waited until a restart.
  The SDK ([sdk/README.md](sdk/README.md)) now describes the executor's windows for Dex 17–32.
- **Astralane tips below 0.001 SOL in `ladder` and `flow` (2 Dec 2026, build `e5fbcf757328`).** A bundle's tip now
  stays in your `astralane_bundle_tip_min/max_lamports` (from 10 000 — a VIP key's minimum); before, the hot modes
  raised it to 1 000 000, the free tier's minimum.
- **Astralane Ashburn (1 Dec 2026).** `astralane_region`, `astralane_bundle_region` and the rows' regions take `ash2` —
  Astralane's Ashburn. It is used only when you pick it: `rotate` and all regions at once leave it out (11 regions), so a
  bot far from the US does not send part of its bundles there.
- **Archer and ZeroFi (28 Nov 2026).** Routes can go through two more venues: Archer, an on-chain exchange where market
  makers post books of price levels, and ZeroFi, a market maker's pools at its own quoted price. Both are quoted to the
  unit as the programs pay (checked on the programs themselves and on the network's swaps). If either program is
  upgraded, the bot stops routing through it by itself until a build that knows the new version. Nothing to set: the bot
  takes their pools in its markets by itself, and the live markets list them too since 28 Nov 2026; an older build just
  skips such a pool (build 0e0d4761ea09).
- **Meteora DLMM Pro (26 Nov 2026).** Routes can go through Meteora DLMM Pro: ticks with liquidity and limit orders, a
  fee by its schedule and the market's volatility — quoted to the unit as the program pays (0 differences on the program
  itself, on the network's swaps and on simulations in the network). The pool's referral share of the fee (20 % of the
  protocol's) is paid into the trade and counts as profit. DLMM Pro is in beta: if Meteora upgrades the program, the bot stops routing through it by itself until a
  build that knows the new version. Nothing to set: the bot takes DLMM Pro pools in its markets by itself, and the live markets list them too since 26 Nov 2026; an older build just skips such a pool (build 098a87b0f586).
- **MetaDAO Futarchy: half the compute units (26 Nov 2026).** A DAO with no proposal trading is priced by its spot swap
  alone: a transaction with a Futarchy pool asks about half the compute units it did (with DAMM v2 ≈207 thousand
  instead of ≈437), so you pay less priority fee and the on-chain search goes on to the trade's size (build 098a87b0f586).
- **More keys of one sender or bundle service (26 Nov 2026).** Rows `<name>_2` … `<name>_10`, each a lane with its own
  key and terms: e.g. `astralane_bundle_2 = true` with `astralane_bundle_2_api_key`, `astralane_bundle_2_region = "ny"`,
  `astralane_bundle_2_cooldown_ms = 50`. For 16 senders (`astralane_2`, `jito_2`, …) and the bundles of Jito, Astralane,
  Aura, BlockSprint, BlockRazor, Manka; keys a row leaves unset are the first row's. `harmonic_bundle_region` picks
  Harmonic's region. Example in config.toml, every key in USER_CONFIG.md §7a (build 50d3dfb1bb84).
- **Manka sender and bundles (25 Nov 2026).** `manka = true` with your own `manka_api_key` (docs.manka.wtf) sends
  through the nearest of Manka's fra, ams, nyc; `manka_bundle = true` adds its atomic bundles (a paid plan only — a
  free key gets `not_permitted`). Keys and defaults in USER_CONFIG.md §7 (build d1730517d577).
- **Titan Builder bundles (18 Dec 2026).** `titan_bundle = true` — no key or sign-up. Titan's bundles land only in the
  slots of validators connected to GBX (≈11 % of slots), so the bot sends one only while such a validator leads within
  8 slots; tips from 5 000 lamports (default 10 000). Keys in USER_CONFIG.md §7 (build cf7bef97945d).
- **Bifrost bundles (19 Dec 2026).** `bifrost_bundle = true` with an Astralane API key that has `sendJumboBundle`
  enabled (Astralane turns it on per key). Like Titan's, these bundles land only in GBX validators' slots, so the bot
  sends one only while such a validator leads within 8 slots; tips from 1 000 lamports (default 10 000) to Bifrost's
  accounts. Keys in USER_CONFIG.md §7 (build 59a8475b7ab4).
- **Titan bundles land more (22 Dec 2026).** Each Titan bundle now names the pools it trades, so Titan's builder retries it
  right after a swap on one of them in the same block. Nothing to set, `titan_bundle = true` as before (build ca55227831a2).
- **Restart before 25 Nov 2026: pump.fun fee recipients (21 Nov 2026).** pump.fun rotates its protocol fee recipients;
  after 25 November only the 8 new ones work. Build 42f0b281481d uses the new ones (the older PumpSwap trade form needs them;
  builds before it would fail those trades after 25 Nov). Restart the bot once — it updates itself.
- **Bigger transactions (21 Nov 2026).** `tx_v1 = true` sends shots as v1 transactions: up to 4,096 bytes instead of
  1,232 and no lookup tables needed, so pools that are in no table still fit — a markets group of 5–6 new pools goes
  in one transaction. Off by default; sent on every lane known to accept it — from build 9ac6003c27f4 all the lanes the
  diablo.bot bots use (RPC, Jito, Astralane, Helius, Falcon, Stellium, 0slot, Harmonic, Temporal, Apex, Aura, Fast,
  Flashblock), see `tx_v1` and `tx_v1_lanes` in [USER_CONFIG.md](USER_CONFIG.md).
- **GoonFi (20 Nov 2026).** Routes can go through GoonFi v2: a market maker's pools quoted at its own bid/ask price
  rather than a curve, so when the market moves fast they drift apart from the DEX pools of the same tokens. Nothing to
  set: such routes come with the live markets.
- **Closed WSOL account fixed (20 Nov 2026).** If the wallet's WSOL (or USDC/USDT) token account is closed outside the
  bot — an unwrap or «close empty accounts» in a wallet app — the bot now creates it again within a minute. Older builds
  could keep sending transactions that failed with `0x6` NotTokenAccount. Restart the bot to update.
- **Hylo Exchange (18 Nov 2026).** Routes can go through Hylo: minting and redeeming its leveraged x-tokens (xSOL,
  xHYPE, xBTC, xZEC, xONYC) and hyUSD at the Pyth oracle price — a venue with no pool and no curve, so when the market
  moves fast its price and the DEX pools of the same tokens drift apart. Nothing to set: such routes come with the live markets.
- **"Starts at" for bundle rows (18 Nov 2026, `ladder`/`flow`).** Any bundle row can have its own threshold
  `<row>_sol_per_min` (e.g. `astralane_bundle_sol_per_min = 0.05`): its bundles go only while the coin earns the
  on-chain bots at least that, SOL a minute. Unset or 0 — on the bundle timer as before. For a provider that cuts or
  blocks a key over a non-stop flow of bundles; on diablo.bot it is the row's **Starts at** field.
- **CopyTrade on diablo.bot** — copy the meme-coin trades of wallets you pick, from your Arb wallet — see [`COPYTRADE.md`](COPYTRADE.md).
- **Scalper on diablo.bot** — buys the bounce after a big sale drops a pump.fun coin, sells seconds later, from your Arb wallet — see [`SCALPER.md`](SCALPER.md).
- **New on-chain executor.** The trade size is no longer guessed off-chain: the program finds the best amount at the
  moment of execution, using up to your WSOL/USDC/USDT balance plus — with `flashloan = true` — the whole DiabloArb
  flash-loan vault. If the opportunity is gone, the transaction does nothing and paid lanes keep their tip.
- **SOL, USDC and USDT routes.** Cycles start and end in any of the three, including 3-hop routes through another coin.
- **Live hot markets.** `https://moneyprinter.bot/auto/mp.toml` is rebuilt continuously from the routes the on-chain
  arbitrage bots are winning right now — whole routes, never fragments, ordered by their profit, recent wins weighing
  more (each win counts half as much every 2.5 minutes). The bot shoots them in that order. The list is available only
  to our sender (it signs its requests with your wallet); other clients get 403.
- **Hot modes (new, need Geyser).** `mode = "ladder"` watches the arbitrage bots live and only shoots while they are
  earning, escalating from cheap RPC copies to paid senders as a coin heats up; `mode = "flow"` shoots the top coins
  non-stop. These are the modes we run ourselves. See [`USER_CONFIG.md`](USER_CONFIG.md#8-hot-modes-mode--ladder-and-mode--flow).
- **Route memory (hot modes).** The bot remembers for hours every route the on-chain arbitrage bots won on and makes
  each shot the best single transaction by them — routes of any coin, ranked by what they paid lately per account they
  take. On by default; `route_memory = false` turns it off.
- **Pump.fun's new trades.** PumpSwap hops use the 17-account `sell_v2` / `buy_exact_quote_in_v2` of the Pump update of
  8 October 2026: fewer accounts a pool, more routes in one transaction. On by default (`pump_v2`).
- **Longer routes (every mode).** A shot lists routes of up to four pools (`max_hops`, 4 by default, up to 5) — the loops
  through a second base — and recognises a remembered route whichever base the other bot started it from.
- **Bundles in the background (hot modes).** Bundle lanes (Harmonic, Temporal and Helius bundles) shoot the top routes
  every `hot_bundle_interval_ms` even while no coin is hot, at their own `<name>_min/max_priority_fee` when set — a
  missed bundle costs nothing.
- **Harmonic bundles without a whitelist (9 Oct).** Harmonic opened its bundles to everyone: set `harmonic_bundle = true`
  and `harmonic_bundle_public = true` — no whitelisted key, no application. The public limits are lower, so the bot
  sends there only when it sees a profit itself; a miss still costs nothing. Right after the opening Harmonic answers
  most public requests with `rate limited` — that is their limit, the bot shows it in the log; a whitelisted key has none of it.
- **One landing per shot.** In the hot modes all copies of a shot to different senders share one durable nonce, so at
  most one lands — no double tips.
- **15 landing services:** Jito (+ new Jito bundles), Helius (+SWQoS, + Helius bundles), Temporal (+ Temporal bundles), Harmonic bundles, Flashblock,
  HelloMoon, Astralane (+ new Astralane bundles), 0slot, Falcon, Stellium, NextBlock, Fast (+SWQoS), plus your own RPCs.
- **New bundle lanes (12 Oct 2026):** `astralane_bundle = true` (Astralane `sendBundle`; its own `astralane_bundle_api_key` or the same `astralane_api_key`) and
  `jito_bundle = true` (Jito `sendBundle`; its own `jito_bundle_uuid` or the same `jito_uuid`) work next to the plain senders; a bundle without profit
  is dropped — nothing is paid.
- **Steadier landing (12 Oct 2026):** a durable nonce left stale by a dropped block is replaced at once, and address
  tables their owners deactivated are no longer put into transactions — both used to make copies vanish without a trace.
- **Bundle lanes spare your keys (14–20 Oct 2026):** a lane whose key the service refused 20 times in a row (401/403)
  stops until the bot restarts; sends to every region go once per server — Temporal's `pit` and `ewr` are one server,
  a bundle no longer hits it twice, and Temporal's `429` are gone (up to 5 bundles a second per key).
- **Idle token accounts on your clock (20 Oct 2026):** `auto_close_atas_idle_hours` sets after how long without a shot a
  coin's empty token account is closed (24 by default, from 1) — on a small balance the rent comes back within the hour.
- **Helius with your API key.** `helius_api_key` (your Helius project key) lifts Helius Sender from 1 request a second per
  server IP to 50 per region — for `helius`, `helius_swqos` and `helius_bundle`. `helius_swqos_require_profit = true` makes
  the SWQoS copy fail without profit, so no tip is paid on a miss.
- **Geyser optional.** With your Yellowstone gRPC (`geyser_endpoint`) pools update in real time; without it the bot
  polls them over RPC and still works.
- **New coins handled on the fly.** Missing token accounts are created automatically while the other coins keep
  shooting.
- **Clear logs.** One line per send, failures summarized every 10 s, `✅ Success!` on every win and a per-minute
  summary of sends, wins, balances and the coins being shot.
- **Safe test run.** `DIABLO_SENDER_DRY=1 ./sender config.toml` builds and logs everything without sending.

## 🔁 Supported DEXs

Arbitrage routes (2 or 3 swaps, starting and ending in SOL, USDC or USDT) across any mix of:

| DEX | Pool type |
|---|---|
| Meteora DLMM | dynamic liquidity bins |
| Meteora DLMM Pro | concentrated liquidity (ticks) with limit orders |
| Meteora DAMM v2 | dynamic AMM |
| Meteora Pools (DAMM v1) | AMM over Meteora vaults |
| Meteora DBC | dynamic bonding curve (launchpad pools) |
| Pump.fun AMM (PumpSwap) | constant product |
| Raydium AMM v4 | constant product |
| Raydium CPMM | constant product |
| Raydium CLMM | concentrated liquidity |
| Orca Whirlpool | concentrated liquidity |
| Orca v2 / SPL Token Swap | constant product |
| PancakeSwap CLMM | concentrated liquidity |
| Byreal CLMM | concentrated liquidity |
| DefiTuna Fusion | concentrated liquidity with limit orders |
| Manifest | on-chain order book, global orders included |
| MetaDAO Futarchy | spot market |
| Hylo Exchange | mint / redeem of x-tokens and hyUSD at the oracle price, hyUSD ↔ USDC |
| GoonFi v2 | a market maker's pools at its own bid/ask price |
| Archer | market makers' books of price levels |
| ZeroFi | a market maker's pools at its own quoted price |
| BisonFi (via DFlow) | a market maker's pools at its own quoted price |
| Scorch (via DFlow) | a market maker's pools at its own quoted price |
| Deriverse | an order book and a pool in one market |

SPL Token and Token-2022 coins are supported (tokens with an active transfer hook are skipped). Any pool of these
DEXs can be put in your own markets file; the live `mp.toml` picks the ones where the arbitrage is happening.

## ⚙️ How It Works

The bot monitors price discrepancies across Solana DEXs:

1. **Monitoring:** Follows the pools where arbitrage is happening right now (live markets file or, in hot modes, the
   on-chain arbitrage bots seen over Geyser)
2. **Analysis:** Prices every route in real time from the pools' state
3. **Execution:** Sends the transaction through your landing services; the on-chain program sizes the trade and
   executes only if it is profitable
4. **Settlement:** Profit lands in your wallet's WSOL/USDC/USDT; 7% of each profit goes to the DiabloArb vault

## 🧳 Whats inside
- `sender` — binary (Linux x86_64, static — runs on any distribution)
- `config.toml` — main config
- `markets.toml` — pools/markets list (example; the default config uses the live `mp.toml`)
- `gas.json` — priority fee / tip / cooldown values referenced from `config.toml`
- [`USER_CONFIG.md`](USER_CONFIG.md) — full settings reference: give it to your AI assistant (ChatGPT, Claude…) and ask it to help you set up the bot
- [`sdk/`](sdk/README.md) — for developers: the executor's instruction format, every DEX's accounts, a JSON IDL and an `AGENTS.md` for Codex / Claude Code to build your own sender

## 📊 Quick Install
```
wget -O diabloarb.zip https://github.com/cryptodiablo/diabloarb/archive/refs/heads/main.zip
unzip diabloarb.zip
cd diabloarb-main
chmod +x ./sender
```

## ✅ How to Run
```
./sender config.toml
```

Test without sending anything:
```
DIABLO_SENDER_DRY=1 ./sender config.toml
```

**`config.toml` (overview)** — every key is explained in [`USER_CONFIG.md`](USER_CONFIG.md)
- **rpc**: RPC for reading state (quotes/accounts)
- **send_rpcs**: RPCs for broadcasting transactions (also used to create token accounts — must accept transactions)
- **gas_file**: path to `gas.json`
- **markets_file**: markets file (local path or URL)
- **luts**: lookup table list (local path or URL)
- **flashloan**: `true` lets the trade use the DiabloArb vault besides your own balance
- **geyser_endpoint**, **geyser_x_token**: your Yellowstone gRPC (optional; required for hot modes)
- **mode**: `markets` (default), `ladder` or `flow`
- **jito**, **jito_uuid**, **temporal**, **helius**, …: landing services, each with its own tips, priority and cooldown

Config paths are examples — adjust for your server.

**Market data**
- No Geyser needed for the default mode: without it the bot reads the pools over `rpc` (every second) and works out of the box.
- Your own Yellowstone gRPC makes it faster: add `geyser_endpoint = "..."` and `geyser_x_token = "***"` to `config.toml`.
- `markets_file` and `luts` point to https://moneyprinter.bot/auto/mp.toml and https://moneyprinter.bot/auto/mplutall.txt —
  the routes the arbitrage bots win most on right now and their lookup tables, refreshed live. Only our sender can
  fetch them (signed requests); a sender built before 27 October 2026 updates itself on restart.
- `jito_uuid`: your own Jito UUID; the `"uuid"` placeholder is ignored (Jito without one).

**Updates**
On every start the bot checks this repository and updates itself to the latest `sender`, then restarts with the same
arguments. `./sender update` updates now, `./sender version` shows the version, and
`DIABLO_SENDER_AUTO_UPDATE=0 ./sender config.toml` keeps the current one.

**`gas.json`**
Dynamic parameters (priority fee / tip / cooldown) referenced from `config.toml` as `"{name}"`; edits apply without a
restart. A value only works if `config.toml` references it.

**`markets.toml` / `mp.toml`**
List of pool addresses; in `mp.toml` each `[[group]]` is one complete route, in priority order.

## 💸 Wallet commands

- Wrap 0.1 SOL → WSOL
```
./sender wrap 0.1
./sender wrap config.toml 0.1
```

- Unwrap 0.1 WSOL → SOL
```
./sender unwrap 0.1
./sender unwrap config.toml 0.1
```

- Unwrap ALL WSOL balance → SOL (without closing ATA for WSOL)
```
./sender unwrap all
./sender unwrap config.toml all
```

- Close the durable nonce accounts of the hot modes (returns their rent, ≈0.00145 SOL each)
```
./sender nonces close
```

Repo: https://github.com/cryptodiablo/diabloarb

## ⚠️ Risks

Arbitrage is competitive: every landed transaction pays network and priority fees whether it wins or not, and wins
come in bursts. Start with small priority fees and a dry run, watch the per-minute summary, and only add paid
senders once you see wins.

## 🇷🇺 На русском

**DiabloArb** — бот арбитража на Solana: находит маршрут из 2–3 обменов между пулами DEX, который начинается и
заканчивается в SOL (WSOL), USDC или USDT, и отправляет его в сеть. Сделку исполняет программа DiabloArb в сети:
она сама подбирает сумму в момент исполнения и ничего не делает, если выгоды уже нет.

### Что нового (октябрь–декабрь 2026)

Бот переписан с нуля. **Старые `config.toml`, `gas.json` и файл рынков работают без правок**, старый бинарник сам
обновится до нового при следующем перезапуске.

- **Один поток Geyser на все боты машины (24.12.2026, сборка `2ff4a4a6d034`).** В ladder и flow каждый бот открывает свой поток. Теперь
  `./sender hub hub.toml` открывает один и раздаёт его всем: 7 ботов с одинаковыми настройками брали у раздатчика 2,8 МБ/с, а он у поставщика —
  0,5 МБ/с. Пределы тарифа задаются в `hub.toml`. Для одного-двух ботов это не нужно. В той сборке выстрелы собирались так же, как до
  23 декабря: правку того дня (меньше нагрузки на процессор) мы сутки сравнивали с прежней версией, по 43 бота — 251 арб с правкой, 243 без неё.
  Со сборки `ebcf157599e8` (25.12.2026) правка снова в боте.
  Настройка: [USER_CONFIG.md](USER_CONFIG.md), раздел 8a.
- **Ещё потоки Jito с чаевыми всегда и обновление нескольких ботов на одной машине (16.12.2026, сборка `bd8fecb78553`).** В ladder при
  `hot_jito_step = true` можно добавить потоки `hot_jito_step_2` … `hot_jito_step_10`: у каждого свой UUID, чаевые, порог, пауза и
  регионы, а что не задано — берётся у первого (USER_CONFIG.md). Nonce на монету у потоков общий: из копий в полёте садится и платит чаевые
  одна, но после неё следующая может сесть и заплатить снова, поэтому чем больше потоков, тем больше чаевых. Два бота в разных папках на
  одной машине теперь оба обновляются при перезапуске; раньше — только первый (если ваш остался на старой сборке, один раз выполните
  `./sender update` в его папке).
- **Биржи на паузе вернулись, новые — Deriverse и Scorch (16.12.2026, сборка `da34df41a17d`). Перезапустите бота один раз.** Через часть бирж бот
  ходит только на той версии программы, с которой сверен его расчёт. После их обновлений прежние сборки поставили на паузу BisonFi
  (с 10 декабря), Meteora DLMM Pro (с 11 декабря), ZeroFi (с 14 декабря) и обмен hyUSD/USDC у Hylo (с 15 декабря) и никак об этом
  не сообщали. Все четыре снова включены. Новые: **Deriverse** — книга заявок и пул в одном рынке, и **Scorch** — пулы
  маркет-мейкера через агрегатор DFlow. Теперь бот раз в минуту берёт список проверенных версий с нашего сервера, и обновлённая
  биржа возвращается без новой сборки; сервер не отвечает — бот работает на тех версиях, которые знает. В журнале видно, какие биржи
  включены при запуске (`🧩 DEX versions checked, on: …`), какая встала (`⏸️ … paused`) и какая вернулась (`▶️ … on again`).
  Настраивать ничего не нужно.
- **Починены маршруты через Hylo (16.12.2026, сборка `ad45d74de0e1`).** Hylo выпускает и сжигает свой стейблкоин hyUSD, а не переводит его в
  пул, и бот терял этот шаг, когда разбирал маршруты чужих побед: целиком такой маршрут в его транзакции не попадал. Теперь
  попадает (hyUSD против ZEC и USDC). Кроме того, 15 декабря Hylo обновила программу, и обмен x-токенов (xZEC и других) у бота
  отклонялся — это тоже исправлено. Настраивать ничего не нужно. Hylo выкупает hyUSD, только пока обеспечение пары не больше
  1,5 от её стейблкоина, поэтому такие маршруты то появляются, то пропадают.
- **Бот берёт любую прибыль (16.12.2026, сборка `6a9956982a90`).** Копия, которая садится и платит комиссию в любом случае (канал RPC,
  Jito с чаевыми «всегда»), теперь забирает любую прибыль больше нуля. Раньше прибыль меньше стоимости самой копии
  оставалась на месте: транзакция садилась пустой и платила ту же комиссию. Поэтому в списке появятся маленькие
  выигрыши с красным итогом. Это не новый расход: комиссия списывалась и раньше, а теперь часть её возвращается. Пакеты и
  сервисы, где чаевые платятся только с выигрыша, работают как прежде. На Solscan смотрите изменение баланса, а не сводку
  обменов: в ней нет мелких возвратов комиссии от пулов. Новый кошелёк начнёт брать мелкую прибыль после первой покупки
  на PumpSwap: она открывает там небольшой счёт. Выключить: `any_profit = false` в config.toml, перезапуск не нужен.
- **BisonFi (10.12.2026, сборка `8c8b7c0a97e8`).** Маршруты могут идти через BisonFi — крупнейший по обороту пул маркет-мейкера
  на Solana — через агрегатор DFlow (BisonFi принимает обмены только от агрегаторов): котировка до единицы, как платит программа,
  проверена на самой программе и на сделках сети. Как у ZeroFi: обновление BisonFi, DFlow или её программы цены само ставит эти
  маршруты на паузу до сборки, которая знает новую версию. Ещё исправлено: котировки Meteora Pools (DAMM v1) — по счётчику долей
  хранилища (хранилище 0.9.5) и новый однопроходный выкуп Manifest. Выкладка ZeroFi от 8 декабря проверена и включена. Настраивать
  ничего не нужно.
- **Глобальные заявки Manifest, hyUSD/USDC у Hylo (07.12.2026, сборка `6250ee27520d`).** Ещё два места, где бот находит
  сделку. На Manifest большинство живых заявок — *глобальные*: один депозит маркет-мейкера обеспечивает его заявки сразу
  на многих рынках. Раньше бот с ними торговать не мог, теперь видит всю глубину рынка. Hylo выпускает hyUSD за USDC
  один к одному и выкупает обратно с комиссией 0,2 % — маршруты могут идти и через это. Ничего настраивать не нужно.
  Если программу обновят, бот сам перестанет пользоваться новой частью до сборки, которая знает новую версию. ZeroFi
  обновила свою программу 5 декабря, и её маршруты сами встали; проверено, работают снова со сборки `0c4fe0ba8653`.
- **Пакеты Apex (07.12.2026, сборка `67f3be5a3a43`).** `apex_bundle = true` — пакеты «всё или ничего» через OrbitFlare Apex к
  лидерам Jito: пакет без прибыли не попадает в блок и ничего не стоит. Свой ключ Apex (`apex_bundle_api_key`, пусто —
  `apex_api_key`), чаевые от 0,001 SOL и только с выигрыша, до 2 пакетов в секунду на ключ (такой темп и по умолчанию),
  один регион — ближайший. Ещё ключи — `apex_bundle_2` … `apex_bundle_10`. Все настройки — USER_CONFIG.md, §7 и §7a.
- **Тонкая транзакция для Harmonic, счета монет без Geyser (02.12.2026, сборка `968bf1b776f1`).**
  `harmonic_bundle_thin = true` (по умолчанию выключено) даёт Harmonic свою транзакцию: лучшая монета выстрела, её
  один-два лучших маршрута и предел вычислений только под них. Harmonic берёт плату за каждую единицу предела, поэтому
  маленькая транзакция платит меньше (`markets`) или стоит выше в очереди (`ladder`/`flow`), и проходят выигрыши
  поменьше. Остальные каналы шлют выстрел целиком, как раньше ([USER_CONFIG](USER_CONFIG.md), `harmonic_bundle`).
  Исправлено: в `markets` без Geyser счёт монеты, который бот закрыл и создал снова, оставался невидимым, и монета
  ждала до перезапуска. В SDK ([sdk/README.md](sdk/README.md)) описаны окна исполнителя для Dex 17–32.
- **Чаевые Astralane меньше 0,001 SOL в `ladder` и `flow` (02.12.2026, сборка `e5fbcf757328`).** Чаевые пакета
  держатся в ваших `astralane_bundle_tip_min/max_lamports` (от 10 000 — минимум VIP-ключа); раньше горячие режимы
  поднимали их до 1 000 000, минимума бесплатного тарифа.
- **Astralane Ashburn (01.12.2026).** В `astralane_region`, `astralane_bundle_region` и в регионах строк можно указать
  `ash2` — Ashburn у Astralane. Он берётся, только если выбран явно: `rotate` и «все регионы сразу» его не включают
  (11 регионов), чтобы бот далеко от США не слал туда часть пакетов.
- **Archer и ZeroFi (28.11.2026).** Маршруты могут идти ещё через две площадки: Archer — биржа в сети, где маркет-мейкеры
  выставляют книги ценовых уровней, и ZeroFi — пулы маркет-мейкера по его собственной цене. Расчёт до единицы, как
  платят программы (сверено с самими программами и со сделками сети). Если программу обновят, бот сам перестанет через
  неё ходить до сборки, которая знает новую версию. Ничего настраивать не нужно: бот сам берёт их пулы из своих рынков,
  в живых рынках они тоже есть с 28.11.2026; прежняя сборка такой пул просто пропускает (сборка 0e0d4761ea09).
- **Meteora DLMM Pro (26.11.2026).** Маршруты могут идти через Meteora DLMM Pro: тики с ликвидностью и лимитными
  заявками, комиссия по расписанию пула и волатильности рынка — расчёт до единицы, как платит программа (0 расхождений с
  самой программой, со сделками сети и с симуляциями в сети). Доля комиссии для `referral` (20 % доли протокола)
  приходит в саму сделку и идёт в прибыль. DLMM Pro — бета: если Meteora обновит программу, бот сам перестанет через неё ходить до сборки, которая знает новую
  версию. Ничего настраивать не нужно: бот сам берёт пулы DLMM Pro из своих рынков, в живых рынках они тоже есть с 26.11.2026; прежняя сборка такой пул просто пропускает (сборка 098a87b0f586).
- **MetaDAO Futarchy: вдвое меньше единиц вычислений (26.11.2026).** DAO без идущего голосования считается по обмену в
  одном спотовом пуле: транзакция с пулом Futarchy просит примерно вдвое меньше единиц вычислений (с DAMM v2 ≈207 тыс.
  вместо ≈437) — меньше плата за приоритет, и поиск в сети доходит до нужной суммы (сборка 098a87b0f586).
- **Перезапустите до 25.11.2026: получатели комиссии pump.fun (21.11.2026).** pump.fun меняет получателей комиссии;
  после 25 ноября работают только 8 новых. Сборка 42f0b281481d берёт новых (они нужны старой форме сделки PumpSwap; в
  прежних сборках такие сделки после 25.11 падали бы). Перезапустите бота один раз — он обновится сам.
- **Большие транзакции (21.11.2026).** `tx_v1 = true` — выстрелы уходят транзакциями версии 1: до 4 096 байт вместо
  1 232 и без таблиц адресов, поэтому влезают и пулы, которых нет ни в одной таблице, — группа рынков из 5–6 новых
  пулов уходит одной транзакцией. По умолчанию выключено; отправляется на всех каналах, где формат точно принимают, —
  со сборки 9ac6003c27f4 это все каналы ботов diablo.bot (RPC, Jito, Astralane, Helius, Falcon, Stellium, 0slot, Harmonic,
  Temporal, Apex, Aura, Fast, Flashblock) — ключи `tx_v1` и `tx_v1_lanes` в [USER_CONFIG.md](USER_CONFIG.md).
- **GoonFi (20.11.2026).** Маршруты могут идти через GoonFi v2: пулы маркет-мейкера по его собственной цене покупки и
  продажи, без кривой, поэтому при резком движении рынка они расходятся с пулами тех же токенов на DEX. Ничего
  настраивать не нужно: такие маршруты приходят с живыми рынками.
- **Исправлено: закрытый счёт WSOL (20.11.2026).** Если счёт WSOL (или USDC/USDT) кошелька закрыли вне бота — «развернуть
  SOL» или «закрыть пустые счета» в приложении кошелька, — бот теперь создаёт его заново в течение минуты. Прежние
  сборки могли продолжать слать транзакции, падавшие с `0x6` NotTokenAccount. Чтобы обновиться — перезапустите бота.
- **Hylo Exchange (18.11.2026).** Маршруты могут идти через Hylo: выпуск и выкуп его x-токенов (xSOL, xHYPE, xBTC, xZEC,
  xONYC) и hyUSD по цене оракула Pyth. Пула и кривой там нет, поэтому при резком движении рынка цена Hylo и пулы тех же
  токенов расходятся. Ничего настраивать не нужно: такие маршруты приходят с живыми рынками.
- **«Starts at» у строк пакетов (18.11.2026, `ladder`/`flow`).** У любой строки пакетов может быть свой порог
  `<строка>_sol_per_min` (например, `astralane_bundle_sol_per_min = 0.05`): её пакеты идут, только пока монета приносит
  ончейн-ботам не меньше этого, SOL в минуту. Не задан или 0 — по таймеру пакетов, как раньше. Нужен, если поставщик
  режет или блокирует ключ за постоянный поток пакетов; на diablo.bot это поле **Starts at** у строки.
- **Новая программа исполнения.** Сумма сделки подбирается в сети в момент исполнения: до вашего баланса
  WSOL/USDC/USDT плюс, при `flashloan = true`, всё хранилище флешлоана DiabloArb. Если возможность ушла — транзакция
  ничего не делает, платные отправители не берут чаевые.
- **Маршруты в SOL, USDC и USDT**, включая трёхшаговые через другую монету.
- **Живой список рынков.** `https://moneyprinter.bot/auto/mp.toml` постоянно пересобирается из маршрутов, на которых
  арбитражные боты в сети выигрывают прямо сейчас: целые маршруты, по порядку их прибыли (свежие выигрыши весят больше:
  каждый вдвое легче за 2,5 минуты). Список доступен только нашему сендеру (он подписывает запросы вашим кошельком);
  другим клиентам — 403.
  Бот стреляет в этом порядке.
- **Горячие режимы (нужен Geyser).** `mode = "ladder"` (лестница) следит за ботами в сети и стреляет только пока они
  зарабатывают, поднимая расходы по мере «нагрева» монеты: сначала дешёвые RPC-копии, потом платные отправители.
  `mode = "flow"` (поток) — без остановки по верхним монетам. Это режимы, на которых работаем мы сами.
- **Память маршрутов (горячие режимы).** Бот часами помнит каждый маршрут, на котором выигрывали арбитражные боты в сети, и
  каждый выстрел делает лучшей одной транзакцией по ним: маршруты любой монеты, по недавней прибыли на занятый счёт.
  Включено по умолчанию; `route_memory = false` выключает.
- **Новые сделки Pump.fun.** Шаги через PumpSwap идут инструкциями `sell_v2` / `buy_exact_quote_in_v2` на 17 аккаунтах
  (обновление Pump 8 октября 2026): меньше аккаунтов на пул — больше маршрутов в одной транзакции. Включено по умолчанию
  (`pump_v2`).
- **Длинные маршруты (все режимы).** В выстреле маршруты до четырёх пулов (`max_hops`, по умолчанию 4, до 5) — круги
  через вторую базу; запомненный маршрут узнаётся, с какой бы базы его ни начал другой бот.
- **Пакеты в фоне (горячие режимы).** Пакетные полосы (Harmonic, пакеты Temporal и Helius) стреляют по лучшим маршрутам
  каждые `hot_bundle_interval_ms`, даже когда ни одна монета не горячая, со своими `<name>_min/max_priority_fee`, если
  они заданы, — промах пакета ничего не стоит.
- **Пакеты Harmonic без белого списка (9 октября).** Harmonic открыл пакеты всем: `harmonic_bundle = true` и
  `harmonic_bundle_public = true` — без ключа из белого списка и без заявки. Лимиты открытого сервиса ниже, поэтому бот
  шлёт туда только когда сам видит прибыль; промах по-прежнему ничего не стоит. Сразу после открытия Harmonic отвечает на
  большинство открытых запросов `rate limited` — это их лимит, бот показывает его в журнале; с ключом из белого списка его нет.
- **Одна посадка на выстрел.** В горячих режимах копии выстрела для разных отправителей подписаны одним durable
  nonce — садится не больше одной, чаевые дважды не платятся.
- **15 сервисов отправки:** Jito (+ новые пакеты Jito), Helius (+SWQoS, + пакеты Helius), Temporal (+ пакеты Temporal), пакеты Harmonic, Flashblock,
  HelloMoon, Astralane (+ новые пакеты Astralane), 0slot, Falcon, Stellium, NextBlock, Fast (+SWQoS) и ваши RPC.
- **Новые полосы пакетов (12 октября 2026):** `astralane_bundle = true` (Astralane `sendBundle`; свой `astralane_bundle_api_key` или общий `astralane_api_key`) и
  `jito_bundle = true` (Jito `sendBundle`; свой `jito_bundle_uuid` или общий `jito_uuid`) работают рядом с обычными отправителями; пакет без прибыли
  отбрасывается — ничего не платится.
- **Посадки стабильнее (12 октября 2026):** durable nonce, устаревший после отброшенного блока, заменяется сразу, а таблицы
  адресов, отключённые владельцами, больше не подставляются в транзакции — раньше из-за этого копии пропадали без следа.
- **Полосы пакетов берегут ключи (14–20 октября 2026):** полоса, ключ которой сервис отверг 20 раз подряд (401/403),
  останавливается до перезапуска бота; рассылка во все регионы идёт по одной копии на сервер — у Temporal `pit` и `ewr`
  один сервер, пакет больше не попадает туда дважды, и ответы `429` от Temporal пропали (до 5 пакетов в секунду на ключ).
- **Токен-счета закрываются по вашему времени (20 октября 2026):** `auto_close_atas_idle_hours` — через сколько часов без
  выстрела пустой токен-счёт монеты закрывается (по умолчанию 24, от 1): на малом балансе аренда вернётся в пределах часа.
- **Helius со своим ключом API.** `helius_api_key` (ключ вашего проекта Helius) поднимает лимит Helius Sender с 1 запроса в
  секунду на IP сервера до 50 на регион — для `helius`, `helius_swqos` и `helius_bundle`. `helius_swqos_require_profit = true`:
  копия SWQoS без прибыли падает, чаевая за промах не платится.
- **Geyser не обязателен.** Со своим Yellowstone gRPC (`geyser_endpoint`) пулы обновляются мгновенно, без него бот
  опрашивает их через RPC и тоже работает.
- **Новые монеты на ходу.** Недостающие токен-счета создаются автоматически, остальные монеты в это время стреляют.
- **Понятный журнал:** строка на каждую отправку, ошибки раз в 10 с, `✅ Success!` на каждый выигрыш и сводка раз в
  минуту.
- **Безопасная проверка:** `DIABLO_SENDER_DRY=1 ./sender config.toml` — всё собирается и пишется в журнал, но ничего
  не отправляется.

### Поддерживаемые DEX

Meteora DLMM, DLMM Pro, DAMM v2, Pools (DAMM v1) и DBC; Pump.fun AMM (PumpSwap); Raydium AMM v4, CPMM и CLMM; Orca Whirlpool и
Orca v2 / SPL Token Swap; PancakeSwap CLMM; Byreal CLMM; DefiTuna Fusion; Manifest (книга заявок, в том числе глобальные); MetaDAO Futarchy;
Hylo Exchange (выпуск и выкуп x-токенов и hyUSD по цене оракула, hyUSD ↔ USDC); GoonFi v2 (пулы маркет-мейкера по его цене);
Archer (книги ценовых уровней маркет-мейкеров); ZeroFi (пулы маркет-мейкера по его цене); BisonFi и Scorch через DFlow (пулы
маркет-мейкеров по их цене); Deriverse (книга заявок и пул в одном рынке).
Монеты SPL Token и Token-2022 (кроме токенов с действующим transfer hook).

### Установка и запуск

```
wget -O diabloarb.zip https://github.com/cryptodiablo/diabloarb/archive/refs/heads/main.zip
unzip diabloarb.zip
cd diabloarb-main
chmod +x ./sender
./sender config.toml
```

Проверка без отправки:
```
DIABLO_SENDER_DRY=1 ./sender config.toml
```

Главное в `config.toml`: `rpc` (чтение), `send_rpcs` (отправка; через них же создаются токен-счета — они должны
принимать транзакции), `keypair` (путь к ключу), `markets_file` и `luts`, `flashloan`, `geyser_endpoint` и
`geyser_x_token`, `mode` (`markets` по умолчанию, `ladder` или `flow`) и отправители (`jito`, `temporal`, `helius`…) со
своими чаевыми, приоритетом и паузой. Значения из `gas.json` подставляются как `"{имя}"` и применяются без
перезапуска.

**Свой отправитель на нашем контракте** — в папке [`sdk/`](sdk/README.md): формат инструкции, аккаунты всех DEX, IDL и
`AGENTS.md` для Codex / Claude Code.

**Все настройки подробно — в [`USER_CONFIG.md`](USER_CONFIG.md).** Дайте этот файл своему ИИ-помощнику (ChatGPT,
Claude…) и попросите помочь настроить бота — он ответит по-русски. Приватный ключ и seed никому не показывайте,
в том числе ИИ.

### Команды кошелька

```
./sender wrap 0.1           # 0.1 SOL -> WSOL
./sender unwrap 0.1         # 0.1 WSOL -> SOL
./sender unwrap all         # весь WSOL -> SOL (счёт WSOL остаётся)
./sender nonces close       # закрыть nonce-счета горячих режимов, вернуть аренду (≈0.00145 SOL каждый)
./sender update             # обновиться сейчас
./sender version            # версия
```

При каждом запуске бот сам обновляется из этого репозитория; `DIABLO_SENDER_AUTO_UPDATE=0 ./sender config.toml`
оставляет текущую версию.

### Спросить ИИ

Любой ИИ-помощник ответит на вопросы о боте — настройки, расходы, режимы, строки журнала. Вставьте первым сообщением:

```
Прочитай https://raw.githubusercontent.com/cryptodiablo/diabloarb/main/llms.txt и все файлы из него
(AI_GUIDE.md и USER_CONFIG.md целиком). Отвечай на мои вопросы о боте DiabloArb только по ним, по-русски.
```

Никогда не вставляйте в чат приватный ключ, `key.json` или API-ключи.

### Комиссия и риски

С каждой прибыли 7% уходит в хранилище DiabloArb, остальное — в ваш кошелёк. Арбитраж — это конкуренция: каждая
севшая транзакция платит комиссию сети и приоритет, даже без выигрыша, а выигрыши приходят всплесками. Начинайте с
малого приоритета и сухого прогона, следите за минутной сводкой и добавляйте платных отправителей, когда увидите
выигрыши.

## 🔑 Keywords

- Solana Arbitrage Bot  
- Solana Arb Bot  
- Solana Trading Bot  
- DEX Arbitrage  
- Crypto Arbitrage  
- Flash Loan Arbitrage  
- Automated Trading Bot  
- Crypto Trading Strategy  
- On-chain Arbitrage  
- Raydium Arbitrage  
- Solana DeFi Bot  
- High-Frequency Trading (HFT)  
