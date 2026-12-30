# EVM Contract Call Verification

## Decode the calldata before execution

- Strip the leading 0x from the calldata and split the remainder into the 8 character function selector followed by one 64 character word for each argument.

- Count every word and stop when any word is not exactly 64 characters or when the total length does not match the selector plus 64 characters per argument.

- Decode each numeric word as a big-endian unsigned integer and convert a wei value to the native token by dividing by 1000000000000000000 without rounding.

- Compare the decoded recipient and token identifier and price with the intended values character by character and value by value before execution.

- Treat a preview rendering as a display only and do not execute when the decoded calldata disagrees with that rendering.

- Stop a listing when the decoded price is below the requested price or below the current floor and proceed only after the user explicitly confirms the lower price.

## Check the chain state before execution

- Read the contract state directly from the chain for the values that decide whether the call can succeed.

- Compare the chain supply and minted count and mintable amount with the site display and trust the chain value when they disagree.

- Stop before building a transaction when the chain shows a sold-out supply or a zero mintable amount even when a site still shows availability.

- Treat a preview revert as a chain signal and stop instead of retrying the same calldata.

- Confirm the argument order from the function definition before decoding a call with more than one numeric argument.

## Verify the result on chain after execution

- Wait for transaction confirmation and then read the same contract state variable that the call was meant to change.

- Compare the on-chain value with the intended value in both wei and the native token unit.

- Report a mismatch to the user at once and offer a cancel or correction step before taking any further on-chain action.

- Report success only after the on-chain read matches the intended value and include the transaction hash and the verified on-chain value in the report.

- Keep the decoded calldata and the on-chain read together in the task record so a later check can repeat the comparison.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to confirm a decoded price in both wei and the native token unit when the price has many digits.

- Check the floor from the current on-chain listings before choosing a listing price rather than copying a price from a site display.

- Rebuild the calldata from the function definition when a decoded word fails the length check instead of editing the hex by hand.
