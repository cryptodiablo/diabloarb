# DiabloArb executor — build your own sender

The DiabloArb on-chain executor `DiabLokxisGR8P4Qqp2QL6PmBhhVsdzPstCE4WoLxc5z` finds and executes the most profitable
arbitrage route **at execution time**. You list candidate routes over hot pools; the program quotes them on chain,
picks the best route and the best amount, borrows from the DiabloArb flash-loan vault if needed, swaps, repays and
keeps the profit in your wallet — or does nothing / fails if there is no profit.

This folder lets you write your own sender against it:

| File | What |
|---|---|
| `README.md` | this guide: instruction format, accounts, every DEX's swap window, errors, budgets, a decoded example |
| [`diabloarb-executor.idl.json`](diabloarb-executor.idl.json) | machine-readable description of the instruction (byte layout, enums, accounts, errors) |
| [`AGENTS.md`](AGENTS.md) / [`CLAUDE.md`](CLAUDE.md) | instructions for AI coding agents (Codex, Claude Code…) building a sender from this folder |

There is **no Anchor IDL**: the program is not Anchor (pinocchio, sBPF v3) and its lists are counted by `u8` fields of a
fixed header, not Borsh vectors. The JSON above describes the same layout in plain terms.

The ready-made sender in this repository (`../sender`, `../README.md`) already does all of this; build your own only if
you want your own pool discovery, pricing or landing.

## Contents

1. [Terms and fees](#1-terms-and-fees)
2. [How a search works](#2-how-a-search-works)
3. [Instruction data](#3-instruction-data-tag-1-search)
4. [Accounts](#4-accounts)
5. [Hop windows](#5-hop-windows)
6. [Supported DEXs and their windows](#6-supported-dexs-and-their-windows)
7. [Transaction layout, compute budget, lookup tables](#7-transaction-layout-compute-budget-lookup-tables)
8. [Return data and errors](#8-return-data-and-errors)
9. [An example, decoded](#9-an-example-decoded)
10. [Checklist](#10-checklist)
11. [Program upgrades](#11-program-upgrades)

## 1. Terms and fees

- **Program:** `DiabLokxisGR8P4Qqp2QL6PmBhhVsdzPstCE4WoLxc5z` (upgradeable; the ELF in the network since 2026-11-27
  21:05 UTC, slot 474 694 627, SHA-256 `1a6c708ff916c18d013d33909ca6285114bf0d90cba7ef650266ac761404310c`; every
  upgrade — in [Program upgrades](#11-program-upgrades)).
- **Vault (flash loan):** PDA `Bank4kzA4xv6zsLfXXx4YrMK7io8fWTvCEHsbQZoh2Jc` (seeds `"bank"`, `3310317` as u64 LE,
  bump 255). Its token accounts lend to any signer, up to their whole balance, free, repaid in the same instruction:

  | Base | Mint | Vault token account |
  |---|---|---|
  | WSOL | `So11111111111111111111111111111111111111112` | `HGoYKDXhjq1CVXvCDxTZcYhthZj4nTp1R6WSoKSKgceb` |
  | USDC | `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v` | `8QrVSVbhMgpTMjXskuFmmF7WFe4SLLg43tvpQfsnGA7k` |
  | USDT | `Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB` | `AzNFA4u7yGkLdN4wUJZ993JkYSiNhhyJnVAefiSLtPJr` |

- **Fee:** 7% of the realized profit (rounded up) goes to the vault token account of the profit's token, in the same
  instruction. Every signer pays it except the program owner. **You must always pass the vault section** (flag bit1):
  without it the program refuses anyone but the owner (`NotOwner`).
- You keep 93% of every profit; a transaction without profit costs you only the network fee and priority (and, on paid
  landing services, nothing more when it fails — see [§8](#8-return-data-and-errors)).
- Only `tag 1` (search) and `tag 2` (quote) are public. `tag 0` (fixed route) and `tag 3` (vault withdrawal) are
  owner-only.

## 2. How a search works

1. You pass **bases** (up to 4: the tokens your routes start and end in — WSOL, USDC, USDT), **windows** (swap steps:
   a pool + direction + its accounts) and **routes** (up to 16; each a base and 1–5 window indexes in swap order).
   A window used by several routes is listed once.
2. The program quotes your routes on chain and picks the most profitable route and amount, within `max_in` and your
   balance of the base plus the vault. It runs only if the profit reaches `min_profit`; otherwise nothing happens.
3. The vault lends, the swaps run, the vault is repaid plus the fee, and the profit lands in your base token account
   (e.g. your WSOL ATA).
4. With a **budget** (flag bit2) the program keeps the best route within your transaction's compute limit.

## 3. Instruction data (tag 1, search)

Little-endian, no padding.

```text
offset  size  field
0       1     tag = 1
1       1     flags: bit0 FAIL_WHEN_DRY, bit1 VAULT (required), bit2 BUDGET
2       1     rounds: set 0; bit7 0x80 = HINT (bases' `start` is your estimate of the best amount)
3       8     min_profit: i64, lamports of value — the least profit after the 7% fee worth executing
11      1     n_bases   (1..=4)
12      1     n_windows (>=1)
13      1     n_routes  (1..=16)
14      24×n_bases   bases:   u64 weight | u64 start | u64 max_in
...     5×n_windows  windows: u8 dex | u8 flags | u8 first | u8 len | u8 out
...     (2+n)×n_routes routes: u8 base | u8 n_hops | n_hops × u8 window index
...     4     u32 budget — only with flag bit2
```

- **weight** — value of one base unit in lamports, Q32: WSOL `1 << 32` = `4294967296`; USDC/USDT `round(2^32 × 1e9 /
  (SOL price in USD × 1e6))` (at 150 USD/SOL ≈ 28 633 115 306). Only used to compare profits of different bases and to
  check `min_profit`.
- **start** — the amount to try first, base units. 0.001–0.01 SOL is safe; set `HINT` when it is your estimate of the
  best amount (saves compute).
- **max_in** — your cap. Use `u64::MAX / 4` (`0x3fffffffffffffff`) for "no cap of mine": the program caps by your balance
  plus the vault anyway.
- **FAIL_WHEN_DRY** — set it on paid landing services (Jito, Temporal, Helius sender…): a transaction without profit
  then fails, so the tip inside it is not paid. Leave it off when you want a successful no-op (e.g. on plain RPC).
- **min_profit** — the least profit after the fee (lamports of value) worth executing: at least your tip + priority for
  that copy.
- **budget** — the transaction's compute-unit limit minus what runs before the executor (reserve about 30 000 CU per
  `CreateIdempotent` ATA instruction in the same transaction). Recommended.

## 4. Accounts

```text
0                       user                       signer, writable (pays the fee to the vault)
1 .. n_bases            base token accounts         writable: your SPL Token account of each base mint, in base order
                                                    (must exist; may hold 0 — the vault lends)
1+n_bases               vault PDA                   Bank4kzA4xv6zsLfXXx4YrMK7io8fWTvCEHsbQZoh2Jc
2+n_bases               SPL Token program           TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA
3+n_bases ..            vault token accounts        writable, one per base in the same order (table in §1)
then                    hop windows                 for each window: the DEX program, then its swap accounts (§6)
```

- Indexes in windows (`first`, `out`) are positions in **this instruction's** account list (u8: up to 256 entries).
- The same account may appear many times (every window carries its own full account list, including your token
  accounts, the token programs, etc.). Only the **unique** accounts of the whole transaction count against Solana's
  account-lock limit — use address lookup tables (§7).
- Every intermediate token (the coin you route through) needs **your** token account for it, existing before the
  executor runs (create it in an earlier instruction of the same transaction with ATA `CreateIdempotent`, or beforehand).

## 5. Hop windows

```text
u8 dex    the DEX id (§6)
u8 flags  bit0 A_TO_B: swap the pool's token A into token B (which mint is A — per DEX, §6)
          bit1 PUMP_CANONICAL (Pump AMM only, §6)
          bit2 LEGACY: the older `swap` of Whirlpool / Raydium CLMM (+forks) / DLMM — classic SPL Token mints only;
               fewer accounts and 0.7–3.9 thousand CU less per swap, same output
u8 first  index of the DEX program account; its swap accounts are accounts[first+1 .. first+1+len]
u8 len    number of swap accounts after the program
u8 out    index of your token account that receives this hop's output
```

The program builds each swap's instruction data itself (exact input: the amount the previous hop delivered, minimum
out 0 — the route's profit check protects you) and passes the window's accounts to the DEX **in the order you give
them**, so the window must be exactly the account list of that DEX's swap instruction, as listed in §6.

A route's first hop takes the input from the base token account; each later hop swaps exactly what the previous hop
delivered (the balance change of its `out` account). The last hop's `out` must be the route's base token account.

## 6. Supported DEXs and their windows

Every window below is exactly the account list the deployed executor accepts. "Window index" = position after the DEX program (`accounts[first + 1 + index]`). Keep
the order and the writable/signer marks: the executor forwards both to the DEX unchanged, and reads some accounts at
**fixed window indexes** to quote on chain (section 6.23) — a window in another order may still swap but will be
quoted wrongly or dropped.

### 6.0 Common rules

#### Hop encoding

```
hop (5 bytes): u8 dex | u8 flags | u8 first | u8 len | u8 out
accounts[first]                    = DEX program id
accounts[first+1 .. first+1+len]   = the DEX swap instruction's accounts, in the DEX's order ("the window")
accounts[out]                      = the user's token account that receives this hop's output
flags: bit0 (1) a_to_b | bit1 (2) Pump canonical pool | bit2 (4) legacy (older `swap`), see per-DEX sections
```

In this document **window index `i`** means `accounts[first + 1 + i]` (index 0 = first account after the
program). The executor uses the same 0-based window indexes.

#### What the executor does with a window

- **CPI** (`swap`): it builds the CPI `AccountMeta`s from the window's `AccountView`s **unchanged**: same
  order, and `is_writable` / `is_signer` copied from the outer transaction. So the writable/signer
  privileges you give an account in the outer executor instruction are exactly what the DEX receives. Mark every
  window account as listed below. One exception: an Archer window (Dex 31, §6.20) — the executor forwards its 11
  fixed accounts and, of the accounts after them, only the first four that are books of the window's market.
- **Program**: CPI goes to `accounts[first]`, which must be one of that `dex`'s programs (the IDL's `Dex` enum lists
  them); any other program is refused with `UnknownDex` before the call. The `dex` byte also selects the instruction
  data layout and the on-chain quote math.
- **Instruction data**: `swap_data(dex, amount_in, min_out = 0, a_to_b, legacy)`. The executor
  always passes `min_out = 0` (Pump buy writes `max(min_out, 1)`); slippage protection is the
  executor's own profit check after the route, not a per-hop minimum. `amount_in` is in the input token's base
  units, except Archer (Dex 31), whose swap takes lots of its market: the executor divides by the lot itself.
- **Limits**: at most 48 accounts per window (`MAX_CPI_ACCOUNTS`, checked); hop indexes are
  `u8`, so the whole instruction must stay within 256 accounts.
- **Hop output**: after the CPI, the executor reads the SPL token amount (bytes 64..72) of `accounts[out]` and
  takes the balance delta as the next hop's input. `out` must be a token account (else
  `NotTokenAccount`). Point `out` at your token account of the hop's output mint.
- **On-chain quoting** (tag 1 search, tag 2 quote): the executor reads pool state, vault balances, mints (for
  Token-2022 transfer fees), tick/bin arrays at **fixed window indexes** per DEX. These
  offsets are listed per DEX below (subsection "Executor reads") and summarized in section 6.23. A window built in a
  different order may still CPI correctly but will be quoted wrongly or not at all (a failed quote drops the
  route).

#### Conventions

- `user` = the transaction signer (also `accounts[0]` of the executor instruction). Every window's signer slot
  is the same `user`.
- `user_a` / `user_b` = the user's token accounts for the venue's mint A / mint B, which the
  are ATA(user, mint, the mint's owner program: SPL Token or Token-2022) (associated token address:
  seeds `[owner, token_program, mint]`, program `ATokenGPvbdGVxr1b2hvZbsiqW5xWH25efTNsLJA8knL`).
- `a_to_b = true` swaps mint A for mint B. "A" is defined per DEX below.
- Programs used in windows:
  - SPL Token `TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA`, Token-2022 `TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb`
  - Memo `MemoSq4gqABAXKb96qnH8TysNcWxMyWCqXgDLGmfcHr`, System `11111111111111111111111111111111`
  - Associated Token `ATokenGPvbdGVxr1b2hvZbsiqW5xWH25efTNsLJA8knL`
- **Transfer hooks**: pools where either mint has an active Token-2022 transfer hook (non-zero hook program id) are
  not supported: no window passes the hook's extra accounts, so the swap would fail.
- **Legacy flag** (`FLAG_LEGACY = 4`): only Whirlpool (4), Raydium CLMM family (5, 8) and
  Meteora DLMM (6) have a legacy variant. Set it only when **both mints are owned by classic SPL Token**
  (fewer accounts, less compute). Legacy is only valid for SPL-Token-only pairs (no Token-2022
  handling in the older instruction). The executor reads the bit as "legacy" for these DEXes only (instruction data
  and window offsets). On three other DEXes the same bit means something else — **do not set it as "legacy" there**: on
  Pump AMM (1, 2) it selects the program's `_v2` trades and their own window (not the window of §6.2 — leave the bit
  clear with that window); on Futarchy (11) it is a compute-budget mark the executor sets or clears itself from the
  DAO in the window (§6.11); on Manifest (9) the window ends with a global account and its vault (§6.9). All remaining DEXes ignore it.
- **Labels**: `W` = writable, `R` = read-only, `S` = signer.
- **Account letters for the "Executor reads" lines**: `amount(x)` = token account amount (bytes 64..72),
  `supply(x)` = mint supply (bytes 36..44), "T22 fee" = Token-2022 `TransferFeeConfig` read from the mint's data.

#### Pool kind detection

| owner program | condition | kind | Dex id |
|---|---|---|---|
| `CPMMoo8L3F4NbTegBCKVNunggL7H1ZpdTHKxQB5qKP1C` | disc `account:PoolState` | cpmm | 0 |
| `pAMMBay6oceH9fJKBRHGP5D4bD4sWpmSwMn52FMfXEA` | disc `account:Pool` | pump | 1 / 2 |
| `675kPX9MHTjS2zt1qfr1NYHuzeLXfQM9H24wFSUt1Mp8` | data len = 752 | v4 | 3 |
| `whirLbMiicVdio4qvUfM5KAg6Ct8VwpYzGff3uctyCc` | disc `account:Whirlpool` | whirlpool | 4 |
| `CAMMCzo5YL8w4VFF8KVHrK22GGUsp5VTaW7grrKgrWqK` | disc `account:PoolState` | clmm | 5 |
| `HpNfyc2Saw7RKkQd8nEL4khUcuPhQ7WwY1B2qjx8jxFq` (PancakeSwap CLMM) | disc `account:PoolState` | pancake | 5 |
| `REALQqNEomY6cQGZJUGwywTBD2UmDT32rZcNnfxQ5N2` (Byreal CLMM) | disc `account:PoolState` | byreal | 8 |
| `LBUZKhRxPF3XUpBCjp4YzTKgLccjZhTSDM9YuVaPwxo` | disc `account:LbPair` | dlmm | 6 |
| `cpamdpZCGKUy5JxQXB4dcpGPiikHawvSWAd6mEn1sGG` | disc `account:Pool` | damm2 | 7 |
| `MNFSTqtC93rEfYHB6hF82sKdZpUDFWkViLByLd1k1Ms` | u64 discriminant = 4859840929024028656 | manifest | 9 |
| `Eo7WjKq67rjJQSZxS6z3YkapzY3eMj6Xy8X5EQVn5UaB` | damm1 pool discriminator | damm1 | 10 |
| `FUTARELBfJfQ8RDGhg1wdhddq1odMAJUePHFuBYfUxKq` | DAO discriminator | futarchy | 11 |
| `fUSioN9YKKSa3CUC2YUc4tPkHJ5Y6XW1yz8y6F7qWz9` | Fusion pool discriminator | fusion | 12 |
| `SwaPpA9LAaLfeLi3a68M4DjnLqgtticKg6CnyNwgAC8`, `9W959DqEETiGZocYWCQPaJ6sBmUzgfxXfqGeTEdp3aQP` (Orca v2) | len = 324, bytes[0]=1 (version), bytes[1]=1 (initialized) | tokenswap | 13 |
| `dbcij3LWUppWqq96dh6gJWwBifmcGfLSB5D4DuSMaqN` | DBC pool discriminator and len = 424 | dbc | 14 |
| `TessVdML9pBGgG9yGks7o4HewRaXVAMuoVj4x83GLQH` | len = 1264 | tessera | 15 |
| `PERPHjGBqRHArX4DySjwM6UJHiR3sWAatqfdBS2qQJu` | disc `account:Custody` and len = 2000 (a custody; one pool) | perps | 16 |
| `HYEXCHtHkBagdStcJCp3xbbb9B7sdMdWXFNj6mdsG4hn` | disc `account:ExoPair` (a pair), disc `account:LstHeader` (an LST of the SOL market), disc `account:Hylo` (the state), disc `account:UsdcPair` (the USDC pair) — no pools: §6.17 | hylo | 17–28, 33, 34 |
| `goonuddtQRrWqqn5nFyczVKaie28f3kDkHWkHtURSLE` | len = 2048 and first 8 bytes `30 bc 2f 35 34 58 32 9a` | goonfi | 29 |
| `dPro1D5wiqnGMH8vMDG23jh35btTHoWdyqXjqkqxe8n` | disc `account:Pool` (the same discriminator as Pump AMM's and DAMM v2's pools: tell them by the owner) | dlmmpro | 30 |
| `Archer8kgiavM61GyusMzaaS2ft5sALtNsD1HxkUPMhy` | len = 272 and first 8 bytes ASCII `ACHRMKT1` (a market; its books: len = 776, `ACHRMKR1`) | archer | 31 |
| `ZERor4xhbUycZ6gb9ntrhqscUcZmAbQDjEAtCf4hbZY` | len = 38 176 and first byte 5 (a market) | zerofi | 32 |

---

### 6.1 Dex 0: Raydium CPMM

- **Program** (`accounts[first]`): `CPMMoo8L3F4NbTegBCKVNunggL7H1ZpdTHKxQB5qKP1C`.
- **Instruction**: `swap_base_input`.
- **Mints**: A = `token_0_mint` (pool offset 168), B = `token_1_mint` (offset 200). `a_to_b` = token0 -> token1.

Pool fields used: `amm_config` (pool offset 8), vault 0/1 (offsets 72/104), mint 0/1 (168/200), token program
0/1 (offsets 232/264), observation (offset 296).

| idx | account | W/R | S |
|---|---|---|---|
| 0 | user (payer) | R | S |
| 1 | CPMM authority `GpMZbSM2GgvTKHJirzeGfMFoaZ8UR2X7F4v8vHTvxFbL` (constant) | R | |
| 2 | amm config (pool +8) | R | |
| 3 | pool state | W | |
| 4 | user input token account (`user_a` if a_to_b else `user_b`) | W | |
| 5 | user output token account (`user_b` if a_to_b else `user_a`) | W | |
| 6 | input vault (vault 0 if a_to_b else vault 1) | W | |
| 7 | output vault | W | |
| 8 | input token program (of input mint) | R | |
| 9 | output token program | R | |
| 10 | input mint | R | |
| 11 | output mint | R | |
| 12 | observation state (pool +296) | W | |

Fixed length 13. Flags: bit0 = a_to_b (token0 in). No legacy, no canonical.

**Executor reads**: config = w[2], pool = w[3], `amount(w[6])` input vault,
`amount(w[7])` output vault (mapped back to vault0/1 by a_to_b), mints w[10] (in) / w[11] (out) for T22 fees.
Quote fails if the pool's swap is disabled or before `open_time`.

---

### 6.2 Dex 1 / 2: Pump AMM (PumpSell / PumpBuy)

- **Program**: `pAMMBay6oceH9fJKBRHGP5D4bD4sWpmSwMn52FMfXEA`.
- **Dex id by direction**: `a_to_b = true` (sell base for quote) -> **1 PumpSell** (`sell`);
  `a_to_b = false` (quote in, base out) -> **2 PumpBuy** (`buy_exact_quote_in`; data also carries
  `track_volume = None`).
- **Mints**: A = base mint (pool offset 43), B = quote mint (pool offset 75).

Derived accounts (all PDAs under the Pump AMM program unless stated):

- `global_config` = PDA `["global_config"]`.
- `fee_config` = PDA `["fee_config", PUMP_AMM program id]` under the **Pump fee program**
  `pfeeUxB6jkeY1Hxd7CsFCAjcbHA9rWtchMGdZ6VojVZ`.
- `event_authority` = PDA `["__event_authority"]`.
- `creator_vault_authority` = PDA `["creator_vault", coin_creator]`, `coin_creator` = pool offset 211.
- `user_volume_accumulator` = PDA `["user_volume_accumulator", user]`.
- `global_volume_accumulator` = PDA `["global_volume_accumulator"]`.
- `pool_v2` = PDA `["pool-v2", base_mint]`.
- `ATA_q(owner)` = ATA(owner, quote_mint, quote mint's token program).
- **Protocol fee recipient**: any of the 8 keys in `global_config` at offsets `57 + 32*i` (i = 0..7) whose quote ATA
  exists.
- **Buyback recipient**: any of the 8 keys at `global_config` offsets `643 + 32*i` whose quote ATA exists (else the
  first key).
- `is_cashback` = pool byte 244 != 0. `is_pump_pool` (canonical) = pool `creator` (offset 11) equals PDA
  `["pool-authority", base_mint]` under the **Pump bonding-curve program** `6EF8rrecthR5Dkzon8Nwu78hRvfCKubJ14M5uBEwF6P`.

`accounts(sell, user, user_base, user_quote)` — note the user accounts are passed as base/quote, i.e. `user_a`
= user base account, `user_b` = user quote account, independent of direction.

| idx (sell) | idx (buy) | account | W/R | S |
|---|---|---|---|---|
| 0 | 0 | pool | W | |
| 1 | 1 | user | **W** | S |
| 2 | 2 | global_config | R | |
| 3 | 3 | base mint | R | |
| 4 | 4 | quote mint | R | |
| 5 | 5 | user base token account | W | |
| 6 | 6 | user quote token account | W | |
| 7 | 7 | pool base vault (pool +139) | W | |
| 8 | 8 | pool quote vault (pool +171) | W | |
| 9 | 9 | protocol fee recipient | R | |
| 10 | 10 | ATA_q(protocol fee recipient) | W | |
| 11 | 11 | base token program | R | |
| 12 | 12 | quote token program | R | |
| 13 | 13 | System program | R | |
| 14 | 14 | Associated Token program | R | |
| 15 | 15 | event_authority | R | |
| 16 | 16 | Pump AMM program | R | |
| 17 | 17 | ATA_q(creator_vault_authority) | W | |
| 18 | 18 | creator_vault_authority | R | |
| — | 19 | global_volume_accumulator (buy only) | R | |
| — | 20 | user_volume_accumulator (buy only) | W | |
| 19 | 21 | fee_config | R | |
| 20 | 22 | Pump fee program `pfeeUx…` | R | |
| *remaining accounts, in this order:* |||||
| +0 | +0 | if `is_cashback`: ATA_q(user_volume_accumulator) | W | |
| +1 | — | if `is_cashback` and sell: user_volume_accumulator | W | |
| next | next | if `coin_creator != 0`: pool_v2 | R | |
| next | next | buyback recipient | R | |
| last | last | ATA_q(buyback recipient) | W | |

Length: sell 21 + tail, buy 23 + tail; tail = [cashback: 2 (sell) / 1 (buy)] + [pool_v2: 1 if coin creator set]
+ 2. The remaining-accounts order follows pump-swap-sdk 1.20.0 `offlinePumpAmm`.

**Flags**: bit0 = sell (`a_to_b`, base in); **bit1 = Pump canonical**: set when the pool is the
canonical pool of a token graduated from the Pump bonding curve (`is_pump_pool` above). It selects the fee schedule:
for canonical pools the fee comes from `fee_config` tiers by market cap (for SOL / wSOL-2022 quote: market-cap
tiers), otherwise flat fees.
The executor cannot afford the PDA derivation on chain, so it trusts this bit.
Setting it wrongly makes the on-chain quote use the wrong fee; the actual swap is unaffected. No legacy.

**Executor reads**: pool = w[0], global_config = w[2], base mint = w[3]
(supply for market cap, and T22 fee), quote mint = w[4], `amount(w[7])` base vault, `amount(w[8])` quote vault,
**fee_config = w[19] for sell, w[21] for buy** (it must be at exactly that index). Input/output mints for T22
fees: sell (w[3], w[4]), buy (w[4], w[3]).

---

### 6.3 Dex 3: Raydium AMM V4

- **Program**: `675kPX9MHTjS2zt1qfr1NYHuzeLXfQM9H24wFSUt1Mp8`.
- **Instruction**: `swap_base_in_v2` (tag 16, 8 accounts, no OpenBook/Serum accounts).
- **Mints**: A = coin mint (amm offset 400), B = pc mint (offset 432). `a_to_b` = coin -> pc.

| idx | account | W/R | S |
|---|---|---|---|
| 0 | SPL Token program (always classic) | R | |
| 1 | amm (pool) | W | |
| 2 | V4 authority `5Q544fKrFoe6tsEbD7S8EmxGTJYAKtTVhAW5Q5pge4j1` = PDA `["amm authority"]` (asserted) | R | |
| 3 | coin vault (amm +336) | W | |
| 4 | pc vault (amm +368) | W | |
| 5 | user input token account (`user_a` if a_to_b else `user_b`) | W | |
| 6 | user output token account | W | |
| 7 | user | R | S |

Fixed length 8. Vaults are in coin/pc order regardless of direction. Flags: bit0 only.

**Executor reads**: amm = w[1], `amount(w[3])` coin vault, `amount(w[4])` pc
vault. No Token-2022 handling (V4 is SPL Token only). Quote fails when `can_swap` is false (status / open time).

---

### 6.4 Dex 4: Orca Whirlpool

- **Program**: `whirLbMiicVdio4qvUfM5KAg6Ct8VwpYzGff3uctyCc`.
- **Instruction**: `swap_v2`, or legacy `swap`. The data carries `a_to_b` explicitly
  (`amount_specified_is_input = 1`, no price limit, `remaining_accounts_info = None` in v2).
- **Mints**: A = `token_mint_a` (pool offset 101), B = `token_mint_b` (offset 181). Vaults A/B offsets 133/213.

PDAs:
- tick array = PDA `["tick_array", pool, start_tick_index as decimal ASCII string]`, e.g. `"-5632"`.
- oracle = PDA `["oracle", pool]`.

Tick array selection: with
`T = 88 * tick_spacing` and `base = floor(tick_current_index / T) * T`:
- a_to_b: starts `base, base - T, base - 2T`;
- b_to_a: `base + T, base + 2T, base + 3T` if `tick_current_index + tick_spacing >= base + T`, else `base, base + T, base + 2T`;
- starts outside the valid tick range are dropped (so fewer than 3 near the price limits).
Pass **3** tick-array accounts: fill missing ones by repeating the last valid one (or the pool address if none).
Tick-array accounts that do not exist on chain may be passed; the executor treats an empty account as a zeroed array
at its start.

**v2 window** (non-legacy; any pair with a Token-2022 mint):

| idx | account | W/R | S |
|---|---|---|---|
| 0 | token program A (owner of mint A) | R | |
| 1 | token program B | R | |
| 2 | Memo program | R | |
| 3 | user (token authority) | R | S |
| 4 | whirlpool | W | |
| 5 | mint A | R | |
| 6 | mint B | R | |
| 7 | user token account A (`user_a`) | W | |
| 8 | vault A | W | |
| 9 | user token account B (`user_b`) | W | |
| 10 | vault B | W | |
| 11 | tick array 0 | W | |
| 12 | tick array 1 | W | |
| 13 | tick array 2 | W | |
| 14 | oracle PDA | W | |

**Legacy window** (`FLAG_LEGACY`, both mints classic SPL Token; `swap`):

| idx | account | W/R | S |
|---|---|---|---|
| 0 | token program (SPL Token) | R | |
| 1 | user (token authority) | R | S |
| 2 | whirlpool | W | |
| 3 | user token account A | W | |
| 4 | vault A | W | |
| 5 | user token account B | W | |
| 6 | vault B | W | |
| 7 | tick array 0 | W | |
| 8 | tick array 1 | W | |
| 9 | tick array 2 | W | |
| 10 | oracle PDA | W | |

User and vault accounts are always in A/B order (not input/output); direction is only in the data.
Fixed length: 15 (v2) / 11 (legacy).

**Flags**: bit0 = a_to_b (A in); bit2 = legacy, only when both mints are SPL Token.

**Executor reads**: pool = w[4] (legacy w[2]); the executor recomputes
`tick_array_starts(a_to_b)` from the pool on chain and reads the first `n` arrays from w[11..] (legacy w[7..]);
oracle at w[14] (legacy w[10]), empty = no oracle. Mints for T22 fees: w[5]/w[6] (v2 only).
**The tick arrays must be passed in the `tick_array_starts` order.**

---

### 6.5 Dex 5: Raydium CLMM (and PancakeSwap CLMM) — and Dex 8: Byreal CLMM

One builder (`ClmmVenue`) for three programs with the same accounts and instructions:

| program | kind | Dex id |
|---|---|---|
| Raydium CLMM `CAMMCzo5YL8w4VFF8KVHrK22GGUsp5VTaW7grrKgrWqK` | clmm | **5** RaydiumClmm |
| PancakeSwap CLMM `HpNfyc2Saw7RKkQd8nEL4khUcuPhQ7WwY1B2qjx8jxFq` (Raydium fork) | pancake | **5** RaydiumClmm |
| Byreal CLMM `REALQqNEomY6cQGZJUGwywTBD2UmDT32rZcNnfxQ5N2` | byreal | **8** ByrealClmm |

Use Dex 8 for pools owned by the Byreal program, else 5. Put the pool's actual owner program at `accounts[first]`. Byreal pools with the
Pyth dynamic fee (byte at offset 1096 has bit `0x10`) are not supported. Byreal
uses its own fee rules on the same accounts. The executor tells PancakeSwap apart only for its
compute-budget estimate, by the program at `accounts[first]`.

- **Instruction**: `swap_v2` or legacy `swap`, `is_base_input = 1`, no price limit. Direction comes
  from which token accounts are passed (input/output), not from the data.
- **Mints**: A = `token_mint_0` (pool offset 73), B = `token_mint_1` (offset 105); `a_to_b` = zero_for_one.
  Pool: amm_config +9, vault 0/1 +137/+169, observation +201.

PDAs (under the pool's own program):
- tick array = PDA `["tick_array", pool, start_tick_index as i32 big-endian 4 bytes]`.
- tick-array bitmap extension = PDA `["pool_tick_array_bitmap_extension", pool]`.

Tick array selection:
list the first array the swap uses (the current one if initialized in the bitmap, else the next initialized one in
the direction) and the following initialized ones, in swap order, only arrays whose accounts **exist** (up to 10 are
read). Array span = 60 * tick_spacing.
The extension is passed **only when the account exists** ("the program stops at the first account it does not
know").

**v2 window** (non-legacy):

| idx | account | W/R | S |
|---|---|---|---|
| 0 | user (payer) | R | S |
| 1 | amm config | R | |
| 2 | pool state | W | |
| 3 | user input token account (`user_a` if a_to_b else `user_b`) | W | |
| 4 | user output token account | W | |
| 5 | input vault (vault 0 if a_to_b) | W | |
| 6 | output vault | W | |
| 7 | observation state | W | |
| 8 | SPL Token program | R | |
| 9 | Token-2022 program | R | |
| 10 | Memo program | R | |
| 11 | input mint | R | |
| 12 | output mint | R | |
| 13 | [bitmap extension, if it exists] | W | |
| 13/14.. | tick arrays, in swap order | W | |

**Legacy window** (`swap`; both mints SPL Token):

| idx | account | W/R | S |
|---|---|---|---|
| 0–8 | same as v2 idx 0–8 (user … SPL Token program) | | |
| 9.. | tick arrays (1–2), the first is the instruction's named `tick_array` | W | |
| last | [bitmap extension, if it exists] — after the tick arrays | W | |

Length: v2 13 + [1] + n_arrays; legacy 9 + n_arrays + [1].

**Flags**: bit0 = zero_for_one (mint 0 in); bit2 = legacy iff both mints SPL Token.

**Executor reads**: config = w[1] (trade fee rate at config offset 47),
pool = w[2]; every account from w[13] (legacy w[9]) on is classified **by data length**: length
`8 + 32 + 64*14*2 = 1832` = bitmap extension, anything else must parse as a tick array (max 10 arrays used) —
a non-existent tick array in the tail breaks the quote. Mints for T22 fees: w[11] (in) / w[12] (out), v2 only.
Tick arrays must be in the swap's walking order.

---

### 6.6 Dex 6: Meteora DLMM

- **Program**: `LBUZKhRxPF3XUpBCjp4YzTKgLccjZhTSDM9YuVaPwxo`.
- **Instruction**: `swap2` (with `remaining_accounts_info` = no slices), or legacy `swap`.
- **Mints**: A = token X (lb_pair offset 88), B = token Y (offset 120); `a_to_b` = swap_for_y (X in).
  Reserves X/Y at +152/+184, oracle at +552.

PDAs:
- bin array = PDA `["bin_array", lb_pair, (index as i64) little-endian 8 bytes]`.
- bitmap extension = PDA `["bitmap", lb_pair]`.
- event authority = PDA `["__event_authority"]`.

Bin array selection: list the bin arrays
**with liquidity** starting at the active bin's array (`bin_array_index(active_id)`, 70 bins per array) in the
swap direction (X->Y: decreasing index), in swap order, only those whose account exists (up to 10 are read).

Host fee account (`host_fee_in`, idx 9): when the pair pays a host share
(`protocol_share > 0`) and the fee token has no Token-2022 transfer fee:
- fee taken on the output (`collect_fee_mode == 1` and the swap is X->Y; with mode 1
  the fee is always in token Y) -> the user's **output** token account;
- fee taken on the input and the input mint is wSOL, USDC or USDT -> the user's **input** token account;
- otherwise -> the DLMM program id (Anchor "None").

| idx | account | W/R | S |
|---|---|---|---|
| 0 | lb_pair | W | |
| 1 | bitmap extension if it exists (W), else the DLMM program id (R) | W/R | |
| 2 | reserve X | W | |
| 3 | reserve Y | W | |
| 4 | user input token account (`user_a` if a_to_b else `user_b`) | W | |
| 5 | user output token account | W | |
| 6 | mint X | R | |
| 7 | mint Y | R | |
| 8 | oracle | W | |
| 9 | host fee account: user output (W), user input (W), or DLMM program id (R) | W/R | |
| 10 | user | R | S |
| 11 | token program X | R | |
| 12 | token program Y | R | |
| 13 | Memo program — **omitted in the legacy window** | R | |
| 14 (13) | event authority PDA | R | |
| 15 (14) | DLMM program | R | |
| 16.. (15..) | bin arrays, swap order | W | |

(Numbers in parentheses = legacy window.) Length: 16 + n_arrays (legacy 15 + n_arrays). The executor's
comment sizes the longest window as DLMM with 10 bin arrays = 26 accounts.

**Flags**: bit0 = swap_for_y (X in); bit2 = legacy (`swap`, no memo account) iff both mints SPL Token.

**Executor reads**: pair = w[0]; w[1] is the extension iff its data length
equals 1576 bytes (the bitmap extension); bin arrays from w[16] (legacy w[15]) to the end, each must parse as a bin
array (up to 10; a non-existent account breaks the quote); mints w[6]/w[7] for T22 fees (in = w[6] if a_to_b).
**Fee share** (`DLMM_SHARE = [9, 4, 5]`): the executor compares the address at w[9] with w[4] (input) and
w[5] (output): equal to w[5] -> the host share is counted into the hop output; equal to w[4] -> counted as profit
returned to the route's input (first hop only); anything else -> no share. The compute budget adds
the share transfer whenever w[9] is not the program id at `accounts[first]`.

---

### 6.7 Dex 7: Meteora DAMM v2 (CP-AMM)

- **Program**: `cpamdpZCGKUy5JxQXB4dcpGPiikHawvSWAd6mEn1sGG`.
- **Instruction**: `swap2`, exact input.
- **Mints**: A = token A mint (pool offset 168), B = token B (offset 200); vaults +232/+264.

PDAs: pool authority = PDA `["pool_authority"]`; event authority = PDA `["__event_authority"]`.

Referral account (idx 11): when the pool pays a referral share (`protocol_fee_percent > 0` and
`referral_fee_percent > 0`) and the fee token has no T22 transfer fee: fee on the output -> the user's **output**
account; fee on the input (`!a_to_b && collect_fee_mode in {1,2}`) and the input mint is wSOL/USDC/USDT -> the
user's **input** account; otherwise the DAMM v2 program id.

| idx | account | W/R | S |
|---|---|---|---|
| 0 | pool authority PDA | R | |
| 1 | pool | W | |
| 2 | user input token account (`user_a` if a_to_b else `user_b`) | W | |
| 3 | user output token account | W | |
| 4 | vault A | W | |
| 5 | vault B | W | |
| 6 | mint A | R | |
| 7 | mint B | R | |
| 8 | user (payer) | R | S |
| 9 | token program A | R | |
| 10 | token program B | R | |
| 11 | referral token account: user output (W), user input (W), or DAMM v2 program id (R) | W/R | |
| 12 | event authority PDA | R | |
| 13 | DAMM v2 program | R | |

Fixed length 14. Flags: bit0 = a_to_b (A in).

**Executor reads**: pool = w[1]; mints w[6]/w[7] (in = w[6] if a_to_b) for T22
fees; **fee share** `DAMM2_SHARE = [11, 2, 3]`: w[11] equal to w[3] -> referral counted into output, equal to w[2] ->
returned to input; else none. Budget adds the transfer when w[11] is not the program id.
Quote fails when `pool_status != 0` or before the activation point (spot path).

---

### 6.8 Dex 8: Byreal CLMM

Same window, PDAs, tick-array rules, legacy flag and executor offsets as **section 5** (Raydium CLMM). Program
`REALQqNEomY6cQGZJUGwywTBD2UmDT32rZcNnfxQ5N2`; Dex id 8 so the executor parses the pool with
Byreal fee rate at pool offset 393, decay-fee parameters at 1096..1100. Pools with the Pyth dynamic fee flag are rejected. The executor comment notes
Byreal tick arrays may be "fixed or dynamic".

---

### 6.9 Dex 9: Manifest

- **Program**: `MNFSTqtC93rEfYHB6hF82sKdZpUDFWkViLByLd1k1Ms`.
- **Instruction**: `Swap` (tag 4), `is_base_in = a_to_b`, `is_exact_in = 1`.
- **Mints**: A = base mint (market offset 16), B = quote mint (offset 48); vaults +80/+112. `a_to_b` = sell base.

| idx | account | W/R | S |
|---|---|---|---|
| 0 | user (payer) | **W** | S |
| 1 | market | W | |
| 2 | System program | R | |
| 3 | user base token account (`user_a`) | W | |
| 4 | user quote token account (`user_b`) | W | |
| 5 | base vault | W | |
| 6 | quote vault | W | |
| 7 | base token program | R | |
| 8 | base mint | R | |
| 9 | quote token program | R | |
| 10 | quote mint | R | |

Length 11; user accounts in base/quote order regardless of direction. **No global-order accounts** are passed, so
matching stops at a global order. Flags: bit0 (also encoded in data).

**With global orders** (since the upgrade of 2026-12-07, §11): set flag **bit2** and add two accounts — length 13:

| idx | account | W/R | S |
|---|---|---|---|
| 11 | global account of the **output** token: PDA `["global", output mint]` of the Manifest program | W | |
| 12 | its vault: PDA `["global-vault", output mint]` | W | |

The output token is the quote when selling base (`a_to_b`), else the base. A global order is backed by its maker's deposit
in that account: an order is filled whole, or passed over when the deposit no longer covers it — the executor quotes it so
from the account. The global account is writable and shared by every taker of the token: add the two only where the book's
best orders have a global one. For a Token-2022 output with a transfer fee or hook the program takes no global order: leave
the bit clear. An account that does not exist yet is passed over, as by the program.

**Executor reads**: market = w[1]; mints w[8] (base) / w[10] (quote) for T22 fees; with bit2 the global account = w[11].

**Compute** (kept for the hop under the `BUDGET` flag): with bit2 a swap — 48 000 CU, a quote — 8 000 (without: 40 000 and
5 000).

---

### 6.10 Dex 10: Meteora Pools (DAMM v1)

- **Program**: `Eo7WjKq67rjJQSZxS6z3YkapzY3eMj6Xy8X5EQVn5UaB`; Meteora vault program
  `24Uqj9JCLxUeoC3hGfh5W3s9FM9uCHDS2SG3LYwBpyTi`.
- **Instruction**: Anchor `swap`.
- **Mints**: A = token A mint (pool offset 40), B = token B (offset 72). SPL Token only.

Accounts read from the pool: a/b vault (+104/+136), pool's a/b vault LP token accounts (+168/+200), protocol
token a/b fee accounts (+234/+266). From each Meteora vault account: its token vault (vault +19) and LP mint
(vault +115). (A helper `meteora_vault(mint)` derives vault = PDA `["vault", mint,
HWzXGcGHy4tcpYfaRDCyLNzXqBTv3E6BttpCH2vJxArv]` and token vault = PDA `["token_vault", vault]` under the vault
program, but the window uses the addresses stored in the pool/vaults; LP mints are not PDAs on old
vaults.) Depeg (LST) stable pools and unknown layouts are rejected.

| idx | account | W/R | S |
|---|---|---|---|
| 0 | pool | W | |
| 1 | user source (input) token account (`user_a` if a_to_b else `user_b`) | W | |
| 2 | user destination (output) token account | W | |
| 3 | a vault (Meteora vault account) | W | |
| 4 | b vault | W | |
| 5 | a token vault | W | |
| 6 | b token vault | W | |
| 7 | a vault LP mint | W | |
| 8 | b vault LP mint | W | |
| 9 | pool's a vault LP account | W | |
| 10 | pool's b vault LP account | W | |
| 11 | protocol fee account **of the input token** (token A fee if a_to_b, else token B fee) | W | |
| 12 | user | R | S |
| 13 | Meteora vault program | R | |
| 14 | SPL Token program | R | |

Fixed length 15. Flags: bit0 only.

**Executor reads**: pool = w[0], vault a/b = w[3]/w[4] (parsed vault state),
`amount(w[5])`, `amount(w[6])` token vaults, `supply(w[7])`, `supply(w[8])` LP mints, `amount(w[9])`,
`amount(w[10])` pool LP accounts — all in A/B order.

---

### 6.11 Dex 11: MetaDAO Futarchy (spot)

- **Program**: `FUTARELBfJfQ8RDGhg1wdhddq1odMAJUePHFuBYfUxKq`.
- **Instruction**: Anchor `spot_swap`: `input_amount`, `swap_type` (= `a_to_b`: 1 Sell = base in, 0 Buy = quote
  in), `min_output_amount`.
- **Pool account**: the DAO account (the AMM lives in it). Mints/vaults are read from the DAO at layout-dependent
  offsets.
- **Mints**: A = base, B = quote; `a_to_b` sells base. SPL Token only.

| idx | account | W/R | S |
|---|---|---|---|
| 0 | DAO | W | |
| 1 | user base token account (`user_a`) | W | |
| 2 | user quote token account (`user_b`) | W | |
| 3 | AMM base vault | W | |
| 4 | AMM quote vault | W | |
| 5 | user | R | S |
| 6 | SPL Token program | R | |
| 7 | event authority = PDA `["__event_authority"]` (Futarchy program) | R | |
| 8 | Futarchy program | R | |

Fixed length 9; user accounts in base/quote order. Flags: bit0 (also in data).

**Executor reads**: only w[0] (reserves come from the DAO data, not from vault balances).

**Compute budget** (since the upgrade of 2026-11-26, §11; nothing to change in the window, the data or the flags): with
the `BUDGET` flag the executor now sizes a Futarchy hop by the DAO's state, read from w[0]. While no proposal is trading
(byte 8 of the DAO account is 0 — the swap trades the spot pool alone) it keeps 54 000 CU for the swap and 2 000 for a
quote; while a proposal is trading (the program also arbitrages the pass and fail pools after the swap) — 250 000 and
64 000. Before the upgrade it kept 191 000 and 48 800 in both cases. Hop flag bit2 on a Futarchy hop is that state's
mark: the executor sets or clears it itself, so whatever you send in it changes nothing. In practice a route through a
DAO with no proposal is now searched under a much lower compute limit; one through a DAO with a proposal trading needs
a higher limit than before.

---

### 6.12 Dex 12: Fusion AMM

- **Program**: `fUSioN9YKKSa3CUC2YUc4tPkHJ5Y6XW1yz8y6F7qWz9`.
- **Instruction**: Anchor `swap` with Whirlpool `swap_v2` arguments: amount, min out, no price limit,
  `amount_specified_is_input = 1`, `a_to_b`, `remaining_accounts_info = None`.
- **Mints**: A = mint A (pool offset 11), B = mint B (offset 43); vaults +75/+107.

Tick arrays: PDA `["tick_array", pool, start as decimal ASCII string]` under the Fusion program.
Always **exactly 3**: with
`size = 88 * tick_spacing` and `first` = start of the current tick's array: a_to_b `first, first - size, first - 2*size`;
b_to_a `first, first + size, first + 2*size`. Passed whether they exist or not (a missing one counts as empty).

| idx | account | W/R | S |
|---|---|---|---|
| 0 | token program A | R | |
| 1 | token program B | R | |
| 2 | Memo program | R | |
| 3 | user | R | S |
| 4 | pool | W | |
| 5 | mint A | R | |
| 6 | mint B | R | |
| 7 | user token account A (`user_a`) | W | |
| 8 | user token account B (`user_b`) | W | |
| 9 | vault A | W | |
| 10 | vault B | W | |
| 11 | tick array 0 | W | |
| 12 | tick array 1 | W | |
| 13 | tick array 2 | W | |

Note the order differs from Whirlpool: **user A, user B, vault A, vault B**. Fixed length 14. Flags: bit0
(A in; also in data). No legacy.

**Executor reads**: pool = w[4]; tick arrays w[11..14] (empty data = empty array at the
recomputed start); mints w[5]/w[6] (in = w[5] if a_to_b) for T22 fees.

---

### 6.13 Dex 13: SPL Token Swap (and Orca v2)

- **Programs**: SPL Token Swap `SwaPpA9LAaLfeLi3a68M4DjnLqgtticKg6CnyNwgAC8` or its fork Orca v2
  `9W959DqEETiGZocYWCQPaJ6sBmUzgfxXfqGeTEdp3aQP` — the pool's owner goes to `accounts[first]`.
  Saros (`SSwapUty…`) has the same layout but is **not supported** (its deployed program charges a different fee).
- **Instruction**: `Swap` (tag 1).
- **Mints**: A = mint A (pool offset 131), B = mint B (offset 163); token accounts A/B +35/+67; pool mint +99; fee
  account +195. Only pools whose stored token program (offset 3) is classic SPL Token and that are initialized
  constant-product pools.

Authority: `create_program_address([pool, [bump]], program)` with `bump` = pool data byte 2.

| idx | account | W/R | S |
|---|---|---|---|
| 0 | swap pool | R | |
| 1 | pool authority | R | |
| 2 | user (transfer authority) | R | S |
| 3 | user input token account (`user_a` if a_to_b else `user_b`) | W | |
| 4 | pool input token account (A if a_to_b) | W | |
| 5 | pool output token account | W | |
| 6 | user output token account | W | |
| 7 | pool mint | W | |
| 8 | pool fee account | W | |
| 9 | SPL Token program | R | |

Fixed length 10. Flags: bit0 only.

**Executor reads**: pool = w[0], `amount(w[4])` input reserve, `amount(w[5])` output reserve.

---

### 6.14 Dex 14: Meteora Dynamic Bonding Curve (DBC)

- **Program**: `dbcij3LWUppWqq96dh6gJWwBifmcGfLSB5D4DuSMaqN`.
- **Instruction**: Anchor `swap` (exact input).
- **Mints**: A = base mint (pool offset 136), B = quote mint (config offset 8); base/quote vault pool +168/+200;
  config = pool +72. `a_to_b` = base in.

PDAs: pool authority = PDA `["pool_authority"]`; event authority = PDA `["__event_authority"]` (DBC program).
Transfer-hook pools (their own layouts) are not supported .

| idx | account | W/R | S |
|---|---|---|---|
| 0 | pool authority PDA | R | |
| 1 | config | R | |
| 2 | pool | W | |
| 3 | user input token account (`user_a` if a_to_b else `user_b`) | W | |
| 4 | user output token account | W | |
| 5 | base vault | W | |
| 6 | quote vault | W | |
| 7 | base mint | R | |
| 8 | quote mint | R | |
| 9 | user (payer) | R | S |
| 10 | base token program | R | |
| 11 | quote token program | R | |
| 12 | referral token account: none = the DBC program id | R | |
| 13 | event authority PDA | R | |
| 14 | DBC program | R | |

Fixed length 15. Flags: bit0 only.

**Executor reads**: config = w[1], pool = w[2]; mints w[7] (base) / w[8] (quote) for T22
fees (in = w[7] if a_to_b).

---

### 6.15 Dex 15: Tessera V

- **Program**: `TessVdML9pBGgG9yGks7o4HewRaXVAMuoVj4x83GLQH`.
- **Instruction**: tag 16 — `u8 16 | u8 side (1 = A in) | u64 amount_in | u64 min_out`. Tessera takes the swap only from
  another program (it refuses it as a top-level instruction), so it is reachable through the executor only.
- **Pool**: an account of the program, 1 264 bytes: mint A at offset 24, mint B at 56. A market maker writes a ladder
  of price levels for each side into it; a swap walks the ladder of its side. `a_to_b` = A in (written into the data).
- **Vaults**: one token account per mint owned by the program's state `8ekCy2jHHUbW2yeNGFWYJT9Hm9FW7SvZcZK66dSZCDiF`,
  shared by all pools of that mint (not associated token accounts — the state's funded account of the mint):

| mint | vault |
|---|---|
| `So11111111111111111111111111111111111111112` (WSOL) | `5pVN5XZB8cYBjNLFrsBCPWkCQBan5K5Mq2dWGzwPgGJV` |
| `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v` (USDC) | `9t4P5wMwfFkyn92Z7hf463qYKEZf8ERVZsGBEPNp8uJx` |
| `Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB` (USDT) | `Ci3HZCb6fr5YiYLG9R6XbxHcjm2mDb1R3ugQ3bPZ7oKZ` |
| `JUPyiwrYJFskUPiHa7hkeR8VUtAeFoSYbKedZNsDvCN` | `772WVdWd7u7wFew2fR3sWXGMhDRCNm2geWT8ZvebsMw3` |
| `DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263` | `Hd4cod5AVn54WYFfJuZ4inBSdCJcWRaAuxG83zyJDcwN` |
| `27G8MtK7VtTcCHkpASjSDdkWWYfoqT6ggEuKidVJidD4` | `5w7jCMkboWJz8sVRVgfUFWpdCnrjuB1w5ooJhbyuJHkp` |
| `4k3Dyjzvzp8eMZWUXbBCjEvwSkkk59S5iCNLY3QrkX6R` | `7QQsbmzDfXsgLeVaCYfm78iqLwrXHKi8Aowb65A3ocF1` |
| `7vfCXTUXx5WJV5JADk17DUJ4ksgau7utNKj4b963voxs` | `GYaM9Coc9gG4vzqTLRzGAZS6HFaBrebDohMUMYkyADRm` |
| `98sMhvDwXj1RQi5c5Mndm3vPe9cBqPrbLaufMXFNMh5g` | `7w5mXNYE4V4uhLDK7EsjoGdWhwtH1mdtKtCiAkTsz5XD` |
| `Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk` | `68akEwyqPfMRV4ZrigHWSFSrZmT9GJ4WvvgFdiygsiFB` |
| `cbbtcf3aa214zXHbiAZQwf4122FBYbraNdFqgw4iMij` | `37hggNyT4Ec8GEcxMLrWrZyrMSSFMSiFT6VBayRYceZH` |
| `jtojtomepa8beP8AuQc6eXt5FriJwfFMwQx2v2f9mCL` | `HWpU1EtsrD1wQ2moY699gg4jduYCK5cSFdPZXK9kV4GT` |
| `orcaEKTdK7LKz57vaAYr9QeNsVEPfiu6QeMU1kektZE` | `GvaR9FyF92HBFYy9i5c4DSA8tSz92i85DzJyCQVhcj8w` |
| `pumpCmXqMfrsAkQ5r49WcJnRayYRqmXz6ae8H7H9Dfn` | `FhdiaEWUX8ZrW5TT2iNjWivMCzuBZhUJutrpfw6CvsxU` |

| idx | account | W/R | S |
|---|---|---|---|
| 0 | state `8ekCy2jHHUbW2yeNGFWYJT9Hm9FW7SvZcZK66dSZCDiF` | R | |
| 1 | pool | W | |
| 2 | user (payer) | W | S |
| 3 | vault of mint A | W | |
| 4 | vault of mint B | W | |
| 5 | `user_a` | W | |
| 6 | `user_b` | W | |
| 7 | mint A | R | |
| 8 | mint B | R | |
| 9 | token program of mint A | R | |
| 10 | token program of mint B | R | |
| 11 | instructions sysvar `Sysvar1nstructions1111111111111111111111111` | R | |
| 12 | `BAT1Ndpu5gbLTp2AZkSXP79LJBZfCH4B3zGhi6LtvdhK` | R | |
| 13 | `4cG31VNF9TzFinNc7BmnjhFvGjxkY3sCETVMtMgbrhPs` | R | |

Fixed length 14. Flags: bit0 only.

**Executor reads**: pool = w[1]; mints w[7] (A) / w[8] (B) for T22 fees (in = w[7] if a_to_b). The executor quotes
the ladder with the larger fee Tessera charges (25 millionths), so the program pays the quote or up to 25 millionths
more, and quotes a pool only while its prices were written in the current slot or the one before.

### 6.16 Dex 16: Jupiter Perpetuals pool (JLP)

- **Program**: `PERPHjGBqRHArX4DySjwM6UJHiR3sWAatqfdBS2qQJu`; pool `5BUwFW4nRbftYTDMbgxykoFWqWHPzahFSNAaaaJtVKsq`.
- **Instruction**: Anchor `swap2` — `u64 amount_in | u64 min_amount_out`. No curve: the pool trades one custody's token
  for another's at the prices of their Doves oracles, less a fee.
- **Direction**: the order of the custodies in the window — the *receiving* custody takes your input, the *dispensing*
  one pays out. The data carries no side and the executor's quote follows the window, not bit0. A = the token, B = USDC
  is the convention for `user_a` / `user_b` below; keep bit0 consistent with it.
- **Custodies** (custody, its Doves price, its token account, mint):

| token | custody | Doves price | custody token account | mint |
|---|---|---|---|---|
| USDC | `G18jKKXQwBbrHeiK3C9MRXhkHsLHf7XgCSisykV46EZa` | `6Jp2xZUTWdDD2ZyUPRzeMdc6AFQ5K3pFgZxk2EijfjnM` | `WzWUoCmtVv7eqAbU3BfKPU3fhLP6CXR8NCJH78UK9VS` | `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v` |
| SOL | `7xS2gz2bTp3fwCC7knJvUWTEU9Tycczu6VhJYKgi1wdz` | `FYq2BWQ1V5P1WFBqr3qB2Kb5yHVvSv7upzKodgQE5zXh` | `BUvduFTd2sWFagCunBPLupG8fBTJqweLw9DuhruNFSCm` | `So11111111111111111111111111111111111111112` |
| ETH | `AQCGyheWPLeo6Qp9WpYS9m3Qj479t7R636N9ey1rEjEn` | `AFZnHPzy4mvVCffrVwhewHbFc93uTHvDSFrVH7GtfXF1` | `Bgarxg65CEjN3kosjCW5Du3wEqvV3dpCGDR3a2HRQsYJ` | `7vfCXTUXx5WJV5JADk17DUJ4ksgau7utNKj4b963voxs` |
| BTC | `5Pv3gM9JrFFH883SWAhvJC9RPYmo8UNxuFtv5bMMALkm` | `hUqAT1KQ7eW1i6Csp9CXYtpPfSAvi835V7wKi5fRfmC` | `FgpXg2J3TzSs7w3WGYYE7aWePdrxBVLCXSxmAKnCZNtZ` | `3NZ9JMVBmGAqocybic2c7LQCJScmgsAZ6vQqTDzcqmJh` |

| idx | account | W/R | S |
|---|---|---|---|
| 0 | user (owner) | R | S |
| 1 | user input token account (funding) | W | |
| 2 | user output token account (receiving) | W | |
| 3 | transfer authority `AVzP2GeRmqGphJsMxWoqjpUifPpCret7LqWhD8NWQK49` | R | |
| 4 | perpetuals `H4ND9aYttUVLFmNypZqLjZ52FYiGvdEB45GmwNoKEjTj` | R | |
| 5 | pool `5BUwFW4nRbftYTDMbgxykoFWqWHPzahFSNAaaaJtVKsq` | W | |
| 6 | receiving custody (of the input token) | W | |
| 7 | its Doves price | R | |
| 8 | its Pythnet price — pass the Doves price again | R | |
| 9 | receiving custody token account | W | |
| 10 | dispensing custody (of the output token) | W | |
| 11 | its Doves price | R | |
| 12 | its Pythnet price — pass the Doves price again | R | |
| 13 | dispensing custody token account | W | |
| 14 | SPL Token program | R | |
| 15 | event authority `37hJBDnntwqhGbK7L6M1bLyvccj4u55CCUiLPdYkiqBN` | R | |
| 16 | Perpetuals program | R | |

Fixed length 17.

**Executor reads**: pool = w[5]; receiving custody w[6] and its price w[7]; dispensing custody w[10] and its price
w[11]. What the program refuses, and the executor's quote with it:
- a custody with swaps off, or a price older than the custody's limit (5 s for SOL, ETH, BTC; 180 s for a stable);
- a trade after which the receiving custody's share of the pool's value would exceed its target plus the pool's
  buffer, or the dispensing one's fall under its target less the buffer (`Exceed Token Weightage`, error 6043);
- the fee is the pool's swap fee rule (base fee, a rebate towards the custody's target share, a tax away from it) times
  one plus the larger custody fee multiplier over 10 000 — e.g. a 12 bps rule with a multiplier of 20 000 charges 36 bps.
  A stable's price counts at most 1 on the input side and at least 1 on the output side.

---

### 6.17 Dex 17–28, 33, 34: Hylo Exchange

- **Program**: `HYEXCHtHkBagdStcJCp3xbbb9B7sdMdWXFNj6mdsG4hn` (Anchor; the windows below are its instructions' account
  lists as its IDL `hylo_exchange` 2.0.5 names them).
- **What it is**: no pool and no curve. The program mints and redeems *levercoins* (xSOL, xHYPE, xBTC…) and its
  stablecoin hyUSD against collateral at a Pyth price, and converts a levercoin into hyUSD and back. Two markets:
  **exogenous pairs** — one per collateral mint: the collateral, its levercoin, hyUSD — and the **SOL market**: an LST
  (JitoSOL, hyloSOL), xSOL, hyUSD. The price comes from the oracle, not from reserves: a trade's size changes only the
  fee it pays, so a route's size is set by its other hops and by the protocol's limits.
- **Twelve steps, one Dex id each.** The id selects the instruction, its direction, the window layout and the on-chain
  quote (like Pump's 1 / 2). **Flag bit0 is not read for these ids** (the id is the direction); no other flag applies.
- **Instruction data** (17 bytes): `8-byte discriminator | u64 amount_in | u8 0`. The last byte is
  `slippage_config = None`: Hylo's slippage argument is an expected output with a tolerance, not a plain minimum, so
  the executor passes none and the route's profit check protects you.
- **Mints**: classic SPL Token only (no Token-2022 handling). Levercoins and hyUSD have 6 decimals.

| Dex | Name | Instruction | Discriminator (hex) | In → out (`out` = your account of the output) | Window |
|---|---|---|---|---|---|
| 17 | HyloMint | `mint_levercoin_exo` | `ce9cf763ebc7a64f` | collateral → its levercoin | exo mint |
| 18 | HyloRedeem | `redeem_levercoin_exo` | `3362dfca0d61b702` | levercoin → collateral | exo redeem |
| 19 | HyloStableMint | `mint_stablecoin_exo` | `3479bb6ce3ed3316` | collateral → hyUSD | exo mint |
| 20 | HyloStableRedeem | `redeem_stablecoin_exo` | `ab0fbec460293a5b` | hyUSD → collateral | exo redeem |
| 21 | HyloToStable | `convert_lever_to_stable_exo` | `4b4d171503571480` | levercoin → hyUSD | exo convert |
| 22 | HyloToLever | `convert_stable_to_lever_exo` | `df26fce20cfbc2d7` | hyUSD → levercoin | exo convert |
| 23 | HyloLstMint | `mint_levercoin_lst` | `b84b63649940f344` | LST → xSOL | LST mint |
| 24 | HyloLstRedeem | `redeem_levercoin_lst` | `229342c5a05293ca` | xSOL → LST | LST redeem |
| 25 | HyloLstStableMint | `mint_stablecoin_lst` | `06d01cafe52391e2` | LST → hyUSD | LST mint |
| 26 | HyloLstStableRedeem | `redeem_stablecoin_lst` | `0ce6bd7e6ee9eac3` | hyUSD → LST | LST redeem |
| 27 | HyloLstToStable | `convert_lever_to_stable_lst` | `cbfb8fb5e67540cf` | xSOL → hyUSD | SOL-market convert |
| 28 | HyloLstToLever | `convert_stable_to_lever_lst` | `4699ec8d9866ee9d` | hyUSD → xSOL | SOL-market convert |

Accounts (all PDAs under the Hylo program; "ATA" here = associated token account under the classic SPL Token program):

- `state` = PDA `["hylo"]` (Anchor account `Hylo`): hyUSD mint at offset 104, xSOL mint at 136, the SOL/USD oracle (a
  Pyth `PriceUpdateV2` account) at 392.
- `event authority` = PDA `["__event_authority"]`.
- hyUSD: `hyUSD mint authority` = PDA `["mint_auth", hyUSD mint]`; `hyUSD fee authority` = PDA
  `["fee_auth", hyUSD mint]`; `hyUSD fee vault` = ATA(hyUSD fee authority, hyUSD mint).
- xSOL: `xSOL mint authority` = PDA `["mint_auth", xSOL mint]`.
- An exogenous pair of a collateral mint `C`: `pair` = PDA `["exo_pair", C]` (Anchor account `ExoPair`: collateral
  mint at offset 8, its oracle — a Pyth `PriceUpdateV2` account — at 44); `levercoin mint` = PDA
  `["exo_levercoin", C]`; `levercoin mint authority` = PDA `["mint_auth", levercoin mint]`; `vault authority` = PDA
  `["exo_vault_auth", C]`; `collateral vault` = ATA(vault authority, C); `fee authority` = PDA `["fee_auth", C]`;
  `collateral fee vault` = ATA(fee authority, C).
- The SOL market, for an LST mint `L`: `LST header` = PDA `["lst_header", L]` (Anchor account `LstHeader`: the mint at
  offset 8); `LST vault authority` = PDA `["vault_auth", L]`; `LST vault` = ATA(LST vault authority, L);
  `fee authority` = PDA `["fee_auth", L]`; `LST fee vault` = ATA(fee authority, L).
- Collateral mints the program's SDK lists (a pair trades only if its `ExoPair` account exists):
  `98sMhvDwXj1RQi5c5Mndm3vPe9cBqPrbLaufMXFNMh5g`, `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS`,
  `cbbtcf3aa214zXHbiAZQwf4122FBYbraNdFqgw4iMij`, `5Y8NV33Vv7WbnLfq3zBcKSdYPrk7g2KoiQoe7M2tcxp5`,
  `7vfCXTUXx5WJV5JADk17DUJ4ksgau7utNKj4b963voxs`, `59obFNBzyTBGowrkif5uK7ojS58vsuWz3ZCvg6tfZAGw`. LSTs:
  `J1toso1uCk3RLmjorhTtrVwY9HJ7X8V9yYac6Y7kGCPn` (JitoSOL), `hy1oXYgrBW6PVcJ4s6s2FKavRdwgWTXdfE69AxT7kPT` (hyloSOL).

Every window ends with the same three accounts, called **tail** below: SPL Token program (R), `event authority` (R),
Hylo program (R).

**Exo mint** — Dex 17 (`mint_levercoin_exo`) and Dex 19 (`mint_stablecoin_exo`), 16 accounts:

| idx | account | W/R | S |
|---|---|---|---|
| 0 | user | W | S |
| 1 | `state` | R | |
| 2 | `pair` | R (17) / **W** (19) | |
| 3 | Dex 17: `levercoin mint authority`; Dex 19: `hyUSD mint authority` | R | |
| 4 | `vault authority` | R | |
| 5 | `fee authority` (of the collateral) | R | |
| 6 | `collateral vault` | W | |
| 7 | `collateral fee vault` | W | |
| 8 | user collateral token account (input) | W | |
| 9 | Dex 17: user levercoin token account; Dex 19: user hyUSD token account (output) | W | |
| 10 | collateral mint | R | |
| 11 | Dex 17: levercoin mint; Dex 19: hyUSD mint | W | |
| 12 | the pair's oracle | R | |
| 13–15 | tail | R | |

**Exo redeem** — Dex 18 (`redeem_levercoin_exo`) and Dex 20 (`redeem_stablecoin_exo`), 15 accounts:

| idx | account | W/R | S |
|---|---|---|---|
| 0 | user | W | S |
| 1 | `state` | R | |
| 2 | `pair` | R (18) / **W** (20) | |
| 3 | `vault authority` | R | |
| 4 | `fee authority` (of the collateral) | R | |
| 5 | `collateral vault` | W | |
| 6 | `collateral fee vault` | W | |
| 7 | Dex 18: user levercoin token account; Dex 20: user hyUSD token account (input) | W | |
| 8 | user collateral token account (output) | W | |
| 9 | collateral mint | R | |
| 10 | Dex 18: levercoin mint; Dex 20: hyUSD mint | W | |
| 11 | the pair's oracle | R | |
| 12–14 | tail | R | |

**Exo convert** — Dex 21 (`convert_lever_to_stable_exo`) and Dex 22 (`convert_stable_to_lever_exo`), 18 accounts, the
same list in both directions:

| idx | account | W/R | S |
|---|---|---|---|
| 0 | user | W | S |
| 1 | `state` | R | |
| 2 | `pair` | W | |
| 3 | `levercoin mint authority` | R | |
| 4 | `hyUSD mint authority` | R | |
| 5 | `vault authority` | R | |
| 6 | `hyUSD fee authority` | R | |
| 7 | `collateral vault` | R | |
| 8 | `hyUSD fee vault` | W | |
| 9 | user levercoin token account (input of 21, output of 22) | W | |
| 10 | user hyUSD token account (output of 21, input of 22) | W | |
| 11 | hyUSD mint | W | |
| 12 | levercoin mint | W | |
| 13 | collateral mint | R | |
| 14 | the pair's oracle | R | |
| 15–17 | tail | R | |

**LST mint** — Dex 23 (`mint_levercoin_lst`) and Dex 25 (`mint_stablecoin_lst`), 16 accounts:

| idx | account | W/R | S |
|---|---|---|---|
| 0 | user | W | S |
| 1 | `state` | W | |
| 2 | `fee authority` (of the LST) | R | |
| 3 | `LST vault authority` | R | |
| 4 | Dex 23: `xSOL mint authority`; Dex 25: `hyUSD mint authority` | R | |
| 5 | `LST fee vault` | W | |
| 6 | `LST vault` | W | |
| 7 | `LST header` | R | |
| 8 | user LST token account (input) | W | |
| 9 | Dex 23: user xSOL token account; Dex 25: user hyUSD token account (output) | W | |
| 10 | LST mint | R | |
| 11 | Dex 23: xSOL mint; Dex 25: hyUSD mint | W | |
| 12 | SOL/USD oracle (`state` +392) | R | |
| 13–15 | tail | R | |

**LST redeem** — Dex 24 (`redeem_levercoin_lst`) and Dex 26 (`redeem_stablecoin_lst`), 15 accounts:

| idx | account | W/R | S |
|---|---|---|---|
| 0 | user | W | S |
| 1 | `state` | W | |
| 2 | `fee authority` (of the LST) | R | |
| 3 | `LST vault authority` | R | |
| 4 | `LST fee vault` | W | |
| 5 | `LST vault` | W | |
| 6 | `LST header` | R | |
| 7 | Dex 24: user xSOL token account; Dex 26: user hyUSD token account (input) | W | |
| 8 | user LST token account (output) | W | |
| 9 | Dex 24: xSOL mint; Dex 26: hyUSD mint | W | |
| 10 | LST mint | R | |
| 11 | SOL/USD oracle | R | |
| 12–14 | tail | R | |

**SOL-market convert** — Dex 27 (`convert_lever_to_stable_lst`) and Dex 28 (`convert_stable_to_lever_lst`), 14
accounts, the same list in both directions (no LST account in it):

| idx | account | W/R | S |
|---|---|---|---|
| 0 | user | W | S |
| 1 | `state` | W | |
| 2 | SOL/USD oracle | R | |
| 3 | hyUSD mint | W | |
| 4 | `hyUSD mint authority` | R | |
| 5 | `hyUSD fee authority` | R | |
| 6 | `hyUSD fee vault` | W | |
| 7 | user hyUSD token account (output of 27, input of 28) | W | |
| 8 | xSOL mint | W | |
| 9 | `xSOL mint authority` | R | |
| 10 | user xSOL token account (input of 27, output of 28) | W | |
| 11–13 | tail | R | |

**Executor reads** (all steps: `state` = w[1], whose pause byte at offset 478 must be 0):

| Dex | window indexes |
|---|---|
| 17, 19 | pair w[2], `amount(w[6])` collateral vault, collateral mint w[10] (decimals), `supply(w[11])`, oracle w[12] |
| 18, 20 | pair w[2], `amount(w[5])` collateral vault, collateral mint w[9] (decimals), `supply(w[10])`, oracle w[11] |
| 21, 22 | pair w[2], `amount(w[7])` collateral vault, `supply(w[12])` levercoin, collateral mint w[13] (decimals), oracle w[14] |
| 23 | `amount(w[6])` LST vault, LST header w[7], `supply(w[11])` xSOL, oracle w[12] |
| 24 | `amount(w[5])` LST vault, LST header w[6], `supply(w[9])` xSOL, oracle w[11] |
| 25 | `amount(w[6])` LST vault, LST header w[7], oracle w[12] |
| 26 | `amount(w[5])` LST vault, LST header w[6], oracle w[11] |
| 27, 28 | oracle w[2], `supply(w[8])` xSOL |

**The quote fails (the route is dropped), as the program would refuse the trade, when**: the protocol is paused; an
exogenous pair is paused or its borrow rate has not been harvested in the current epoch yet; on the SOL market — the
market is paused, the state's SOL total is not of the current epoch or (Dex 23–26) the LST header's price is not; the
oracle is not a fully verified Pyth update, its price was published more than `interval` seconds ago or posted more
than `interval × 5` slots ago (`interval` is the pair's, on the SOL market the state's; a quarter of it, rounded up,
for the hyUSD mints and redemptions 19, 20, 25, 26 — e.g. 3 s for an interval of 10 s), or its confidence is wider
than the tolerance; the collateral ratio (now or after the trade) does not allow the step, a levercoin's market-cap
limit is reached on a mint (17), or a redemption on the SOL market (24, 26) exceeds that LST's vault balance.

**Compute** (what the executor keeps for the hop under the `BUDGET` flag): a swap of 17–20 — 64 000 CU, 21–22 —
76 000, 23–28 — 68 000, 33–34 — 70 000; a quote — 4 000.

**The USDC pair** — Dex 33 and 34 (since the upgrade of 2026-12-07, §11). hyUSD against USDC at face value less the pair's
fee (on 7 December 2026: none on a mint, 0.2 % on a redemption), whatever the size; the same data as above.

| Dex | Name | Instruction | Discriminator (hex) | In → out |
|---|---|---|---|---|
| 33 | HyloUsdcMint | `mint_stablecoin_usdc` | `0e0ea31ae0b69f9b` | USDC → hyUSD |
| 34 | HyloUsdcRedeem | `redeem_stablecoin_usdc` | `aaed62683c5248a1` | hyUSD → USDC |

`USDC pair` = PDA `["usdc_pair"]` (`CMNPACEDebyvNJDgBxRc5fbScF8kmx52ZPBY4Cu4wuwS`, Anchor account `UsdcPair`); with `U` the
USDC mint: `USDC vault authority` = PDA `["usdc_vault_auth", U]`, `USDC vault` = its ATA of U; `USDC fee authority` = PDA
`["fee_auth", U]`, `USDC fee vault` = its ATA of U; `USDC oracle` = `6HAuqASbHEh4w4REJEUUUCginTLfj1kwCh215ZLtMkrT`. One
window for both, 18 accounts:

| idx | account | W/R | S |
|---|---|---|---|
| 0 | user | W | S |
| 1 | `state` | R | |
| 2 | `USDC pair` | W | |
| 3 | `hyUSD mint authority` | R | |
| 4 | `USDC vault authority` | R | |
| 5 | `USDC fee authority` | R | |
| 6 | `hyUSD fee authority` | R | |
| 7 | `USDC vault` | W | |
| 8 | `USDC fee vault` | W | |
| 9 | `hyUSD fee vault` | W | |
| 10 | user hyUSD token account (output of 33, input of 34) | W | |
| 11 | user USDC token account (input of 33, output of 34) | W | |
| 12 | hyUSD mint | W | |
| 13 | USDC mint | R | |
| 14 | `USDC oracle` | R | |
| 15–17 | tail | R | |

**Executor reads**: `state` = w[1] (pause byte), pair w[2], `amount(w[7])` USDC vault, oracle w[14]. The quote fails when the
pair is paused, the oracle is older than the pair's interval (60 s and 300 slots on 7 December 2026), wider than its
tolerance or further from 1 than the par tolerance, or a redemption exceeds the vault or the pair's virtual stablecoin.

---

### 6.18 Dex 29: GoonFi v2

- **Program**: `goonuddtQRrWqqn5nFyczVKaie28f3kDkHWkHtURSLE` (closed source).
- **Instruction**: tag 1 — `u8 1 | u8 side (1 = B in, 0 = A in) | u64 amount_in | u64 min_out | u8 0` (19 bytes). Note
  the side byte is the **inverse** of flag bit0.
- **Pool**: a market maker's pool — an account of the program, 2 048 bytes, first 8 bytes `30 bc 2f 35 34 58 32 9a`:
  mint A at offset 80, mint B at 112, vault A at 144, vault B at 176, the maker's price account at 208. The maker
  writes a bid and an ask into the price account (32 bytes) almost every slot; a swap is priced off them by tables kept
  in the pool. The whole input is always taken.
- **Mints**: A = the base token, B = the quote token (the pool's order). `a_to_b` = A in (a sale of the base).
- **Key filter**: `BNrK9LpEn65QA4TyBLVSMdngW3XHj3xLfFPwGdCBv8wV` — one account for all pools, named by every swap.

| idx | account | W/R | S |
|---|---|---|---|
| 0 | user | W | S |
| 1 | pool | W | |
| 2 | `user_a` | W | |
| 3 | `user_b` | W | |
| 4 | vault A (pool +144) | W | |
| 5 | vault B (pool +176) | W | |
| 6 | mint A | R | |
| 7 | mint B | R | |
| 8 | the maker's price account (pool +208) | R | |
| 9 | key filter `BNrK9LpEn65QA4TyBLVSMdngW3XHj3xLfFPwGdCBv8wV` | R | |
| 10 | instructions sysvar `Sysvar1nstructions1111111111111111111111111` | R | |
| 11 | token program of mint A | R | |
| 12 | token program of mint B | R | |

Fixed length 13; user and vault accounts in A/B order regardless of direction. Flags: bit0 (A in; its inverse is
written into the data).

**Executor reads**: pool = w[1], price account = w[8], `amount(w[4])` vault A, `amount(w[5])` vault B; mints w[6] (A) /
w[7] (B) for T22 fees (in = w[6] if a_to_b).

Notes:

- GoonFi prices a swap by who calls it. The executor quotes what a caller the program does not know gets (bots, direct
  calls) — that is what a swap through the executor is paid.
- The quote fails (the route is dropped) when the program would refuse: the pool is paused; the price account is older
  than the pool's limit in slots; the price has moved since the last swap of that side by more than the pool's breaker;
  the amount is dust (the paid price falls outside the pool's allowed deviation from the bid or ask).
- Do not put the same GoonFi pool into one route twice: a swap changes the pool (a second swap in the slot of the last
  one pays a surcharge), and the executor quotes every hop from the state before the route.
- The key filter is 719 000 bytes: count it in `SetLoadedAccountsDataSizeLimit` (§7) and keep it in a lookup table.
  Its contents do not matter to you; the swap only has to carry it.
- **Compute**: 95 000 CU kept for a swap, 9 000 for a quote.

---

### 6.19 Dex 30: Meteora DLMM Pro

- **Program**: `dPro1D5wiqnGMH8vMDG23jh35btTHoWdyqXjqkqxe8n`. Not Meteora DLMM (Dex 6): another program, other
  accounts, ticks instead of bins.
- **Instruction**: Anchor `swap` (exact input, the program's only swap), 28 bytes:
  `8-byte discriminator f8c69e91e17587c8 | u64 amount_in | u64 min_out | u32 0` — the last field is an empty
  `RemainingAccountsInfo`. Direction comes from which token accounts are passed (input/output), not from the data.
- **Pool**: concentrated liquidity with limit orders inside ticks. Anchor account `Pool` owned by the program
  (**check the owner**: Pump AMM and DAMM v2 pools carry the same discriminator): mint X at offset 8, mint Y at 40,
  reserve X at 72, reserve Y at 104, the tick-array bitmap at 408, current tick (i32) at 560, tick spacing (u16) at
  564, `collect_fee_mode` at 574, "has a bitmap extension" (1) at 576.
- **Mints**: A = token X, B = token Y; `a_to_b` = `swap_for_y` (X in).

PDAs (under the DLMM Pro program):
- pool authority = `FSUXyUKbTJ4A5Ccz5M6Uo4J2myc3RsDKTPU9vZwyeXru` (one fixed address for all pools);
- tick array = PDA `["tick_array", pool, index as i32 little-endian 4 bytes]`;
- bitmap extension = PDA `["bitmap", pool]`;
- oracle = PDA `["oracle", pool]`;
- event authority = PDA `["__event_authority"]`.

Tick array selection: an array holds 128 × `tick_spacing` ticks, `index = floor(floor(tick / tick_spacing) / 128)`.
List the arrays **with liquidity** the swap walks, from the current tick's array in the swap's direction (X in:
descending indexes, Y in: ascending) — the pool's bitmap, and past ±512 arrays the bitmap extension, tell which have
liquidity —, in swap order, only arrays whose accounts **exist**. Our sender passes two of them (three when
`tick_spacing ≤ 4`) and, before them, the nearest array with liquidity behind the current one: a trade landing before
yours can move the price back into it, and the program skips an array that is not next in its walk. Network swaps cross
a single array in over 99 % of cases.

Referral account (idx 7): the pool pays a referral 20 % of the protocol's share of the fee, in the token the fee is
collected in. The fee is collected from the output — except in a pool with `collect_fee_mode = 1` when Y is the input:
then from the input.
- fee on the output and that token has no Token-2022 transfer fee -> the user's **output** token account;
- fee on the input, the input mint is wSOL, USDC or USDT and has no transfer fee -> the user's **input** token account;
- otherwise -> the DLMM Pro program id (Anchor "None").

| idx | account | W/R | S |
|---|---|---|---|
| 0 | pool | W | |
| 1 | pool authority `FSUXyUKbTJ4A5Ccz5M6Uo4J2myc3RsDKTPU9vZwyeXru` | R | |
| 2 | bitmap extension if the pool has one (W), else the DLMM Pro program id (R) | W/R | |
| 3 | reserve X | W | |
| 4 | reserve Y | W | |
| 5 | user input token account (`user_a` if a_to_b else `user_b`) | W | |
| 6 | user output token account | W | |
| 7 | referral account: user output (W), user input (W), or DLMM Pro program id (R) | W/R | |
| 8 | mint X | R | |
| 9 | mint Y | R | |
| 10 | oracle PDA | W | |
| 11 | user | R | S |
| 12 | token program X | R | |
| 13 | token program Y | R | |
| 14 | Memo program | R | |
| 15 | event authority PDA | R | |
| 16 | DLMM Pro program | R | |
| 17.. | tick arrays | W | |

Length: 17 + n_arrays (at least one array). **Flags**: bit0 = `swap_for_y` (X in). No legacy variant (bit2 is ignored).

**Executor reads**: pool = w[0] (must be owned by the DLMM Pro program); w[2] is the bitmap extension when its data is
one (808 bytes with the extension's discriminator), else none; the output reserve's balance — `amount(w[4])` if a_to_b
else `amount(w[3])`; mints w[8]/w[9] for T22 fees (in = w[8] if a_to_b); tick arrays from w[17]: at least one, the
first 8 are read and **each of them must be an existing tick array of the pool** (anything else there breaks the
quote; arrays past the eighth are forwarded but not quoted).
**Fee share** (`[7, 5, 6]`): the executor compares the address at w[7] with w[5] (input) and w[6] (output): equal to
w[6] -> the referral's share is counted into the hop output; equal to w[5] -> counted as profit returned to the
route's input (first hop only); anything else -> no share. Unlike DLMM and DAMM v2, **a share account on the wrong
side fails the quote** when the share is above zero (your output account while the fee is taken from the input, or
the reverse — the swap itself would fail on the token transfer): when unsure, pass the program id.

Notes:

- Pass the bitmap extension at w[2] whenever the pool has one (pool byte 576 = 1), the program id otherwise.
- The quote fails (the route is dropped) when the program would refuse: the arrays passed do not take the whole input
  (the program's error 6020 — it never fills partly), the output (plus a share in the output token) exceeds the output
  reserve's balance, the pool is disabled or not open to everyone yet.
- The executor's quote reproduces the program's release 0.1.0 (deployed at slot 465 954 434). The program is
  upgradeable; our own sender stops routing through it when its ProgramData slot changes, until the math is checked
  again — consider the same (ProgramData = PDA `[program id]` under `BPFLoaderUpgradeab1e11111111111111111111111`,
  the deployment slot is the u64 at its bytes 4..12).
- **Compute**: 45 000 CU kept for a swap, plus 4 700 for every tick with liquidity it steps through past the first
  and 3 400 when w[7] is not the program id; a quote 6 000, a window's first quote 12 000 more.

---

### 6.20 Dex 31: Archer

- **Program**: `Archer8kgiavM61GyusMzaaS2ft5sALtNsD1HxkUPMhy` (closed source; layouts in the public `archer-sdk`).
- **Instruction**: `Swap` (tag 15) in the mode "spend at most":
  `u8 15 | u64 amount | u64 threshold | u8 side (1 = sell the base, 0 = buy it) | u8 mode 0` — 19 bytes, no builder
  fee. **`amount` and `threshold` are in lots of the market, not base units**: a sell delivers base lots, a buy spends
  quote lots. The executor converts for you: it divides the hop's input by the market's lot (the base lot on a sell,
  the quote lot on a buy), rounding down, and writes threshold 0.
- **Market**: an account of the program, 272 bytes, first 8 bytes ASCII `ACHRMKT1`: base mint at offset 40, quote mint
  at 72, base vault at 104, quote vault at 136, base lot (u64, base units) at 200, quote lot (u64) at 208, status at
  258 (0 = trading).
- **Books**: a market is a set of order books, one per market maker or limit-order owner — accounts of the program,
  776 bytes, first 8 bytes ASCII `ACHRMKR1`, the market's address at offset 40. The market account does not list its
  books: find them with `getProgramAccounts` (`dataSize` 776, `memcmp` of the market at offset 40). A swap fills only
  the books it names.
- **Mints**: A = the base, B = the quote; `a_to_b` sells the base.

| idx | account | W/R | S |
|---|---|---|---|
| 0 | user | R | S |
| 1 | market | W | |
| 2 | builder fee wallet — pass the user's quote token account (`user_b`); nothing is paid to it | W | |
| 3 | base mint | R | |
| 4 | quote mint | R | |
| 5 | base vault (market +104) | W | |
| 6 | quote vault (market +136) | W | |
| 7 | user base token account (`user_a`) | W | |
| 8 | user quote token account (`user_b`) | W | |
| 9 | base token program | R | |
| 10 | quote token program | R | |
| 11.. | books of the market, best for the side first | W | |

Length: 11 + n_books; user accounts in base/quote order regardless of direction. **Flags**: bit0 = sell the base
(also written into the data).

**Which accounts reach the program.** The executor forwards w[0..11] and then, of the accounts from w[11] on, the
**first four** that are books of this market — owned by the Archer program, a book by length and discriminator, naming
the market at w[1], not already taken — in the window's order. Everything else there is left out of both the swap and
the quote: a closed book, a foreign account, a repeat, a fifth book. (Passed to the program directly, a closed book
would fail the whole swap.) So list the books you want filled first — the ones with the best price on your side — and
do not pad the window: every account after the 11th is budgeted as a book.

**Executor reads**: market = w[1] (must be owned by the Archer program); the books as above; the output mint for the
T22 fee — w[4] on a sell, w[3] on a buy. The cluster's last restart slot comes from the `LastRestartSlot` sysvar by
syscall: no account to pass.

Notes:

- **Lots.** What is left of a hop's input under one lot is not swapped and stays on your input token account: on a
  route's first hop that is the base account (the remainder never leaves it, and the executor counts it back when it
  sizes the route); on a later hop it stays on your intermediate token account, outside the route's result. An input
  under one lot is refused — so a route that **opens** with Archer needs the base's `start` (§3) to be at least one
  lot of the input (e.g. with a base lot of 1 000 000 lamports, selling SOL: `start` ≥ 0.001 SOL), and a later Archer
  hop needs the hop before it to deliver at least a lot at that size: the executor drops a route whose opening quote
  fails.
- A book is filled only while it is active, was last written after the cluster's last restart and, when it has a term
  (`expiry_in_slots`), within that many slots of its last write. The program skips any other book silently, and the
  executor's quote with it.
- The quote fails (the route is dropped) when: the market is not trading; the market has a positive maker fee (not
  quoted); no book in the window has a level to fill; **the amount is past the depth of the (at most four) books** —
  the program would fill what they hold and leave the rest, the executor refuses such an amount, so the size search
  settles within the depth.
- Our sender does not route markets where a mint carries a Token-2022 transfer fee (the program counts whole lots).
- The executor's quote reproduces the program as deployed at slot 473 788 104. Archer has been upgraded one to three
  times a month; our own sender stops routing through it when its ProgramData slot changes, until the math is checked
  again (how to read the slot — §6.19).
- **Compute**: 19 000 CU kept for a swap, plus 4 300 for every maker fill past the first and 600 for every book past
  the first; a quote 2 500 plus 800 a book past the first; a window's first quote 6 000 more, plus 2 000 a book past
  the first.

---

### 6.21 Dex 32: ZeroFi

- **Programs**: ZeroFi `ZERor4xhbUycZ6gb9ntrhqscUcZmAbQDjEAtCf4hbZY` (closed source) — the program at
  `accounts[first]`. A second program, `W1LDCARDa67SPBG7TFpQivHnEZXRtxCFP13ysEd1bWR`, writes the markets' price
  accounts; it is not in the window.
- **Instruction**: `swap_v4` (tag `0x10`) — `u8 0x10 | u64 amount_in | u64 min_out` (17 bytes). No side in the data:
  **the side is the order of the accounts** (the input token's vault account and token vault first, then the
  output's, then the user's input and output accounts).
- **Market**: a market maker's ladder of up to ten price steps a side around the price account. An account of the
  program, 38 176 bytes, first byte 5: base mint at offset 72, quote mint at 104, base token vault at 136, base vault
  account at 168, quote token vault at 200, quote vault account at 232, price account at 2 184.
  - *token vault* = the SPL token account holding the token; *vault account* = ZeroFi's own account of that token
    (1 072 bytes, first byte 1). Both are **per token and shared by every market of that token**.
  - price account: 128 bytes, written almost every slot.
- **Mints**: A = the base, B = the quote; `a_to_b` sells the base.

| idx | account | W/R | S |
|---|---|---|---|
| 0 | market | W | |
| 1 | price account (market +2184) | R | |
| 2 | vault account of the **input** token (base's if a_to_b, else quote's) | W | |
| 3 | token vault of the input token | W | |
| 4 | vault account of the **output** token | W | |
| 5 | token vault of the output token | W | |
| 6 | user input token account (`user_a` if a_to_b else `user_b`) | W | |
| 7 | user output token account | W | |
| 8 | user | R | S |
| 9 | base token program | R | |
| 10 | base mint | R | |
| 11 | quote token program | R | |
| 12 | quote mint | R | |
| 13 | instructions sysvar `Sysvar1nstructions1111111111111111111111111` | R | |

Fixed length 14: accounts 2–7 follow the direction, 9–12 are always base then quote. Some swaps in the network carry
a 15th account (a market-tick account); it changes no price and this window does not pass it. **Flags**: bit0 = sell
the base — it must agree with the order of accounts 2–7 (the program follows the accounts, the executor's quote the
flag).

**Executor reads**: market = w[0] (must be owned by the ZeroFi program), price account = w[1], the input token's vault
account w[2] and `amount(w[3])`, the output token's vault account w[4] and `amount(w[5])`; the output mint for the T22
fee — w[12] on a sell, w[10] on a buy.

Notes:

- ZeroFi prices a swap by the program at the top of the transaction. The executor quotes what a program the market does
  not list gets — that is what a swap through the executor is paid.
- The quote fails (the route is dropped) when: the market is switched off or is not of quoting version 4; the price is
  not a positive finite number or is older than the market's limit in slots; nothing would be paid; **the swap would
  take only part of the input** (the ladder's steps or the input vault's room run out — the program would take what
  fits and leave the rest; the executor refuses such an amount, so the size search settles within the depth).
- **One ZeroFi market per route** — or markets that share no vault account. A swap rewrites its market and both vault
  accounts, and the vault accounts are shared by every market of their token, so a second ZeroFi hop would be quoted
  from a state the first one has changed: the executor does not search a route in which two ZeroFi hops have a vault
  account (w[2] or w[4]) in common.
- Our sender does not route markets where a mint carries a Token-2022 transfer fee.
- A market account is 38 176 bytes: count it in `SetLoadedAccountsDataSizeLimit` (§7).
- The executor's quote reproduces ZeroFi as deployed at slot 470 784 727 with its price program at slot 470 784 742.
  Both are upgradeable; our own sender stops routing through ZeroFi when either ProgramData slot changes, until the
  math is checked again (how to read the slot — §6.19).
- **Compute**: 45 000 CU kept for a swap, 17 000 for a quote.

---

### 6.22 Flags summary

| bit | value | meaning | DEXes |
|---|---|---|---|
| 0 | 1 | `a_to_b`: mint A in (A as defined per DEX). For Whirlpool, Fusion, Futarchy, Manifest, Tessera, Archer it is also written into the instruction data, for GoonFi its inverse is; Jupiter Perps does not read it (its direction is the custodies' order in the window), nor does Hylo (17–28, 33, 34: the Dex id is the direction); Pump encodes direction in the Dex id (1 sell / 2 buy) **and** bit0. For all others (ZeroFi and DLMM Pro among them) the DEX infers direction from the token accounts, but the executor's quote still uses bit0, so it must match the window. | all |
| 1 | 2 | Pump canonical pool (pool creator = `pool-authority` PDA of the base mint under `6EF8rr…`): fee-tier schedule in the on-chain quote | 1, 2 |
| 2 | 4 | legacy `swap` + legacy window; only for SPL-Token-only pairs | 4, 5, 6, 8 |
| 2 | 4 | Pump AMM: the program's `_v2` trades and their own window — **not** the window of §6.2; leave the bit clear with that window | 1, 2 |
| 2 | 4 | Manifest: the window ends with the output token's global account and vault (§6.9) | 9 |
| 2 | 4 | Futarchy: the "no proposal trading" budget mark; the executor sets or clears it itself from the DAO account, your value changes nothing (§6.11) | 11 |

---

### 6.23 Executor offset requirements (external builders must respect these)

The executor's on-chain quoting reads accounts by window index. For each
DEX, the following positions are load-bearing; everything else is only forwarded in the CPI.

| Dex | window indexes the executor reads | notes |
|---|---|---|
| 0 CPMM | w[2] config, w[3] pool, w[6]/w[7] in/out vault amounts, w[10]/w[11] in/out mints | |
| 1/2 Pump | w[0] pool, w[2] global config, w[3] base mint (supply), w[4] quote mint, w[7] base vault, w[8] quote vault, **w[19] (sell) / w[21] (buy) fee config** | flag bit1 = canonical |
| 3 V4 | w[1] amm, w[3] coin vault, w[4] pc vault | |
| 4 Whirlpool | v2: w[4] pool, w[5]/w[6] mints A/B, w[11..14] tick arrays, w[14] oracle; legacy: w[2] pool, w[7..10] tick arrays, w[10] oracle | arrays in `tick_array_starts` order; empty = zeroed |
| 5/8 CLMM, Pancake, Byreal | w[1] config, w[2] pool, v2: w[11]/w[12] in/out mints, tail from w[13]; legacy: tail from w[9] | tail: extension recognized by length 1832, every other tail account must be an existing tick array (≤ 10 used) |
| 6 DLMM | w[0] pair, w[1] extension (by length 1576) or program, w[4]/w[5] user in/out (share check), w[6]/w[7] mints X/Y, w[9] host account, bin arrays from w[16] (legacy w[15]) | all tail accounts must be existing bin arrays (≤ 10); share: |
| 7 DAMM v2 | w[1] pool, w[2]/w[3] user in/out (share check), w[6]/w[7] mints A/B, w[11] referral | |
| 9 Manifest | w[1] market, w[8] base mint, w[10] quote mint, with bit2 w[11] the output token's global account | |
| 10 DAMM v1 | w[0] pool, w[3]/w[4] vaults, w[5]/w[6] token vaults, w[7]/w[8] LP mints, w[9]/w[10] pool LP accounts | |
| 11 Futarchy | w[0] DAO | |
| 12 Fusion | w[4] pool, w[5]/w[6] mints, w[11..14] tick arrays | |
| 13 TokenSwap | w[0] pool, w[4] input reserve, w[5] output reserve | |
| 14 DBC | w[1] config, w[2] pool, w[7]/w[8] mints | |
| 15 Tessera V | w[1] pool, w[7]/w[8] mints A/B | quoted only while written this slot or the one before |
| 16 Jupiter Perps | w[5] pool, w[6] receiving custody, w[7] its Doves price, w[10] dispensing custody, w[11] its Doves price | direction = custody order |
| 17, 19 Hylo exo mint | w[1] state, w[2] pair, w[6] collateral vault amount, w[10] collateral mint, w[11] levercoin / hyUSD mint (supply), w[12] oracle | direction = the Dex id (all of 17–28) |
| 18, 20 Hylo exo redeem | w[1] state, w[2] pair, w[5] collateral vault amount, w[9] collateral mint, w[10] levercoin / hyUSD mint (supply), w[11] oracle | |
| 21, 22 Hylo exo convert | w[1] state, w[2] pair, w[7] collateral vault amount, w[12] levercoin mint (supply), w[13] collateral mint, w[14] oracle | |
| 23, 25 Hylo LST mint | w[1] state, w[6] LST vault amount, w[7] LST header, w[11] xSOL mint (supply; 23 only), w[12] SOL/USD oracle | |
| 24, 26 Hylo LST redeem | w[1] state, w[5] LST vault amount, w[6] LST header, w[9] xSOL mint (supply; 24 only), w[11] SOL/USD oracle | |
| 27, 28 Hylo SOL-market convert | w[1] state, w[2] SOL/USD oracle, w[8] xSOL mint (supply) | |
| 33, 34 Hylo USDC pair | w[1] state, w[2] USDC pair, w[7] USDC vault amount, w[14] oracle | direction = the Dex id |
| 29 GoonFi v2 | w[1] pool, w[4]/w[5] vault A/B amounts, w[6]/w[7] mints A/B, w[8] price account | |
| 30 DLMM Pro | w[0] pool (owner checked), w[2] extension (by length 808 and discriminator) or program, w[3]/w[4] reserves X/Y (the output's amount), w[5]/w[6] user in/out (share check), w[7] referral, w[8]/w[9] mints X/Y, tick arrays from w[17] | at least one array; the first 8 are read, each must be an existing tick array |
| 31 Archer | w[1] market (owner checked), w[3]/w[4] mints base/quote (the output's), books from w[11] | the first 4 valid books, in window order; only they and w[0..11] are forwarded; amounts in lots |
| 32 ZeroFi | w[0] market (owner checked), w[1] price account, w[2]/w[4] input/output vault accounts, w[3]/w[5] input/output token vault amounts, w[10]/w[12] mints base/quote (the output's) | direction = order of w[2..8]; no partial fills; no two ZeroFi hops of a route on a common vault account |

Other executor-side requirements:

- **Signer**: the window's signer account is forwarded with the signer flag from the outer instruction; use
  `accounts[0]` (the executor's signer) there.
- **Fee shares** (DLMM w[9], DAMM v2 w[11], DLMM Pro w[7]): the executor classifies them by address equality with the
  window's user input/output accounts. Pass the DEX program id to mean "none". Any other account is treated as no share
  in the quote, but the budget estimate still charges the transfer. DLMM Pro only: the user's account on the wrong side
  of the fee fails the quote (§6.19).
- **PancakeSwap** is identified only for compute-budget estimates, by the program id at `accounts[first]`.
- **Per-window caching**: in a tag 1 search a window index used by several routes is quoted from one cached state, so list each (pool, direction) window once.
- **Legacy bit** changes both the data and the offsets the executor reads; set it only together with
  the legacy window.

## 7. Transaction layout, compute budget, lookup tables

A typical transaction:

1. *(paid landing services)* the tip — a System transfer to the service's tip account. It is inside the transaction,
   so with `FAIL_WHEN_DRY` a miss fails and the tip is not paid. *(durable nonce)* `AdvanceNonceAccount` goes first
   instead when you sign over a nonce.
2. `SetComputeUnitLimit` — enough for the search and the best route. Winning searches use ~150–380 thousand CU;
   misses ~40 thousand.
3. `SetComputeUnitPrice` — your priority (µlamports per CU; priority in lamports = price × limit / 10⁶).
4. `SetLoadedAccountsDataSizeLimit` — the sum of the data sizes of all accounts the transaction loads (programs
   included), rounded up. Optional, but a tight limit lowers the transaction's cost for the scheduler.
5. *(new coins)* ATA `CreateIdempotent` for every intermediate token account you do not have yet.
6. The executor's search instruction, with the `BUDGET` flag set to the limit minus what the earlier instructions
   spend.

**Lookup tables.** A two-route transaction touches 40–70 unique accounts; Solana allows at most 64 locked accounts
and 1232 bytes. Put pools, their vaults, bin/tick arrays, programs, mints and your token accounts in address lookup
tables.

## 8. Return data and errors

Return data of a search (19 bytes): `u8 route | u64 amount_in | u64 profit | u16 quotes` — `route` is the index of
the executed route (255: none reached `min_profit`, a no-op), `profit` in base units before the fee, `quotes` the
number of on-chain quotes the search made. With `simulateTransaction` it tells you what would execute and why.

| Code | Name | Meaning |
|---|---|---|
| 1 (0x1) | InvalidData | malformed data: counts out of range, sizes do not add up, unknown tag |
| 2 (0x2) | AccountIndex | an index (`first`, `out`, base, vault) points past the account list |
| 3 (0x3) | Unprofitable | the route executed but realized less than expected (state moved) or, after the fee, below `min_profit` |
| 4 (0x4) | UnknownDex | `dex` not in 0..=34 (17–32 from the November upgrades, 33–34 from the December one, §11), or a window's program is not one of that DEX's |
| 5 (0x5) | NotSigner | account 0 did not sign |
| 6 (0x6) | NotTokenAccount | a base or `out` account is not a token account |
| 7 (0x7) | NoProfit | no route reached `min_profit` with `FAIL_WHEN_DRY` — **normal**: the opportunity was gone |
| 8 (0x8) | BadVault | wrong vault section (PDA, token program, a vault account of another mint) or the vault not repaid |
| 9 (0x9) | NotOwner | owner-only tag, or a search without the vault section |

Errors from inside a swap are the DEX's own (e.g. Anchor `3007` = an account it expected is missing or wrong — check
the window against §6).

## 9. An example, decoded

An illustrative search (not a real transaction): one base (WSOL), two windows — Raydium CPMM WSOL→coin and Meteora
DAMM v2 coin→WSOL — and one route over them; `FAIL_WHEN_DRY | VAULT | BUDGET`, compute budget 300 000.
Accounts 0–5: user, user's WSOL account, vault PDA, SPL Token program, vault WSOL account, user's coin account; then
the CPMM program at 6 with its 13 window accounts, the DAMM v2 program at 20 with its 14.

```text
01                                  tag 1 (search)
07                                  flags: FAIL_WHEN_DRY | VAULT | BUDGET
00                                  rounds: 0
40 42 0f 00 00 00 00 00             min_profit 1 000 000 lamports
01 02 01                            1 base, 2 windows, 1 route
00 00 00 00 01 00 00 00             base 0 weight 2^32 (WSOL)
80 96 98 00 00 00 00 00                    start 10 000 000 (0.01 SOL)
ff ff ff ff ff ff ff 3f                    max_in u64::MAX/4 (no cap)
00 01 06 0d 05                      window 0: CPMM, A_TO_B, program at 6, 13 accounts, out 5 (coin account)
07 00 14 0e 01                      window 1: DAMM v2, B->A, program at 20, 14 accounts, out 1 (WSOL)
00 02 00 01                         route: base 0, two windows [0, 1]
e0 93 04 00                         budget 300 000 CU
```

A return data of `AABlzR0AAAAAAAk9AAAAAAAFAA==` would mean: route 0 executed, 500 000 000 lamports in, profit 4 000 000 lamports before the
fee, 5 quotes.

[`encode_search.py`](encode_search.py) is a reference encoder; run it — it rebuilds these bytes exactly.

## 10. Checklist

- [ ] Vault section present (flag bit1), vault token accounts in base order.
- [ ] Your base token accounts and every intermediate token account exist before the executor runs.
- [ ] Each window is exactly the DEX's swap account list (§6), program at `first`; `len` counts the accounts after it.
- [ ] Every route ends in its base: the last hop's `out` is the base token account.
- [ ] `FAIL_WHEN_DRY` on paid landing services; `min_profit` ≥ tip + priority of that copy.
- [ ] `BUDGET` = compute limit minus earlier instructions; compute limit large enough for a win (≥ 300 thousand for
      2-hop routes with DLMM/CLMM).
- [ ] Simulate first (`simulateTransaction`, `sigVerify: false`) and read the return data and logs; only then send.
- [ ] Start with one window and `tag 2` (quote) to check a window's accounts: data `02 | hop (5 bytes) | u64 amount`,
      accounts `user, then the window`; return data = the quoted output.

## 11. Program upgrades

Each upgrade of the executor in the network: the date (UTC), the slot, the SHA-256 of the ELF and what changed. A line is
added with every upgrade; an upgrade that adds venues leaves the existing ones as they were (checked on the same network
snapshots before and after: same quotes, same results).

| Date (UTC) | Slot | SHA-256 | What changed |
|---|---|---|---|
| 2026-10-26 | — | `e925e50fdf5f99b64a9df1a6610807ff1637beef34d5ee133d9f2b5ba27a3eb3` | Jupiter Perpetuals pool (Dex 16) — §6.16. |
| 2026-11-17 17:14 | 470 613 607 | `2c47b9d96b2483740fe6e95bfdc5f40888330ba427469d0eb8f505633f538108` | Hylo Exchange: 12 steps (Dex 17–28 — mint and redeem of x-tokens and hyUSD, x-token ↔ hyUSD, for the exogenous pairs and for the SOL/LST market) — §6.17. Existing DEXes unchanged. `dex` 0..=28 accepted. |
| 2026-11-19 16:46 | 471 407 864 | `2130e26f905dd9dd7a05160c6309b82bdba29a88990d66f6f9c5f7fbbcf7d794` | GoonFi v2 (Dex 29) — §6.18. Existing DEXes unchanged. `dex` 0..=29 accepted. |
| 2026-11-26 08:48 | 474 086 707 | `15c9b9fd8d3fad874e7a929b39a49de71ea2672127f7e8c8947dc13035b233ff` | Meteora DLMM Pro (Dex 30) — §6.19. Futarchy (Dex 11): the compute budget of a hop now follows the DAO's state (no proposal trading — 54 000 CU kept for the swap and 2 000 for a quote instead of 191 000 and 48 800; a proposal trading — 250 000 and 64 000); its window, data and flags are as before — §6.11. Other DEXes unchanged. `dex` 0..=30 accepted. |
| 2026-11-27 21:05 | 474 694 627 | `1a6c708ff916c18d013d33909ca6285114bf0d90cba7ef650266ac761404310c` | Archer (Dex 31) — §6.20 — and ZeroFi (Dex 32) — §6.21. Existing DEXes unchanged. `dex` 0..=32 accepted: `UnknownDex` now means `dex` not in 0..=32 or a window's program not one of that DEX's. |
| 2026-12-07 20:07 | 478 715 985 | `9415500ba5fc7399123fc127e81751f1e32d85f189058fcd96aba222bd29cb66` | Hylo's USDC pair (Dex 33, 34) — §6.17. Manifest (Dex 9): with flag bit2 and two more accounts a window's global orders trade; without the bit, as before — §6.9. Other DEXes unchanged. `dex` 0..=34 accepted. |
