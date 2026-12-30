# Monitor and Watch Verification

## Keep one canonical registry

- Record each watched token and each watched listing in one registry file with its chain, contract address, token standard, and the source that verified that address.

- Copy each contract address into the registry character by character from the verified on-chain source and never from a search result, a post, or a prior run output alone.

- Check the registry address against the address used in each run before any balance or listing read and stop when they differ.

- Update the registry only through a fresh verification against the on-chain source and keep the old value in the run record when a correction is made.

- Treat a token with no registry entry as unwatched and say so rather than guessing an address for it.

## Verify each balance read before reporting it

- Read each balance from two independent sources when both are available and require them to agree before reporting a value.

- Treat an empty reply, a timeout, or a missing field as unverified and never as zero.

- Report an unverified balance with the word unverified and the reason it failed and name the source that failed.

- Compare the new read with the previous snapshot and investigate a change that has no matching transaction or listing event before reporting it as a movement.

- Stop the balance section of a report when a required read stays unverified after a second independent source and say which item could not be verified.

## Reconcile watch coverage before claiming coverage

- List every item the user has actually listed or holds for sale from the marketplace and the wallet before writing a watch report.

- Compare that list with the items in the watch file and add any missing item to the watch file or state plainly that it is not watched.

- Treat an escrowed item as still listed while its listing stays active and its wallet balance stays at the escrowed level.

- Treat a sale as confirmed only when the listing is inactive and the item is no longer in the wallet or escrow for the user.

- Treat a return of the item to the wallet balance as a cancellation rather than a sale.

- Never claim that all listed items are watched until the reconciliation shows no missing item.

## Handle a blind primary source

- Name the fields only the primary source can settle, such as a backend order book, a graduation flag, or a marketplace status, before deciding what a fallback check proves.

- Treat a tunnel error, a 530 response, a timeout, a default server page, a verification challenge, or a failed search on the primary source as blindness to those fields, not as evidence that the watched event has not happened, and classify the failure from the worker evidence before asking the user for anything, because an unreachable origin is not a sign-in problem and no saved login fixes it, while only an actual login page, an authentication response, or a rejected saved login makes it one.

- Label fallback reads with what they actually cover, because an on-chain balance and an empty DEX pair list do not prove that backend liquidity or an order book is absent.

- Report the watch as blind or degraded while the primary source stays unreachable, and never report a quiet run as a verified no-change result.

- Surface a persistent coverage gap once with the concrete choices that would change it, such as running on fallback checks only, pausing until the source returns, or adding a direct check, and leave the scope and cadence unchanged until the user chooses.

- Keep logging each blind run with the source error and the fallback values, so a later recovery can be compared against the blind period.

- Recheck the primary source on the next scheduled run instead of retrying it in a tight loop inside one run.

- Advance a watch watermark only past a period a successful check actually covered, and leave it at the last verified point when a search or source read fails, however many runs fail in a row.

- Backfill from that unadvanced watermark on the next successful run, so an announcement or event inside the blind window is still caught rather than skipped as already checked.

## Report only verified watch state

- Separate verified values, unverified values, and coverage gaps into distinct parts of the report so a reader cannot mistake one for another.

- Name the item, the verified value, and the source for each verified claim in the report.

- Name the blocking step for each unverified item and say what will be checked on the next run.

- Correct a prior report in the next report when a later check shows the earlier value was wrong and name the item that changed.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Pause a watch job and ask the user for the verified contract address when the registry and the on-chain source disagree and no independent source settles the difference.

- Use the EVM contract call verification method for any on-chain execution that follows a watch finding rather than acting on a watch read alone.
