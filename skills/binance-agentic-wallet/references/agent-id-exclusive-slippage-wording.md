# Agent ID exclusive launches — explaining slippage to the user

Detail for [agent-id-exclusive-token-launches.md](agent-id-exclusive-token-launches.md). Open it when showing a bonding-curve quote or confirmation and you need the exact plain-words explanation.

Explain the slippage in plain words, with this trade's numbers — when showing the quote and again in the confirmation. Cover three things:

1. **What it means here**: the worst case it allows, in tokens or BNB (budget buy: at least `minTokenOut`; token-amount buy: at most `pay.maxPay`; sell: at least `minReceive`).
2. **The trade-off**: a higher slippage fills more easily on a busy curve but allows a worse price; a lower slippage protects the price but fails more often when the price moves.
3. **What a failure costs**: if the quote or the preview fails on slippage, nothing is sent and nothing is spent; if the transaction is already on-chain and then reverts on slippage, nothing is traded but the gas is still paid.

Templates (fill in the real values; translate to the user's language):

- Buy by budget: "Slippage 20% (default). This quote is about `<estimate.tokenAmount>` `<symbol>`; you are guaranteed at least `<minTokenOut>`. If the price moves more than that, the trade fails instead of filling worse. Higher slippage fills more easily but you may get fewer tokens; lower slippage protects the price but fails more often, and a failed on-chain transaction still costs gas. Tell me if you want another value, e.g. 5%."
- Buy by token amount: "Slippage 20% (default). You buy exactly `<estimate.tokenAmount>` `<symbol>`; it should cost about `<estimate.userPays>` BNB and at most `<pay.maxPay>` BNB — anything unused is refunded in the same transaction. …(same trade-off and cost sentences)…"
- Sell: "Slippage 20% (default). You should receive about `<estimate.userReceives>` `<receive>`, and at least `<minReceive>`. …(same trade-off and cost sentences)…"
