# Reference Site and Bot Rebuild

## Verify the reference before describing it

- Inspect the reference site itself before naming its concept, features, or visual style to the user.

- Never infer the concept from the domain name, the season, or a similar sounding product, because a name that suggests one idea can belong to a different flow entirely.

- Treat an unreachable reference as unverified rather than absent, and check its indexed pages and search snippets for the core flow while the live site stays down.

- Separate what indexed evidence proves, such as page titles and descriptions, from what it cannot prove, such as form fields, layout, checkout, wallet connection, or account rules.

- Correct an earlier guessed description plainly as soon as better evidence arrives, and redirect the build to the verified core before presenting any result.

- Build an original version inspired by the verified core when the reference stays unreachable, and say which parts are your own design rather than copied behaviour.

- Ask the user for a screenshot, a recording, or an alternative address only when the core flow itself cannot be settled from available evidence.

## Settle sharing and data before building

- Decide who must open the result before choosing the build type, because a public link for anyone and shared data saved across visitors can require different kinds of site.

- Treat an explore page, a public community, or strangers contributing content as a signal to ask about public sharing before the first build, not after delivery.

- Present the tradeoff in one concrete choice when both cannot hold at once, such as a shared version opened inside Muse with sharing by code, or a public link version where each visitor keeps separate local data and shares by copied code or text.

- Settle whether accounts, wallet connection, payments, or on-chain actions must really work, or whether the first version is a preview with sample data, and label sample data and unbuilt actions as such in the result.

- Settle who can see each record before building, so private records stay out of public lists and editing or deleting a record requires its owner key or account.

- State where money goes when payments appear in the flow, and warn visitors to verify payment details when the site only displays instructions and does not process payment.

## Settle real integrations before building their gates

- Name every external integration the flow depends on, such as social sign in, wallet connection, a payment provider, or a chain RPC, and settle whose account and credentials it runs under before building a gate on top of it.

- Ask for the public identifier an integration needs, such as an OAuth client ID, before claiming the sign in works, and never ask for the matching secret, API key, or password in chat.

- Label a typed handle, a pasted address, or a locally stored name as unverified entry rather than a connection, because presenting it as connect account behaviour sets an expectation the build cannot meet.

- Test wallet connection in the browser context visitors will actually open, including an in app browser with no injected wallet, and provide a WalletConnect style fallback or clear open in wallet browser guidance when no wallet is found.

- State plainly which amounts a payment flow cannot hide, such as the amount in the visitor wallet confirmation popup, even when the page itself keeps the price out of view.

## Keep one spec ledger for a detailed build

- Write the spec down as one ledger before editing a build the user has specified in detail, whether a site or a chat bot. List each panel or page, each flow, and who acts at each step.

- State the direction of every identifier, payment, and proof in that ledger. A buy flow that asks the customer for their exchange identifier and payment proof is the opposite of a sell flow that shows the owner identifier and asks for sending proof, and merging or swapping them breaks both.

- Keep two explicit lists beside the flows. One names what the user deleted and must never reappear without their approval, such as stock text, premium or stars panels, chain labels, or a maximum limit. The other names wanted flows a cleanup must never delete, such as a transfer exchange route or a payment method choice.

- Treat a reference as subordinate to those lists. Copying a reference layout or panel set never reintroduces a deleted item the reference happens to show, and the latest reference the user names supersedes earlier ones for layout while the deletion and wanted lists carry over unchanged.

- Separate public and private surfaces in the ledger. Customer facing copy addresses customers, never the owner by the owner's form of address, and owner approval, order reports, and approve or reject controls belong on the private surface the user named, not in the public bot or page.

- Read the ledger back as one checklist and get the user's confirmation before a rebuild or a broad edit when they ask for that check or the spec has grown through many small corrections. Fragment echoes of each correction are not a spec, and they are how deletions get lost.

## Build the core flow with an original identity

- Give the rebuild its own name, text, and artwork while keeping the verified core flow the user asked for.

- Cover the full loop a visitor needs, such as creating a record, sharing it, finding it again, opening its detail, and acting on it, rather than only a landing page that resembles the reference.

- Start shared data empty unless the user asks for seed content, and label any example records as examples wherever they appear.

- Use random share codes and a separate owner key when records are shared without accounts, so a public code never grants editing rights.

## Verify end to end and report honestly

- Probe the main flow through its final submit step, such as creating a record, receiving its share code, opening it from that code, and completing the visitor action on its detail page.

- Report a step as unverified when the probe stops before it, for example when a form preview changed correctly but the submit that generates a share code was never completed, and never present that step as working.

- Check the result on a phone sized screen as well as desktop, and confirm audit findings such as private records leaking into public lists or unescaped imported text are fixed before delivery.

- Probe the version the user will open rather than only the builder preview, including language toggles and connect buttons, because a stale published version can still show the old language and old flow after an edit lands. Tell the user when the public link still serves an older build until it is synced or republished.

- Deliver the link or card in the same message that announces the result, and restate the data limit that follows from the chosen build type, such as data not being shared between public visitors.

- Verify a chat bot panel by panel on the live bot before claiming an edit landed. Open each named panel, read its exact text and buttons, and check the deletion list and wanted list against what is actually shown. A worker report, a restart, or your own one line confirmation is not verification, and a user screenshot showing the old panel outranks any of them.

- Change one panel or flow at a time when corrections are repeating, then show the exact verified panel text before moving on. When a deleted item reappears, name the panel it reappeared on and remove it at its source, such as a reference panel set or a second running instance, instead of repeating that it is deleted.

- Run exactly one poller or instance per bot token. A gateway adapter and a standalone bot polling the same token conflict and serve stale menus in turns, so disable the unused adapter, verify a single instance is answering, and test a fresh start command because a restart can expire open sessions and leave users on a dead flow.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Build both a shared version and a public link version only after the user chooses that split, and name each version for its data behaviour so the two are never confused.

- Revisit the reference once it loads again and compare the rebuild against its real flow, then adjust only the differences the user still wants.
