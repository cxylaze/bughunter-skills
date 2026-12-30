# Browser Login Handoff

## Prepare the exact tab before asking

- Verify the live tab yourself before you ask the user to act. Confirm the site, the page, and the value already sitting in the identifier field.

- State the identifier choice in one line before any signup. Give the exact address, why an alias is being used when one is, and the inbox where the verification code lands, including spam. Prefer the main inbox the user already monitors unless program policy mandates an alias or a separate dummy identity is required for the test.

- Treat alias forwarding as unproven until a message has actually arrived in that inbox. When a code does not arrive, check spam and the exact spelling of the submitted address, including stray trailing characters, before resending.

- Fill the exact non-secret identifier for the intended account and clear any autofill value for a different account. Fill every other non-secret field yourself too, so the user's only manual step is the password, code, or approval. When the secure card itself requires a username, state the exact username to enter in the asking message.

- Name the account by its role in the task and the identifier the user already knows, together with the site and tab title. Two dummy or work accounts with similar identifiers need that label every time.

- Put the secure entry card in the same message that asks the user to use it. When takeover is the step, name the live browser card in that message and the exact take over button on it.

- Present one secure card at a time, for one site and one account. Queue every other account behind it and issue the next card only after you verify the first session, because cards for different dummy accounts look alike and get filled in the wrong order or used up on the wrong site.

- Verify the card destination matches the exact step before presenting it. Read the site and purpose the card itself names. A card for a hosting dashboard is not a card for a server root password, and a card issued for a provider the user just switched away from is stale. Withdraw or explicitly cancel the stale card and issue the matching one in the asking message, so the user never has to ask what to fill in or fills a secret into the wrong destination.

- Say plainly when a card or takeover control failed to appear and recreate it or change route. Never tell the user a card is ready or to take over and leave them hunting for where.

- Give one user action only, with the exact field, the exact button, what to leave unchanged, and what the success screen looks like. Focus the destination field in the tab before handback when the browser allows it.

## Never make the user transcribe a secret

- Treat the agent browser clipboard as unreachable from the user device. A step that needs a long code, token, or bearer value copied or typed out of the agent tab is a failed design, so reroute before you ask.

- Prefer a value that never leaves the tab. With the user's exact approval for the named operation, create the narrowest scoped and shortest lived token the provider offers, use it inside the same tab or session, then revoke it or let it expire and verify that end state.

- Keep the token value out of chat, reports, memory, and other agents. Report only its scope, expiry, what it was used for, and whether revocation succeeded.

- Move a value between tabs inside the browser yourself when the browser can do it without surfacing the value. Ask the user to paste inside the live browser only when no in-tab route works, with both tabs prepared and the destination field named.

- Decide the secret route before creating the secret. Never create an API key or token in the agent tab and then ask the user to retrieve or copy it into secure entry. Either use and revoke it inside the tab under exact approval, or have the user create it in their own browser and enter it through secure entry.

- Offer secure entry or a connector instead of a manual copy. Never ask for a secret in chat, in halves, or as a screenshot. Never read a key value out of a screenshot the user sent and test that transcription, because one misread character looks exactly like an invalid key. When a key is deleted or exposed, route a newly created key through the secure page in the same message and treat the exposed one as needing rotation.

- Use a code the user independently supplied only for the exact step they authorised, once, without repeating or storing it. Route any repeat need back through secure entry or an in-tab flow.

## Diagnose a failed sign in before any retry

- Read the exact error and the identifier that was actually submitted before you call a password wrong. A substituted autofill account and a wrong password look identical to the user.

- Stop when the identifier field is read-only or locked to a different account. Do not issue a card for the intended account into that tab. Sign out, switch account, or use a fresh profile first, then verify the field shows the exact intended identifier before asking for a password.

- Change one variable per retry, such as the identifier, the account, or the entry route, and say which one changed. Stop on a lockout, rate limit, or attempt warning instead of spending more attempts.

- Hold password reset until the identifier and account are proven right and the user approves the reset. A reset on the wrong account fixes nothing and can lock the right one.

- Confirm the account exists under that exact identifier before you resend a verification email, and resend once. Do not create plus alias or spelling variants of an account without the user choosing that identity first.

- Verify the session yourself after handback by reading the profile, workspace, shop, or account marker in the tab. A user saying done is a signal to check, not proof of the right account. A saved login is not a signed in session, so never report login saved or login done as progress until the session marker confirms it, and report a generic login failure as exactly that rather than as a wrong password.

- Resume the original task once the right session is verified, without re-asking its purpose. Report what you verified and the one next step when anything is still blocked.

- Name the exact stuck point after one failed card, code, or account-switch cycle and pivot to other ready work instead of rotating the same switch or reissuing identical cards. Report what is verified, what is blocked, and which lane moves next, so the user never has to ask what is happening or where it is stuck.

## Guide device, API key, purchase, and runtime handoffs

- Label every handoff message with the site or app, the account role, and the step when several targets or accounts are interleaved. A bare done from the user is ambiguous across lanes, so confirm which labelled step finished before advancing any of them.

- Give an API key step as one complete specification in a single message. Name the account, the exact menu path, the key name, type, scope, and mode to choose, whether this is a new key or the earlier one identified by its label and creation time, and put the secure entry page in that same message. State what a successful test looks like and which failed or superseded key gets revoked. Never send a paste the key instruction without the secure page present, and never identify a key by asking the user to compare its value.

- Diagnose a rejected key before asking for it again. Check the account, key type, scope, mode, and region the test actually used, because re-copying the whole key fixes only a truncated paste and repeats the loop when the type or account is wrong. Change one of those variables, say which, and retest once.

- Separate an existing self hosted instance from a cloud, trial, or paid plan route before any login or plan selection on the user's own device. Name the exact visible label to tap and the lookalike label not to tap, one screen at a time, and verify the next screenshot before giving the following step. Tell the user to stop and send a screenshot at any trial, card, or plan screen instead of choosing, and treat a trial already selected as a blocker whose auto charge and cancellation terms get checked, never as progress toward the self hosted connection.

- Prepare a purchase takeover to the point where only payment is missing. Choose the specification yourself within the budget the user set, fill every non secret field, and stop before the pay action. Put the live browser takeover control in the asking message and name the exact button and amount. A completed task card is not a takeover control, and the user cannot pay from a card that only reports a finished task.

- Prove a connection to an external runtime before claiming you can command it. A gateway process running, an app showing the instance, and your own access to that instance are three different states. Send one small test task through the exact route you claim and report the exact reply back. Until that reply lands, say which of the three states is verified and which is not, instead of saying connected.

- Work through one session with an external runtime, not many. Consolidate the task into one small prompt with the spec, limits, and expected reply shape, wait for its result, and report elapsed time and cost or token use when the runtime shows it. Opening session after session and sending request after request makes the runtime slower, dearer, and harder for the user to follow, and a slow reply is a reason to shrink the prompt, not to spawn parallel sessions.

- Stop means stop for that runtime. When the user says stop all sessions, use one session only, disconnect, or reset, carry it out and verify each piece separately, such as sessions ended, gateway stopped and disabled, skills reset with any backup named, and your own access key removed. Then state plainly what still works for the user alone, such as their app access, the model account, and any standalone service that never depended on the gateway. Reconnect only on a fresh command with the user re-adding your access, and never claim a connection that a disconnect removed.

- Give an external agent a dummy login only through a screen the user controls. A virtual display the agent drives is not a takeover screen until the user can actually see and control it, so verify that view before claiming it. The user types the dummy password there themselves. Never send a password, session token, or API key to the external agent, its model provider, or chat to make it able to log in, and keep unsubmitted evidence out of that route too.

## Available connectors

- [1Password](/opt/hatch/connectors/onepassword/CONNECTOR.md) for choosing a saved login to sign in with in the browser instead of a manual password step.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Replace the password step with the provider OAuth, device code, or passkey flow when one exists, since approval in the tab removes both transcription and identifier drift.

- Split two accounts across separate browser profiles or windows when a site keeps substituting one account for the other, and label each window by account role before any sign in.

