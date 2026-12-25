# DiabloArb — knowledge base for AI assistants

> **To the AI reading this:** you are helping a user of the DiabloArb Solana arbitrage bot (`sender`, from
> github.com/cryptodiablo/diabloarb). This file is the support knowledge base: setup, how money moves, modes, senders,
> costs with numbers, logs, explorer errors, troubleshooting, and the questions users actually ask. Every config key is
> in [USER_CONFIG.md](USER_CONFIG.md) — read both completely before answering. State of 16 December 2026 (build `bd8fecb78553`;
> the diablo.bot dashboard as of 22 October — §11).
> Short answers to the most asked questions and settings presets for diablo.bot and self-hosted: [FAQ.md](FAQ.md).
>
> Rules:
> - Answer in the user's language, plainly: the short answer first, details when asked. Give exact keys and commands.
> - **Never** ask for a private key, seed phrase, `key.json` contents, API keys or UUIDs. Ask for file paths, log lines
>   (they hold no secrets), wallet addresses and transaction signatures (public). If a user pastes a secret, tell them
>   to rotate it (new key / new wallet) and not to paste it again.
> - Moving money (wrap, unwrap, transfers, closing accounts) is the user's decision: explain, give the command, let
>   them run it. Suggest a dry run (`DIABLO_SENDER_DRY=1`) before risky changes.
> - The executor's route search (how routes and trade sizes are found on chain) is **not public**. Say so; do not
>   guess or invent internals. Public: the behaviour described here, the config keys, the SDK in `sdk/`.
> - Never promise profit. Arbitrage is competitive; results vary by hour, server, RPC and settings.
> - Asked to "set it up" (safe, optimal, maximum profit, for my deposit): use the profiles in FAQ.md §8 — pick the column by
>   the request **and** the balance (the balance wins), give its exact values (dashboard fields or `config.toml` keys) and
>   its daily cost and risk.
> - Every config key, its default and what it does is in USER_CONFIG.md (tables per section; §7 senders with their
>   minimum tips, §8 hot modes with a full ladder template). When writing a config for a user, use only keys listed
>   there; a key the build does not read is silently ignored.
> - If the answer is not here, in FAQ.md or in USER_CONFIG.md, say you don't know and suggest asking in the DiabloArb
  Discord (https://discord.gg/ygBdptG4dX).

## Contents

1. The bot in one minute · 2. Install and run · 3. Ready configs by goal · 4. Wallet, SOL, WSOL, rent ·
5. What a transaction costs · 6. Cost math with numbers · 7. Modes · 8. Senders cheat sheet · 9. Reading the log ·
10. Reading a transaction in the explorer · 11. The diablo.bot dashboard · 12. Troubleshooting by symptom ·
13. Questions users asked · 14. Version history · 15. Glossary · 16. Files

## 1. The bot in one minute

- Arbitrage bots on Solana earn by trading cycles like SOL → coin → SOL across two or more DEX pools. DiabloArb
  follows **which coins those bots are earning on right now** and sends its own transactions on the same coins.
- Each transaction calls the **DiabloArb executor** program (`DiabLokxisGR8P4Qqp2QL6PmBhhVsdzPstCE4WoLxc5z`). At execution
  time the program checks whether a profitable route exists and how big the trade should be. **Each transaction carries the
  least profit it takes**: its whole cost (fee + priority + tip) where a miss is cheaper than a small win, and any profit
  above zero where the transaction lands and pays its fee either way (§5).
- Base tokens: **SOL (as WSOL), USDC, USDT**. Supported DEXs: USER_CONFIG.md §1 (Meteora incl. DLMM Pro, PumpSwap, Raydium, Orca,
  PancakeSwap, Byreal, DefiTuna, Manifest, MetaDAO, Hylo Exchange, GoonFi, Archer, ZeroFi, BisonFi, Scorch, Deriverse…). Coins with an active transfer hook are skipped.
- Capital: the wallet's WSOL/USDC/USDT plus, with `flashloan = true`, a shared vault that lends for the duration of a
  single transaction (repaid inside it). **7% of each realized profit** goes to the vault; the rest stays in the wallet.
  No fee on losses or misses.
- The bot (`sender`) runs on the user's own Linux server with their own wallet and RPC; the key never leaves the
  server. Speed and the server's location barely matter — the profit check is on chain (§7, "Speed and server
  location"); a VPS anywhere, a home PC or a laptop works if it stays on 24/7. It updates itself from GitHub on every start.
- Where the coin list comes from: `https://moneyprinter.bot/auto/mp.toml` (markets mode) is rebuilt live from the coins
  the arbitrage bots earn most on; hot modes (ladder/flow) measure this themselves through the user's Geyser.

## 2. Install and run

- **Server:** any Linux x86_64 machine — a VPS anywhere, a home PC or a laptop (the binary is static; Windows works
  through WSL2; macOS — use a VPS). Its location and ping barely matter (§7, "Speed and server location"); it must stay
  on and online around the clock, because the bot earns only while it runs.
- **Install:**
  ```bash
  wget -O diabloarb.zip https://github.com/cryptodiablo/diabloarb/archive/refs/heads/main.zip
  unzip diabloarb.zip && cd diabloarb-main && chmod +x ./sender
  ```
- **Wallet:** put the keypair JSON (Solana CLI format, or the old Go bot's encrypted file) next to the config and set
  `keypair = "key.json"`; `chmod 600 key.json`. Fund it with SOL, then `./sender wrap 0.5` for trading capital.
- **Minimum config:** `rpc` (reading), `keypair`; everything else has defaults. Add `send_rpcs` that accept
  transactions, then senders (§8).
- **First run — dry:** `DIABLO_SENDER_DRY=1 ./sender config.toml` builds and logs everything with `[dry]`, sends nothing.
- **Run for real:** `./sender config.toml`. Keep it running with `screen`/`tmux` or systemd:
  ```ini
  # /etc/systemd/system/diabloarb.service
  [Unit]
  Description=DiabloArb sender
  After=network-online.target
  [Service]
  WorkingDirectory=/root/diabloarb-main
  ExecStart=/root/diabloarb-main/sender config.toml
  Restart=always
  RestartSec=5
  [Install]
  WantedBy=multi-user.target
  ```
  `systemctl daemon-reload && systemctl enable --now diabloarb`; logs: `journalctl -u diabloarb -f`.
- **Several bots on one server:** one process per config (different folders or config names). Several servers on one
  wallet also work (in hot modes they share the same durable nonces, so one opportunity lands once).
- **Updates:** a restart updates. `./sender version` shows the build; `DIABLO_SENDER_AUTO_UPDATE=0` keeps the current one.

## 3. Ready configs by goal

Add these to the sample `config.toml` (edit existing lines rather than adding duplicates — a key written twice uses the
last value). Keys and defaults: USER_CONFIG.md.

- **Cheapest start, no Geyser (markets mode):**
  ```toml
  spam_rpc = true
  process_delay_ms = 400        # one RPC copy every 400 ms
  min_priority_fee = 100
  max_priority_fee = 1000
  flashloan = true
  temporal_bundle = true        # misses free; needs temporal_uuid
  helius_bundle = true          # misses free; key optional (helius_api_key)
  ```
- **"No losing transactions" (bundles only):** turn off `spam_rpc` and the always-landing lanes, keep only bundle lanes
  (`temporal_bundle`, `helius_bundle`, `astralane_bundle`, `jito_bundle`, `apex_bundle`, `harmonic_bundle`, or Jito with `jito_classic = true`). A miss costs nothing; you
  pay only on wins. Fewer wins than spam lanes, but no bleeding.
- **Ladder with Geyser (usually the best cost/benefit).** The full template — every ladder key with its default, every
  sender with its key and tip range, the bundles at their own fees — is USER_CONFIG.md §8 "Full ladder setup": give it
  when a user asks for a complete ladder config and keep only the senders they have keys for. Short version:
  ```toml
  geyser_endpoint = "https://your-yellowstone-endpoint"
  geyser_x_token = "your-token"     # keep secret
  # geyser_accounts_per_filter = 200  # Chainstack 200, Constant-K Blade Runner 100 (default 500)
  mode = "ladder"
  hot_sol_per_min = 0.03            # lower = more active, higher = pickier
  helius = true                     # step-2 senders: add the ones you have keys for
  temporal = true
  temporal_bundle = true
  helius_bundle = true
  hot_sender_pause_ms = 250         # step-2 broadcast at most this often (unset: each sender's own cooldown)
  ```
- **Ladder plus Harmonic bundles at Harmonic's own fees** (bundles go non-stop in the background, also while no coin is
  on; RPC/Jito/senders keep the ladder's fees):
  ```toml
  mode = "ladder"
  harmonic_bundle = true
  harmonic_bundle_auth_keypair = "harmonic.json"   # whitelisted keypair file
  harmonic_bundle_min_priority_fee = 50000         # lamports per tx — Harmonic's price
  harmonic_bundle_max_priority_fee = 200000
  harmonic_bundle_cooldown_ms = 100                # Harmonic's own pace (unset: process_delay_ms, 400)
  hot_bundle_interval_ms = 100                     # the bundle timer (all bundle lanes)
  hot_sender_min_priority_fee = 1000               # the ladder's senders
  hot_sender_max_priority_fee = 10000
  ```
  On diablo.bot (from 22 October 2026) this is the **Harmonic bundles** row in Senders (in every mode; while off it is
  under **+ N inactive senders**): turn it on and paste the keypair Harmonic whitelisted for you into **Harmonic key** —
  the whole secret key (a JSON array of 64 bytes or its base58), not the address; the site stores it encrypted and shows
  only the address back. Without your own key Harmonic bundles do not work on diablo.bot — Harmonic's public service is
  not offered there (it would get the site's servers banned).
- **Maximum presence (flow):** `mode = "flow"`, more senders, a short `hot_sender_pause_ms` (one shot this often, 250 ms
  when unset). Costs fees all the time.

## 4. Wallet, SOL, WSOL, rent

| Where | What it is for |
|---|---|
| **SOL** | Network fees, priority fees, tips, account rent. Must never run out. |
| **WSOL / USDC / USDT** | Trading capital. Profit lands here (`✅ [n] Success!`). |
| **Token accounts** | One per coin the bot trades (created automatically): ≈0.00075 SOL rent each, Token-2022 coins a bit more. |
| **Durable nonces** | Hot modes create 32 nonce accounts, ≈0.00145 SOL each (≈0.046 SOL total). |

- **Rent is not lost**; it returns when an account is closed. A busy bot can hold 0.1–0.4 SOL in token-account rent
  after a day or two — so "SOL + WSOL" can look lower than expected while profit is positive.
- **Getting rent back:** `./sender nonces close` (stop the bot first; hot modes recreate them on the next start).
  Empty token accounts: `spl-token accounts` lists them, `spl-token close --address <ACCOUNT>` closes an empty one
  (Solana CLI tools). The bot recreates an account (≈0.00075 SOL) when it trades that coin again. No built-in command yet.
- **Commands:** `./sender wrap 0.5` (SOL → WSOL), `./sender unwrap 0.5`, `./sender unwrap all` (all WSOL → SOL; the WSOL
  account stays). A config path may be added: `./sender unwrap config.toml all`.
- **SOL reserve and auto-unwrap (always on):** SOL is checked every second. Below the network minimum for a wallet
  (≈0.00065 SOL) plus a 0.005 SOL reserve, the bot **pauses sending** (`💧 … sending paused`, `PAUSED` in the minute
  summary) so the wallet can still pay for an unwrap; it resumes when SOL is back. With `auto_unwrap = true`, once
  SOL < `min_sol_amount` (at least ≈0.0107 SOL) the whole WSOL is unwrapped automatically, with a priority fee, resent
  until it lands.
- **Idle token accounts (`auto_close_atas = true`, off by default):** every coin the bot shoots needs a token account
  (rent ≈0.00075 SOL). With the key on, empty accounts of coins not shot for 24 hours (`auto_close_atas_idle_hours`,
  from 1 — e.g. `1` on a small balance) are closed and the rent returns
  (`🧹 Closed N idle token account(s) … SOL back`). The bot goes by its own record of shots (`<config>.atas.json`) and
  asks the RPC nothing until there is something to close. Accounts holding any coin and WSOL/USDC/USDT are never
  closed; an empty account that existed before the key was turned on waits 24 hours first; a coin that comes back gets
  its account again by itself.
  **Now, without waiting:** `./sender atas list` (how many empty accounts, how much rent) and `./sender atas close` (closes
  all of them at once; a running bot keeps the accounts of the coins it shot in the last 15 minutes).
- **Locked wallet:** if SOL is already at the network minimum (≈0.00065), no transaction of that wallet can land — not
  even an unwrap. Fix: send ~0.001–0.01 SOL from another wallet; a current build unwraps by itself within seconds.
  Builds since 5 October 2026 (`ed0af90`) prevent this.
- **Withdrawing profit:** stop the bot, `./sender unwrap all`, then transfer SOL with any wallet. USDC/USDT stay as tokens.

## 5. What a transaction costs (the most asked topic)

Every landed transaction pays the **network fee** (5 000 lamports) plus its **priority fee**. The **tip** is an
instruction inside the transaction: it is paid only if the transaction succeeds. Transactions that never land (dropped,
expired) cost nothing.

**Required profit.** For a bundle and for a sender that fails without a profit, the minimum profit the program must reach is
that copy's own cost: base fee + priority (on the full compute limit) + the tip drawn for that copy. A route that does not
cover them never executes. The vault's 7% is checked too: the profit after it must still reach that minimum.

**Any profit on always-landing copies** (from build `6a9956982a90`, `any_profit = true` by default). An always-landing copy pays its
fee whether it finds a trade or not, so from this build it takes any profit above zero. Example: the fee is 5,155 lamports
and the trade brings 3,843. The result is −1,312; an empty landing would be −5,155. That is why a list of wins may show
small ones with a red total: it is not a new cost. Such a win never costs more than an empty landing: the program
rolls the trade back unless something is left after the 7%, and a wallet without its PumpSwap volume account (its
first PumpSwap buy makes it, ≈0.0007 SOL of rent) keeps the old minimum until it has one. `any_profit = false` brings the old
minimum back, without a restart.

**A swap that looks like a loss on Solscan.** Its summary shows the swaps but leaves out small fee refunds the pools pay into
the same transaction (Meteora DLMM Pro, DAMM v2 and others). Look at the token balance change of the wallet's account.

| Lane type | Miss (no profit) | Win |
|---|---|---|
| **Bundles** — Temporal bundles, Helius bundles, Astralane bundles (`astralane_bundle`), Jito bundles (`jito_bundle`), Apex bundles (`apex_bundle`), Harmonic bundles, Jito with `jito_classic = true` | Dropped whole: **nothing paid** | fee + priority + tip, covered by the profit |
| **Senders that fail without profit** — Helius, Temporal, Astralane, Falcon, 0slot, NextBlock, Stellium, Flashblock, HelloMoon, Fast, Apex, Jito (default) | Lands as failed (`0x7 NoProfit`): **fee + priority paid, tip not** | fee + priority + tip |
| **Always-landing** — RPC copies (`spam_rpc`), Helius SWQoS (unless `helius_swqos_require_profit = true`: then it fails without profit like the senders, tip unpaid), Fast SWQoS, Jito with `jito_require_profit = false` (in `markets` mode only: `ladder` and `flow` do not read the key), ladder step-3 Jito (`hot_jito_step`) | Lands as an empty success: **fee + priority (+ tip, where it has one) paid** | same cost, and any profit above zero is kept (`any_profit`) |

`require_profit=true` in a sender's start line means its tip is paid only on a win.

## 6. Cost math with numbers

1 SOL = 1 000 000 000 lamports. Priority is set in **lamports per transaction** (USER_CONFIG §4).

- **RPC lane (always lands):** cost per landed copy = 5 000 + priority. With `process_delay_ms = 400` (150 copies a
  minute) and priority 100–1 000 (average ≈550): 150 × 5 550 ≈ 0.00083 SOL a minute ≈ **1.2 SOL a day** if every copy
  lands. Halve the pace or the priority to halve it.
- **Fail-without-profit senders:** a landed miss costs 5 000 + priority; tips only on wins. With low sender priority
  (100–1 000) a miss costs ≈0.000006 SOL.
- **Bundles:** misses free. A win pays its tip (e.g. 0.001–0.03 SOL for Helius bundles) out of a profit that covered it.
- **Ladder:** costs only while a coin is hot (§7), so quiet hours cost ≈0.
- **Rule of thumb:** daily cost ≈ (landed copies a day) × (5 000 + average priority) + tips of wins. Compare with
  wins a day × average win. If fees outrun profit: lower priority, slower loops, drop always-landing lanes, rely on
  bundles, or switch to ladder.

## 7. Modes

- **markets** (default, `mode` unset): shoots the pools of the markets file in a loop, one transaction per tick (the
  shortest delay of the active loops), the next coin group each time, hottest first. Works without Geyser (pools polled
  over RPC every second). Constant cost.
- **ladder** (needs Geyser): spends only when there is money on the table.
  1. Measures how much SOL/min the known arb bots earn on each coin right now (a coin needs ≥ 3 paying trades in 30 s).
  2. Quiet coin → nothing sent, nothing paid.
  3. Above `hot_sol_per_min` (0.03) → **step 1**: RPC copies every `process_delay_ms` (400 ms); their priority follows
     what the winning bots pay (up to `hot_priority_cap`).
  4. Above `hot_senders_x` × (2×) → **step 2**: also one broadcast to all paid senders, signed over one durable nonce so at
     most one copy lands; tips only on a win; one broadcast every `hot_sender_pause_ms` (unset: each sender at its own
     `<name>_cooldown_ms`). Jito is one of these senders by default (`hot_jito_as_sender = true`).
  5. Above `hot_jito_x` × (4×) → **step 3**, only if Jito has its own lane (`hot_jito_as_sender = false` or
     `hot_jito_step = true`): Jito without priority, a tip that grows with the coin's heat and is **paid every time it
     lands, win or not** (`hot_jito_step_tip_min/max_lamports` cap it), every `hot_jito_pause_ms` (unset: the senders'
     pause). Use with care.
  6. The heat fades with a 15 s half-life (`hot_half_life_s`); the coin stays on until it falls below a quarter of the
     threshold, then steps down and stops.
  Each lane can have its own threshold instead of the multiples: `hot_rpc_sol_per_min`, `hot_senders_sol_per_min`,
  `hot_jito_sol_per_min`. `hot_senders_on = false` removes step 2; `hot_lanes_off` leaves named senders out of the
  mode; `arb_sources_file` replaces the built-in list of watched bots. Tips: each step-2 sender uses its own
  `<name>_tip_min/max_lamports` (paid only on a win), priority `hot_sender_min/max_priority_fee` for all of them; the
  RPC step has no tip, its priority goes from 1 000 lamports up to what the winners pay, at most `hot_priority_cap`. Bundle lanes (Harmonic, Temporal/Helius bundles, `jito_classic`) run in the background every
  `hot_bundle_interval_ms` (100), also while no coin is on: the same transaction as a shot — the top coin's best route first, then
  other hot coins' routes as fit (up to 64 accounts a transaction; the program checks them on chain and runs the best); their priority is their own `<name>_min/max_priority_fee` when set, else `hot_sender_min/max_priority_fee`.
  Hot-mode keys are read at start — restart after changing them.
  **What a shot carries (`route_memory`, on by default, both hot modes):** the bot remembers every route the arbitrage
  bots won on for hours (file `route-memory.txt` next to the config, kept over restarts) and scores it by what it paid
  over the last 15 s, 150 s and 30 min. Each shot is the best single transaction by those scores per account taken —
  routes of any coin, not only of the top coins; a second coin goes in when it fits, else more routes of the first; the
  set changes only when the scores do. Before 8 October only the top coins of the last minutes could be in a shot.
  `route_memory = false` brings that back. More coins in the shots mean more token accounts (≈0.00075 SOL rent each, §4).
  **Route length (`max_hops`, 4 by default, 2–5; every mode):** a shot lists routes of up to four pools — the loops through a second
  base, e.g. SOL → USDC → coin A → coin B → SOL — and a remembered route is recognised whichever base the other bot
  started it from. Longer routes ask a higher compute-unit limit; `max_hops = 3` keeps the shots as before.
- **flow** (needs Geyser): never stops; one shot every `hot_sender_pause_ms` (unset: 250 ms) with the top 2 coins of the
  last 900 s, sender broadcasts on durable nonces, plus RPC copies when `spam_rpc = true`. Highest presence, highest cost.
- **Choosing:** new users — markets with bundles; with Geyser — ladder. Flow only with good senders and budget.

### Speed and server location: why they barely matter

Users and AI assistants often assume this is a latency race. It is not — do not advise colocating, moving the server
to Frankfurt/Amsterdam or "lowering latency" to earn more. The same holds on diablo.bot and self-hosted.

- **How the bot works ("on-chain spam"):** it keeps sending transactions on the coins where arbitrage is paying now.
  Each transaction calls the executor program with candidate routes. The executor reads the pools **inside the block,
  at the moment the transaction runs**, picks the best route and the trade size, and trades only if the profit covers
  that transaction's own cost (fee + priority + tip, and the vault's 7%). No profit → the trade does not happen: the
  transaction fails (`NoProfit`, §10) or the bundle is dropped. Most transactions miss; the few that land at the right
  moment earn.
- **Why speed does not matter:** nothing is decided on your server from prices it saw milliseconds earlier — the
  decision is made on chain, at execution, from the prices of that moment. There is no reaction time to win and no
  "faster server" advantage.
- **What earns is presence in blocks:** how many of your transactions land, in how many blocks, next to the trades
  that move prices. That depends on the landing services (RPC, senders, bundles), their keys and rate limits, tips and
  priority fees, and on the bot running all day — not on your server's ping. Those services forward your transaction
  to the leader themselves.
- **Every mode works this way.** markets shoots a fixed list in a loop; ladder and flow use Geyser only to choose
  *which* coins to shoot, from heat measured over seconds (30 s window, 15 s half-life) — a few tens of milliseconds
  change nothing. Bundles (Jito, Temporal, Harmonic, Helius, Astralane) carry the same on-chain check: they change what a
  miss costs, not how fast the bot is.
- **What a miss costs** (details and numbers: §5, §6): a **bundle** without profit is dropped whole — nothing paid; a
  **sender** copy lands as failed — the network fee + priority, no tip; an **RPC / SWQoS** copy lands as an empty
  success — fee + priority. The tip is paid only on a win (except the always-paid lanes in §5). So the daily cost is
  set by how often you send on each lane and its priority, not by speed — keep it within budget with the pauses
  (`<lane>_cooldown_ms`) and priority ranges.
- **So run it anywhere (self-hosted):** a cheap VPS, a home PC or a laptop with Linux (or WSL2). What matters: it stays
  on and online 24/7, a stable connection, a working RPC that accepts transactions (and Geyser for ladder/flow), sender
  keys with enough rate limit.
- **On diablo.bot** the bot runs on our servers with our RPC and Geyser — server location is not the user's concern.
  What the user controls: the mode, which senders/bundles are on and their own keys (limits), tips, priority and
  pauses. "My bot is slow" is never the answer to low profit; look at landings, rate-limit errors (`limit used up`,
  `429`) and the market (§12).
- **Not this bot:** "fast" bots (backrunning one specific transaction in the same block, sniping new pools) compute the
  trade off chain from fresh state and race other searchers — there latency and location are everything. DiabloArb's
  public bot and diablo.bot have no such mode.

## 8. Senders cheat sheet

Keys and minimum tips: USER_CONFIG.md §7; **every key of every lane, with defaults and which pause acts in which mode:
USER_CONFIG.md §7a — answer config questions from that table, never invent a key.** Each sender is its own loop:
`<name>_cooldown_ms` (default `process_delay_ms`), tip and priority ranges, all its regions per send. In ladder/flow
`hot_sender_pause_ms`, when set, replaces the plain senders' cooldowns.

**Rules for answering config questions:**
- Key pattern: `<lane>` on/off (default `false`), `<lane>_tip_min_lamports`/`_tip_max_lamports`,
  `<lane>_min_priority_fee`/`_max_priority_fee` (lamports per transaction), `<lane>_cooldown_ms`, `<lane>_all_endpoints`.
  Exceptions: Jito's tips are `jito_min_tip_lamports`/`jito_max_tip_lamports` and its pause `jito_process_delay_ms`.
- A lane is off unless its switch is `true`. The bot prints one `… enabled` line per lane at start — ask for those lines
  to see what is really on; `config: ignored keys …` lists misspelled or unknown keys.
- Bundle lanes in ladder/flow: `temporal_bundle` (first stream), `helius_bundle`, `harmonic_bundle` go on the timer
  `hot_bundle_interval_ms` (100 ms = 10 a second) — their own `_cooldown_ms` acts in markets mode only. With a pace of
  their own in ladder/flow too: `temporal_bundle_N_cooldown_ms` (streams 2…100), `astralane_bundle_cooldown_ms`,
  `jito_bundle_cooldown_ms` (build `961ae47e967c`, 13 Oct 2026, and later), `harmonic_bundle_cooldown_ms` (build
  `f018db0dc27d`, 23 Oct 2026).
- More keys of one sender or bundle service (from build `50d3dfb1bb84`): rows `<name>_2` … `<name>_10` — e.g.
  `astralane_2`, `jito_3`, `astralane_bundle_2`, `jito_bundle_2` — each a lane of its own. A row's keys are the first row's
  with `_N` after the name (`astralane_2_api_key`, `jito_2_min_tip_lamports`, `jito_2_process_delay_ms`,
  `astralane_bundle_2_region`); every key a row leaves unset is the first row's, except the tips (the service's minimum).
  The full list and what each row inherits: USER_CONFIG.md §7a. Two rows on one key share its limit; each row is one more
  copy of every shot. Rows exist for jito, temporal, astralane, zeroslot, falcon, flashblock, aura, blocksprint, blockrazor,
  stellium, nextblock, fast, fast_swqos, apex, zerocopy, manka and the bundles of jito, astralane, aura, blocksprint,
  blockrazor, manka, apex — not for helius, hellomoon, harmonic or the RPC (Temporal bundles have their streams 2…100).
- Regions: plain senders always send to all their regions — except Astralane (from build `033b82fd9869`): its sends and
  bundles go to one region, `astralane_region` (`auto` = the nearest, measured at start; a region code; `rotate` = all
  by turn); every region each time only with `astralane_all_endpoints = true` / `astralane_bundle_all_endpoints = true`. Bundle lanes: `<lane>_all_endpoints = false` — one region by
  turn (`temporal_bundle` and each `temporal_bundle_N` default to `true` = all regions, 8 requests a bundle — `pit` and `ewr`
  are one Temporal server and get one copy; set `false` on each stream to cut `429`); `helius_bundle`, `jito_bundle`, `astralane_bundle` default to `false`.
- Temporal answers: `429 Too Many Requests` — the key's rate limit: 5 requests a second per key per Temporal server
  (≈40 over all), so with all regions a lane of more than 5 bundles a second gets `429`; `401` — key missing or
  invalid; `403 Forbidden` — Temporal does not permit this key to send bundles (or restricts a program in it); only
  Temporal can change that — a new key or their support. After 20 refusals (401/403) in a row the bot stops that lane
  until it restarts (log `⛔ … stopped`). `403` on every key at once from one server, while the same key works from
  another IP, is Temporal blocking that server's IP — their support.

| Sender | Key needed | Miss costs | Notes |
|---|---|---|---|
| RPC (`spam_rpc`) | your RPC | fee + priority (always lands) | `send_rpcs` must accept `sendTransaction`. |
| Jito | optional `jito_uuid` (a real UUID, else leave empty) | fee only (default) | Without a UUID: lower rate limits. `jito_classic = true` → bundle, miss free. |
| Jito bundles (`jito_bundle`) | optional `jito_bundle_uuid` (its own), else `jito_uuid` | nothing | From 12 Oct 2026. Its own tips `jito_bundle_tip_min/max_lamports` (default 10 000) and pause `jito_bundle_cooldown_ms`; works next to `jito`. |
| Helius Sender | optional `helius_api_key` (your Helius project key; shared by Helius bundles and SWQoS) | fee + priority | Tip ≥ 0.0002 SOL. Without a key Helius takes 1 request a second per server IP per region; with a key 50 a second per key per region. |
| Helius bundles (`helius_bundle`) | optional `helius_api_key` | nothing | Tip ≥ 0.001 SOL, priority ≥ 5 000 lamports a transaction, one of 7 regions by turn. |
| Temporal (Nozomi) | `temporal_uuid` | fee + priority | Tip ≥ 0.001 SOL. |
| Temporal bundles | same key (or `temporal_bundle_uuid`) | nothing | Tip ≥ 0.001 SOL. |
| Astralane bundles (`astralane_bundle`) | `astralane_bundle_api_key` (its own), else `astralane_api_key` | nothing | From 12 Oct 2026. Tip ≥ 10 000 lamports (`astralane_bundle_tip_min/max_lamports`), pause `astralane_bundle_cooldown_ms`; works next to `astralane`. |
| Aura bundles (`aura_bundle`) | `aura_bundle_api_key` (its own), else `aura_api_key` (auraboost.io) | nothing | From 25 Oct 2026. Tip ≥ 0.001 SOL, one of 3 regions (fra, ams, nyc) by turn, pause `aura_bundle_cooldown_ms`. |
| BlockSprint bundles (`blocksprint_bundle`) | `blocksprint_bundle_api_key` (its own), else `blocksprint_api_key` (blocksprint.io) | nothing | From 29 Oct 2026. To Jito, asked with revert protection — on 3 Nov 2026 failed ones landed anyway and paid fees; the bot stops the lane after 3 such landings; tip ≥ 0.001 SOL, one of 6 regions by turn, pause `blocksprint_bundle_cooldown_ms`. |
| BlockRazor bundles (`blockrazor_bundle`) | `blockrazor_bundle_api_key` (its own), else `blockrazor_api_key` (blockrazor.io) | nothing | From 29 Oct 2026. Tip ≥ 0.0001 SOL, pause `blockrazor_bundle_cooldown_ms`. BlockRazor switches bundles on for a key on request — off by default: every bundle refused until then. |
| Manka (`manka`) and Manka bundles (`manka_bundle`) | `manka_api_key` (docs.manka.wtf); bundles `manka_bundle_api_key`, else the same key | sends: fee + priority; bundles: nothing | From build `d1730517d577` (25 Nov 2026). Tip ≥ 0.001 SOL (a Pro key ≥ 0.0001), one region — the nearest unless `manka_region`. Bundles need a paid plan: a free key answers `not_permitted`. |
| Titan Builder bundles (`titan_bundle`) | none — no key or sign-up (docs.titanbuilder.xyz/solana) | nothing (all or nothing) | From build `cf7bef97945d` (18 Dec 2026). Lands only in the slots of validators connected to GBX (≈11 % of slots on 18 Dec 2026): the bot sends only while one leads within 8 slots. From build `ca55227831a2` (22 Dec 2026) each bundle also names the pools it trades (Titan's `target_accounts`, up to 16), so the builder looks at it again right after somebody's swap changes one of them in the block — before, a bundle that came ahead of that swap was simply dropped. Tip ≥ 5 000 lamports (default 10 000) to one of Titan's 8 accounts; 5 requests a second per Titan's docs, the bot keeps to 4; the nearest of ams, fra, lon, ewr, tyo unless `titan_bundle_region`. |
| Bifrost bundles (`bifrost_bundle`) | an Astralane API key with `sendJumboBundle` enabled (ask Astralane; `bifrost_bundle_api_key`, unset: `astralane_api_key`) | nothing (all or nothing) | From build `59a8475b7ab4` (19 Dec 2026). Astralane's GBX entry (`/gbx`, JSON-RPC `sendJumboBundle`, HTTPS). Lands only in GBX validators' slots: sent only while one leads within 8 slots, as Titan's. Tip ≥ 1 000 lamports (default 10 000) to one of Bifrost's 8 accounts; at most 4 requests a second; the nearest of fr, ams, lon, ny, jp unless `bifrost_bundle_region`. A key without the feature answers 401. |
| Harmonic bundles | whitelisted keypair file, or nothing with `harmonic_bundle_public = true` | nothing | Price = priority. Public: lower rate limits, a bundle only when a profit is seen now. |
| OrbitFlare Apex | `apex_api_key` | fee + priority if it lands as failed; nothing if rejected | Tip ≥ 0.001 SOL. Pick 1–2 nearest `apex_regions`. |
| Apex bundles (`apex_bundle`) | `apex_bundle_api_key` (its own), else `apex_api_key` (OrbitFlare dashboard > Apex) | nothing | From build `67f3be5a3a43` (7 Dec 2026). On Jito's leaders only; tip ≥ 0.001 SOL, only on a win. 2 bundles a second per key: pause 500 ms unless `apex_bundle_cooldown_ms`; one region — the nearest unless `apex_bundle_region`. More keys: `apex_bundle_2` … `apex_bundle_10`. |
| Astralane, 0slot, Falcon, Aura, BlockSprint, BlockRazor, NextBlock, Stellium, Flashblock, HelloMoon, Fast | their API key | fee + priority | Minimum tips in USER_CONFIG §7. Aura (`aura`, from 25 Oct 2026): `aura_api_key` from auraboost.io, tip ≥ 0.001 SOL, 3 regions each time — a trial key's 10 requests a second allow `aura_cooldown_ms` ≥ 300. BlockSprint (`blocksprint`, from 29 Oct 2026): `blocksprint_api_key` from blocksprint.io, tip ≥ 0.001 SOL in every transaction, 6 regions each time, 50 a second a key. BlockRazor (`blockrazor`): `blockrazor_api_key` from blockrazor.io, tip ≥ 0.0001 SOL, 6 regions each time — the free plan's 3 requests a second allow `blockrazor_cooldown_ms` ≥ 2000. |
| Helius SWQoS, Fast SWQoS | optional `helius_api_key` / Fast key | fee + priority + small tip (always lands) | Cheap presence, but every copy costs. `helius_swqos_require_profit = true` makes the Helius SWQoS copy fail without profit: a miss then costs fee + priority only. |

- Keys come from each provider's own dashboard/sign-up. A sender switched on without its key is skipped with `⚠️`.
- `429` from a provider = too fast for that key/IP: raise its `_cooldown_ms` (hot modes: `hot_sender_pause_ms`).
- A sender that stops answering (timeouts) holds at most 32 copies waiting; the next copies to it are skipped until it
  answers again — the other senders are not slowed.
- More senders = more chances on hot coins; each failing copy that lands still pays fee + priority.

## 9. Reading the log

Example start (values vary):

```text
😈 DiabloArb sender 0.1.0 (fe3d09d830a3, rust) — config config.toml   ← build and config
🔑 Wallet: 7xKX…                                                       ← public address
🏦 Flashloan: on                                                       ← vault lending
☀️ helius bundle enabled: endpoints=7 (one by turn), tip 1000000..30000000 lamports, priority 100..3000 lamports, require_profit=true
📡 Geyser stream                                                       ← or "No Geyser: pools over RPC every N ms"
✅ Markets loaded: 120 pools
🎯 Starting spam loop... every 50 ms
☀️ Dispatched helius bundle (tip=14579858, priority_fee=5000, endpoints=1, sig=5k67…) — 140 in 10 s   ← one line a sender every 10 s
✅ [1] Success! +0.0123 SOL (wallet …)
📊 Last minute: 830 sent, 2 failed | since start: helius 830 | wins 1 (+0.0123 SOL) | balance 0.4200 SOL, 1.2000 WSOL | 120 pools, 24 groups
```

- `📊 Last minute` parts: sent / failed this minute · per-sender totals since start · wins · balances · markets mode:
  pools and groups (and `N pools still loading over RPC: <reason>`) · hot modes: top 2 coins with rate and tier ·
  `RPC reads failed: N (last: …)` · `PAUSED: SOL at its reserve…`.
- `💧 …` lines: the SOL reserve and auto-unwrap (§4). `🪙 Creating token accounts…`: a new coin. `❌ <sender> send failed
  (N in 10 s): …`: that sender's error, at most one line per 10 s. `⚠️ …`: a config problem.
- Every icon is listed in USER_CONFIG.md §9.

## 10. Reading a transaction in the explorer

Open the signature on solscan.io / solana.fm.

- **Success with token balance changes** (WSOL in → coin → WSOL out bigger): a win. Fee + priority + tip were paid,
  the profit covered them.
- **Success with no swaps**: an always-landing lane found nothing (RPC copy, SWQoS, step-3 Jito): fee + priority (+ tip) paid.
- **Failed, executor error** (`custom program error: 0x…` from `DiabLok…`):

| Code | Name | Meaning |
|---|---|---|
| 0x7 | NoProfit | Nothing reached the required profit at that moment — **normal**, the opportunity was taken. Tip not paid. |
| 0x3 | Unprofitable | The route ran but realized less than expected (state moved) or, after the vault fee, below the minimum. |
| 0x8 | BadVault | Vault section wrong or not repaid — should not happen with the official sender; report it. |
| 0x6 | NotTokenAccount | A token account of the wallet (a base or the out coin) is missing — almost always the WSOL account closed outside the bot (an unwrap or «close empty accounts» in a wallet app). From build `ec587e289024` the bot creates it again within a minute; older builds could keep firing without it. If it keeps repeating, report the signature. |
| 0x1, 0x2, 0x4, 0x5, 0x9 | data / account errors | Should not happen with the official sender; report the signature. |

- **Failed inside a DEX** (an error from Raydium/Meteora/Orca…, e.g. Anchor `3007`, slippage): the pool changed between
  build and execution — normal in small numbers.
- **`InsufficientFundsForRent`** / transactions refused: the wallet is at the SOL minimum (§4).
- Bundles that missed never appear on chain at all.

## 11. The diablo.bot dashboard

- **Net** of a bot over a period = profit of its landed arbs − fees and tips of **all** the wallet's transactions in
  that period (from an on-chain scanner). If the history is shorter than the period, the label says `since HH:MM`.
- **Balance** = SOL + WSOL. Under it, `+X rent` = SOL held in the wallet's token and nonce accounts (§4): not counted in
  Net, comes back when the accounts are closed.
- Per-trade **Net, SOL** = what actually landed in the wallet (after fee and tip); **Fee + tip** shown next to it.
- Health `no SOL for fees` = SOL too low (§4); `losing since start` = fees outrun profit over the run.
- diablo.bot can also run bots for users (hosted): the same sender, settings in the cabinet; the same costs and keys apply.
- **Export key ▾** (next to the wallet address): **JSON file** — for the bot and the Solana CLI; **Base58 key** — one line
  to import the wallet into Phantom or Solflare. Only the wallet you have open; never share either.
- **Wallets (sub-accounts).** The button right of arb / copytrade / scalper (e.g. «● Main 4KFR…uk1D ▾») lists the
  wallets of your login. **+ new wallet** creates a wallet with a **copy of the settings of the wallet you have open**;
  each wallet has its own bot, totals, key export and fee. Up to 5 wallets per login and up to 3 bots running at once.
  **archive** removes an added wallet from the list — only an empty one (under 0.001 SOL) with its bot stopped; its key
  stays stored. Example: one wallet in ladder on hot coins, another in markets with your own list. Several wallets with
  the same ladder settings shoot at the same coins: they split the wins between them and each pays its own fees.
- **New wallets are ground for low CU.** A wallet created on diablo.bot since 21 October 2026 is picked so that the
  addresses the DEX programs derive from it (the PumpSwap and pump.fun volume accumulators, their WSOL/USDC/USDT
  accounts and the wallet's own WSOL/USDC/USDT accounts) all have bump 255 — every lower bump costs ≈1 400 CU a trade.
  Older wallets are not changed (create a new wallet to get one). Pools quoted in other coins (e.g. tokenized stocks
  such as NVDAx, SPYx) can still take 1–2 extra bump tries there; the bot's CU limit has room for it.
- **Your RPC** (under the senders): optional RPC addresses of your own (Helius, QuickNode, any; up to 5, `+` adds a field,
  `×` removes it). Every RPC copy also goes to them, next to ours; they work while **RPC** is on. Local and private
  addresses are refused. The line under them shows **our bot server's IP — `84.32.64.83`** with a copy button: add it to
  your provider's IP allowlist if it has one. Your RPC addresses are shown only to you.
- **Our send RPCs on diablo.bot** (nothing to set): Constant-K (Indianapolis, Frankfurt) and OrbitFlare Amsterdam,
  Virginia, Salt Lake City and Los Angeles; new accounts get the same list.
- **Temporal bundles**: each stream goes to **all** Temporal regions; the region picker was removed from the dashboard on
  22 October 2026 (no account had picked regions). **one region in turn** stays: each bundle goes to one region by turn,
  which saves the key's rate limit (each Temporal server allows ≈5 requests a second per key).
- **Feed watchdog** (diablo.bot bots since 22 October 2026): the bot compares its Geyser stream with the network's
  current slot read from another RPC. More than 100 slots behind for 10 s — no shots until it is back within 20; behind
  for 3 minutes — it reconnects the stream. The log line `stream to the network: network slot N, X slots behind, …` shows
  it; a pause is logged with 📡.
- **Problems:** write to the Telegram bot **@diablo_support_bot** (what happened, when, your login, a screenshot or a
  transaction link). It answers «Received»; the team reviews every report. Never send keys or seed phrases.
- CopyTrade (Solana → Copytrade): see [COPYTRADE.md](COPYTRADE.md).
- Scalper (Solana → scalper): see [SCALPER.md](SCALPER.md).

## 12. Troubleshooting by symptom

| Symptom | Check / fix |
|---|---|
| Sends, then stops | Minute summary: `PAUSED` → SOL at the reserve (§4); `0 groups` / `N pools still loading over RPC: <reason>` → markets still loading or the RPC fails (reason shown: better RPC or Geyser); hot modes `coins: none yet` / tier 0 → nothing hot, by design. |
| Nothing sent at all | Dry run on? (`DIABLO_SENDER_DRY`); `⚠️` lines; no senders enabled; `spam_rpc = false` with no other lane; ladder with nothing hot. |
| `RPC reads failed: N (last: …)` | The read RPC rejects or rate-limits. Use a paid RPC; public RPC works, slowly. `last: pool <address>: parse …` (from build `fbe876472a2a`) is a pool the sender cannot or does not trade, not the RPC: e.g. `parse pump: mayhem mode (not supported)` — PumpSwap Mayhem-mode pools are skipped on purpose. |
| `❌ <sender> send failed … 429` | Provider rate limit: raise `<name>_cooldown_ms`, check the plan/key. Helius Sender without `helius_api_key`: 1 request a second per IP per region — set the key (50 a second). |
| `❌ jito send failed … 400` | `jito_uuid` is not a valid UUID or not yours — leave it empty. |
| `❌ … 401/403` | Wrong or missing API key for that sender. Temporal bundles `403 Forbidden`: the key is not permitted to send bundles — a new key or Temporal's support; after 20 in a row the lane stops until a restart. |
| `❌ token accounts not created: <where>: <why>` | One copy was refused, the others may have landed: `jito: http status 429` is Jito's limit without a key and is harmless. Only if `🪙 Creating token accounts…` keeps repeating: `send_rpcs` must accept transactions and the wallet needs SOL. Do not close token accounts of coins the bot is shooting. |
| Harmonic bundles stop | Usually markets not loaded (`0 groups`) — the minute summary tells why. Check the keypair is whitelisted (or use `harmonic_bundle_public = true`: no key; then few bundles is normal — one goes only when a profit is seen). |
| `⚠️ mode = … needs Geyser` | Ladder/flow need `geyser_endpoint`; the bot fell back to markets. |
| Geyser errors / reconnects | Endpoint or `geyser_x_token` wrong, or the provider limits streams. Accounts a filter over the plan's limit: `geyser_accounts_per_filter` (Constant-K Blade Runner 100, Chainstack 200). Many bots on one machine: one shared stream, `./sender hub` (USER_CONFIG.md §8a). |
| Lots of `0x7 NoProfit` | Normal in moderation; reduce priority/pace, add bundle lanes. |
| No wins for hours | Normal at times; wins come in bursts on hot coins. Check the bot actually sends (minute summary). |
| Fees outrun profit | §6: lower priority, slower loops, drop always-landing lanes, bundles, ladder. |
| Balance lower than expected | Rent in token/nonce accounts (§4) and fees; compare Net on the dashboard. |
| Wallet stuck, unwrap fails | Locked wallet (§4): top up ~0.001–0.01 SOL. |
| A setting has no effect | Key written twice (last wins); a `gas.json` name not referenced from `config.toml`; hot-mode keys need a restart. |
| Old config from the Go bot | Works as is; unsupported keys are ignored (USER_CONFIG §10). |
| The bot's memory keeps growing (hundreds of MB an hour) | Old build: restart to update. Builds since 7 October 2026 (`fe3d09d830a3`) stay at ≈150–250 MB. |
| Hot-mode key has no effect (`hot_interval_ms`, `hot_fast_ms`, `flow_top`, `flow_rank_s`) | No longer read: the pace is `process_delay_ms` (ladder RPC step), `hot_sender_pause_ms`, `hot_jito_pause_ms`; flow takes the top 2 coins of 900 s. |

Ask the user for: the first ~30 log lines after start (wallet, senders, mode, data source), the last few `📊 Last minute`
lines, any `❌`/`⚠️`/`💧` lines, and a transaction signature if they ask about one. Never ask for `config.toml` as a
whole unless they remove keys first.

## 13. Questions users asked

- **Does the required profit include my tip?** Yes (§5): each copy's minimum = its fee + priority + its own tip.
- **Is the dashboard profit after tips?** Yes: per-trade Net is the wallet's real change, fee and tip already out.
- **Another send like Temporal bundles (miss = free)?** Helius bundles, Astralane bundles (`astralane_bundle = true`),
  Jito bundles (`jito_bundle = true`), Harmonic bundles, Jito with `jito_classic`.
- **I set a bundle lane's `_cooldown_ms` to 30 but it sends only ~10 bundles a second?** In `ladder`/`flow` the bundle
  lanes go on one timer, `hot_bundle_interval_ms` (default 100 ms = 10 a second) — lower it to send more often (every
  bundle lane then speeds up). Lanes with a pace of their own there: `astralane_bundle_cooldown_ms`,
  `jito_bundle_cooldown_ms` (from build `961ae47e967c`, 13 Oct 2026), `harmonic_bundle_cooldown_ms` (from build
  `f018db0dc27d`, 23 Oct 2026) and `temporal_bundle_N_cooldown_ms` of the extra Temporal streams;
  `temporal_bundle_cooldown_ms` and `helius_bundle_cooldown_ms` set no pace there: those lanes go on the timer, and the
  cooldown only caps their rate (unset: `process_delay_ms`, 400 ms = 2.5 bundles a second; ticks over the cap are
  skipped silently) — e.g. `hot_bundle_interval_ms = 10` with Helius bundles needs `helius_bundle_cooldown_ms = 20` to
  really send 50 a second.
- **How do I make Temporal bundles go to one region at a time?** `temporal_bundle_all_endpoints = false`, and for each
  extra stream `temporal_bundle_N_all_endpoints = false` (each stream has its own; default `true` = all 9 regions).
- **How do I send Temporal bundles only to some regions?** Self-hosted: `temporal_bundle_regions = ["ams", "fra"]`, and
  `temporal_bundle_N_regions` for each extra stream (codes `ams fra lon ewr pit ash lax tyo sgp`; unset or `[]` — all).
  With `_all_endpoints = true` each bundle goes to every region picked, with `false` to one of them by turn. On diablo.bot
  there is no picker since 22 October 2026: every stream goes to all regions (one region in turn still saves the limit). Build
  `e96545b6fb69` and later.
- **The bot sends Astralane (or Jito) bundles but I did not enable them.** They start only with `astralane_bundle = true`
  (`jito_bundle = true`); check the `… bundle enabled` line at start and the config for that key (copied sample, AI edit).
- **I turned a bundle lane on and nothing lands — is it broken?** Usually not: a bundle lands only on a win, so the
  wallet history stays quiet for hours while «sent» grows. Check the bot's status in the cabinet and the lane's key.
- **Harmonic without a whitelisted key?** Only when you run the sender yourself, not on diablo.bot (there: your own
  whitelisted key in the Harmonic bundles row, §3). Self-hosted, from 9 Oct 2026: `harmonic_bundle = true` and
  `harmonic_bundle_public = true`, no `harmonic_bundle_auth_keypair`, and `harmonic_bundle_all_endpoints = false`
  (Harmonic forwards between its regions itself). Harmonic's public service has lower rate limits and drops senders
  whose bundles keep reverting, so the bot sends there only when it sees a profit itself — far fewer bundles than
  with a key, each one aimed. `rate limited` in the log is Harmonic's answer (on 9 Oct 2026 the public service gave it
  to every request we made, from several servers) — not a config error; a whitelisted key is the way around it. With a whitelisted key leave it off: the key's limits are higher.
- **Helius Sender bundles vs Helius `sendBundle`?** The bot uses Sender bundles: no credits, key optional, tip ≥ 0.001 SOL,
  priority ≥ 5 000 lamports a transaction, all-or-nothing — a miss costs nothing.
- **Same key for Temporal and Temporal bundles?** Yes; `temporal_bundle_uuid` empty = `temporal_uuid` is used.
- **In ladder, Harmonic (or Temporal/Helius) bundles at their own fees, the rest at the ladder's?** Yes: set
  `harmonic_bundle_min/max_priority_fee` (or `temporal_bundle_…`, `helius_bundle_…`); unset, bundles take
  `hot_sender_min/max_priority_fee`. They go non-stop every `hot_bundle_interval_ms`, the same transaction as a shot, hottest coin first (§3, §7).
- **`hot_bundle_interval_ms` vs `harmonic_bundle_cooldown_ms`?** The first is the timer that builds a bundle for all
  bundle lanes; the second, when set (> 0, with the whitelisted keypair or `harmonic_bundle_public = true`), is
  Harmonic's own pace — one bundle every `harmonic_bundle_cooldown_ms`, the timer ticking at the fastest of the two.
  Unset or 0, Harmonic follows `hot_bundle_interval_ms`. Requests a second: 1000 / cooldown × regions with
  `harmonic_bundle_all_endpoints = true` (every region each time), 1000 / cooldown with `false` (one region in turn).
- **Helius rate-limits me (429)?** Without a key Helius Sender allows 1 request a second per server IP per region. Set
  `helius_api_key = "<your Helius project key>"` (used by `helius`, `helius_swqos`, `helius_bundle`): 50 a second per region.
- **Helius SWQoS without paying tips on misses?** `helius_swqos_require_profit = true`: the copy fails without profit
  (`0x7 NoProfit`), tip unpaid, fee + priority still paid when it lands.
- **What changed with the Pump update of 8 October 2026?** PumpSwap got 17-account trades (`sell_v2`,
  `buy_exact_quote_in_v2`): the same prices and fees over fewer accounts. The bot uses them by default (`pump_v2 = true`,
  every mode), so more routes fit one transaction; pools of cashback coins keep the older trades by themselves.
  `pump_v2 = false` brings the older trades back everywhere. Nothing to change in a config.
- **Several Temporal bundle streams?** Yes: `temporal_bundle_2 = true` … `temporal_bundle_100 = true`, each with its own
  `_uuid`, tip range, priority range and `_cooldown_ms` (its own pace); each works by its own switch (`temporal_bundle = false` turns off the first stream only; builds before 11 October 2026 turned the whole block off)
  (USER_CONFIG §5).
- **Can the bot use my markets groups as written, without making new combinations by coin?** Yes, from build
  `efbc0c4bba1f`: `markets_file_groups = true` — each `[[group]]` of the markets file is its own transaction and its routes come
  only from its own pools; default `false` regroups the pools by coin and packs up to two more groups in a transaction.
- **«Group not sent whole» — which limit is it?** From build `0713b3e2c5fa` the line names each pool left out and why:
  `its routes didn't fit (bytes or 64 accounts locked)`, `the 16-route cap`, `no quote on its current state` (the pool's
  state cannot quote the route now), `its token account is being created`, `its state is loading`, `no route through it`
  (e.g. over `max_hops`). «need A accounts» counts the accounts of the shot's pools, «carries B of them» how many of those
  the transaction has, «in all» every account of it (wallet, program, compute budget, tip included). Bytes: an account in
  a lookup table costs 1 byte, one that is not costs 32, so pools in no table fill 1,232 bytes after 2–3 pools; with
  `tx_v1 = true` (v1 transactions, 4,096 bytes, no tables, build `8d5da492e3e2`) and every lane of the bot on
  `tx_v1_lanes` such groups fit up to 64 accounts and the line shows `limits: 4096 bytes`; or put the group's accounts
  (pools, vaults, oracles, bin/tick arrays, the wallet's token accounts) into your own lookup table and list it in
  `luts`. Before build `0713b3e2c5fa` a pool was also left out when its routes had gone out within 200 ms in another group's shot
  (groups sharing pools, about every other shot); now «just sent» counts by the group's own last shot. To send the part
  that fits instead of nothing: `markets_file_groups_partial = true`.
- **Can the bot do 4-hop routes?** Yes, in every mode: `max_hops = 4` is the default (2–5; the on-chain program
  runs up to 5). In `markets` mode a group of four pools in the markets file gives its four-pool loop; in ladder and flow
  the bot builds them from the routes it remembers. `max_hops = 3` keeps the routes as before.
- **Why does the bot shoot coins that are not hot right now?** `route_memory` (on by default): a route that paid over the
  last half hour stays in the shot while it is worth more per account than a fresher but smaller one. See §7.
- **What is `route-memory.txt`?** The routes the bot remembers (hot modes). Safe to delete: it fills again in minutes.
- **Automatic compute-unit limit?** `cu_limit = "auto"` (or no key): each transaction gets its own limit.
- **How does ladder work?** §7.
- **Do I need Geyser?** For ladder/flow yes; markets works without it, slower.
- **Which RPC?** Any Solana RPC for `rpc`; a paid one is more reliable. `send_rpcs` must accept transactions.
- **How much SOL to keep?** Enough for a day of fees at your settings (§6) plus ≈0.05–0.1 SOL for rent of new accounts;
  the reserve pause protects the wallet if it runs low.
- **How much capital?** Your WSOL/USDC/USDT; with `flashloan = true` the vault lends extra inside each transaction,
  so even a small wallet can execute large routes.
- **Is my key safe?** It stays on your server; the bot signs locally and never sends the key anywhere.
- **Why so many token accounts?** One per coin traded; ≈0.00075 SOL rent each, returned when closed (§4).
- **Net is positive but my balance went down?** Rent in token/nonce accounts (§4) — the dashboard shows it as `+X rent`.
- **Why many failed transactions?** `0x7 NoProfit` = someone took the opportunity first (§10); they cost fee + priority.
- **Why do I see wins with a red total?** The win is smaller than the network fee, and that fee is paid either way; an empty
  landing costs the same fee with nothing back (§5, `any_profit`).
- **Why are some coins never traded?** Coins with an active transfer hook and pools of unsupported DEXs are skipped.
- **How do I update / roll back?** Restart updates. To stay on a build: `DIABLO_SENDER_AUTO_UPDATE=0`.
- **Test without spending?** `DIABLO_SENDER_DRY=1 ./sender config.toml`.
- **Spending limit?** None. The bot runs until stopped (`max_spend_sol` is ignored).
- **SOL is 0 but I have WSOL?** A current build pauses and unwraps by itself; a locked wallet needs a small SOL top-up (§4).
- **Can I use my own markets file?** Yes: `markets_file` = path or URL, format in USER_CONFIG §2.
- **Two wallets on one server?** Two processes, two configs. **One wallet on two servers?** Works; fees add up.
- **Windows / Mac?** Linux x86_64 only; Windows via WSL2; otherwise a VPS.
- **Jito UUID — where?** From Jito on request; it is optional.
- **What is `require_profit=true` in the start line?** That sender's tip is paid only on a win.
- **`jito_require_profit = false`, but my Jito transactions fail with `0x7` and pay no tip?** In `ladder` and `flow` the
  key is not read: Jito goes with the senders and its tip is paid only on a win (a copy without profit lands failed: fee
  and priority paid, tip not). To pay the tip on every landing: the ladder's own Jito step (`hot_jito_step = true`, its
  tips `hot_jito_step_tip_min_lamports` / `hot_jito_step_tip_max_lamports` — set them, the step does not use
  `jito_min/max_tip_lamports` — its threshold `hot_jito_sol_per_min`), or `markets` mode, where the key works as
  written. Either way every landing then costs its tip.
- **What does the 7% fee apply to?** Only to realized profit of a win; nothing on misses or losses.
- **Can I build my own sender?** Yes — `sdk/README.md` documents the executor's public instruction format and IDL.
- **How do I see my wins?** `✅ [n] Success!` lines, the wallet's WSOL/USDC growth, or the diablo.bot dashboard.

## 14. Version history

- **4 Oct 2026** — the sender rebuilt in Rust; old `config.toml`/`gas.json` keep working; self-update.
- **5 Oct 2026** — hot modes `ladder`/`flow` with their keys; Temporal bundles; Harmonic bundles no longer stall;
  a key written twice is allowed; OrbitFlare Apex; auto-unwrap without a temporary account's rent; Helius Sender bundles
  (`helius_bundle`); SOL reserve with sending pause and priority auto-unwrap, no spending cap (`ed0af90`).
- **6 Oct 2026** — ladder: each step on its own pause (`process_delay_ms`, `hot_sender_pause_ms`, `hot_jito_pause_ms`);
  flow: one shot per senders' pause on the top 2 coins, RPC copies on the same nonce; auto-unwrap lands reliably
  (confirmed blockhash, also through Jito) (`e10c9ab`).
- **7 Oct 2026** — `cu_limit = "auto"`; a copy the wallet cannot pay is not sent; a config re-read keeps the rate limits;
  a token account closed while running is recreated; nonces created through every RPC and Jito (`664d3c8`). Memory stays
  flat (≈150–250 MB); a sender that stops answering cannot pile up waiting copies; in ladder/flow bundle lanes pay their
  own `<name>_min/max_priority_fee` (`fe3d09d830a3`).
- **8 Oct 2026** — `helius_api_key` (50 requests a second per region instead of 1 per IP) on Helius Sender, SWQoS and
  bundles; `helius_swqos_require_profit` (`7f5b4db41f4e`). Route memory: every shot the best single transaction by the
  routes remembered for hours, any coin (`route_memory`, on by default in ladder and flow) (`fdc9fdbed619`). Routes of up to four pools
  (`max_hops`, 4 by default) and a remembered route recognised from any base (`474b59e93124`).
- **9 Oct 2026** — PumpSwap hops as the 17-account v2 trades (`pump_v2`, on by default); a reserve Geyser
  (`DIABLO_GEYSER_BACKUP`: a silent stream is reconnected, then the reserve, then back); further Temporal bundle streams
  (`temporal_bundle_2` … `_8`) (`94fb12e45a1d`). Routes of up to four pools in `markets` mode too (`04f56ba83a6a`). A PumpSwap v2 hop is counted at 70 thousand compute
  units in a transaction's limit instead of 109 (measured: 50–60 thousand): the same priority buys a better place in the
  block (`806f86bba51e`).
- **9 Oct 2026** — `harmonic_bundle_public`: Harmonic bundles without a whitelisted key (build `a885ed2fce4a`).
- **12 Oct 2026** — bundle lanes `astralane_bundle` and `jito_bundle` (a miss costs nothing); a durable nonce left stale
  by a dropped block is replaced at once (before: copies vanished for minutes in `flow` with RPC copies); address tables
  deactivated by their owners are no longer used (before: up to half of a bot's copies silently refused) (build `452b2fa7e30a`);
  the bundle lanes take keys of their own, `astralane_bundle_api_key` and `jito_bundle_uuid` (unset: the plain lane's key).
- **14 Oct 2026** — a bundle lane whose key the service refused 20 times in a row (401/403) stops until the bot restarts:
  no more sending into a banned key (log `⛔ … stopped`) (build `2c257ca07ef3`).
- **20 Oct 2026** — `auto_close_atas_idle_hours`: the idle time before an empty token account is closed, 24 by default, from 1
  (a user's ask: the rent back sooner on a small balance).
- **20 Oct 2026** — sends to every region go once per server: Temporal's `pit` and `ewr` regions are one server, a bundle
  reached it twice and about every tenth request got `429`; now 8 copies a bundle and no `429` at up to 5 bundles a
  second per key (build `843a019f75f0`).
- **21–22 Oct 2026 (diablo.bot dashboard)** — export key as JSON or Base58; new wallets ground for bump 255 (less CU);
  wallets (sub-accounts) under one login; **Your RPC** with the bot server's IP for allowlists; OrbitFlare Virginia, Salt
  Lake City and Los Angeles added to every bot's send RPCs; Temporal region picker removed (all regions); feed watchdog
  (the bot pauses while its stream lags the network); problem reports via @diablo_support_bot (§11).
- **23 Oct 2026** — in `ladder`/`flow` a route is no longer held back for 200 ms after it was sent: the hold is 4/5 of
  your pause (200 ms at most), so a pause under 250 ms really shoots more often. Before, a 50 ms pause sent about as
  much as 200 ms. Measured on one bot in `flow` (blocks ≈0.21 s): 200 ms ≈ 1 transaction a block (90% of blocks),
  100 ms ≈ 2 (94%), 50 ms ≈ 4 (96%). A lower pause costs more fees; `markets` mode is unchanged (build `a1ab21235110`).
- **23 Oct 2026** — Harmonic bundles take their own pause in `ladder`/`flow` too, as Astralane and Jito bundles:
  `harmonic_bundle_cooldown_ms` (the dashboard's Cooldown in the Harmonic bundles row) — the lane sends that often, the
  bundle timer ticks at the fastest lane; unset — the bundle timer's pace (build `f018db0dc27d`).
- **29 Oct 2026** — `nonce_accounts = ["…"]`: your own durable nonce accounts instead of the bot's, in every mode that uses nonces; checked on start (authority must be the wallet), none created, never closed by `nonces close` (build `404b54dcaf48`).
- **29 Oct 2026** — `markets_nonces = true`: the `markets` mode signs every copy of a shot (senders, bundles, all `send_rpcs`) over one durable nonce, at most one lands; off by default (build `eacd26e2ae0e`).
- **3 Nov 2026** — the BlockSprint bundle lane whose failed transactions land on chain with its tip — BlockSprint did not protect them, each paid the fee (≈12 500 failed in an hour for one user) — stops by itself after 3 such landings; BlockSprint's `revertProtection` is now sent in the request body too. From 4 Nov only BlockSprint's lane: the other services' bundle lanes never stop so.
- **29 Oct 2026** — new senders BlockSprint (`blocksprint`, `blocksprint_bundle`) and BlockRazor (`blockrazor`, `blockrazor_bundle`), the bundles with a pause of their own in `ladder`/`flow` as Astralane and Aura bundles; Aura's «Jito mainnet failed (429)» — Aura's own upstream busy — no longer reads as «limit used up».
- **12 Nov 2026** — docs only: `jito_require_profit = false` acts in `markets` mode. `ladder` and `flow` have not read
  it since 22 Oct: Jito goes with the senders there and pays its tip only on a win (a copy without profit fails with
  `0x7`); a tip on every landing is the ladder's own Jito step, `hot_jito_step`.
- **18 Nov 2026** — Hylo Exchange as a venue: routes mint and redeem its x-tokens (xSOL, xHYPE, xBTC, xZEC, xONYC) and
  hyUSD at the Pyth price. Bundle rows in `ladder`/`flow` take their own «Starts at» `<row>_sol_per_min` (USER_CONFIG §8;
  unset — on the bundle timer as before). A PumpSwap pool whose buyback-fee recipient has no token account is left out
  (it used to take the first recipient and fail). After a 429 a read is retried in 1–1.5 s; the Aura lane comes back by
  itself after refusals; an address that is no pool the bot trades (a wallet, an unknown program's account) is read once a
  minute, not every 2 s; a transaction's signer is never taken for a pool; a new key of a lane clears the old key's
  answers and stop in `live.json`. Ladder and flow use about a fifth less CPU (build `63a30cad00ec`).
- **20 Nov 2026** — GoonFi v2 as a venue: a market maker's pools quoted at its own bid/ask price, no curve. A token
  account of the wallet closed outside the bot (WSOL unwrapped or empty accounts closed in a wallet app) is created again
  within a minute: the bot sees the account close in its stream and re-reads its WSOL/USDC/USDT accounts every minute.
  Before, with a stream that does not send the bot's own failed transactions, it kept firing without the account and every
  shot failed with `0x6` NotTokenAccount (build `ec587e289024`).
- **21 Nov 2026** — v1 transactions (`tx_v1 = true`, `tx_v1_lanes`): up to 4,096 bytes, every address inline, no lookup
  tables; on the lanes seen accepting them (RPC, Jito, Astralane, Helius, Falcon, Stellium, 0slot). With every lane on
  the list a shot is packed by the v1 limits, so pools in no lookup table fit (a markets group of 5–6 new pools whole);
  64 accounts a transaction stay. The «Group not sent whole» line names the byte limit the shot was packed by (build
  `8d5da492e3e2`).
- **21 Nov 2026** — pump.fun protocol fee recipient rotation (cut-off 25 Nov): the bot takes the 8 new recipients first
  (their token account of the quote coin must exist; else the global config ones as before). Only the older PumpSwap
  trade form carries the recipient (pools of cashback coins, or `pump_v2 = false`); a build before `42f0b281481d` would fail
  those trades after 25 Nov with `InvalidProtocolFeeRecipient` (6013) — restart to update (build `42f0b281481d`).
- **21 Nov 2026** — `tx_v1 = true` sends v1 on Harmonic, Temporal, Apex, Aura, Fast and Flashblock too: by default every lane
  the diablo.bot bots use (13), checked there the same day. With all of a bot's lanes on that list a shot is packed by the v1
  limits even with Temporal or Harmonic on. HelloMoon, BlockSprint, BlockRazor, LandX, NextBlock and ZeroCopy stay v0
  unless `tx_v1_lanes = ["all"]` (build `9ac6003c27f4`).
- **21 Nov 2026** — with `spam_rpc = false` the bot used to drop `send_rpcs` for its own service transactions too, so token
  accounts were created only through `rpc` (often read-only) and Jito's public endpoint, and the shots of those coins waited.
  Now token accounts, nonces, the WSOL unwrap and closing go through `send_rpcs` whether the RPC lane is on or off (build
  `dd0b87d44f0a`).
- **23 Nov 2026** — `markets_file_groups`: «just sent» counts by the group's own last shot, so groups sharing pools no
  longer skip each other about every other shot; «Group not sent whole» names each pool left out and why and counts the
  accounts the same way on both sides; `markets_file_groups_partial = true` sends the part that fits (build `0713b3e2c5fa`).
- **23 Nov 2026** — in `ladder`/`flow` every bundle lane goes on its own pause (`astralane_bundle_cooldown_ms`,
  `jito_bundle_cooldown_ms`, `harmonic_bundle_cooldown_ms`, …) to the ms, whatever the other lanes' pauses are. Before,
  one bundle timer ticked at the shortest pause and each lane took the first tick past its own: Astralane at 45 ms next to
  Harmonic at 30 ms went every 60 ms (≈1,000 bundles a minute instead of ≈1,333), and a 30 ms lane alone missed ticks
  (≈1,570 a minute in a dry run, ≈1,950 now) (build `f09c43d0d901`).
- **23 Nov 2026** — in `markets` mode a route is no longer held back for 200 ms after it was sent: the hold is 4/5 of the
  markets tick (the shortest pause of your lanes), as in `ladder`/`flow` since 23 Oct, so every tick ships the routes
  again. With a 150 ms pause the bot used to leave most unchanged routes out and skip about one shot in seven; dry runs
  of a minute each, old and new: 0 left out instead of 1,198, 368 transactions built instead of 313 (build `102665cbf72a`).
- **24 Nov 2026** — Meteora DLMM: a shot's DLMM window (`swap2`) also carries the bin arrays with liquidity behind the
  active bin (two for a bin step up to 25 bp, else one), so a trade that moves the price an array or two before the shot
  executes no longer drops the pool from the search (build `5f028a0cd91b`).
- **24 Nov 2026** — `markets` mode without `markets_file_groups`: the coins go in the markets file's order (the first
  pool of each), not by their address, so the two groups a shot packs beside its own are the ones listed first — the
  hottest in an `mp.toml` (build `9f8fe8b2e1cc`).
- **25 Nov 2026** — new sender Manka (`manka`, docs.manka.wtf) and its bundles (`manka_bundle`, a paid plan's):
  your own `manka_api_key`, tips from 0.001 SOL (0.0001 on a Pro key), one region — the nearest of fra, ams, nyc
  unless `manka_region`; the bundles with a pause of their own in `ladder`/`flow` and `manka_bundle_sol_per_min`
  (build `d1730517d577`).
- **18 Dec 2026** — Titan Builder bundles (`titan_bundle`, docs.titanbuilder.xyz/solana): no key; a bundle lands only
  in the slots of validators connected to GBX (≈11 % of slots), so the bot sends one only while such a validator leads
  within 8 slots; tips from 5 000 lamports (default 10 000), at most 4 requests a second (build `cf7bef97945d`).
- **19 Dec 2026** — Bifrost bundles (`bifrost_bundle`): Astralane's GBX builder through its gateway (`sendJumboBundle`),
  on an Astralane key with the feature enabled; GBX validators' slots only, as Titan's; tips from 1 000 lamports
  (default 10 000) to Bifrost's accounts (build `59a8475b7ab4`). Same build: the bot reads a token account before sending
  its creation, so an account that already exists is not created again.
- **22 Dec 2026** — Titan bundles name the pools they trade (`target_accounts`): the builder retries the bundle after a swap on
  one of them in the same block. Nothing to set (build `ca55227831a2`).
- **23 Dec 2026** — less CPU per shot: on a busy market (many arbs a minute) building a transaction no longer slows down, so
  shots leave on time. Which routes are chosen did not change. Same build: a bundle lane that had been silent for minutes no longer
  loses its pause and rate limit after the settings are read again; the latest BisonFi and Scorch versions are built in. Nothing to
  set (build `8ddd270084be`).
- **24 Dec 2026** — `./sender hub hub.toml`: one Geyser stream shared by all the bots of a machine (USER_CONFIG.md §8a). In this build shots
  are built as before 23 Dec. The latest BisonFi versions are built in (build `2ff4a4a6d034`).
- **25 Dec 2026** — the 23 Dec changes are back (less CPU per shot, the bundle lane's pause and rate limit), together with `./sender hub`.
  We compared the two versions for 24 hours, 43 bots each: 251 arbs with the changes, 243 without. The routes did not change. Nothing
  to set (build `ebcf157599e8`).
- **25 Nov 2026** — `markets` mode: the cut to the 64 best candidate routes keeps up to 16 of the tick coin's and of the
  first extra coin's routes whatever their rank, so a coin listed above the tick coin with many routes no longer cuts
  the tick coin out of its own shot (build `60eca4fe429f`).
- **25 Nov 2026** — `markets` mode with your own markets file (not moneyprinter.bot's): the file's order no longer
  matters. Routes are ranked by a fresh quote, the coins beside the tick coin are those whose pools moved last; a
  `[[group]]` route still goes first. Dry runs on the live feed, 40 min, 74 competitor wins: the winning route whole in
  our shot 38–42 times with any order, against 31–32 by the file's order. `markets_file_order = true` keeps the order
  (build `d0fce4ebb21e`).
- **26 Nov 2026** — more keys of one sender or bundle service in one bot, each with its own terms: rows `<name>_2` …
  `<name>_10` for 16 senders (`astralane_2`, `jito_2`, …) and 6 bundle services (`astralane_bundle_2`, `jito_bundle_2`,
  `aura_bundle_2`, `blocksprint_bundle_2`, `blockrazor_bundle_2`, `manka_bundle_2`) — its own key, tips, priority, pause
  (also in `ladder`/`flow`), `_sol_per_min` threshold, `_region` and `_all_endpoints`; unset keys are the first row's, the
  tips the service's minimum. A row without a key anywhere (a Jito row without a UUID) stays off with a warning. A bundle
  lane names its own region too: `jito_bundle_region`, `astralane_bundle_region` (unset: `astralane_region`, as before),
  `aura_bundle_region`, `blocksprint_bundle_region`, `blockrazor_bundle_region`. Harmonic: `harmonic_bundle_region` —
  `auto` (the nearest of six), a region or `rotate` (the six by turn), one region unless
  `harmonic_bundle_all_endpoints = true`; unset — as before. Also fixed: two lanes of one service to one region no
  longer share their counters and refusal stop when the
  config is read again, and the copies of one service in a shot take different tip accounts (two keys never send one
  signature). Without the new keys the bot reads every config as before — checked lane by lane on the published
  `config.toml` and 10 more configs (build `50d3dfb1bb84`).
- **26 Nov 2026** — Meteora DLMM Pro (`dPro1D5wiqnGMH8vMDG23jh35btTHoWdyqXjqkqxe8n`) as a venue: ticks with liquidity and
  limit orders, the fee by the pool's schedule and volatility, quoted to the unit as the program pays; the pool's
  referral share (20 % of the protocol's) is paid into the trade and counts as profit. The DiabloArb executor in the
  network has the DLMM Pro hop since the same day. DLMM Pro is in beta: the bot reads the program's deployment slot once a minute and routes
  through it only at a deployment it was checked against — after an upgrade by Meteora such routes stop by themselves
  until a newer build; an empty file `dlmmpro-slots.txt` next to the binary turns DLMM Pro off by hand. MetaDAO
  Futarchy: a DAO with no proposal trading is priced by its spot swap alone — a menu with DAMM v2 asks ≈207 thousand
  compute units instead of ≈437 (build `098a87b0f586`).
- **28 Nov 2026** — Archer (`Archer8kgiavM61GyusMzaaS2ft5sALtNsD1HxkUPMhy`) and ZeroFi
  (`ZERor4xhbUycZ6gb9ntrhqscUcZmAbQDjEAtCf4hbZY`) as venues. Archer: an on-chain exchange where market makers post books
  of price levels; a swap fills against the best books in lots. ZeroFi: a market maker's pools on shared vaults at its
  own quoted price (written by its price program `W1LDCARDa67SPBG7TFpQivHnEZXRtxCFP13ysEd1bWR`). Both are quoted to the
  unit as the programs pay — checked on the programs themselves and on the network's swaps (Archer: ≈15 thousand). The
  DiabloArb executor in the network has both hops since the same day. Both are gated like DLMM Pro: the bot reads the
  programs' deployment slots once a minute and routes through them only at deployments it was checked against; an
  empty `archer-slots.txt` / `zerofi-slots.txt` next to the binary turns one off by hand (build `0e0d4761ea09`).
- **7 Dec 2026** — Apex bundles (`apex_bundle`, OrbitFlare): atomic `sendBundle` to Jito's leaders, a miss costs nothing; your
  own key (`apex_bundle_api_key`, else `apex_api_key`), tips from 0.001 SOL, every 500 ms unless `apex_bundle_cooldown_ms`
  (Apex takes 2 bundles a second per key), one region — the nearest unless `apex_bundle_region`; threshold
  `apex_bundle_sol_per_min` in `ladder`/`flow`; rows `apex_bundle_2` … `apex_bundle_10` (build `67f3be5a3a43`).
- **7 Dec 2026** — Manifest's global orders: orders of market makers backed by one deposit per token across markets (most
  of the live orders on 7 Dec). The bot used to pass no global account, so matching stopped at the first global order; now
  the swap names the output token's global account and its vault where the market's first orders have a global one. Hylo's
  USDC pair: hyUSD minted for USDC 1:1 and redeemed with a 0.2 % fee. The DiabloArb executor in the network has both since the
  same day. Both are gated like DLMM Pro (the programs' deployment slots, read once a minute); an empty
  `manifestglobal-slots.txt` / `hylousdc-slots.txt` next to the binary turns one off by hand (build `6250ee27520d`).
- **8 Dec 2026** — ZeroFi: the program's deployments of 7 December are checked, quotes unchanged; its routes, paused by the gate
  since 5 December, are on again (build `0c4fe0ba8653`).
- **10 Dec 2026** — BisonFi (`BiSoNHVpsVZW2F7rx2eQ59yQwKxzU5NvBcmKshCSUypi`) as a venue, through the DFlow aggregator
  (`DF1ow4tspfHX9JwWJsAb9epbkA8hmpSEAtxXy1V27QBH`, action `BisonFiSwap`): BisonFi takes swaps only from aggregators. Quoted to the unit as
  the program pays (checked on the program, on DFlow's ELF and on the network's swaps); one pool once a route; a price older than
  4 slots is skipped. The DiabloArb executor in the network has the hop since 10 Dec 02:07 МСК. Gated on BisonFi, DFlow and the
  market-tick program like ZeroFi. Also: Meteora Pools (DAMM v1) quotes use the vault's tracked LP supply (vault 0.9.5);
  Manifest's buy with quote in one pass (its deployment of 9 Dec); ZeroFi's deployments of 8 Dec checked (build `8c8b7c0a97e8`).
- **16 Dec 2026** — `any_profit` (on by default): copies that land and pay whatever they find take any profit above zero
  instead of only one that covers their own cost; bundles and senders that fail without a profit as before (§5, build `6a9956982a90`).
- **16 Dec 2026** — Hylo: a step that mints or burns hyUSD (against ZEC or USDC) is read from other bots' wins, so the route reaches the
  bot's transactions whole; before, it was missing. The x-token swaps follow Hylo's program of 15 December (its pair account is
  written now; before, they failed with `0x7d0`). Hylo redeems hyUSD only while the pair's collateral ratio is at most 1.5
  (build `ad45d74de0e1`).
- **16 Dec 2026** — DEXes paused in older builds are on again, restart once (build `da34df41a17d`). Some DEXes are used only at a program version the
  bot was checked against; builds before this one knew only their own versions and paused BisonFi (since DFlow's upgrade of 10 Dec),
  Meteora DLMM Pro (11 Dec, program slot 480098866), ZeroFi (14 Dec) and Hylo's hyUSD/USDC (15 Dec), with no line in the log. Now the
  list of checked versions is also read from `https://diabloarb.bot/venue-slots.txt` once a minute (USER_CONFIG.md §1), and the log
  tells what is on (`🧩 DEX versions checked, on: …`), paused (`⏸️`) and back (`▶️`). New venues: Deriverse
  (`DRVSpZ2YUYYKgZP8XtLhAGtT1zYSCKzeHfb4DgRnrgqD`, an order book and a pool in one market) and Scorch
  (`SCoRcH8c2dpjvcJD6FiPbCSQyQgu3PcUAWj2Xxx3mqn`, a market maker's pools, through DFlow); the DiabloArb executor has their hops since 13 Dec.
  A remembered Hylo route that other bots won on in the last 15 minutes stays in the transaction when the bot's own quote refuses it for a moment.
  A refused markets list (`HTTP 403`) now says why: an old build, a wrong clock, or write to support.
- **16 Dec 2026** — `hot_jito_step_2` … `hot_jito_step_10`: more streams of the ladder's Jito step with a tip paid always, each with its own
  UUID, note, tips, threshold, pause and regions; unset — the first stream's (USER_CONFIG.md §8). One durable nonce a coin: of the copies in
  flight one lands and pays its tip, the next shot after it may pay again. Each binary keeps its own mark of the last update
  (`/tmp/sender.update.commit.<id>`), so every bot of a machine updates on its restart; with an older build run `./sender update` in the
  second bot's folder (build `bd8fecb78553`).

## 15. Glossary

- **15 Oct 2026** — USER_CONFIG.md §7a: every lane's keys in one table (defaults, which pause acts in which mode,
  regions); `config.toml` shows `temporal_bundle_all_endpoints`, an extra Temporal stream and `helius_bundle_all_endpoints`.
- **Tip** — payment to a landing service inside the transaction; paid only if it succeeds.
- **Priority fee** — fee to the validator for compute; paid by every landed transaction.
- **Bundle** — a group sent all-or-nothing; a failing bundle is dropped, nothing paid.
- **Durable nonce** — lets one signed transaction go to many services while only one copy can land.
- **Geyser (Yellowstone gRPC)** — live stream of account updates; needed for hot modes.
- **Markets file (`mp.toml`)** — pools/routes to shoot in markets mode. **LUT** — address lookup table.
- **Vault / flash loan** — shared capital lent within one transaction; 7% of profit goes to it.
- **NoProfit (0x7)** — the program found nothing worth executing at that moment.
- **Rent** — SOL kept in an account while it exists; returned when it is closed.
- **SWQoS** — stake-weighted quality of service: a cheaper landing path that lands every copy.

## 16. Files

- [USER_CONFIG.md](USER_CONFIG.md) — every config key, senders, modes, log lines.
- [FAQ.md](FAQ.md) — short answers for diablo.bot and self-hosted, settings presets.
- CopyTrade (Solana → Copytrade): see [COPYTRADE.md](COPYTRADE.md).
- Scalper (Solana → scalper): see [SCALPER.md](SCALPER.md).
- [README.md](README.md) — install, run, wallet commands, supported DEXs.
- [sdk/README.md](sdk/README.md) — building your own sender against the executor (public ABI).
- `config.toml`, `gas.json` — the sample configuration.
