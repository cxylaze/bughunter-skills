# Browser Wallet Listing Verification

## Verify the session in the same tab

- Check the page itself for a connected address before you start a listing step.

- Compare that address character by character with the owner address for the token.

- Stop when the page shows a connect button or no address, even when the user says the wallet is connected elsewhere.

- Treat a wallet connection as tied to that tab and that device, so a connection made in another tab or on another device does not count for this tab.

- Scan only the QR code shown in the current tab, and do not reload the page after the scan, because a reload can return the page to the unconnected state.

- Ask the user to confirm that the same tab now shows the connected address, before you move to the price or signature step.

## Sign an off-chain order without repeating a rejected format

- Preview an off-chain order first and read maker, token identifier, price, nonce, counter and expiry from the preview.

- Compare each preview field with the intended order before you execute, and rebuild the preview when any field differs.

- Stop retrying a raw typed data format after the wallet rejects it, and try the versioned wrapper preview only once for that order.

- Check the Secure Auto Sign setting before you execute a message signature, because a successful preview does not prove that execution is enabled.

- Tell the user the exact setting to enable and wait for confirmation that it is on, instead of executing the same preview again while it is off.

- When a service returns a signature and a separate recovery value, combine them into the 65 byte form the service expects, using the conversion the service accepted, such as recovery 00 becoming v 1b.

- Stop after a second identical external rejection, such as a 403 with code 1010, and report the block instead of repeating the same request.

## Report only what the listing check confirms

- Treat a price change from the user as a pending instruction while no listing exists, and say that it is pending rather than applied.

- Keep only the latest price as the pending price, and do not describe an earlier price as still active.

- Report a listing as made only after the marketplace listing check shows the token with that price.

- When the listing check still shows no listing, report that no listing exists at any price, and name the blocking step.

- Check the listing again after a successful signature submission, because a signature alone does not prove the marketplace accepted the order.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Freeze the price instruction until the session is verified, rather than accepting rapid price changes during a pending browser task.

- Use an on-chain listing route when the marketplace offers one, and verify the resulting listing with the EVM contract call verification method.
