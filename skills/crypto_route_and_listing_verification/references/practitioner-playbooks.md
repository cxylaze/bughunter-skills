# Practitioner Playbooks

Detail for the crypto route verification skill. These are practitioner heuristics recorded at the user's request on 2026-12-22, not verified facts. Every candidate still passes the route, custody, quote, and risk checks in `SKILL.md`.

## Flash-pump and listing-gap notes from @0xrendi (recorded 2026-12-22)

Source: https://x.com/0xrendi/status/1888265084822278559 (8 Feb 2025), notes from an Alpha Today Space with GE and @zksrzkshmr.

- Watch for flash pumps on DEX and CEX and compare the same token's price across platforms. Confirm trading is actually open before entering, and beware local-CEX maintenance windows that can block execution mid-trade.

- Gate.io and KuCoin are frequent hunting grounds. On Gate a bought token may not reach the market immediately, and listing-time gaps between DEX and tier-1 CEX can open a spread.

- Exploited or hacked projects and re-deployed tokens on new chains with a dev switch are recurring spread sources. Verify exact contract and whether the old token is redeemable into the new one before quoting.

- Speed decides outcomes: Telegram alert bots, watching developer bridge activity, and large developer liquidity adds (which often, not always, precede a pump) are the early-warning signals. Copy-trading and front-running bots are the competition.

- Size capital for network fees (Solana cheaper than Ethereum) and aim first at recovering capital with minimal risk rather than maximizing the trade.

- Correction by @zksrzkshmr (9 Feb 2025): the post's final "buy low / extreme pumpfun pump" points were answers about the fastest Meteora DLMM fee-farming strategy, not general arbitrage advice.


## Solana DEX-to-DEX playbook from @uyar121 (recorded 2026-12-22)

Source: https://x.com/uyar121/status/2068881426595078235 (22 Jun 2026), X Article "Solana Arbitrage: Dex to Dex".

- Know the full venue map, including obscure DEXes and launchpads: Meteora DLMM/DAMM v2/DAMM v1 legacy/DBC, Pump.fun/PumpSwap, Orca Whirlpool, Raydium AMM/CPMM/CLMM/Launchpad, plus Fluxbeam, Invariant, Byreal, Humidifi, Manifest, Dexlab, Stabble, Solfi, Zerofi, Serum, Phoenix. Obscure venues are where stale pools hide.

- Three structures: internal-DEX arbitrage across versions of one ecosystem (e.g. Meteora DLMM vs DAMM v2), DEX-to-DEX across different venues, and triangle cycles through a third token.

- Hidden Treasure (manual-friendly): scan low/zero-volume tokens and pools with anomalous price or liquidity (e.g. Orca Pools filters), verify the contract on Solscan's Market tab, then simulate a tiny swap (about $1) to measure the real spread before sizing up. A token whose liquidity reads on only one venue may still trade far off-price on another.

- New-liquidity gaps are the biggest but most bot-contested: a NEW pool created at a different ratio than existing liquidity is the root cause of most dislocations. Jupiter often misses optimal routing into ratio-skewed new pools, so route manually on the DEX itself.

- Detect new liquidity via Solscan DeFi activity filtered to Add Liq (random-coded pair names and create/initialize-pool calls signal a new pool), Birdeye Find Trades with Direction = Add liquidity, or Telegram new-liquidity trackers (check the tracker is still updating).

- Buy-and-unstake: LSTs trading below redemption value can be bought and unstaked for SOL. Verify unstake fee, delay, and that redemption is actually open before quoting the spread.

- Buy-and-remove-liquidity: LP tokens sometimes get paired against SOL as a new market. Buying the LP token below its underlying value and removing liquidity can extract the base assets. Verify the LP mint, pool reserves, and remove path first.

- Speed costs money: Jito tips/bribes decide contested fills (one recorded example paid about 2.3 SOL). Manual play favors patient Hidden Treasure scanning over racing MEV bots on new liquidity.
