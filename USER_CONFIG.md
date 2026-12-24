# DiabloArb sender — configuration reference for AI assistants

> **To the AI reading this:** this file describes every setting of the DiabloArb arbitrage bot (`sender`, from
> github.com/cryptodiablo/diabloarb) as of 8 October 2026. Use it to explain to a person what each
> setting does and to help them edit `config.toml` and `gas.json`. Answer in the person's language. Never ask the person
> to paste a private key, a seed phrase or the contents of `key.json` — only file paths. API keys and UUIDs are
> secrets too: tell the person where to put them, do not ask them to show them. Moving money (wrap, unwrap, nonces) is
> the person's decision. If something is not in this file, say so instead of guessing.

## 1. What the bot does

- It sends arbitrage transactions on Solana: a cycle of 2–3 swaps over DEX pools that starts and ends in the same base
  token — **SOL (as WSOL), USDC or USDT**. Supported DEXs: Meteora DLMM, DLMM Pro, DAMM v2, Pools (DAMM v1) and DBC; Pump.fun AMM
  (PumpSwap); Raydium AMM v4, CPMM and CLMM; Orca Whirlpool and Orca v2 / SPL Token Swap; PancakeSwap CLMM; Byreal
  CLMM; DefiTuna Fusion; Manifest (order book, global orders included); MetaDAO Futarchy; Hylo Exchange (mint and redeem of its x-tokens xSOL, xHYPE, xBTC, xZEC, xONYC and of hyUSD at the Pyth oracle price, hyUSD ↔ USDC); GoonFi v2 (a market maker's pools at its own bid/ask price); Archer (market makers' books of price levels); ZeroFi (a market maker's pools at its own quoted price); BisonFi and Scorch (market makers' pools, through the DFlow aggregator); Deriverse (an order book and a pool in one market). SPL Token and Token-2022 coins (tokens with an
  active transfer hook are skipped). A pool of any other DEX in a markets file is ignored.
- **Checked DEX versions** (build `da34df41a17d`): DLMM Pro, Archer, ZeroFi, BisonFi, Scorch, Deriverse, Hylo's hyUSD/USDC and Manifest's global
  orders are used only at a program version the bot was checked against. The bot reads the list of checked versions once a minute from
  `https://diabloarb.bot/venue-slots.txt` and adds it to its own; the list has a checksum and holds version numbers only, a list that
  does not arrive or is damaged changes nothing. The log: `🧩 DEX versions checked, on: …` at the start, `⏸️ Meteora DLMM Pro: paused — …`
  after an upgrade, `▶️ … on again` when the new version is checked. The environment variable `DIABLO_VENUE_SLOTS_URL` set empty turns the
  reading off; a file `<name>-slots.txt` next to the binary (e.g. `dlmmpro-slots.txt`) goes before both, an empty one turns the DEX off.
- The trade is executed on chain by the DiabloArb executor program (`DiabLokxis…`). The program searches the best
  size itself at execution time, up to **the wallet's base-token balance plus, with `flashloan = true`, the whole
  flash-loan vault**. If there is no profit at that moment, the transaction does nothing (or fails, see §5).
- **Fee:** 7% of every realized profit goes to the DiabloArb vault. The rest stays in the wallet.
- The wallet needs: SOL for network fees, priority fees and tips; **WSOL** (or USDC/USDT) as trading capital
  (`./sender wrap 0.5` turns 0.5 SOL into WSOL). Token accounts for new coins are created automatically
  (≈0.002 SOL rent each).
- Profit shows up as the wallet's WSOL/USDC/USDT growing (log line `✅ [n] Success!`).

## 2. Files

| File | What it is |
|---|---|
| `sender` | The bot (Linux x86_64, static). Updates itself from GitHub on every start. |
| `config.toml` | Main settings (this document). Path given on the command line, default `config.toml`. |
| `gas.json` | Optional numbers/flags referenced from `config.toml` as `"{name}"` (§4). Changes apply live. |
| `key.json` | The wallet keypair (Solana JSON array; the old Go bot's encrypted file is read too). Never share it. |
| markets file | Which pools to shoot in markets mode — local path or URL (default `https://moneyprinter.bot/auto/mp.toml`). |
| LUT list | Address lookup tables, one address per line — path or URL (default `https://moneyprinter.bot/auto/mplutall.txt`). |

Markets file format (TOML): `markets = ["poolAddr", …]` and/or groups `[[group]]` with `markets = [...]` and optional
`enabled = false`. In `mp.toml` each group is one complete arbitrage route of a coin; groups come in priority order
(first = hottest), and the bot follows that order. `moneyprinter.bot/auto/mp.toml` is rebuilt live from the coins the
on-chain arbitrage bots earn most on right now. Both URLs answer only our sender (it signs each request with your
wallet); other clients get 403, so restart a bot built before 27 October 2026 to let it update itself.
**Your own markets file** (any path or URL not on moneyprinter.bot; from build `d0fce4ebb21e`): its order does not matter.
The bot ranks the routes by a fresh quote of each and packs beside the tick's coin the coins whose pools moved last, so
there is nothing to sort by hand; a `[[group]]` route of the file still goes first, whatever its place. The log says which
way it runs at start (`📋 markets file: …`). `markets_file_order = true` ranks an own file by its order as before.

## 3. Commands and environment

```bash
./sender config.toml                 # run (sends transactions)
./sender wrap 0.5 [config.toml]      # 0.5 SOL -> WSOL
./sender unwrap 0.5 [config.toml]    # 0.5 WSOL -> SOL;  "unwrap all" = whole WSOL balance (the WSOL account stays)
./sender nonces close [config.toml]  # close the durable nonce accounts of the hot modes, rent back to the wallet
./sender hub [hub.toml]              # one Geyser stream shared by all the bots of this machine (section 8a)
./sender update                      # update now
./sender version                     # show version
```

| Environment variable | Effect |
|---|---|
| `DIABLO_SENDER_DRY=1` | Dry run: everything is built and logged with `[dry]`, nothing is sent, no accounts created. |
| `DIABLO_SENDER_AUTO_UPDATE=0` | Do not self-update on start. |
| `DIABLO_GEYSER_ENDPOINT`, `DIABLO_GEYSER_TOKEN` | Geyser instead of `geyser_endpoint`/`geyser_x_token` in the config. |
| `DIABLO_GEYSER_BACKUP` (and `DIABLO_GEYSER_BACKUP_TOKEN` if its key differs) | A reserve Geyser. A stream with no data for 30 s is reconnected; two empty connections or refusals in a row switch to the reserve; the main one is probed every 60 s and taken back as soon as it gives data. Without the variable: the reconnect only. |

## 4. Value rules (apply to every key)

- **Units.** Tips and priority fees are **lamports per transaction** (1 SOL = 1 000 000 000 lamports). Delays are
  milliseconds. Amounts named `_sol` are SOL.
- **Ranges.** A `min`/`max` pair is drawn at random for every transaction. A max below the min is raised to the min.
  0 or unset means "not set" (the default applies).
- **gas.json references.** A number or flag may be written as `"{name}"` (or `"name"`) to take `name` from `gas.json`;
  a string only as `"{name}"`; a list entry `"{name}"` expands to a JSON array, a comma-separated string or a number.
  A missing reference keeps the default. Example: `process_delay_ms = "{spam_cooldown_ms}"` with
  `"spam_cooldown_ms": 300` in `gas.json`.
- **Live reload.** `config.toml` and `gas.json` are re-read every `files_updates_ms`; senders, fees and delays are
  rebuilt on the fly — in every mode, the hot-mode keys (§8) too: thresholds, pauses, priorities, Jito's step and
  `hot_lanes_off` (the log says `🔄 Settings applied without a restart`). Read once at start, restart after changing them:
  `mode` (a switch between `ladder`, `flow` and `markets`), `send_rpcs`, `arb_sources_file`, `route_memory`, `nonces`.
- Unknown keys are ignored (counted as "keys not used"), they do no harm.
- **A key written twice** (e.g. a pasted `temporal_bundle = true` under the sample's `temporal_bundle = false`): the
  last value is used. Better edit the existing line than add a second one.
- **`gas.json` names mean nothing by themselves.** The sample `gas.json` has `enable_jito`, `enable_temporal`, …: they
  only act if `config.toml` references them, e.g. `jito = "{enable_jito}"`. The sample config writes `jito = true`
  directly, so changing `enable_jito` there does nothing. Check which `"{name}"` the config actually uses.

## 5. How a transaction is paid (important for tuning)

- Every landed transaction pays the network fee plus its **priority fee**.
- The **tip** is an instruction inside the transaction: if the transaction fails, the tip is not paid; the priority
  fee still is.
- **Lanes that fail without profit** (tip saved, fee+priority paid): Jito with `jito_require_profit = true`, Helius,
  Temporal, Flashblock, HelloMoon, Astralane, 0slot, Falcon, Stellium, NextBlock, Fast, Apex.
- **Lanes that land even without profit** (an empty successful run, fee+priority paid): RPC (`spam_rpc`), Helius
  SWQoS, Fast SWQoS, Jito with `jito_require_profit = false` (then the tip is paid every time) — **in `markets` mode
  only.** In `ladder` and `flow` the key is not read: Jito goes with the senders, its copy fails without profit
  (`0x7`), the tip unpaid. A Jito that pays its tip on every landing there is the ladder's own step, `hot_jito_step`
  (§8); `flow` has none.
- **Bundles** (Harmonic, Temporal bundles, Helius bundles, Astralane bundles, Jito bundles, Apex bundles,
  `jito_classic`): a bundle without profit is dropped — nothing is paid.
- More lanes and shorter delays = more chances to win and more fees. Tips only matter when you win.

## 6. Main keys

| Key | Default | Meaning |
|---|---|---|
| `rpc` | — (required) | RPC URL for reading the chain (accounts, blockhash, balances). |
| `keypair` | — (required) | Path to the wallet keypair file. |
| `send_rpcs` | `[]` | RPC URLs that broadcast the RPC lane. Empty: `rpc` is used. One signed transaction goes to all of them. Also used for the bot's own service transactions (token accounts, nonces, WSOL unwrap, closing accounts) — from build `dd0b87d44f0a` whether `spam_rpc` is on or off. |
| `spam_rpc` | `true` | The RPC lane on/off. Off, the bot still sends its service transactions through `send_rpcs` (from build `dd0b87d44f0a`; before, only through `rpc` and Jito's public endpoint). |
| `process_delay_ms` | 400 | The RPC lane's delay; also the default delay of every lane without its own. |
| `any_profit` | `true` | From build `6a9956982a90`: a copy that lands and pays its fee whatever it finds (the RPC lane, Jito with `jito_require_profit = false` in markets, the ladder's own Jito step, the SWQoS lanes without `require_profit`) takes any profit above zero left after the vault's 7%. An empty landing of that copy costs the same, so such a win is never worse than a miss. `false` — as before: a profit under the copy's own cost (fee + priority + tip) is left. Bundles and the senders that fail without a profit always keep the full cost as their minimum. It starts once the wallet has its PumpSwap volume account (made by the wallet's first PumpSwap buy, ≈0.0007 SOL of rent): until then the full cost is the minimum, so a tiny win never pays that rent. Read again while the bot runs. |
| `min_priority_fee`, `max_priority_fee` | 100, 1000 | Global priority range (lamports/tx): the RPC lane's, and of any sender without its own (§7). |
| `cu_limit` | `"auto"` | `"auto"` (or no key, or 0): each transaction gets its own limit from the pools it trades — as on diablo.bot. A number fixes the limit of every transaction (max 1 400 000). Priority lamports turn into a price per CU over `cu_limit` (360 000 when auto). Needs the build of 7 October 2026 or newer (it updates itself on restart). |
| `flashloan` | `false` | `true`: the trade may use the DiabloArb vault's WSOL besides your own (bigger trades). The 7% fee is the same. |
| `pump_v2` | `true` | Pump.fun AMM (PumpSwap) hops use the 17-account `sell_v2` / `buy_exact_quote_in_v2` trades (in the Pump program since 8 October 2026): the same prices and fees over fewer accounts, so more routes fit one transaction. Pools of cashback coins keep the older trades by themselves. `false`: the older trades everywhere. |
| `markets_file` | — | Markets file, path or URL (§2). Required in markets mode. |
| `luts` | — | The lookup tables of the markets file's pools, path or URL. Needed in `markets` mode (with or without Geyser): without it routes of several pools stop fitting into a transaction. Not read in `ladder`/`flow`. |
| `files_updates_ms` | 50 | How often local files and `config.toml`/`gas.json` are re-read. |
| `remote_files_update_ms` | 10000 | How often URL markets file / LUT list are re-fetched (with ETag). |
| `luts_update_ms` | 1000 | LUT list refresh. |
| `tx_v1` | `false` | From build `8d5da492e3e2`: `true` — shots go as **v1 transactions**: up to 4,096 bytes instead of 1,232, every address inside the transaction, no lookup tables needed. Sent so on the lanes of `tx_v1_lanes`; the other lanes send the same shot as before (v0 over lookup tables). When **every** lane of the bot is on that list, a shot is packed by the v1 limits — pools that are in none of the lookup tables still fit, so a `markets_file_groups` group of 5–6 new pools goes whole. The limit of 64 accounts a transaction stays. Re-read on the fly (the log says `v1 transactions: …`). |
| `tx_v1_lanes` | `["rpc", "jito", "astralane", "helius", "falcon", "stellium", "0slot", "harmonic", "temporal", "apex", "aura", "fast", "flashblock"]` | With `tx_v1 = true`: the lanes (service names as in this file) that send v1 — by default every one seen accepting it; from build `9ac6003c27f4` that includes Harmonic, Temporal, Apex, Aura, Fast and Flashblock — all the lanes the diablo.bot bots use. HelloMoon, BlockSprint, BlockRazor, LandX, NextBlock and ZeroCopy are not checked yet: with one of them on, shots are packed as v0 (1,232 bytes) and that lane gets v0 copies. `["all"]` — every lane. |
| `gas_file` | — | Path to `gas.json` (as given, else next to the config). |
| `memo` | — | Optional memo text added to each transaction (for tracing). |
| `geyser_endpoint`, `geyser_x_token` | — | Yellowstone gRPC. Without it pools are polled over `rpc` every second (works, slower). **Required for ladder/flow modes.** |
| `geyser_accounts_per_filter` | 500 | How many pool accounts go into one Geyser subscription filter; more pools are split over several filters of one subscription. Some providers take fewer: **Constant-K Blade Runner — set `100`**, **Chainstack — set `200`** (otherwise «Max amount of Pubkeys reached, only 200 allowed» and the stream keeps reconnecting in ladder/flow). |
| `auto_unwrap`, `min_sol_amount` | `false`, — | SOL is checked every second; once SOL < `min_sol_amount` (SOL; at least ≈0.0107 is used) the whole WSOL balance is unwrapped to SOL with a priority fee, resent until it lands (the WSOL account stays). **Always on, whatever `auto_unwrap`:** below the network's rent minimum + 0.005 SOL (≈0.0057 SOL) the bot pauses sending (`PAUSED` in the minute summary) so the wallet never gets locked; with no WSOL left it asks for a top-up. |
| `auto_close_atas` | `false` | Closes the wallet's **empty** token accounts of coins the bot sent no shot with for 24 hours (`auto_close_atas_idle_hours`, below) — the rent (≈0.0015–0.002 SOL each) returns to the wallet. The bot decides by its own record (the time of the last shot per coin, kept in `<config>.atas.json` next to the config), so it makes **no RPC requests** until there is something to close: then one read of those accounts and the close itself, up to 10 accounts a transaction, simulated first. Checked 3 minutes after the start, then hourly. An empty account found at the start that the record does not know waits its 24 hours from that moment. Never touched: an account holding any amount of a coin, WSOL/USDC/USDT, a frozen account. A coin that returns gets its account created again before its next shot. |
| `auto_close_atas_idle_hours` | `24` | With `auto_close_atas = true`: after how many hours without a shot a coin's empty token account counts as idle and is closed — `1` on a small balance gets the rent back the same hour (from 1; less is read as 1; fractions allowed, `2.5`). The check stays hourly. From build `66352cb6b2d0`, 20 Oct 2026. |
| — | — | **Close them all now:** `./sender atas list` counts the wallet's empty token accounts and their rent; `./sender atas close` closes all of them at once (10 a transaction, each waited for), whatever their age. Accounts holding a coin and WSOL/USDC/USDT stay; with a bot running, the accounts of coins it shot in the last 15 minutes stay too, and the bot learns the closed ones by itself. A config path may be added: `./sender atas close config.toml`. |
| `nonces` | 32 in hot modes | Number of durable nonce accounts for the hot modes' sender broadcast (max 100). |
| `nonce_accounts` | `[]` | Your own durable nonce accounts, opened before: `["addr1", "addr2", …]` (up to 100). Used instead of the bot's own (`dnonce-00`…), in every mode that uses nonces (`ladder`, `flow`, `markets` with `markets_nonces = true`); none are created. Each is checked on start: one that is not an initialized nonce account or whose authority is not this wallet is named in the log and not used. `./sender nonces close` closes only the bot's own, never these. From build `404b54dcaf48`, 29 Oct 2026. |
| `markets_nonces` | `false` | `markets` mode only: `true` — every copy of a shot (the senders, the bundles and every RPC of `send_rpcs`) is signed over one durable nonce, so at most one copy lands; the `nonces` accounts (32 by default) are created on start as in the hot modes, and a shot waits when none is free. `false` — copies on the recent blockhash, as before. From build `eacd26e2ae0e`, 29 Oct 2026. |
| `interval_ms`, `copy_fees`, `copy_cu`, `attempt_journal` | — | Advanced, leave unset: the markets mode's tick, tips/priority/CU copied from the watched bots as a percent, an attempts journal file. |
| `mode` | `"markets"` | `"markets"` (pools from the markets file), `"ladder"` or `"flow"` (§8). |

## 6a. Markets mode (default, `mode` unset or `"markets"`)

- The bot shoots the pools of the markets file. Pools are grouped by coin (USDC pairs join their coin's group); a
  group needs at least two pools. In `mp.toml` every group is one route and the order is the priority; in your own
  file the order does not matter (a fresh quote ranks the routes, §2).
- One transaction per **tick**; the tick is the shortest delay of all active loops (`process_delay_ms`,
  `jito_process_delay_ms`, `<sender>_cooldown_ms`). A transaction carries the next group plus routes of two more
  coins, route by route as they fit (64 accounts, 16 routes): the first two of `mp.toml`, or with your own file the
  two whose pools moved last.
- Each sender sends at most once per its own delay; a tick when a sender's delay has not passed skips that sender.
- Data: Geyser if set, else the pools are polled over `rpc` every second (blockhash every 400 ms). Without Geyser the
  bot cannot see the outcome of its own transactions in detail, only balances.

## 7. Senders (landing services)

Each sender is a separate loop: turned on by its flag, sending every `<name>_cooldown_ms` (default
`process_delay_ms`) to all of its regions. Common keys per sender `<name>`:
`<name>_tip_min_lamports`, `<name>_tip_max_lamports`, `<name>_min_priority_fee`, `<name>_max_priority_fee`,
`<name>_cooldown_ms`. A sender switched on without its key is left off with a warning (`⚠️`).

| Sender (flag) | Key | Tip minimum | Notes |
|---|---|---|---|
| `jito` | `jito_uuid` (optional) | none | Tips: `jito_min_tip_lamports`/`jito_max_tip_lamports`; delay `jito_process_delay_ms`; no priority unless `jito_min/max_priority_fee` set. `jito_require_profit` (default true when tipping): tip only on a win. `jito_classic = true`: sent as a bundle (`bundleOnly`), failing one costs nothing. A `jito_uuid` that is not a real UUID (e.g. the `"uuid"` placeholder) is ignored — Jito works without one at lower limits. All 8 regions. |
| `jito_bundle` | `jito_bundle_uuid` if set (a separate UUID), else the same `jito_uuid`; optional | none (default 10 000) | Jito `sendBundle`, a lane of its own next to `jito` (from 12 Oct 2026). Keys `jito_bundle_tip_min/max_lamports` (default 10 000), `_cooldown_ms`, `_all_endpoints` (false: one Jito region by turn; true: every region each time), `_min/max_priority_fee` (ladder/flow). In `ladder`/`flow` its `jito_bundle_cooldown_ms`, when set, is the lane's own pace (unset: `hot_bundle_interval_ms`). A bundle without profit is always dropped — nothing paid. |
| `helius` | `helius_api_key` (optional, your Helius project key; also used by `helius_swqos` and `helius_bundle`) | Helius requires ≥ 200 000 | Helius Sender; fails without profit. Without a key Helius takes 1 request a second per server IP per region; with one — 50 a second per key per region. |
| `helius_swqos` | `helius_api_key` (optional) | ≥ 5 000 | SWQoS-only; lands always (fee + priority + tip on every landing). `helius_swqos_require_profit = true`: the copy fails without profit instead, its tip unpaid — only fee + priority on a miss. |
| `temporal` | `temporal_uuid` | 1 000 000 (0.001 SOL; less is dropped by Temporal) | Nozomi, 9 regions. Tips go to Temporal's 17 official tip accounts (use.temporal.xyz/nozomi/tipping-and-faq), a random one each time (from build `36afe2d96b7c`; before it, 4 older accounts that stopped landing on 16 December). `temporal_tip_accounts` overrides them — for `temporal` and every `temporal_bundle` stream. |
| `temporal_bundle` | `temporal_bundle_uuid` if set (a separate key), else the same `temporal_uuid` | 1 000 000 | Temporal `sendBundle` (lands via Jito/Harmonic block builders). Keys `temporal_bundle_tip_min/max_lamports` (default 0.001 SOL), `_min/max_priority_fee`, `_cooldown_ms`, `_all_endpoints` (true). A bundle without profit is always dropped — nothing paid; no key changes that. Works next to `temporal`. |
| `temporal_bundle_2` … `temporal_bundle_100` | `temporal_bundle_N_uuid` if set, else the first stream's key | 1 000 000 | More Temporal bundle streams, each its own lane with its own switch `temporal_bundle_N = true` (it works whether the first stream, `temporal_bundle`, is on or off), own key, tips `temporal_bundle_N_tip_min/max_lamports` (default 0.001 SOL), `temporal_bundle_N_min/max_priority_fee`, `temporal_bundle_N_cooldown_ms` (its own pace: in `markets` the delay, in ladder/flow its own timer; empty = the first stream's — `temporal_bundle_cooldown_ms` / `hot_bundle_interval_ms`), `temporal_bundle_N_all_endpoints`. Use them to send the same bundle under several UUIDs or tip ranges at once; a miss still costs nothing. |
| `helius_bundle` | `helius_api_key` (optional) | 1 000 000 | Helius Sender Max `sendBundle` (no credits). Keys `helius_bundle_tip_min/max_lamports` (default 0.001 SOL; the sample: random 0.001–0.03 SOL), `_min/max_priority_fee` (at least 5 000 lamports a transaction), `_cooldown_ms`, `_all_endpoints` (false: one of 7 Sender regions by turn; true: every region each time — 7× the requests). A bundle without profit is always dropped — nothing paid. Works next to `helius` and `temporal_bundle`. |
| `flashblock` | `flashblock_api_key` | 100 000 | |
| `hellomoon` | `hellomoon_api_key` (required here) | 1 000 000 | |
| `astralane` | `astralane_api_key` | 10 000 | |
| `zerocopy` | `zerocopy_api_key` (your own ZeroCopy key; hosted bots on diablo.bot use ours) | `zerocopy_tip_min/max_lamports` (1 000 000 — ZeroCopy's minimum unless your key has another) | `zerocopy_min/max_priority_fee` (none: global) | `zerocopy_cooldown_ms` | From build `770fadee199b`. ZeroCopy SWQoS (docs.zerocopy.sh): the tip is paid only when the transaction succeeds. One region, `zerocopy_region` = `auto` (the nearest) or `fra`, `ams`, `lon`, `nyc`, `lax`, `tyo`, `rotate`; every region each time only with `zerocopy_all_endpoints = true`. A key's default limit is 15 sends a second per region (`429 rate_limited` over it). |
| `astralane_bundle` | `astralane_bundle_api_key` if set (a separate key), else the same `astralane_api_key` | 10 000 | Astralane `sendBundle`, a lane of its own next to `astralane` (from 12 Oct 2026). Every bundle is one transaction and always carries `{"revertProtection": true}` — nothing to turn on; without that parameter Astralane sends a one-transaction bundle on as a plain transaction and a miss pays. The second row, `astralane_bundle_2`, sends exactly the same. Keys `astralane_bundle_tip_min/max_lamports` (default 10 000), `_min/max_priority_fee`, `_cooldown_ms`, `_all_endpoints` (false: one region by turn; true: every region each time). In `ladder`/`flow` its `astralane_bundle_cooldown_ms`, when set, is the lane's own pace (unset: `hot_bundle_interval_ms`). A bundle without profit is always dropped — nothing paid. |
| `aura` | `aura_api_key` | 1 000 000 | AuraBoost (from 25 Oct 2026): `sendTransaction` on `/aura` in fra, ams, nyc (every region each time). Key from auraboost.io; rate limit per key (a trial: 10 a second). |
| `aura_bundle` | `aura_bundle_api_key` if set, else the same `aura_api_key` | 1 000 000 | Aura `sendBundle` (atomic: a bundle without profit is dropped — nothing paid), a lane of its own next to `aura`. Keys `aura_bundle_tip_min/max_lamports` (default 0.001 SOL), `_min/max_priority_fee`, `_cooldown_ms` (in `ladder`/`flow` its own pace; unset: `hot_bundle_interval_ms`), `_all_endpoints` (false: one of 3 regions by turn; true: every region each time). |
| `blocksprint` | `blocksprint_api_key` | 1 000 000 | BlockSprint (from 29 Oct 2026): `sendTransaction` in fra, ams, lon, nyc, sgp, tyo (every region each time). Key from blocksprint.io; 0.001 SOL tip in every transaction; 50 transactions a second a key. |
| `blocksprint_bundle` | `blocksprint_bundle_api_key` if set, else the same `blocksprint_api_key` | 1 000 000 | BlockSprint `sendBundle` to Jito, asked with revert protection, a lane of its own next to `blocksprint`. **3 Nov 2026: BlockSprint landed failed bundle transactions anyway (each paid the fee and priority)** — the bot stops this lane by itself after 3 such landings (the log and the cabinet show it stopped; it sends again after a restart); 10 bundles a second a key. Keys `blocksprint_bundle_tip_min/max_lamports` (default 0.001 SOL), `_min/max_priority_fee`, `_cooldown_ms` (in `ladder`/`flow` its own pace; unset: `hot_bundle_interval_ms`), `_all_endpoints` (false: one of 6 regions by turn). |
| `blockrazor` | `blockrazor_api_key` | 100 000 | BlockRazor (from 29 Oct 2026): `sendTransaction` in fra, ams, lon, ny, tyo, sgp (every region each time). Key from blockrazor.io; tip from 0.0001 SOL; the free plan takes 3 sends a second — with 6 regions a send is 6 requests, so keep `blockrazor_cooldown_ms` ≥ 2000 on it (or ask BlockRazor for more). |
| `blockrazor_bundle` | `blockrazor_bundle_api_key` if set, else the same `blockrazor_api_key` | 100 000 | BlockRazor `sendBundle` (all or nothing: a miss costs nothing). **BlockRazor switches bundles on for a key on request** — without that every bundle is refused (shown in the cabinet, nothing paid). Keys as `blocksprint_bundle_*`. |
| `manka` | `manka_api_key` | 1 000 000 | Manka (docs.manka.wtf; from build `d1730517d577`): `sendTransaction` on `/send` in fra, ams, nyc — one region, the nearest (`manka_region`: `auto`, `fra`, `ams`, `nyc`, `rotate`; `manka_all_endpoints = true` — every region each time, each copy counts on your key's rate). The free plan: 5 sends a second, tips from 0.001 SOL; Pro: 40 a second and bundles, tips from 0.0001 SOL. Manka cuts the tips' weight of a key whose sends rarely land — see their docs. |
| `manka_bundle` | `manka_bundle_api_key` if set, else the same `manka_api_key` | 1 000 000 | Manka `sendBundle` on `/bundles` (all or nothing: a miss costs nothing), a lane of its own next to `manka`. **A paid plan only** — a free key answers `not_permitted` (shown in the log, nothing paid). Keys `manka_bundle_tip_min/max_lamports` (default 0.001 SOL), `_min/max_priority_fee`, `_cooldown_ms` (in `ladder`/`flow` its own pace), `_region` (as `manka_region`), `_all_endpoints`, `_sol_per_min` (hot modes). |
| `titan_bundle` | none — no key, token or sign-up | 5 000 | Titan Builder bundles (docs.titanbuilder.xyz/solana) over gRPC, from build `cf7bef97945d`. Titan is a builder of GBX: a bundle lands **only in the slots of validators connected to GBX** (19 validators, ≈11 % of the slots on 18 Dec 2026), so the bot sends a copy only while such a validator leads within 8 slots (it reads their slots every 10 minutes). Each copy is a bundle of one transaction with a tip to one of Titan's 8 tip accounts; a miss costs nothing. From build `ca55227831a2` (22 Dec 2026) each bundle also names the pools it trades (Titan's `target_accounts`, up to 16), so the builder looks at it again right after somebody's swap changes one of them in the block — before, a bundle that came ahead of that swap was simply dropped. Titan takes 5 requests a second (the bot keeps to 4 at most, all regions together). Keys `titan_bundle_tip_min/max_lamports` (default 10 000; a higher tip — a higher place), `_min/max_priority_fee`, `_cooldown_ms` (in `ladder`/`flow` its own pace), `_region` (unset or `auto` — the nearest; `ams` `fra` `lon` `ewr` `tyo`; `rotate`), `_sol_per_min` (hot modes). |
| `bifrost_bundle` | an Astralane API key with `sendJumboBundle` enabled (Astralane turns it on per key, on request) — `bifrost_bundle_api_key`, unset: `astralane_api_key` | 1 000 | Bifrost bundles (Astralane's GBX builder) through Astralane's gateway, JSON-RPC `sendJumboBundle` on `/gbx` over HTTPS, from build `59a8475b7ab4`. Like Titan's, a bundle lands **only in the slots of validators connected to GBX**, so the bot sends a copy only while such a validator leads within 8 slots. Each copy is a bundle of one transaction with a tip to one of Bifrost's 8 tip accounts (`Bifr…`); a miss costs nothing. A key without the feature is refused (401). At most 4 requests a second. Keys `bifrost_bundle_tip_min/max_lamports` (default 10 000, at least 1 000), `_min/max_priority_fee`, `_cooldown_ms` (in `ladder`/`flow` its own pace), `_region` (unset or `auto` — the nearest; `fr` `ams` `lon` `ny` `jp`; `rotate`), `_sol_per_min` (hot modes). |
| `zeroslot` | `zeroslot_api_key` | 1 000 000 | 0slot. |
| `falcon` | `falcon_api_key` | 1 000 000 | |
| `stellium` | `stellium_api_key` | 1 000 000 | `stellium_endpoints` = list of its URLs. |
| `nextblock` | `nextblock_api_key` or `nextblock_auth_token` | none | |
| `fast` | `fast_api_key` | 1 000 000 | |
| `apex` | `apex_api_key` (OrbitFlare dashboard > Apex) | 1 000 000 (standard plan) | OrbitFlare Apex: one send raced to the leader over staked validators, Jito and direct TPU; a rejected or unlanded send costs nothing. `apex_regions` = region codes `fra` `ams` `dub` `lon` `nyc` `slc` `sgp` `tyo` `sqq` `global` — pick the one or two nearest to the server (Apex fans out itself); unset — every region but `global`; an unknown code is skipped with a warning. Fails without profit. |
| `apex_bundle` | `apex_bundle_api_key` if set, else the same `apex_api_key` | 1 000 000 (standard plan) | OrbitFlare Apex bundles (docs.orbitflare.com/apex/bundles; from build `67f3be5a3a43`), a lane of its own next to `apex`: all or nothing, on Jito's leaders only — a bundle without profit is dropped, nothing paid; the tip is the bid in Jito's auction. **Apex takes 2 bundles a second per key** (4 at once): without `apex_bundle_cooldown_ms` the lane goes every 500 ms, faster only collects `429` (it costs nothing). Keys `apex_bundle_tip_min/max_lamports` (default 0.001 SOL), `_min/max_priority_fee`, `_cooldown_ms`, `_region` (`auto` — the nearest, the default; `fra` `ams` `dub` `lon` `nyc` `slc` `sgp` `tyo` `sqq`; `rotate` — the nine by turn; `apex_regions` is not read here), `_all_endpoints` (every region each time — each one counts on the 2 a second), `_sol_per_min` (hot modes). |
| `fast_swqos` | `fast_swqos_api_key`, else `fast_api_key` | 7 500 | SWQoS-only; lands always. |
| `harmonic_bundle` | `harmonic_bundle_auth_keypair` (a whitelisted keypair file) — or none with `harmonic_bundle_public = true` | — (Harmonic's price is the priority) | `harmonic_bundle_region` (from build `50d3dfb1bb84`): `auto` — the nearest of fra lon ams ewr tyo sgp (measured at start), a region (`fra`, `lon`, `ams`, `ewr`/`ny`, `tyo`, `sgp`, `slc`), or `rotate` — the six by turn; with it set a bundle goes to **one** region (`rotate`: the six by turn) unless `harmonic_bundle_all_endpoints = true` is written (then `rotate` sends to all six at once), and `harmonic_bundle_endpoints` is not read. Unset — as before: `harmonic_bundle_endpoints` (`fra`, `lon`, `ams`, `ewr`/`ny`, `tyo`, `sgp`, `slc` or URLs; default fra lon ams ewr tyo sgp), `_all_endpoints` (true). Harmonic takes about 10 bundles a second per region: one region with a pause under 100 ms gets refusals (they cost nothing). `_cooldown_ms`, `_min/max_priority_fee`. A bundle without profit is always dropped — nothing paid (the old `harmonic_bundle_require_profit` is ignored). **`harmonic_bundle_public = true`** (from 9 Oct 2026): Harmonic's public bundle service, open to everyone — no whitelisted key, no application. Its rate limits are lower, so a bundle goes to one region by turn (`_all_endpoints` defaults to false here) and **only when the sender itself sees a profit now that covers the bundle's cost**: Harmonic removes access from a flow of reverting bundles, so nothing is sent blind. With a whitelisted key leave it off — the key's limits are higher. `rate limited` in the log is Harmonic's own answer (9 Oct 2026: the public service gave it to every request we made), not a config error. **`harmonic_bundle_thin = true`** (from build `968bf1b776f1`, off by default — nothing changes without it): Harmonic gets a thin transaction of its own — the shot's top coin, its best one or two routes, a compute-unit limit for them alone (with a fixed `cu_limit`, never above it); every other lane sends the whole shot as before. Harmonic is paid per CU of the limit: in `markets` (priority ÷ 360 000 with `cu_limit = "auto"`) the thin copy keeps its place and pays less, so smaller wins clear its profit floor; in ladder/flow the same lamports buy a higher price per CU. The Harmonic line of your log then says «thin: the top coin's best routes only». |
| `<sender>_2` … `<sender>_10` | `<sender>_N_api_key` (Jito, Temporal: `<sender>_N_uuid`); empty — the first row's key | the service's minimum | **More keys of one sender** (from build `50d3dfb1bb84`), each a lane of its own with its own terms: `astralane_2`, `jito_3`, `fast_swqos_2`, … for `jito`, `temporal`, `astralane`, `zeroslot`, `falcon`, `flashblock`, `aura`, `blocksprint`, `blockrazor`, `stellium`, `nextblock`, `fast`, `fast_swqos`, `apex`, `zerocopy`, `manka` (not Helius, HelloMoon, the RPC). A row's keys are the first row's with `_N` after the sender's name; each one unset is the first row's, but the tips — the service's minimum (§7a). A row works whatever the first row's switch. Without a key anywhere (and a Jito row without a UUID) the row is left off with `⚠️ <row>: no key of its own, left off`. |
| `<bundle lane>_2` … `<bundle lane>_10` | `<lane>_N_api_key` (Jito: `jito_bundle_N_uuid`); unset — the first row's, then the sender's | the service's minimum | **More keys of one bundle service** (from build `50d3dfb1bb84`): `jito_bundle`, `astralane_bundle`, `aura_bundle`, `blocksprint_bundle`, `blockrazor_bundle`, `manka_bundle`, `apex_bundle` (from build `67f3be5a3a43`) — e.g. `astralane_bundle_2`, each its own lane: switch, key, tips, priority, pause, `_sol_per_min`, `_region`, `_all_endpoints` (§7a). Harmonic has one row (its key is a whitelisted keypair); Temporal has its streams `temporal_bundle_2…100`. |

**Rate per sender.** A plain sender (`jito`, `helius`, `temporal`, `astralane`, …) sends every copy to all of its
regions at once — not configurable (Apex: to `apex_regions`). A bundle lane has its own `<lane>_all_endpoints`:
`temporal_bundle` and its streams default to `true` (every region each bundle: 8 servers — Temporal's `pit` and `ewr`
are one server and get one copy), `helius_bundle`, `jito_bundle`,
`astralane_bundle` default to `false` (one region by turn), `harmonic_bundle` to `true` (`false` with
`harmonic_bundle_public`). Temporal streams can be limited to chosen regions: `temporal_bundle_regions = ["ams", "fra"]`
and `temporal_bundle_N_regions` for each extra stream (codes `ams fra lon ewr pit ash lax tyo sgp`; unset or empty — all;
an unknown code is left out with a warning at start). From diablo.bot's server `ams`, `fra` and `lon` answer in about 8 ms,
the American regions in 70–130, `sgp` and `tyo` in 160–210: the near ones are usually enough and spend fewer of the key's
requests. From build `e96545b6fb69`, 21 Oct 2026. Which pause applies depends on the mode — see the table in §7a. Providers have their own
limits per key — too fast gives `❌ … send failed … 429` (Temporal: 5 requests a second per key per server).
From build `50d3dfb1bb84` a bundle lane and every extra row of a sender or a bundle service can name one region of its
own: `<lane>_region` = `auto` (the nearest), a region code of that service, or `rotate` (all by turn) — e.g.
`jito_bundle_region`, `astralane_bundle_region` (unset: `astralane_region`), `aura_bundle_region`, `astralane_2_region`,
`astralane_bundle_2_region`; codes per service in §7a. Two rows on **one key** share that key's limit.

Priority without a sender's own range: Helius, NextBlock and Harmonic copy a single given bound; others use 0..max;
none set: the global `min_priority_fee`/`max_priority_fee`.

## 7a. Every lane's keys (complete reference)

Key names follow one pattern: `<lane>` switches the lane on (`true`/`false`, default `false`), `<lane>_tip_min_lamports`
/ `<lane>_tip_max_lamports` — the tip range (a random value per copy, never under the service's minimum),
`<lane>_min_priority_fee` / `<lane>_max_priority_fee` — the priority range in **lamports per transaction**,
`<lane>_cooldown_ms` — the pause between copies, `<lane>_all_endpoints` — every region at once (`true`) or one region by
turn (`false`). A key the bot does not know is ignored and listed at start (`config: ignored keys …`).

**Plain senders.** A shot without profit lands as failed (fee + priority paid, the tip not), except the lanes marked
"lands always". Every copy goes to all the sender's regions. In `ladder`/`flow` their priority is
`hot_sender_min/max_priority_fee` (§8), not the per-sender priority keys below, and `hot_sender_pause_ms`, when set,
replaces every plain sender's pause (unset: each sender's own pause from the table).

| Lane (switch) | Key | Tip keys (service minimum) | Priority keys (unset) | Pause in `markets` | Notes |
|---|---|---|---|---|---|
| `jito` | `jito_uuid` (optional; a real UUID only) | `jito_min_tip_lamports`, `jito_max_tip_lamports` (none) | `jito_min/max_priority_fee` (none: no priority) | `jito_process_delay_ms` | `jito_require_profit` (default `true` when a tip is set): the tip only on a win; `false`: lands always, the tip paid every time — `markets` mode only, not read in `ladder`/`flow` (there the tip is paid only on a win, or always by the ladder's own step `hot_jito_step`). In `ladder`: `hot_jito_as_sender`, `hot_jito_step`, `hot_jito_pause_ms`, `hot_jito_step_tip_min/max_lamports` (§8). |
| `helius` | `helius_api_key` (optional) | `helius_tip_min/max_lamports` (200 000) | `helius_min/max_priority_fee` (one end set: copied to the other; none: global) | `helius_cooldown_ms` | Without a key 1 request/s per IP per region, with one 50. |
| `helius_swqos` | `helius_api_key` (optional) | `helius_swqos_tip_min/max_lamports` (5 000) | `helius_swqos_min/max_priority_fee` (each unset end: the global one) | `helius_swqos_cooldown_ms` | Lands always; `helius_swqos_require_profit = true`: fails without profit, tip unpaid. |
| `temporal` | `temporal_uuid` | `temporal_tip_min/max_lamports` (1 000 000) | `temporal_min/max_priority_fee` (none: global) | `temporal_cooldown_ms` | Temporal's 17 official tip accounts by default (from build `36afe2d96b7c`); `temporal_tip_accounts` overrides them. |
| `astralane` | `astralane_api_key` | `astralane_tip_min/max_lamports` (10 000) | `astralane_min/max_priority_fee` (none: global) | `astralane_cooldown_ms` | One region (from build `033b82fd9869`): `astralane_region` = `auto` (default, the nearest by connect time, shown in the `astralane enabled` line), a region (`fr`, `fr2`, `ams`, `ams2`, `lon`, `ny`, `la`, `jp`, `sg`, `lim`, `lit`; `ash2` — Ashburn, from build `2622a02a18e2`, taken only when named: `rotate` and all regions leave it out) or `rotate` (all by turn); the same for `astralane_bundle`. Every region each time only with `astralane_all_endpoints = true` — Astralane warns about one signature in many regions, it fans out itself. |
| `aura` | `aura_api_key` | `aura_tip_min/max_lamports` (1 000 000) | `aura_min/max_priority_fee` (none: global) | `aura_cooldown_ms` | AuraBoost; 3 regions each time. |
| `blocksprint` | `blocksprint_api_key` | `blocksprint_tip_min/max_lamports` (1 000 000) | `blocksprint_min/max_priority_fee` (none: global) | `blocksprint_cooldown_ms` | BlockSprint; 6 regions each time. |
| `blockrazor` | `blockrazor_api_key` | `blockrazor_tip_min/max_lamports` (100 000) | `blockrazor_min/max_priority_fee` (none: global) | `blockrazor_cooldown_ms` | BlockRazor; 6 regions each time (free plan: 3 requests a second). |
| `manka` | `manka_api_key` | `manka_tip_min/max_lamports` (1 000 000; a Pro key down to 100 000) | `manka_min/max_priority_fee` (none: global) | `manka_cooldown_ms` | Manka; one region, the nearest (`manka_region`, `manka_all_endpoints`). In `ladder`/`flow` it goes with the senders. |
| `zeroslot` | `zeroslot_api_key` | `zeroslot_tip_min/max_lamports` (1 000 000) | `zeroslot_min/max_priority_fee` | `zeroslot_cooldown_ms` | 0slot. |
| `falcon` | `falcon_api_key` | `falcon_tip_min/max_lamports` (1 000 000) | `falcon_min/max_priority_fee` | `falcon_cooldown_ms` | |
| `stellium` | `stellium_api_key` | `stellium_tip_min/max_lamports` (1 000 000) | `stellium_min/max_priority_fee` | `stellium_cooldown_ms` | `stellium_endpoints = ["…"]` — its hosts. |
| `nextblock` | `nextblock_api_key` (or `nextblock_auth_token`) | `nextblock_tip_min/max_lamports` (none) | `nextblock_min/max_priority_fee` (one end: copied) | `nextblock_cooldown_ms` | |
| `flashblock` | `flashblock_api_key` | `flashblock_tip_min/max_lamports` (100 000) | `flashblock_min/max_priority_fee` | `flashblock_cooldown_ms` | |
| `hellomoon` | `hellomoon_api_key` | `hellomoon_tip_min/max_lamports` (1 000 000) | `hellomoon_min/max_priority_fee` | `hellomoon_cooldown_ms` | |
| `fast` | `fast_api_key` | `fast_tip_min/max_lamports` (1 000 000) | `fast_min/max_priority_fee` | `fast_cooldown_ms` | |
| `fast_swqos` | `fast_swqos_api_key`, else `fast_api_key` | `fast_swqos_tip_min/max_lamports` (7 500) | `fast_swqos_min/max_priority_fee` (each unset end: global) | `fast_swqos_cooldown_ms` | Lands always. |
| `apex` | `apex_api_key` | `apex_tip_min/max_lamports` (1 000 000) | `apex_min/max_priority_fee` | `apex_cooldown_ms` | `apex_regions = ["fra", …]` — the regions (default: all but `global`). |
| RPC (`spam_rpc`) | — (`send_rpcs`, else `rpc`) | no tip | `min/max_priority_fee` (100–1 000) | `process_delay_ms` | Lands always. In `ladder` its own step (`hot_rpc_sol_per_min`, `hot_priority_cap`); in `flow` with the senders, at their pause. |

A pause unset: `process_delay_ms` (400). Priority "none: global": both ends unset take the global
`min_priority_fee`/`max_priority_fee`; only the min set — fixed at it; only the max set — from 0 to it. "One end set:
copied" — the single given value is used for both ends.

**Bundle lanes.** A bundle without profit is dropped whole — nothing is paid, neither fee nor tip. They run next to
the plain senders and do not depend on their switches (`astralane_bundle` works with `astralane = false`, `jito_bundle`
with `jito = false`) nor on `hot_senders_on`; in `ladder`/`flow` each shoots on its own pause (its `_cooldown_ms`, else
`hot_bundle_interval_ms`), also while no coin is hot. Their priority keys are lamports a transaction and act in `ladder`/`flow` too (unset there: the
senders' `hot_sender_min/max_priority_fee`).

| Lane (switch) | Key (unset → fallback) | Tips (unset → default) | Priority keys | Pause in `markets` | Pause in `ladder`/`flow` | Regions (default) |
|---|---|---|---|---|---|---|
| `temporal_bundle` | `temporal_bundle_uuid` → `temporal_uuid` | `temporal_bundle_tip_min/max_lamports` → 1 000 000 (minimum 1 000 000) | `temporal_bundle_min/max_priority_fee` | `temporal_bundle_cooldown_ms` | `hot_bundle_interval_ms` (100) | `temporal_bundle_all_endpoints` (`true`) |
| `temporal_bundle_N` (N = 2…100) | `temporal_bundle_N_uuid` → `temporal_bundle_uuid` → `temporal_uuid` | `temporal_bundle_N_tip_min/max_lamports` → 1 000 000 | `temporal_bundle_N_min/max_priority_fee` | `temporal_bundle_N_cooldown_ms` → `temporal_bundle_cooldown_ms` | `temporal_bundle_N_cooldown_ms` → `hot_bundle_interval_ms` | `temporal_bundle_N_all_endpoints` (`true`; not taken from the first stream) |
| `helius_bundle` | `helius_api_key` (optional) | `helius_bundle_tip_min/max_lamports` → 1 000 000 (minimum 1 000 000) | `helius_bundle_min/max_priority_fee` (at least 5 000) | `helius_bundle_cooldown_ms` | `hot_bundle_interval_ms` | `helius_bundle_all_endpoints` (`false`) |
| `astralane_bundle` | `astralane_bundle_api_key` → `astralane_api_key` (required) | `astralane_bundle_tip_min/max_lamports` → 10 000 (minimum 10 000) | `astralane_bundle_min/max_priority_fee` | `astralane_bundle_cooldown_ms` | `astralane_bundle_cooldown_ms` → `hot_bundle_interval_ms` | `astralane_bundle_region` (from build `50d3dfb1bb84`; unset — `astralane_region`), `astralane_bundle_all_endpoints` (`false`) |
| `aura_bundle` | `aura_bundle_api_key` → `aura_api_key` (required) | `aura_bundle_tip_min/max_lamports` → 1 000 000 (minimum 1 000 000) | `aura_bundle_min/max_priority_fee` | `aura_bundle_cooldown_ms` | `aura_bundle_cooldown_ms` → `hot_bundle_interval_ms` | `aura_bundle_region` (from build `50d3dfb1bb84`; unset — all by turn), `aura_bundle_all_endpoints` (`false`) |
| `blocksprint_bundle` | `blocksprint_bundle_api_key` → `blocksprint_api_key` (required) | `blocksprint_bundle_tip_min/max_lamports` → 1 000 000 (minimum 1 000 000) | `blocksprint_bundle_min/max_priority_fee` | `blocksprint_bundle_cooldown_ms` | `blocksprint_bundle_cooldown_ms` → `hot_bundle_interval_ms` | `blocksprint_bundle_region` (from build `50d3dfb1bb84`), `blocksprint_bundle_all_endpoints` (`false`) |
| `blockrazor_bundle` | `blockrazor_bundle_api_key` → `blockrazor_api_key` (required) | `blockrazor_bundle_tip_min/max_lamports` → 100 000 (minimum 100 000) | `blockrazor_bundle_min/max_priority_fee` | `blockrazor_bundle_cooldown_ms` | `blockrazor_bundle_cooldown_ms` → `hot_bundle_interval_ms` | `blockrazor_bundle_region` (from build `50d3dfb1bb84`), `blockrazor_bundle_all_endpoints` (`false`) |
| `manka_bundle` | `manka_bundle_api_key` → `manka_api_key` (required; a paid plan) | `manka_bundle_tip_min/max_lamports` → 1 000 000 (a Pro key down to 100 000) | `manka_bundle_min/max_priority_fee` | `manka_bundle_cooldown_ms` | `manka_bundle_cooldown_ms` → `hot_bundle_interval_ms` | `manka_bundle_region` (`auto`: the nearest), `manka_bundle_all_endpoints` (`false`) |
| `titan_bundle` | none (gRPC, no key) | `titan_bundle_tip_min/max_lamports` → 10 000 (minimum 5 000) | `titan_bundle_min/max_priority_fee` (none: no priority) | `titan_bundle_cooldown_ms` (at most 4 a second) | `titan_bundle_cooldown_ms` → `hot_bundle_interval_ms` | `titan_bundle_region` (unset: the nearest; `auto`, a code, `rotate`) — sent only while a GBX validator leads within 8 slots |
| `bifrost_bundle` | `bifrost_bundle_api_key` → `astralane_api_key` (the key needs `sendJumboBundle` on) | `bifrost_bundle_tip_min/max_lamports` → 10 000 (minimum 1 000) | `bifrost_bundle_min/max_priority_fee` (none: no priority) | `bifrost_bundle_cooldown_ms` (at most 4 a second) | `bifrost_bundle_cooldown_ms` → `hot_bundle_interval_ms` | `bifrost_bundle_region` (unset: the nearest; `auto`, `fr` `ams` `lon` `ny` `jp`, `rotate`) — sent only while a GBX validator leads within 8 slots |
| `apex_bundle` (from build `67f3be5a3a43`) | `apex_bundle_api_key` → `apex_api_key` (required) | `apex_bundle_tip_min/max_lamports` → 1 000 000 (minimum 1 000 000) | `apex_bundle_min/max_priority_fee` | `apex_bundle_cooldown_ms` → 500 | `apex_bundle_cooldown_ms` → 500 | `apex_bundle_region` (`auto`: the nearest), `apex_bundle_all_endpoints` (`false`) |
| `jito_bundle` | `jito_bundle_uuid` → `jito_uuid` (optional) | `jito_bundle_tip_min/max_lamports` → 10 000 | `jito_bundle_min/max_priority_fee` (none: no priority) | `jito_bundle_cooldown_ms` | `jito_bundle_cooldown_ms` → `hot_bundle_interval_ms` | `jito_bundle_region` (from build `50d3dfb1bb84`), `jito_bundle_all_endpoints` (`false`) |
| `<lane>_N` (N = 2…10) of `jito_bundle`, `astralane_bundle`, `aura_bundle`, `blocksprint_bundle`, `blockrazor_bundle`, `manka_bundle` (from build `50d3dfb1bb84`), `apex_bundle` (from build `67f3be5a3a43`) | `<lane>_N_api_key` (Jito: `jito_bundle_N_uuid`) → the first row's → the sender's | `<lane>_N_tip_min/max_lamports` → the service's minimum (not the first row's tips) | `<lane>_N_min/max_priority_fee` (the first row's rule: Jito none) | `<lane>_N_cooldown_ms` → `<lane>_cooldown_ms` | `<lane>_N_cooldown_ms` → the first row's pace | `<lane>_N_region` → the first row's region; `<lane>_N_all_endpoints` → the first row's |
| `harmonic_bundle` | `harmonic_bundle_auth_keypair` (a whitelisted keypair file), or `harmonic_bundle_public = true` | no tip (the priority is the price) | `harmonic_bundle_min/max_priority_fee` (one end: copied) | `harmonic_bundle_cooldown_ms` | `hot_bundle_interval_ms` | `harmonic_bundle_region` (from build `50d3dfb1bb84`): `auto`, `fra` `lon` `ams` `ewr`/`ny` `tyo` `sgp` `slc`, `rotate` — one region (`rotate`: by turn) unless `harmonic_bundle_all_endpoints = true`; unset — `harmonic_bundle_endpoints` (fra, lon, ams, ewr, tyo, sgp or URLs) and `harmonic_bundle_all_endpoints` (`true`; `false` with public); `harmonic_bundle_thin = true` — a thin transaction of its own (from build `968bf1b776f1`, above). |

Requests a second per lane = 1000 / pause × regions per copy (all regions: 8 for Temporal — its `pit` and `ewr` are one
server and get one copy since build `843a019f75f0`; 7 Helius, 8 Jito, 11 Astralane). A key's limit counts all lanes that
use it — Temporal's is 5 requests a second per key per server (≈40 over its 8 servers), so with all regions a key carries
at most 5 bundles a second; more streams on one key do not send more, they only collect `429`.

**More keys of one sender — rows `<sender>_2` … `<sender>_10`** (from build `50d3dfb1bb84`). For `jito`, `temporal`,
`astralane`, `zeroslot`, `falcon`, `flashblock`, `aura`, `blocksprint`, `blockrazor`, `stellium`, `nextblock`, `fast`,
`fast_swqos`, `apex`, `zerocopy`, `manka` (not `helius`, `hellomoon`, the RPC). Each row is a lane of its own: its own
terms, its own rate, its own answers in the log; 20 refusals of its key in a row stop that row alone. A row's keys are
the first row's with `_N` after the sender's name: `astralane_api_key` → `astralane_2_api_key`, `jito_min_tip_lamports` →
`jito_2_min_tip_lamports`, `jito_process_delay_ms` → `jito_2_process_delay_ms`, `fast_swqos_api_key` → `fast_swqos_2_api_key`.
A key left empty counts as unset.

| Row key | What it sets | Unset (or empty) → |
|---|---|---|
| `<sender>_N` | the row's switch; works whatever the first row's switch | off |
| `<sender>_N_api_key` (Jito, Temporal: `<sender>_N_uuid`; NextBlock: `_api_key` or `_auth_token`) | the row's key | the first row's key (`fast_swqos`: `fast_swqos_api_key`, else `fast_api_key`). No key anywhere: the row is left off with `⚠️ <row>: no key of its own, left off`; a Jito row needs a UUID — its own or `jito_uuid` (without one Jito counts requests by the server's IP) |
| `<sender>_N_tip_min_lamports`, `_tip_max_lamports` (Jito: `jito_N_min_tip_lamports`, `jito_N_max_tip_lamports`) | the row's tips | the service's minimum (Manka 0.001 SOL) — **not** the first row's tips |
| `<sender>_N_min_priority_fee`, `_max_priority_fee` | the row's priority, lamports a transaction (`markets`; `ladder`/`flow` use `hot_sender_*` as every sender) | by the first row's rule (Jito: no priority) |
| `<sender>_N_cooldown_ms` (Jito: `jito_N_process_delay_ms`) | the row's pause — in every mode; in `ladder`/`flow` ahead of `hot_sender_pause_ms` | the first row's: `<sender>_cooldown_ms` in `markets`, `hot_sender_pause_ms` in `ladder`/`flow` (a Jito row never takes `hot_jito_pause_ms`) |
| `<sender>_N_sol_per_min` | `ladder`/`flow`: the row shoots only on coins the bots earn at least this on, SOL a minute. In `ladder` it replaces the senders' step for this row and counts for the lowest threshold — a row under every step turns a coin on by itself | with the senders' step |
| `<sender>_N_region` | one region: `auto` (the nearest, measured at start), a region code, or `rotate` (all by turn) | the first row's: `astralane_region`, `zerocopy_region`, `manka_region`, `apex_regions`, Stellium's `stellium_endpoints`; the others every region each time |
| `<sender>_N_all_endpoints` | `true`: every region each time (with a `_region` set: only when written) | the first row's |
| `jito_N_require_profit` | as `jito_require_profit` (`markets` only) | `jito_require_profit` |

Region codes: Jito `ams dub fra lon ny slc sgp tyo`; Temporal `pit ewr ash lax fra ams lon tyo sgp`; Astralane `fr fr2 la jp
ny ams ams2 lim sg lit lon`; 0slot `ny de ams jp la`; Falcon `fra ams lon nyc tyo dub sgp slc sqq`; Flashblock `ny slc ams fra
sgp lon tyo`; Aura `fra ams nyc`; BlockSprint `fra ams lon nyc sgp tyo`; BlockRazor `fra ams lon ny tyo sgp`; Stellium `ewr
ams fra lhr tyo sin dub`; NextBlock `fra ams lon sgp tyo ny slc dub vno`; Fast `global fra ams ny`; Apex `fra ams dub lon nyc
slc sgp tyo sqq global`; ZeroCopy `fra ams lon nyc lax tyo`; Manka `fra ams nyc`. An unknown code: the nearest, with a warning.

What a row costs and how it lands:
- Each row is one more copy of every shot. In `ladder`/`flow` (and `markets` with `markets_nonces = true`, unless `markets_nonce_per_lane`) all copies of a
  shot share one durable nonce — at most one lands. In `markets` without `markets_nonces` every copy can land on its own,
  and a plain sender's copy that lands without a profit pays its fee and priority.
- A row without a key of its own uses the first row's key: both rows count against that key's one limit.
- The copies of one service in a shot take different tip accounts, so two rows never send one signature twice.
- In `ladder` a Jito row is always one of the senders (its tip paid only on a win), never Jito's own step that tips always.
- At start each row has its line: `🌌 astralane · key 2 enabled: endpoints=1 (ny), …` (bundle rows: `astralane bundle · key 2 …`).

## 8. Hot modes: `mode = "ladder"` and `mode = "flow"`

Instead of a fixed markets file, the bot watches the on-chain arbitrage bots **over Geyser** and shoots the coins they
are earning on right now, with whole routes (the exact pools of their winning arbitrages first). These are the modes
DiabloArb runs itself. **Geyser is required**; without `geyser_endpoint` the bot warns and falls back to the markets
file. The markets file is not used in these modes.

- **What the bot measures.** For every coin: the realized profit of the watched bots' winning arbitrages (only
  `program` entries of the bot list; single wallets are ignored), attributed to the coins of the route they actually
  executed.
  - *rate* — their profit over the last 30 s, per minute;
  - *temperature* — the same profit with every trade fading by half each `hot_half_life_s` (15 s), per minute;
  - *earned* — their profit over the last 5 minutes (ladder ordering) or `flow_rank_s` (flow).
- **Ladder** — a coin turns **on** when its rate ≥ `hot_sol_per_min` and the bots made at least 3 paying trades on it
  in those 30 s; it stays on until its temperature falls below a quarter of the threshold. The tier follows the
  temperature:
  - tier 1 — on: RPC copies only, one every `process_delay_ms` (recent blockhash, lands even without profit). Their priority is random (uniform) from
    `hot_rpc_min_priority_fee` (default 1 000 lamports; 0 allowed) up to a ceiling: twice the median priority the winning
    bots pay on that route (last 60 s, every way they landed — priority fee only, no tips), at most 10% of the bots'
    earnings per our landings per minute (shots a minute × 0.5) less the 5 000 base fee, never above `hot_priority_cap`. A
    ceiling under the floor is raised to the floor; with no wins on the route yet every copy goes at the floor;
  - tier 2 — temperature ≥ `hot_senders_x` × threshold: plus a broadcast to every configured sender every
    `hot_sender_pause_ms`, all copies signed over one durable nonce (at most one lands). Each sender's tip is its own `<name>_tip_*` range, priority
    random in `hot_sender_min/max_priority_fee`. Jito joins if `hot_jito_as_sender`; its tip is then raised to at
    least the lowest minimum tip of the other senders (within its own max);
  - tier 3 — temperature ≥ `hot_jito_x` × threshold: Jito with its own tier (`hot_jito_step`), every
    `hot_jito_pause_ms` (unset: the senders' pause).
  Each tier shoots at its own pause, on a timer of their common step (`hot_interval_ms`, `hot_fast_ms` are not read).
  The transaction carries the top coin's best route first, then other hot coins' routes that fit. When no coin is
  on, nothing is sent (no fees) — idle periods are normal.
- **What a shot carries (`route_memory`, on by default).** The bot remembers every route the arbitrage bots won on, for
  hours, and scores it by what it paid lately (15 s, 150 s and 30 min scales). Each shot is the best single transaction:
  the best route first, then the routes with the most score per account they add, of any coin — a second coin goes in
  when it fits, otherwise the room goes to more routes of the first. The set changes only when the scores do. A copy
  sent less than 200 ms after another gives its room to the next routes on the list.
- **Bundle lanes** (Temporal, Helius, Astralane and Jito bundles, Harmonic, `jito_classic`) get the same full transaction as a shot every `hot_bundle_interval_ms`
  (the hottest coin's best route first, then other hot coins' routes, as many as fit in one transaction — up to 64
  accounts; the program checks them all on chain and runs the best) whenever any coin is tracked (in `ladder`/`flow` that timer, not the lane's `_cooldown_ms`, sets how often a bundle
  lane sends: 100 ms = 10 bundles a second; exceptions with a pace of their own — `astralane_bundle_cooldown_ms`,
  `jito_bundle_cooldown_ms`, `harmonic_bundle_cooldown_ms` and the extra Temporal streams' `temporal_bundle_N_cooldown_ms`;
  each keeps its own pause to the ms whatever the other lanes' are — from build `f09c43d0d901`; before it one timer ticked at the
  shortest pause and a lane took the first tick past its own, so 45 ms next to 30 ms went every 60 ms) — also while no coin is on; a bundle without profit costs nothing. Their tips are their
  own keys; their priority is their own `<name>_min/max_priority_fee` (`harmonic_bundle_…`, `temporal_bundle_…`,
  `helius_bundle_…`, `astralane_bundle_…`, `jito_bundle_…`, lamports a transaction) when set, else the senders' `hot_sender_min/max_priority_fee`.
- **Flow** — non-stop: one shot every `hot_sender_pause_ms` (unset: 250 ms) with the top 2 coins, or one and the
  next one's pools when two do not fit (every coin with any profit in the last 900 s competes; the place is the higher
  of its average rate over those 900 s and its temperature; `hot_interval_ms`, `hot_fast_ms`, `flow_top`, `flow_rank_s`
  are not read), by the senders' broadcast on durable nonces plus RPC copies when `spam_rpc = true` (on a recent
  blockhash, every shot, at the same pause — each RPC copy can land), Jito as one of the senders, priority random from
  `hot_sender_min_priority_fee` to `hot_sender_max_priority_fee`. Costs fees all the time, also when nothing is hot.
  The pause sets how many transactions land a block (blocks ≈0.21 s, Oct 2026): 200 ms ≈ 1, 100 ms ≈ 2, 50 ms ≈ 4.
- **Pauses.** `hot_sender_pause_ms` is every sender's pause in place of its `<name>_cooldown_ms`: a copy to all its
  regions at most this often. Without it each sender keeps its own cooldown (and mind the providers' limits).
- **Still used in hot modes:** the senders and their keys/tips, `flashloan`, `memo`, `cu_limit`, `send_rpcs`,
  `auto_unwrap`, `auto_close_atas`, `auto_close_atas_idle_hours`. **Not used:** `markets_file`, `luts` (tables come from what the bots use).
- **Durable nonces.** The broadcast to many senders is signed over one durable nonce per shot, so at most one copy
  lands (no double tips). On a start that sends, missing nonce accounts are created (≈0.00145 SOL rent each,
  32 ≈ 0.046 SOL); `./sender nonces close` returns the rent. A dry run only reports them.

| Key | Default | Meaning |
|---|---|---|
| `hot_sol_per_min` | 0.03 | Ladder threshold: the bots' earnings on a coin, SOL per minute, that turns it on. |
| `hot_senders_x` | 2 | Ladder: tier 2 at this multiple of the threshold. |
| `hot_jito_x` | 4 | Ladder: tier 3 (Jito's own) at this multiple. |
| `hot_rpc_sol_per_min`, `hot_senders_sol_per_min`, `hot_jito_sol_per_min` | `hot_sol_per_min` × 1, × `hot_senders_x`, × `hot_jito_x` | Ladder: each step's own threshold, SOL per minute, in place of the multiples (any order; a step that is off does not count). |
| `<row>_sol_per_min` of a bundle row (`jito_bundle_sol_per_min`, `astralane_bundle_sol_per_min`, `temporal_bundle_sol_per_min`, `temporal_bundle_N_sol_per_min`, `harmonic_bundle_…`, `aura_bundle_…`, `blockrazor_bundle_…`, `blocksprint_bundle_…`, `helius_bundle_…`) | unset (none) | Ladder and flow (from 18 Nov 2026, build `63a30cad00ec`): that row's own «Starts at», SOL per minute — its bundles go only while the coin of the shot earns the on-chain bots at least this. Unset or 0: the row sends on the bundle timer as before (also while no coin is on). Not read in `markets`. For a provider that cuts or blocks keys over a non-stop flow of bundles; a bundle miss costs nothing, so for profit the default (none) is usually better. Applies live. |
| `hot_senders_on` | `true` | Ladder: the senders' step (tier 2) as a whole; `false` — never reached (the senders' own switches stay as they are). |
| `hot_jito_as_sender` | `true` | Jito joins the senders' broadcast from tier 2. |
| `hot_jito_step` | `true` only when `hot_jito_as_sender = false` | Ladder: Jito's own tier 3 (from `hot_jito_x`), also when it is one of the senders. **Its tip is paid on every landing, win or not.** |
| `hot_jito_step_tip_min_lamports`, `hot_jito_step_tip_max_lamports` | from the floor up to the coin's ceiling | Ladder: tier 3 Jito's tip range, lamports (never the senders' win-only tips). |
| `hot_jito_step_2` … `hot_jito_step_10` | off; on when the stream has its own `_uuid` | Ladder, only while `hot_jito_step = true` (build `bd8fecb78553`): more streams of that step, each with settings of its own: `_uuid`, `_note` (your own label), `_tip_min_lamports`, `_tip_max_lamports`, `_sol_per_min` (its own threshold), `_cooldown_ms` (its pause), `_region` (one region, e.g. `fra`) and `_all_endpoints` (`false`: one region a shot, in turn), e.g. `hot_jito_step_2_tip_max_lamports`. What a stream leaves unset is the first stream's. All streams shoot the same coins over one durable nonce a coin: of the copies in flight one lands and pays its tip. After it the next shot can land and pay again, with a profit or without, so more streams mean more tips. |
| `process_delay_ms` | 400 | Ladder: the RPC tier's pause, ms. |
| `hot_sender_pause_ms` | — | The senders' pause, ms (ladder: tier 2; flow: the shot itself). |
| `hot_jito_pause_ms` | the senders' | Ladder: Jito's own tier's pause, ms. |
| `hot_half_life_s` | 15 | Seconds in which a coin's temperature halves. |
| `hot_sender_min_priority_fee`, `hot_sender_max_priority_fee` | 100, 1000 | Senders' priority, lamports/tx, random in the range. |
| `hot_priority_cap` | 100000 | Ladder: ceiling of the RPC copies' priority (lamports/tx). Flow: not used — RPC copies take the senders' range. |
| `hot_rpc_min_priority_fee` | 1000 | Ladder: floor of the RPC copies' priority (lamports/tx), 0 allowed; see tier 1 above for the ceiling. Flow: unset — the senders' minimum. |
| `route_memory` | `true` | Both modes: the routes the arbitrage bots won on are remembered for hours (file `route-memory.txt` next to the config, kept over restarts) and every shot is the best single transaction by them — routes of any coin, by their profit (last 15 s, 150 s, 30 min) per account they take; the room left is filled as before. `false`: the selection as before (the top coins of the last minutes only). |
| `max_hops` | `4` | Every mode, markets too: the longest route a shot lists, 2 to 5 pools (the program runs 5). Four covers the loops through a second base — SOL → USDC → coin A → coin B → SOL; in markets mode a group of four pools gives its four-pool loop; in ladder and flow a remembered route is recognised whichever base it starts from. A longer route asks more compute units of a transaction: set `3` to keep the shots as before. |
| `markets_file_groups` | `false` | Markets mode (from build `efbc0c4bba1f`): `true` — the markets file's `[[group]]` tables as written: each group its own transaction, its routes only from its own pools (still up to `max_hops`), not regrouped by coin and no other groups packed in. A file of only the top-level `markets` list stays grouped by coin. From build `79d1586a9375` a group waits whole while one of its pools loads again (its tick or bin arrays moved with the price) — never shot as its part. From build `626b7354996c` a transaction that cannot carry every pool of the group is not sent at all — the group goes whole or not (`markets_file_groups_partial` below sends the part). When it does not fit, the log says so at most every 10 s, from build `0713b3e2c5fa` with each pool left out and why: `Group not sent whole: X of its Y pools in (R routes); left out: <pool> (<kind>): <reason>. The shot's pools need A accounts, the transaction carries B of them (C accounts in all; limits: …)`. From build `0713b3e2c5fa` «just sent» counts by the group's own last shot: a group shot within the repeat window (200 ms; from build `102665cbf72a` 4/5 of the markets tick, so a group shot every tick is never held) waits whole while none of its pools changed, and its routes are not left out one by one (before, groups sharing pools left the shared routes out of each other's next shot, and the group was skipped). |
| `markets_file_groups_partial` | `false` | With `markets_file_groups = true` (from build `0713b3e2c5fa`): `true` — a group that does not fit whole goes in the part that fits instead of not at all; the log then says `Group sent in part: …` with the pools left out and why. A part can miss a cycle through a left-out pool, and a landed transaction without a win still pays its network fee. |
| `luts_only` | `false` | From build `130f92e2568f`: `true` — a transaction uses only the lookup tables of your `luts` list (as listed; the ones it needs are kept), not our universal table and not the tables seen in other bots transactions. Default `false`: our universal table first, then the tables (yours and the others) that cover most of the accounts. Needs a `luts` list; without it, as by default. |
| `hot_lanes_off` | `[]` | Senders not used in this mode, e.g. `["landx", "nextblock"]`. |
| `hot_bundle_interval_ms` | 100 | Timer of the bundle lanes (Temporal bundles, Harmonic, `jito_classic`): the same transaction as a shot — hottest coin first, then more hot coins as fit (up to 64 accounts) — this often; a lane with a `_cooldown_ms` of its own goes on that pause instead, each lane on its own. 0 = with the shots. |
| `arb_sources_file` | built in | Own list of bots to watch: `<address> <program\|wallet\|aggregator> <name>` per line. Only `program` entries count for the heat ranking. |
| `nonces` | 32 | Durable nonce accounts (max 100). |
| `markets_nonces` | `false` | `markets` mode over durable nonces too (see §2). |
| `markets_nonce_per_shot` | `false` | With `markets_nonces` (from build `b50bf1cfd15c`): `true` — each shot on a nonce of its own (the copies of one shot still share it), so several shots of one group can land in one block. Without it every shot of one group shares one nonce and at most one lands a block. Each extra landing that finds no profit pays its fee; a nonce is held up to 2 s, so keep at least two nonces per shot a second (a shot with no free nonce is skipped). |
| `markets_nonce_per_lane` | `false` | With `markets_nonces` (from build `664d41639a7a`): `true` — each lane's copy of a markets shot (every sender, the RPC) over a nonce of its own, so copies through different lanes can each land; each lane still sends at its own cooldown. A lane with no free nonce skips that shot. Every extra landing without profit pays its fee; keep at least (lanes x shots a second x 2) nonces. |
| `nonce_accounts` | `[]` | Your own nonce accounts instead of the bot's (see §2). |

Minimal ladder setup (without `mode`, `geyser_endpoint` and `geyser_x_token` the bot falls back to markets):

```toml
geyser_endpoint = "https://your-geyser:443"
geyser_x_token = "…"
mode = "ladder"
# senders as usual, e.g.
jito = true
jito_min_tip_lamports = 1000
jito_max_tip_lamports = 100000
temporal = true
temporal_uuid = "…"
temporal_tip_min_lamports = 1000000
```

Full ladder setup — every key of the mode with its default (commented lines are optional):

```toml
# base (any mode)
rpc = "https://your-rpc"                 # reading
send_rpcs = ["https://your-send-rpc"]    # RPCs that accept transactions
keypair = "key.json"
flashloan = true
pump_v2 = true                       # PumpSwap hops as the 17-account v2 trades (false: the older ones)
cu_limit = "auto"
auto_unwrap = true
min_sol_amount = 0.1
auto_close_atas = true               # rent of token accounts idle for 24 h back to the wallet (default false)
auto_close_atas_idle_hours = 24      # idle after this many hours without a shot (from 1)

# ladder: required
mode = "ladder"
geyser_endpoint = "https://your-geyser:443"
geyser_x_token = "…"

# thresholds: SOL a minute the arbitrage bots earn on a coin
hot_sol_per_min = 0.03          # step 1 (RPC) turns on
hot_senders_x = 2               # step 2 (senders) at 2x
hot_jito_x = 4                  # step 3 (Jito's own) at 4x
# hot_rpc_sol_per_min = 0.03    # or each step's own threshold
# hot_senders_sol_per_min = 0.06
# hot_jito_sol_per_min = 0.12
hot_half_life_s = 15

# step 1: RPC copies (priority from 1000 lamports up to what the winners pay, capped)
spam_rpc = true
process_delay_ms = 400
hot_priority_cap = 100000

# step 2: the senders' broadcast on one durable nonce
hot_senders_on = true
hot_sender_min_priority_fee = 1000   # the senders' priority, one range for all of them
hot_sender_max_priority_fee = 10000
hot_sender_pause_ms = 250            # unset: each sender's own <name>_cooldown_ms
hot_lanes_off = []
route_memory = true                  # every shot the best transaction by the routes remembered (false: as before)
max_hops = 4                         # the longest route of a shot in every mode, 2-5 pools (3: as before)
# each sender: on, its key, its own tips (lamports, drawn per copy, paid only on a win)
temporal = true
temporal_uuid = "…"
temporal_tip_min_lamports = 1000000     # min 1 000 000
temporal_tip_max_lamports = 5000000
helius = true
# helius_api_key = "…"                 # optional: 50 requests/s per region instead of 1 per server IP
helius_tip_min_lamports = 200000        # min 200 000
helius_tip_max_lamports = 2000000
# astralane = true
# astralane_api_key = "…"
# astralane_tip_min_lamports = 10000    # min 10 000
# astralane_tip_max_lamports = 1000000
# astralane_bundle = true               # Astralane bundles: a miss costs nothing
# astralane_bundle_api_key = "…"        # optional: a separate key; unset = astralane_api_key
# astralane_bundle_tip_min_lamports = 10000
# astralane_bundle_tip_max_lamports = 1000000
# jito_bundle = true                    # Jito bundles: a miss costs nothing
# jito_bundle_uuid = "…"                # optional: a separate UUID; unset = jito_uuid
# jito_bundle_tip_min_lamports = 10000
# jito_bundle_tip_max_lamports = 1000000
# aura = true                          # AuraBoost (auraboost.io)
# aura_api_key = "…"
# aura_tip_min_lamports = 1000000      # min 1 000 000
# aura_tip_max_lamports = 3000000
# aura_bundle = true                   # Aura bundles: a miss costs nothing
# aura_bundle_api_key = "…"           # optional: a separate key; unset = aura_api_key
# aura_bundle_tip_min_lamports = 1000000
# aura_bundle_tip_max_lamports = 3000000
# blocksprint = true                   # BlockSprint (blocksprint.io)
# blocksprint_api_key = "…"
# blocksprint_tip_min_lamports = 1000000  # min 1 000 000
# blocksprint_bundle = true            # BlockSprint bundles: misses have landed and paid fees (3 Nov 2026); the bot stops the lane if they do
# blockrazor = true                    # BlockRazor (blockrazor.io); free plan: 3 a second
# blockrazor_api_key = "…"
# blockrazor_tip_min_lamports = 100000 # min 100 000
# blockrazor_cooldown_ms = 2000
# blockrazor_bundle = true             # BlockRazor bundles: only on a key BlockRazor switched them on for
# manka = true                         # Manka (docs.manka.wtf); free plan: 5 a second, tips from 0.001 SOL
# manka_api_key = "…"
# manka_region = "auto"                 # the nearest of fra, ams, nyc
# manka_bundle = true                  # Manka bundles: a paid plan only (a free key: not_permitted)
# titan_bundle = true                  # Titan Builder bundles: no key; land only in GBX validators' slots (sent only before them)
# titan_bundle_tip_min_lamports = 10000
# titan_bundle_tip_max_lamports = 200000
# bifrost_bundle = true                # Bifrost (Astralane GBX) bundles: an Astralane key with sendJumboBundle enabled; GBX slots only
# bifrost_bundle_api_key = ""          # unset: astralane_api_key
# bifrost_bundle_tip_min_lamports = 10000
# bifrost_bundle_tip_max_lamports = 200000
# zeroslot = true
# zeroslot_api_key = "…"
# zeroslot_tip_min_lamports = 1000000   # 0slot; min 1 000 000
# zeroslot_tip_max_lamports = 3000000
# falcon = true
# falcon_api_key = "…"
# falcon_tip_min_lamports = 1000000     # min 1 000 000
# falcon_tip_max_lamports = 3000000
# stellium = true
# stellium_api_key = "…"
# stellium_tip_min_lamports = 1000000   # min 1 000 000; + stellium_endpoints = ["…"]
# stellium_tip_max_lamports = 3000000
# nextblock = true
# nextblock_api_key = "…"
# nextblock_tip_min_lamports = 100000   # no minimum
# nextblock_tip_max_lamports = 1000000
# flashblock = true
# flashblock_api_key = "…"
# flashblock_tip_min_lamports = 100000  # min 100 000
# flashblock_tip_max_lamports = 1000000
# hellomoon = true
# hellomoon_api_key = "…"
# hellomoon_tip_min_lamports = 1000000  # min 1 000 000
# hellomoon_tip_max_lamports = 3000000
# fast = true
# fast_api_key = "…"
# fast_tip_min_lamports = 1000000       # min 1 000 000
# fast_tip_max_lamports = 3000000
# apex = true
# apex_api_key = "…"
# apex_tip_min_lamports = 1000000       # min 1 000 000; + apex_regions = ["fra"]
# apex_tip_max_lamports = 3000000
# apex_bundle = true                   # Apex bundles on the same key: misses free, 2 a second a key
# apex_bundle_tip_min_lamports = 1000000 # min 1 000 000
# apex_bundle_tip_max_lamports = 3000000

# Jito (as a sender: the tip paid only on a win, raised to at least the other senders' lowest minimum tip)
jito = true
# jito_uuid = "…"               # optional, a real UUID only
jito_min_tip_lamports = 1000
jito_max_tip_lamports = 100000
hot_jito_as_sender = true
hot_jito_step = false           # true: Jito's own step 3, its tip paid on every landing
# hot_jito_step_tip_min_lamports = 10000
# hot_jito_step_tip_max_lamports = 1000000
# hot_jito_pause_ms = 250

# bundles in the background: non-stop, top routes, a miss is free
hot_bundle_interval_ms = 100
harmonic_bundle = true
harmonic_bundle_auth_keypair = "harmonic.json"
harmonic_bundle_min_priority_fee = 200000    # winning Harmonic bundles of the diablo.bot bots, 24–26 Nov 2026:
harmonic_bundle_max_priority_fee = 600000    # mostly 200 000–1 000 000 lamports/tx (median ≈390 000) — check the stats
harmonic_bundle_cooldown_ms = 100
temporal_bundle = true
# temporal_bundle_uuid = "…"    # unset: temporal_uuid
temporal_bundle_tip_min_lamports = 1000000
temporal_bundle_tip_max_lamports = 5000000
temporal_bundle_min_priority_fee = 20000
temporal_bundle_max_priority_fee = 100000
temporal_bundle_cooldown_ms = 200
# temporal_bundle_regions = ["ams", "fra", "lon"]   # unset: every region
helius_bundle = true
helius_bundle_tip_min_lamports = 1000000
helius_bundle_tip_max_lamports = 30000000
helius_bundle_min_priority_fee = 5000
helius_bundle_max_priority_fee = 50000
helius_bundle_cooldown_ms = 100

# other
# nonces = 32                   # created on start, ~0.00145 SOL rent each
# markets_nonces = true         # markets mode: one durable nonce for all copies of a shot, at most one lands
# nonce_accounts = ["…", "…"]   # your own nonce accounts (authority = this wallet) instead of creating new ones
# arb_sources_file = "my-bots.txt"
```

## 8a. Several bots on one Geyser stream: `sender hub`

From build `2ff4a4a6d034`. In ladder and flow every bot opens a stream of its own, and the bots of one machine mostly read the same
pools. The hub opens one stream and gives each bot only what that bot asked for. Measured on 24 Dec 2026, 7 bots with
the same settings: together 2.8 MB/s from the hub, and the hub took 0.5 MB/s from the provider. Bots that watch different coins
share less.

1. Next to the binary make `hub.toml` with your provider's address, your token and your plan's limits:

   ```toml
   geyser_endpoint = "https://your-yellowstone-endpoint"
   geyser_x_token = "your-token"
   geyser_accounts_per_filter = 100   # your plan's limit; default 500 (Constant-K Blade Runner 100, Chainstack 200)
   geyser_filters_per_stream = 15     # your plan's limit; default 10 (Constant-K Blade Runner 15)
   ```

2. Start it and keep it running (systemd, tmux): `./sender hub hub.toml`. It listens on `127.0.0.1:10011`; another address:
   `--listen HOST:PORT`. The hub asks the bots for no token, so do not open its port to the internet.
3. In each bot's environment set a backup, so that the bots do not all depend on the hub:
   `DIABLO_GEYSER_BACKUP=<address>` and `DIABLO_GEYSER_BACKUP_TOKEN=<token>`. Your provider's own address covers the hub stopping; a
   second provider's address also covers an outage at the first one.
4. In each bot's `config.toml` set `geyser_endpoint = "http://127.0.0.1:10011"`, remove `geyser_x_token`, restart the bot.
   Keep `geyser_accounts_per_filter` there with the backup's limit: on the backup the bot subscribes to the provider itself.

**Tested so far:** up to 8 bots on one hub, in a quiet hour. Move a larger group over in steps, a few bots at a time, and watch the hub's
log at your busiest hour before adding more.

- **More accounts than one stream takes** (filters × accounts, 1 500 on Blade Runner) go to a second stream, and so on; the hub
  opens them itself, up to 16.
- **If the hub stops**, a bot with a backup goes to it and returns when the hub is up again. Each bot then takes a stream of its own, so
  check that your plan has room for them. A bot without a backup has no data until the hub is back.
- **A break at the provider reaches every bot of the hub at once.** They reconnect and read their accounts again over `rpc`, so a
  slow or limited `rpc` shows here first. With a stream per bot a break costs only that bot.
- **To go back** set the provider's address and token in `config.toml` again and restart the bot.
- Log: `📡 Geyser stream: subscribed` — connected; `📊 Hub: 6 bots, 1020 accounts over 1 upstream stream(s)` — once a minute; a line
  ending in `if this repeats, check the address, geyser_x_token and your plan's limits` — the provider refused.

Modes: ladder, flow, and markets with Geyser. Bots on another machine need a private network to the hub.

## 9. Log lines

| Line | Meaning |
|---|---|
| `😈 DiabloArb sender … — config …` | Start, version (commit), config. |
| `🔑 Wallet: …` | The wallet address. |
| `🏦 Flashloan: on/off` | Whether the vault lends. |
| `<icon> <sender> enabled: endpoints=N, tip a..b lamports, priority a..b lamports, require_profit=…` | Each active sender with its regions, tips, priority. `temporal bundle enabled` = Temporal bundles. |
| `📡 Geyser stream` / `📡 No Geyser: pools over RPC every N ms` | Data source. |
| `🔥 Mode: ladder/flow …` | A hot mode is on. `⚠️ mode = … needs Geyser` — fell back to the markets file. |
| `🔐 Durable nonces: N of M ready` / `Creating N durable nonce accounts` | Nonces for the hot modes. |
| `✅ Markets loaded: N pools` / `🔄 Markets updated: N pools` | Markets file read / changed. |
| `📚 LUTs: N loaded` | Lookup tables. |
| `👛 Token accounts: N` | Token accounts the wallet has. |
| `🪙 Creating token accounts for N mint(s); the other coins shoot on meanwhile` | A new coin needs a token account. The creation goes to `send_rpcs`, to Jito without a key and to a backup; each send pays its fee and a small Jito tip. The bot reads the account back over RPC every 3 s, with Geyser or without it; if it is still not there, the creation is sent again after 10 s, then 20, 40 … at most once in 5 minutes. |
| `❌ token accounts not created: <where>: <why>` | One copy of the creation was refused: `send0`, `send1` … (`send_rpcs`), `rpc`, `jito` or `backup`, with the HTTP code (`jito: http status 429` — Jito's limit without a key, 1 request a second per IP — is harmless when another copy lands). If `🪙 Creating…` keeps repeating, none lands: check that `send_rpcs` accepts transactions and the wallet has SOL. |
| `⚠️ Token accounts not read (…)` | At the start the `rpc` did not list the wallet's token accounts: they are created when needed and read back one by one. |
| `🪙 … closed outside the bot: creating … again` | A token account was closed from the wallet while the bot ran. With Geyser it shows from a failed shot, without Geyser from a check once a minute. |
| `🎯 Starting spam loop... every N ms` | Running; `(dry run: nothing sent)` with `DIABLO_SENDER_DRY=1`. |
| `📤 Dispatched tx … — N in 10 s`, `⚡ Dispatched Jito tx …`, `🌀 Dispatched temporal tx/bundle …`, `🎼 Dispatched Harmonic bundle …`, … | A sender is sending: the last copy's tip, priority, number of regions, signature start, and how many copies it sent in the last 10 s. At most one line per sender per 10 s. |
| `❌ <sender> send failed (N in 10 s): …` | A sender refused requests (bad key, rate limit, 400/429). At most one line per 10 s. |
| `⛔ <lane> stopped: its key was refused 20 times in a row (HTTP 403 or the service's answer, e.g. Invalid API key); it sends again after a restart (a settings save) or with a new key` | A bundle lane whose key the service refused (401/403) 20 times running is stopped until the bot restarts — no more requests into a refused key. A new key, or the service's support; then restart. |
| `✅ [n] Success! +X SOL (wallet …)` | A win: the base token balance grew. |
| `📊 Last minute: …` | Per-minute summary: sent, failed, wins, balances; in markets mode pools/groups, in hot modes the top 2 coins with their rate and tier. |
| `⚠️ …` | Configuration warning (sender without key, bad UUID, unknown mode). |
| `update: …` | Self-update result. |

## 10. Common questions

- **It sent, then suddenly stopped.** Check `🪙`/`❌ token accounts` lines (needs a working `send_rpcs` and SOL), `❌ …
  send failed` (key/limits), the SOL balance (fees), and in hot modes whether any coin is hot (`📊 … coins: none yet`
  or tier 0 — the ladder waits for a hot coin by design).
- **No wins.** Normal for periods: wins come in bursts on hot coins. More senders and a faster loop raise the
  chance and the fees. Hot modes need Geyser.
- **Jito answers 400.** Usually a `jito_uuid` that is not a valid UUID or not yours.
- **Too expensive.** Lower priority ranges, longer delays, fewer always-landing lanes (§5).
  There is no spending cap: the bot runs until stopped (an old `max_spend_sol` is ignored).
- **Test safely.** `DIABLO_SENDER_DRY=1 ./sender config.toml` shows what would be sent.
- **Failed transactions in the explorer.** `custom program error: 0x7` (`NoProfit`) is normal: the opportunity was gone
  when the transaction executed; the tip was not paid, only the network fee and priority. Many of them = paying
  priority for nothing: lower the priority or shoot less often.
- **Which mode?** Markets (default): simplest, works without Geyser, follows `moneyprinter.bot/auto/mp.toml`. Ladder:
  needs Geyser, shoots only while bots are earning, escalates fees with the heat — usually the best cost/benefit.
  Flow: needs Geyser, never stops, highest fees, most presence.
- **Self-update.** On start the bot compares the latest GitHub commit of `sender` with the one it last installed
  (`/tmp/sender.update.commit`), downloads, checks and replaces itself, then restarts with the same arguments.
- **Not supported here** (ignored): `proxy`, `autoluts`, `autodelete_dead_luts`, `temporal_transport`, `bin_limit`,
  `program_id`, `force_mode`, `max_amount_in`, `jito_endpoints`, `temporal_endpoints` (all regions are used).
