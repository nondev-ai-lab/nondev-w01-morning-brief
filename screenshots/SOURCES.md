# Screenshot sources and privacy edits

Originals stay untouched in `downloads/2026-12-23-w01-test/`.
Only crops / masks below were made for this GitHub package (2026-12-25).

| File here | Original (downloads/2026-12-23-w01-test/) | Edit |
|---|---|---|
| `01-n8n-canvas.png` | `w01-gemini-5line-success-canvas-2026-12-24-062129.png` | Crop: top bar (rows 0–55: trial strip) and bottom account row (rows 845–889: account display name) removed → 1920×790. |
| `02-n8n-execution-succeeded.png` | `w01-gemini-5line-execution-4-succeeded-2026-12-24-062221.png` | Same top/bottom crop (→1920×790) + white mask (x 826–1012, y 161–198 in the original) over the "Started by <name>" text in the status line. |
| `03-gemini-output.png` | `w01-gemini-node-output-5lines-2026-12-24-062245.png` | Crop: top trial strip (rows 0–55) → 1920×834. Shows the test account's credential label (no key) and the 5-line output. |

Not used for the public repo:

- `w01-gemini-5line-slack-n8n-test-result-2026-12-24-062158.png` — shows the Slack workspace name, internal channel list and an email address; kept private as evidence only.
- Credential / password / OAuth screens (`01-slack-oauth-consent.png`, `02-google-account-chooser.png`, `w01-google-nondev-password-page-*.png`, `w01-gemini-credential-screen-ready-*.png`, `w01-credentials-after-gemini-created-*.png`, `w01-*-connected-*.png`) — never publish.
