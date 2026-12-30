# Custom Connector Token 404 Diagnosis

This amendment applies when a custom connector credential sits in the URL path, as bot tokens do, or when the first harmless read returns 404. It corrects the shipped custom connector setup method for that case and leaves the rest of that method unchanged.

## Match the placement to the helper before entry

- Write the exact URL shape the helper will call, with a placeholder where the credential goes, and register a placement that describes that same shape.

- Decide once whether the method suffix belongs in the registered placement or is appended by the helper, and never register one shape while the helper calls another, because a duplicated or missing method segment reads as a provider 404.

- Search for existing connectors for the same service before registering another one, and keep one canonical provider for the setup.

- Name that provider in every secure link message, and check the helper uses the same provider identity as the card the user fills, because near identical duplicates make a correct entry land in the wrong connection.

## Diagnose a 404 before blaming the token

- Make the helper surface the status and the provider error description or message field when the provider returns one, never the token or the credential-bearing URL, and read that body instead of reporting the status code alone.

- Check that the request actually carried the substituted credential, went to the registered host, and used the URL shape the placement describes.

- Check whether the secure entry was saved and for which provider before concluding the token is invalid, revoked, or incompletely copied.

- Change one variable per retry, such as the placement shape, the provider identity, or a freshly rotated token, and state which variable changed.

- Never reissue an identical secure link after the user reports entry done and the same 404 returns, without first saying what your checks ruled out and what is different this time.

- Rotate a token pasted in chat once through the provider, then take the replacement only through the secure link, and do not loop rotation when the diagnosis points at placement or provider mismatch.

## Guide the entry to completion

- Give one complete step at a time, covering what you already verified, the exact action for the user, where to do it, and what the success screen or result looks like.

- Do the checks you can do yourself before asking the user anything, and never ask again for a purpose or detail the user already gave.

- Report a failed check in full sentences with the ranked causes and the next check you are running, not as a bare status fragment.

- Prove access with a harmless identity read and report the identity it returns, and claim nothing about replying, joining a group, or other operations until that read succeeds.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Test the helper URL construction locally with a placeholder credential and a stubbed response, so shape errors surface before the user enters a real token.
