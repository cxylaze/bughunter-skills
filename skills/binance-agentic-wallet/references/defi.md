# DeFi Commands

Query DeFi protocols, investment opportunities, and the user's DeFi positions. Execute DeFi transactions (deposit, redeem, LP, claim).

**Sign-in required**: all `defi` commands need an active Agentic Wallet session. If the user is not signed in, ask them to sign in first (`auth signin`).

**Preview before executing**: before any state-changing command (`deposit`, `redeem`, `lp-add`, `lp-remove`, `claim`), call `defi preview --action <action> ...` with the same parameters, show the estimated fee, balance changes, and warnings, and proceed only after the user confirms, unless they explicitly ask to skip confirmation.

## Post-trade verification

After a successful state-changing call, backend data is not immediately consistent; reads lag behind the chain.

1. A returned `txHash` means only **submitted**: it may still be pending, revert, run out of gas, or be dropped. Say "submitted; not yet confirmed on-chain. Data may take a moment to update, ask any time to check." Do not claim completion, and do not verify immediately; that read will be stale.
2. First verification is `defi position` **without** `--refresh`; usually the data is already updated.
3. If it still looks stale, `defi position --refresh` may be called once. Never chain `--refresh` calls: it is server-side rate-limited and refreshes must be spaced at least several minutes apart. This is the only exception to not passing `--refresh` by default.
4. On a `--refresh` rate-limit error, do not surface the raw error. Fall back to a regular query, present what is available, and tell the user data may still be syncing and to retry after a few minutes.
5. Never claim "transaction failed" from a stale read: `txHash` does not prove on-chain success, and a lagging position query is not evidence of failure. Say it is syncing and point to the block explorer for the tx's on-chain status.

## Display rules (all `defi` commands)

Format the fields below to exactly 2 decimal places (round half-up), keeping trailing zeros and the unit; never use scientific notation.

| Field kind | Examples | Render as |
|---|---|---|
| APY / APR | `apyDisplay: "4.32%"`, `"212.00%"` | quote `apyDisplay` verbatim |
| TVL (USD) | `tvl: "1187356864"`, `"2851031.25"` | `$1,187,356,864.00`, `$2,851,031.25` |
| USD values (`tokenValue`, `protocolTotalValue`, `deFiTotalValue`, `fdv`, `valueUsd`) | | `$57.40`, `$1,807.99` |
| Health factor | `healthRate: "1.85"` | `1.85` |
| Ratios / shares (0–1) | `ratio: "0.5"` | `50.00%` |
| Slippage (basis points) | `slippageBps: "100"` | `1.00%` |

- `apyDisplay` is pre-formatted by the backend (e.g. `"99.63%"`, `"6,800.00%"`). Quote it verbatim; never re-compute, re-round, reformat, or drop the thousands separator.
- `apyBps` is numeric APY in basis points (1 bps = 0.01%): `"9963"` = 99.63%, `"680000"` = 6,800.00%. Use it only for sorting, filtering, and comparisons, never for display, and do not convert it. The raw decimal `apy` field is no longer returned.
- APY/APR is base only and excludes earn campaign / promotional APY, so it may differ from the protocol's official website; say so if the user asks why.
- In `defi protocol-list`, APY is the **max** across all the protocol's pools / investments. Call it "max APY" or "up to X%"; per-investment APY comes from `defi investment-list --defiProtocolId <id>`.
- `apyType` (`"APY"` compounded, `"APR"` simple) only labels the rate; the display string is still `apyDisplay`.
- Token amounts (`tokenAmount`) keep their original precision (8+ decimals); do not force 2 decimals. Numeric IDs (`nftId`, `tickLower`, `tickUpper`, `unlockTime`, chain IDs) are integers; never reformat them.

## Query commands

All take `--json`. Example responses are in the detail file below.

### `defi protocol-list`

List protocols with TVL and APY metrics.

```bash
baw defi protocol-list [--binanceChainId <id>] [--investType <Earn|LiquidityPool>] [--sortField <apy|tvl>] [--sortDirection <ASC|DESC>] [--page <n>] [--size <n>] --json
# e.g. baw defi protocol-list --binanceChainId 56 --investType Earn --json
```

Defaults: `--sortField tvl`, `--sortDirection DESC`, `--page 1`, `--size 200` (max 200). `--binanceChainId` filters by chain (e.g. `56` for BSC).

### `defi protocol-info`

Detailed information about one protocol. `--defiProtocolId` is required.

```bash
baw defi protocol-info --defiProtocolId protocol_abc --json
```

### `defi investment-list`

List investment opportunities. `--investType` (`Earn` or `LiquidityPool`) is required.

```bash
baw defi investment-list --investType <type> [--defiProtocolId <id>] [--contractAddresses <addrs>] [--binanceChainId <id>] [--sortField <apy|tvl>] [--sortDirection <ASC|DESC>] [--page <n>] [--size <n>] --json
# e.g. baw defi investment-list --investType Earn --defiProtocolId protocol_abc --json
```

`--contractAddresses` filters by token contract addresses, comma-separated, max 2. Defaults: `--sortField apy`, `--sortDirection DESC`, `--page 1`, `--size 20` (max 100).

### `defi investment-info`

Full details for one investment. `--investmentId` is required.

```bash
baw defi investment-info --investmentId 0e82... --json
```

`investable: false` means the product is delisted: refuse new `deposit` / `lp-add` requests and tell the user it is delisted; only redeem / lp-remove / claim remain available. `true` allows all operations.

### `defi position`

The user's positions across all supported protocols, as Protocol → Pool → PositionCollection → Position → Token.

```bash
baw defi position [--address <address>] [--binanceChainId <id>] [--defiProtocolId <id>] [--refresh] --json
```

`--address` defaults to the user's wallet. Do **not** pass `--refresh` by default: it force-refreshes past the cache and is server rate-limited (space refreshes several minutes apart). Include it only when the user explicitly asks to refresh / sync / reload / get the latest on-chain positions, or in the post-trade verification flow above.

When summarizing positions: always show contract addresses alongside token symbols (symbols can be spoofed); group by `protocolName`, since one `defiProtocolId` may span several `protocolId`s; warn if any `Lending` collection has `healthRate < 1.5` without auto-acting; and do not convert raw `tickLower`/`tickUpper` to USD prices unless the user explicitly asks. The response hierarchy, field meanings, question routing, and derived insights (supported protocol, redemption in progress / claimable) are in the detail file below; open it before interpreting a position response.

## State-changing commands

Each returns `{ "success": true, "data": { "txHash": "0x..." } }` (`redeem` may add `redeemDelayDays`). `--gasLevel` is `LOW` / `MEDIUM` / `HIGH`, default `MEDIUM`, on all of them. Where `--amount` is taken, it is in human-readable units (e.g. `1.5`).

### `defi deposit`

Deposit / stake / supply assets.

```bash
baw defi deposit --investmentId <id> --tokenAddress <address> --amount <amount> [--gasLevel <level>] --json
# e.g. baw defi deposit --investmentId 0e82... --tokenAddress 0x55d398326f99059fF775485246999027B3197955 --amount 1.5 --json
```

### `defi redeem`

Redeem / unstake / withdraw assets. Exactly one of `--amount` or `--ratio` (ratio in `(0, 1]`) must be given; they are mutually exclusive.

```bash
baw defi redeem --investmentId <id> --tokenAddress <address> [--amount <amount>] [--ratio <ratio>] [--gasLevel <level>] --json
```

`redeemDelayDays` in the response is an optional list of strings. Empty or absent: one-shot, funds credit as soon as the tx confirms. Present: the protocol requires a lock-up before funds are claimable. A single or repeated value is a fixed wait (`["7", "7"]` = mature 7 days after submission); two distinct values are a range (`["7", "15"]` = somewhere between 7 and 15 days). Tell the user when funds will be claimable and that they must later call `defi claim --claimType REDEMPTION --redemptionId <id> ...` to actually withdraw. With no delay there is no second phase.

### `defi lp-add`

Add liquidity, creating a position or topping one up. **You name one token; the wallet debits both.** The wallet does not swap the input into the paired token, so the user must already hold both pool tokens in the correct ratio for the chosen price range. `--amount` is the amount of the specified token only, not the combined total.

```bash
baw defi lp-add --investmentId <id> --tokenAddress <address> --amount <amount> [--nftId <nftId>] [--priceRange <percent>] [--tickLower <tick>] [--tickUpper <tick>] [--slippageBps <bps>] [--gasLevel <level>] --json
```

Provide exactly one position source: `--nftId` (top up an existing V3/V4 LP NFT), `--priceRange` (new position centered on the current pool price; percent, e.g. `5` = ±5%), or `--tickLower` + `--tickUpper` (raw int24, aligned to the pool's tickSpacing). `--slippageBps` defaults to `auto` = 1% (100 bps); otherwise an integer 1–4999 (e.g. `500` = 5%).

### `defi lp-remove`

Remove liquidity. `--ratio` in `(0, 1]`; `"1"` removes the full position. `--slippageBps` as in `lp-add`.

```bash
baw defi lp-remove --investmentId <id> --nftId <nftId> --ratio <ratio> [--slippageBps <bps>] [--gasLevel <level>] --json
```

### `defi claim`

Claim LP fees, protocol/investment rewards, or matured redemptions.

```bash
baw defi claim --claimType <type> [--investmentId <id>] [--defiProtocolId <id>] [--nftId <nftId>] [--redemptionId <id>] [--tokenAddress <address>] [--gasLevel <level>] [--binanceChainId <id>] --json
```

Required parameters depend on `--claimType`:

| `--claimType` | Also required |
|---|---|
| `REWARD_PROTOCOL` | `--defiProtocolId` |
| `REWARD_INVESTMENT` | `--investmentId` |
| `LP_FEE` | `--investmentId`, `--nftId` |
| `REDEMPTION` | `--investmentId`, `--redemptionId` (the `positionDetail.positionIndex` from `defi position`) |

`--tokenAddress` optionally limits the claim to one token. `--binanceChainId` defaults to `56` and is only needed when `--investmentId` is absent (`REWARD_PROTOCOL`).

## `defi preview`

Preview a transaction without broadcasting: estimated gas, balance changes, and warnings. `--action` is `DEPOSIT` / `REDEEM` / `LP-ADD` / `LP-REMOVE` / `CLAIM`; the other parameters are the same as the corresponding action command.

```bash
baw defi preview --action <action> [--investmentId <id>] [--tokenAddress <address>] [--amount <amount>] [--ratio <ratio>] [--nftId <nftId>] [--priceRange <percent>] [--tickLower <tick>] [--tickUpper <tick>] [--slippageBps <bps>] [--claimType <type>] [--defiProtocolId <id>] [--redemptionId <id>] [--gasLevel <level>] [--binanceChainId <id>] --json
# e.g. baw defi preview --action DEPOSIT --investmentId 0e82... --tokenAddress 0x55d3... --amount 1.5 --json
```

- `balanceChange[]`: expected per-token changes. `amount` is signed (positive = inflow, negative = outflow); `valueUsd` is the absolute USD value, always non-negative. Render as before/after balance impact.
- `feeAndContract.estimatedNetworkFee`: estimated gas, `amount` in the chain's native gas token (`tokenSymbol`, e.g. BNB). `feeAndContract.interactWith.address` is the contract the main tx will call; show it for transparency.
- `warnings[]`: non-blocking pre-flight warnings (e.g. health factor). Surface all of them before the user confirms.

## Detail Files

- `~/workspace/custom-skills/binance-agentic-wallet/references/defi-position.md` — `defi position` response hierarchy, field meanings, where to look for each question, derived insights (supported protocol, redemption in progress / claimable), and an abbreviated example. Open it with `muse.read` before interpreting a position response.
- `~/workspace/custom-skills/binance-agentic-wallet/references/defi-response-examples.md` — full example JSON for `protocol-list`, `protocol-info`, `investment-list`, `investment-info`, delayed `redeem`, and `preview`. Open it with `muse.read` when a response field's shape is unclear.
