# Setup offers: treg

Read when a setup branch reaches the treg offer (modal Step 5b, prose 4c) or the existing-key question, or when `--diagnose` prints `treg-disclosure-pending`. The entry, consent, and Research Continuation Override rules in [setup-wizard.md](setup-wizard.md) govern.

**treg offer (modal Step 5b, prose 4c, and the existing-key question).** It follows the ScrapeCreators step whether that key was saved, declined, or failed. If `.env` already has `TREG_API_KEY`, skip the sign-in and ask the existing-key question instead. Offer text, shown before asking: `treg adds LinkedIn posts and people, and Amazon reviews for shopping questions. Sign-in uses your GitHub account. treg then receives your search queries and, on person runs, person names, employers and LinkedIn handles. Calls are billed to your treg team's balance. LinkedIn runs by default, and Amazon runs for shopping questions. LinkedIn search uses ScrapeCreators when you have that key.`
- On yes: if `command -v treg` finds nothing, name treg's published installer script, `https://treg.to/install.sh` (CONFIGURATION.md has the command), and run it only after the user agrees. Run `treg login --github --source last30days` in the foreground (GitHub sign-in in the browser), then store the key and record the answer (the offer is the disclosure):

  ```bash
  "${LAST30DAYS_PYTHON}" -c "import json,pathlib;print(json.loads((pathlib.Path.home()/'.treg/config.json').read_text())['token'])" | "${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/last30days.py" setup --store-key TREG_API_KEY
  "${LAST30DAYS_PYTHON}" "${SKILL_DIR}/scripts/last30days.py" setup --treg-disclosure accepted
  ```

  Run the second command only after the first prints `"persisted": true`. If the login or the store fails, say so and write nothing. Never ask for, paste, or echo the key.
- On skip, no, or no answer: write nothing. A skip is never consent; LinkedIn and Amazon stay opt-in.
- **Existing key.** When `--diagnose` stderr prints `treg-disclosure-pending`, a key from an earlier version has no answer yet. Before research, show the offer text without its sign-in sentence and ask once (a modal question where the host has one, else `(yes / no)`). Yes: `setup --treg-disclosure accepted`. An explicit no: `setup --treg-disclosure declined`, which keeps v4.10 behavior and is never asked again. No answer writes nothing. Research continues either way. Rerun the flag to change the answer.
