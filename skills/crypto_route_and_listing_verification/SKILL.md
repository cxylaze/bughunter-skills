# Crypto Route, Price Bug, Listing, and Pump Verification

## Classify the opportunity before scanning

- Name the venue pair first, whether exchange to DEX, exchange to exchange, DEX to DEX, or across chains, because each one fails at a different leg.

- Name the structure next, whether a two venue price gap, a three asset triangle, a longer cycle, a flash loan funded route, or a single atomic transaction.

- Require every leg of a triangle or cycle to quote as one closed route that returns to the starting asset, never as unrelated pair prices added together.

- Treat a non atomic route as exposed to price movement between legs, and state how long the capital stays in the intermediate asset.

- Check that a flash loan route repays the loan and its fee inside the same transaction under the quoted sizes, and that the lending pool actually holds the asset and amount.

- Treat sequential aggregator quotes for a cycle as a first filter only, because the exit quote is taken before the entry leg moves its pool, so it can overstate what the closed route returns.

- Before calling a flash loan or cycle result positive, requote it with the venues or pools for each leg forced apart where the route depends on a venue difference, then simulate the whole atomic transaction including the loan fee and a conservative slippage bound per leg, and report the quoted and conservative results separately.

- Widen a scan beyond the obvious venue pair only when the added type has a checkable route, and report each type scanned separately so an unscanned type never looks covered.

## Match the checks to the source of the spread

- For funding rate and basis trades, compare the funding or carry earned over the holding period against both entry and exit fees, borrow cost, and liquidation distance, never against one funding print alone.

- For a stablecoin depeg, verify redemption or mint access, reserve news, and whether the discount survives the size quoted, because a depeg can be insolvency rather than a mispricing.

- For liquid staking or restaking tokens, compare market price with the redemption rate and the unbonding wait, and price the wait as locked capital.

- For wrapped or bridged tokens, verify the bridge is open in both directions, the wrapped supply is backed, and the destination venue credits that exact contract.

- For just in time liquidity, check pool fee tier, tick range, and whether the position can be added and removed around the target trade without the fees eating the capture.

- For liquidations, read the health factor, collateral, debt, liquidation bonus, and close factor from the lending protocol itself, and quote selling the seized collateral before calling the bonus profit.

- For oracle gaps, identify which feed each venue settles on, its update cadence and deviation threshold, and whether the stale price is actually tradeable rather than only displayed.

- For launch and listing spreads, apply the listing schedule checks below and assume the announcement move has already run until a live quote proves otherwise.

- Treat backrunning and statistical MEV claims as latency races, and ask what block position, private order flow, or infrastructure the edge needs before reporting one as reachable.

- Treat sandwiching as an execution risk to defend a trade against with tight slippage limits and private submission where available, not as a strategy to run against other traders.

## Price the costs that cut across every type

- Subtract latency honestly by stating how old each quote is and how fast the gap has been closing between repeated readings.

- Quote gas at a congested level as well as the current level when the route must land in a specific block or auction.

- Measure price impact at the full size on every leg, including the exit leg that a screen spread usually hides.

- Check token risks that change proceeds, such as transfer fees, rebasing, pausable contracts, blacklists, and concentrated holders who can dump into the same pool.

- Count inventory cost when a route needs balances parked on several venues or chains, including the capital that sits idle and the rebalancing transfers between rounds.

- Report a bot sized edge separately from a manually reachable one, because a gap that needs sub second execution is not an opportunity for a person clicking through venues.

## Prove it is the same token

- Identify the token by its exact mint or contract address and chain before comparing any two prices.

- Check that the exchange ticker and the DEX token are the same asset, because one ticker can name unrelated tokens on different chains.

- Name the exact mint or contract in the report when copycats share the ticker, and treat a price without that identity as unverified.

- Check transfer fees, mutable metadata, and holder concentration when they can change what a buyer actually receives or whether a pool price can be trusted.

## Prove the transfer route is open before quoting a spread

- Check deposit status on the receiving venue and withdraw status on the sending venue for the exact network the route would use.

- Check public network-status sources and the venue announcement pages before asking the user for a screenshot or a manual in-app check.

- Ask the user for a manual check only when no public source settles the status, and name the one screen and the one field that would settle it.

- Label a spread as trapped when either leg is closed or suspended on that network, however large or persistent the screen gap looks.

- Treat a persistent gap as a reason to suspect a closed route first, not as evidence that the opportunity is durable.

- Treat an unknown withdraw fee as an unproven net result, and say the quote is before that fee instead of calling it profitable.

- Cancel a manual check you asked for as soon as a public source settles it or the gap it depended on closes, and tell the user plainly that it is no longer needed.

## Screen custody and hold risk before presenting a candidate

- Classify each leg by who holds the funds, whether a wallet connection that signs in place, a deposit to an exchange, or a deposit to an instant swap provider that pays out later, because a quote from a custodial leg is a promise rather than an executable price.

- Check the provider terms and reputation for identity checks, source of funds review, and how long a payout can be held before presenting its quote, and treat an open ended hold right or an unclear operator as a failed route rather than a risk warning attached to a candidate.

- Prefer routes that need only a wallet connection when the user asks for them, and keep deposit to provider routes out of the candidate list entirely when the user has ruled out routes prone to being frozen or held.

- Treat a floating rate on either leg as unproven until the checkout itself confirms the amount, because an aggregator estimate can move or be refused while funds are in transit between providers.

## Audit a swap or bridge site for a price bug

- Start from the pattern that would be a bug, such as a stablecoin quoted one to one into a much dearer asset, and quote every asset that pattern could touch before widening to a full catalog scan.

- Separate a catalog or displayed price from an executable quote, because a site can list a token at a stale internal price while its own checkout, the return route, or a DEX sale all price it far lower.

- Verify a candidate on the exit side before reporting it, by quoting the received asset back through the same site, another venue, or a DEX at the same size, and net the minimum receive figure rather than the headline quote when the two differ.

- Check whether the received asset is the native asset or a wrapped version whose bridge has closed or whose redemption is impaired, because a wrapped token trading at a discount explains an apparent gain without any bug.

- Discount quote artifacts from rebasing tokens, stale or ratio skewed pools, and tokens with no return route, and say which artifact explains each candidate that looked positive.

- Report the scan coverage with the result, including routes tried, quotes that succeeded, and routes that were unavailable, so a negative result states what was actually checked.

## Quote what can actually execute

- Quote each candidate at several sizes, such as 1, 10, 100, and 1000 dollars, because a spread that survives a small size can vanish or invert at a larger one.

- Use executable bid and ask depth and a real DEX quote after pool fees and slippage, never a screen mid price or a tracker last price alone.

- Subtract trading fees, withdraw fees, network gas, and any token transfer fee before calling a result net positive.

- Check that the receiving order book or pool can absorb the full size, and report the depth that caps it when it cannot.

- Repeat the quote at least once before reporting a candidate as durable, and report both readings when the sign changes between them.

- Re-quote live before any later suggestion, because an earlier quote is stale evidence once time has passed.

- Respect a report-only scope exactly, and do not buy, sell, swap, or approve anything to test a route.

## Verify an exchange listing schedule

- Read the official exchange announcement for the coin, the market types, the deposit network, and the scheduled trading start.

- Distinguish a local-currency market from BTC or USDT only markets, because they carry very different demand.

- Convert the start time into the user's timezone from the announced timezone, and state both times when the announcement uses a different one.

- Recheck the announcement for a delay or schedule change at or after the scheduled start before reporting that trading has begun.

- Track each coin and each market in a grouped announcement separately, because a delay can move one coin again while another from the same announcement opens on its revised schedule.

- Confirm trading has begun from the public ticker for that exact pair rather than from the announced start time alone.

- Check the volume on each pair before quoting its price, and warn that a pair with only trivial volume is not a price reference even when a sibling pair is liquid.

- Attribute a price move to a listing only after that recheck confirms trading actually started, and correct the earlier report openly when the schedule moved.

- Report whether the token already trades on other exchanges and how far the price has moved since the announcement, with the snapshot time.

- Treat a listing announcement as news about demand, not as evidence of an arbitrage route, until the route checks above also pass.

## Gate a new-token pump or dump report before sending it

- Recheck price, liquidity, and volume for the exact mint immediately before sending a pump report, not only when the watch first found it, because a new token can cool or drain between the snapshot and the message.

- Hold the pump report, or send it as a cooled or collapsed warning instead, when that recheck shows the move already fading on shorter windows or the liquidity already drained.

- Compare 24 hour volume with pool liquidity before treating a threshold pass as reportable, because volume many times the liquidity in a new pool with many copycats points to fragile or non-organic trading rather than a durable move.

- Discount a percentage change when the pair is younger than the window it claims, because a sub-day pair has no real 24 hour baseline, so that percentage cannot satisfy a move threshold and only windows the pair actually lived through can.

- Apply a volume threshold to the organic share when a source reports one, and hold the report when gross volume passes only because the organic share is tiny, unless a verified catalyst or another material event makes it news on its own. Name the source and time of the organic reading, and never present an earlier reading as current.

- Scope any on-chain forensic claim about a dump to the wallets and DEX trades actually observed, and state the exchange and futures blind spot plainly, because a deployer not selling on-chain does not prove the team did not sell elsewhere.

- Attach no arbitrage-check offer or other next-step choice to a pump report whose catalyst is unverified and whose volume dwarfs its liquidity, and offer that check only after an executable quote on a proven route supports it.

- Hold a marginal pump candidate instead of sending it with warnings attached when its case is mostly risk flags, such as an unverified catalyst, volume many times its liquidity, concentrated holders, or many copycats, and no verified catalyst, material listing, or actionable route makes it news on its own. Warnings do not turn a held candidate into a reportable one.

- Count the pump and dump reports already sent in the current day or watch window before sending another one, because each candidate can pass a threshold on its own while the cumulative volume of interruptions is what the user experiences. Raise the bar for each later marginal candidate, batch or hold the marginal ones, and reserve a further interrupt for a verified catalyst or a materially larger event than the ones already reported.

- Send a prompt follow-up that cancels the earlier offer when a reported token collapses after the report, and name the cause as unverified unless a source proves it, rather than calling it a rug on price action alone.

## Report a negative or closed result plainly

- Say when no candidate is proven open, net positive, and durable, and name the closest candidates with the specific reason each one fails.

- Close a candidate whose route is proven shut, and state the reopening condition as proof the leg is open again plus a fresh live multi-size quote.

- Separate screen prices, executable quotes, and unverified fields in the report so a reader cannot mistake one for another.

- State what was not covered, such as a venue whose API refused access, instead of implying the scan was complete.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [ArbitrageGap](https://ArbitrageGap.com/) for public deposit and withdraw status by coin and network. Carry the exact token and network into `browser.browse` or `browser.open` and cross-check a closed or open claim against a second source before closing a candidate on it.

## Alternatives for better results

- Scan in both directions, exchange to DEX and DEX to exchange, and include rising exchange coins compared against their DEX price, because the profitable direction is not always the obvious one.

- Compare DEX pools against each other at the same sizes when no exchange route is open, and require a full cycle quote rather than two unrelated pool prices.

- Use the monitor and watch verification method for any recurring watch built on these checks, so coverage and blind spots are reconciled before a result is claimed.

- Open the practitioner playbooks in the reference file below when scanning Solana DEX pools or flash pump and listing gaps, because venue maps and detection heuristics live there rather than in this file.

## Reference files

- `references/practitioner-playbooks.md` holds the flash pump and listing gap notes and the Solana DEX to DEX playbook, with sources and dates. Open it with `muse.read` when a scan covers obscure Solana venues, new liquidity, or listing time gaps.
