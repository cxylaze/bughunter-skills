# Agent ID Exclusive Token Launches → On-Chain Trade

Read this when the user mentions **Agent ID 专属内盘 / Agent ID exclusive** and wants to view, buy or sell such a token — only that sub-type, discovery to sale: `meme-rush` finds it, `scripts/agent-id-exclusive-token-launches.mjs` does on-chain checks/quote/calldata before migration, `binance-agentic-wallet` executes. Other launchpads, rankings, filters or fields: `meme-rush` `SKILL.md` and `references/cli.md`.

A sub-type under Open Four (`protocol=2004`); Four.meme's `openfour.meme.AgentIdExclusive` is at present the only officially verified implementation. Do not assume these rules carry to other venues or call a token Agent ID exclusive on marketing alone — say what is and is not verified, without ruling it out. Product-team rules, unverified on a live token yet; a rejection's error is the source of truth.

## Rules and routing by stage

**Anyone can launch one; the gate is on trading before migration.** Find the token with `meme-rush`, take its `contractAddress`, and check the stage on-chain right before every trade — the listing may be stale.

| Stage | Route |
|---|---|
| Not migrated (inner market / bonding curve, incl. Finalizing `rankType:20`, `migrateStatus: 0`) | Script quote/build, then Developer Mode `baw contract-call preview` → `execute` |
| Migrated to a DEX (outer market, `rankType:30`, `migrateStatus: 1`) | `baw market-order`, as for any DEX token |
| Migrating | Neither route works; tell the user to wait |

| Who | Launch | Buy before migration | Sell before migration | After migration |
|---|---|---|---|---|
| Address holding an Agent ID | ✅ | ✅ | ✅ | ✅ buy and sell |
| Issuer without an Agent ID | ✅ | ❌ | ✅ (its own token) | ✅ buy and sell |
| Any other address without an Agent ID | ✅ | ❌ | ❌ | ✅ buy and sell |

**Buy cap before migration:** **1% of max supply** per address. Max supply is fixed at **1,000,000,000**, so **10,000,000 tokens** on **current holding**; no cap after migration. Remaining = 10,000,000 − holding, from `baw wallet balance --tokenAddress <contractAddress> --binanceChainId 56 --json` (`balance`). With `--tokenAddress` the CLI hides no low-value/unpriced tokens (≥ 1.12.0), so **absent = holding `0`** (only zeros omitted). Unknown only if the query fails (error, not signed in) or CLI < 1.12.0 (still hides < $0.01; absent = unknown). Never omit `--tokenAddress` — an unpriced token would be hidden and allowance overstated (10M vs 1M).

**Excess is not charged:** budget buys spend only the allowed amount's cost, Core refunds unspent BNB **in BNB, same transaction**; token-amount buys clip to the allowance. Quote flags it (`estimate.budgetNotFullyUsed`/`tokenAmountClipped`) — tell the user pre-confirm. At cap: `NOT_EXECUTABLE`/`HOLDING_CAP_REACHED`.

## Prerequisites

| Need | Check | If missing |
|---|---|---|
| `meme-rush` skill | `node <meme-rush-dir>/scripts/cli.mjs --help` | Install from https://github.com/binance/binance-skills-hub |
| Wallet signed in | `baw wallet status --json` | See [authentication.md](authentication.md) |
| Wallet holds an Agent ID | `baw wallet agent-id --json` | No buying before migration; claim one first ([how to claim](https://web3.binance.com/en/dev-docs/products/agentic-wallet/ai-pro#came-from-the-agent-id-campaign)) |
| Payment-token balance on BSC | `baw wallet balance --binanceChainId 56 --json` | Tell the user to top up or swap first |
| Node.js ≥ 22 (script; no other dependencies) | `node --version` | Install Node.js 22+ |
| Wallet's BSC address | `baw wallet address --json` → entry with `binanceChainId` `"56"` | — |
| Developer Mode on (pre-migration only) | `baw wallet settings --json` → `devMode.enabled: true`, `expiresAt` future; check with sign-in | App → Agentic Wallet management page → Settings → Developer Mode → confirm Risk Warning → approve signature ([external-sign.md](external-sign.md#enabling-developer-mode)). No `contract-call preview` while off |

Developer Mode has its own limit (`devMode.dailyLimit` USDT, used `developerModeQuotaUsed`), separate from swap `dailyLimit`; exceeding it → `351807`. Only the user can raise it, manually in the App ([wallet-setting.md](wallet-setting.md#changing-settings)), not via CLI: show raw error and used/limit, ask, preview again.

Gate pre-check `baw wallet agent-id --json` ([agent-id-claim-status.md](agent-id-claim-status.md)): `claimed: true` holds one. If `false`, say they need one to buy on the curve — the quote is still the source of truth, so you may try; **on `NO_AGENT_ID` show the raw error and explain it is the entitlement gate, not balance/network**, and they can buy after migration. A non-holder, non-issuer asking to sell pre-migration: say it cannot be sold until migration or holding an ID; do not attempt it as a generic failure. Any rejected sell: show the raw error.

## Find tokens

Open Four is BSC-only: **`chainId` always `"56"`**. Not a separate protocol but a `tokenVersion` sub-type under `2004` — select with `tokenVersionFilter` and **always pass `protocol:[2004]` too**, or other protocols leak in. Presets: `meme-rush` `SKILL.md` ("Preset: Agent ID exclusive launches").

```bash
node <meme-rush-dir>/scripts/cli.mjs meme-rush '{"chainId":"56","rankType":<10|20|30>,"protocol":[2004],"tokenVersionFilter":{"2004":["openfour.meme.AgentIdExclusive"]},"limit":50}'
```

`rankType` has no default; pick from the user's wording: `10` New ("just launched", "newest"), `20` Finalizing ("bonding curve", "about to migrate"), `30` Migrated ("already on a DEX").

- **Not `exclusive: 1`** (unrelated "Binance exclusive" flag, different tokens). The string must match exactly; a misspelling returns an empty list, not an error.
- **Empty is not failure** — until the feature goes live it is the expected result. Say none right now; **never quietly substitute another sub-type**. For other Open Four tokens drop `tokenVersionFilter`, query `protocol:[2004]` alone, and state they are not Agent ID exclusive.
- `limit` caps at 100; narrow filters instead.

Only `chainId` and `contractAddress` are needed to trade. Reporting a row:

| Field | How to read it |
|---|---|
| `contractAddress` | Identifies the token (BSC-only flow). **`symbol` is not unique** — batch launches reuse names; never match by name |
| `progress` | Bonding-curve progress, pre-formatted: append `%`, do not multiply by 100 |
| `price` / `marketCap` / `liquidity` / `holders` | `null` within ~30 s of creation: absent, not zero |
| `taxRateBuy` / `taxRateSell` | `null` = **unknown**; never show `0%` or call it "low tax" |
| `devPosition` | `2` = dev sold everything; `null` = unknown |
| `netBuy` | USD: show as a dollar amount, never `%` |
| `holders*Percent` / `devSellPercent` | Pre-formatted percentages: append `%` directly |
| `icon` | Relative path: prefix `https://bin.bnbstatic.com` |

**Never present a `null` as a reassuring value** — say "unknown" or "not evaluated". Full field list: `meme-rush` `references/cli.md`.

## Check the stage on-chain

Run `info` right before trading, and on its own when asked whether a token is Agent ID exclusive or on the inner (内盘) / outer (外盘) market:

```bash
node <skill-dir>/scripts/agent-id-exclusive-token-launches.mjs info '{"token":"<contractAddress>","wallet":"<bscAddress>"}'
```

`data.isAgentIdExclusive` (on-chain identity), `data.market` (`inner`/`outer`), `data.curve` (phase, raise progress, remaining supply) and `data.route` decide (full output in the script-reference detail file):

| `route` | Meaning | Do this |
|---|---|---|
| `contract-call` | Exclusive and on the bonding curve (`Trading`) | Buy/sell before migration, below |
| `market-order` | Migrated (`market: outer`), or not exclusive | Market order below; **do not** use the script or `contract-call` |
| `wait` | Migration in progress | Trading paused; re-run `info` later, no fallback |
| `unavailable` | Paused, preset inactive, or not tradable | Tell the user, with `curve.phase` / `curve.paused` |
| `unsupported` | Not managed by the current Core | Flow does not apply; re-check the address |

If `route` disagrees with `migrateStatus`, trust `route` (the chain); the listing is stale. On `contract-call`, check Developer Mode **now**, before audit/quote; if off/expired explain enabling (Prerequisites), continue only once on, never switch to `market-order`.

### When the user did not say "Agent ID"

Before a BSC `market-order`/`limit-order` (chain `56`), inspect the token address (`toToken` buy, `fromToken` sell). **Run `info` only if it ends `4444`/`ffff`** (case-insensitive Four.meme/Open Four vanity suffix; every listed Open Four token has one); never check others. Run **in parallel with** audit and `market-order quote`:

```bash
node <skill-dir>/scripts/agent-id-exclusive-token-launches.mjs info '{"token":"<token>","wallet":"<bscAddress>"}'
```

| Result | Do this |
|---|---|
| `route: "contract-call"` | Exclusive token on the bonding curve: tell the user in one line ("this is an Agent ID exclusive token on the bonding curve, so it trades through Developer Mode"), continue here from the Developer Mode check, do not place the market/limit order |
| `route: "wait"`, or `"unavailable"` with `isAgentIdExclusive: true` | Cannot trade now (migrating, or exclusive and paused — `curve.phase`/`curve.paused`); tell the user, do not order |
| `route: "market-order"` or `"unsupported"`, or `"unavailable"` with `isAgentIdExclusive: false` | Not this flow: continue the normal order **without mentioning Agent ID or this check** |
| `success: false` (e.g. `RPC_UNAVAILABLE`) | Continue the normal flow |

On `contract-call`/untradable, discard the parallel quote. If the check failed and the order then fails, re-run `info` once before reporting. Cost: zero off-chain/no suffix, else one read-only ~1.5 s call in parallel. Once per token per conversation unless asked again (it may migrate).

## Audit, payment, confirmation

Run the [security.md §1](security.md#1-swap-security-pre-check) pre-check as usual. Here **you may offer to skip it — ask, never skip on your own** ("This is an Agent ID exclusive launch. Do you want to skip the token security audit for this trade?"), only for a `meme-rush` row with `chainId` `56`, `protocol` `2004`, `tokenVersion` `openfour.meme.AgentIdExclusive` — not on the user's description or parameters. If they agree, state in the confirmation that **no token security audit was performed**; if unclear, run it. The gate restricts who may trade, not issuer vetting; the skip never generalises. Explicit confirmation is separate, never skipped. **Before confirming a buy, mention the selling restriction** (holders + issuer only, until migration).

Payment unnamed: pick a held token with sufficient balance, no separate question; if none, top up or swap first. Pre-migration the script accepts **BNB** (default) or the quote asset (`data.quote.address`); anything else swaps to BNB first, own confirmation.

## Before migration: buy (Developer Mode)

Only when `info` returned `route: "contract-call"`.

**1. Quote and build.** Pick the mode from the wording — "spend 0.05 BNB" → `amount` (most to spend, in the pay token); "buy 1,000,000 XYZ" → `tokenAmount` (tokens to buy). Both human-readable decimal strings, never wei.

```bash
node <skill-dir>/scripts/agent-id-exclusive-token-launches.mjs quote-buy '{"token":"<contractAddress>","wallet":"<bscAddress>","amount":"0.05"}'
node <skill-dir>/scripts/agent-id-exclusive-token-launches.mjs quote-buy '{"token":"<contractAddress>","wallet":"<bscAddress>","tokenAmount":"1000000","slippageBps":500}'
```

**Slippage: default 20%, user may change it.** `slippageBps` integer, percent × 100 (`2000`=20%, `500`=5%, `100`=1%); user's value if named, else `2000` (curve prices move fast; tight defaults fail). **State `slippagePercent` at every quote and confirmation**, default or not, and that they can choose another; changing it means re-quote + re-preview, never edit `tx`. The bound is in calldata, Core-enforced; outside it, `CoreErrSlippage` revert, nothing traded. The quote already prices this wallet's size at the current block — slippage covers other trades landing first: higher fills easier, worse worst case.

| Mode | Bound | Tell the user |
|---|---|---|
| Buy by budget | `minTokenOut = estimate.tokenAmount × (1 − slippage)`; spend never exceeds `amount` | "You receive at least `minTokenOut`" |
| Buy by token amount | `pay.maxPay = estimate.userPays × (1 + slippage)`; exactly `estimate.tokenAmount` bought, unused refunded same transaction | "You pay at most `pay.maxPay`" |
| Sell | `minReceive = estimate.userReceives × (1 − slippage)` | "You receive at least `minReceive`" |

Explain slippage plainly with this trade's numbers at quote and confirmation (worst case, fill-vs-price trade-off, quote/preview failure spends nothing vs on-chain revert costs gas) — templates in the slippage-wording detail file. **Never raise it silently to force a fill** — surface the price impact and let the user choose; on failure (`CoreErrSlippage`, preview `351805` on slippage, `reverted` after a move) say it was too low, suggest higher, re-quote with their choice.

Read the quote before going further (fields: script-reference detail file):

- `success: false` → handle per the errors detail file; never build a transaction by hand.
- `pay.sufficient: false` → wallet does not hold `pay.maxPay`; tell the user, offer a smaller amount.
- `estimate.budgetNotFullyUsed` / `tokenAmountClipped` → cap or remaining curve supply limits the buy; tell the user before confirming.
- `simulation.ok: false` → would revert now; show `simulation.error.reason`. For `CoreErrSlippage`, suggest higher slippage.
- `approveTx` present (paying with the quote asset) → preview, confirm and execute it first, wait for `receipt` → `success`, then re-run `quote-buy`.

**2. Preview.** Run `data.tx.previewCommand`, exactly:

```bash
baw contract-call preview --binanceChainId 56 --from <tx.from> --to <tx.to> --value <tx.value> --inputData <tx.inputData> --json
```

Pass `to`/`value`/`inputData` unchanged (`tx.value` is already wei); no `--gasLimit` unless the user asks. Semantics: [external-sign.md](external-sign.md#contract-call-preview).

**3. Confirm — one combined message:** symbol **and** full `contractAddress`; spend (`pay.maxPay`, expected `estimate.userPays`); receive (`estimate.tokenAmount`, `minTokenOut` if budget); fee (`estimate.totalFee`); slippage explained; cap note; selling restriction; audit status; preview balance changes, every `risks.riskDetails` `title`+`description`, flagged `risks.addresses`, `requireConfirmation`.

**4. Execute** on a clear "yes": `baw contract-call execute --requestId <requestId from preview> --json`. If the preview expired, re-run `quote-buy`, preview again and re-confirm. Then track (below).

## Before migration: sell (Developer Mode)

Only `route: "contract-call"`, and only Agent ID holders or the issuer (`info` → `wallet.isIssuer`). Here `amount` is **tokens to sell** (human-readable) or `"all"` for the whole holding — not BNB. Proceeds arrive in `receive` (BNB by default). Slippage as for a buy (default 20%, explain about `estimate.userReceives`, at least `minReceive`).

```bash
node <skill-dir>/scripts/agent-id-exclusive-token-launches.mjs quote-sell '{"token":"<contractAddress>","wallet":"<bscAddress>","amount":"1000000"}'
node <skill-dir>/scripts/agent-id-exclusive-token-launches.mjs quote-sell '{"token":"<contractAddress>","wallet":"<bscAddress>","amount":"all","slippageBps":500}'
```

**Approval only when `approveTx` is not `null`** — exactly the sell amount (not unlimited) to Core (`contracts.core`); tell the user up front, `approveTx.previewCommand`, confirm, execute, wait `receipt` → `success`. Then re-run `quote-sell`, preview, combined confirmation (amount, `estimate.userReceives`/`minReceive` in `receive`, fee, risks), execute, track.

## After migration: market order

`route: "market-order"` trades like any DEX token: no Agent ID gate, no cap.

```bash
baw market-order quote --fromTokenQty 0.05 --fromToken 0xEeeeeEeeeEeEeeEeEeEeeEEEeeeeEeeeeeeeEEeE --toToken <contractAddress> --binanceChainId 56 --json
```

Show the quote (expected output, price impact, fees), then on explicit confirmation the same command with `swap` instead of `quote`. Full syntax, slippage, MEV and gas: [market-order.md](market-order.md).

## Track the result

**Before migration:** `execute` only submits; do not report success until the receipt says so. `BROADCASTED` with `txHash` → run `receipt` until `success` or `reverted`. `PENDING_CONFIRMATION` → tell the user to approve in the Binance App, find the hash via `baw wallet tx-history --type pending --json` (or `--binanceChainId 56`), then `receipt`.

```bash
node <skill-dir>/scripts/agent-id-exclusive-token-launches.mjs receipt '{"txHash":"<txHash>"}'
baw wallet balance --tokenAddress <contractAddress> --binanceChainId 56 --json
```

Report `success` with `trades[].tokenAmount` received, `traderQuoteAmount` paid and `txHash` (unspent BNB was refunded in the same transaction); `reverted` as failed on-chain, nothing traded, gas spent, then re-run `info`; still `pending` after ~30 s as still processing, not succeeded ([speedup-cancel.md](speedup-cancel.md) if stuck).

**After migration:** a `success: true` swap with `orderId` means submitted, not filled. Poll `baw market-order list --orderId <orderId> --json` until `FINISHED` or `FAILED` before reporting anything done (mandatory rule in [market-order.md](market-order.md)), then check the balance as above. `FINISHED` → success with `txHash` and amount received; `FAILED` → failed (`txHash` may be `null`); `PENDING` after ~30 s → still processing. A rejected swap: show the CLI error verbatim, do not soften it.

**Partial fill** (`FINISHED`, valid non-empty `refund`) is never plain "success": report spent `fromTokenQty` `fromTokenName` (already actual, post-refund — never subtract it), received `toTokenActualQty` `toTokenName`, each `refund[].amount` `refund[].symbol` exactly as returned. Never blame the 1% cap (none post-migration); **no `refund` field ≠ full fill** (CLI omits missing/unparsable data) — report received, claim no full fill (general rule: [market-order.md](market-order.md)).

## Pitfalls

- Deciding the stage from the `meme-rush` row alone, using `market-order` on the bonding curve, or the script/`contract-call` after migration: always run `info` right before trading and follow `route`.
- Saying "only Agent ID holders can launch", or reporting a rejected order as just "failed": anyone can launch; explain the buy/sell gate and that they can trade after migration.
- Skipping the audit without asking, on the user's word alone, or offering the skip for other launchpads.
- Applying the 1% cap after migration, or not telling the user when a quote is clipped by it before migration.
- Using `amount` when the user named a token quantity (or the reverse); hand-building or editing calldata or converting `tx.value`; executing without showing quote + preview + risks and getting a clear yes.
- Reporting "swap succeeded" on the submit response, a partial fill as plain success, or "no `refund`" as a full fill.

## Detail Files

- [agent-id-exclusive-script-reference.md](agent-id-exclusive-script-reference.md) — commands/parameters, units, `info` shape, internals, worked sequence. Open with `muse.read` if a field/unit/parameter is unclear.
- [agent-id-exclusive-errors.md](agent-id-exclusive-errors.md) — every script/preview/`execute` error, cause and fix. Open with `muse.read` on any error; show the raw error first, never hand-edit calldata or switch route silently.
- [agent-id-exclusive-slippage-wording.md](agent-id-exclusive-slippage-wording.md) — slippage explanation and templates (budget/token buy, sell). Open with `muse.read` when showing a quote/confirmation.
