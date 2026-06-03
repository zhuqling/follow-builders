# AGENTS.md

## Cursor Cloud specific instructions

This repository is an **AI agent skill** (Follow Builders digest), not a web app. There is no dev server, Docker stack, or lint/test suite in-repo.

### Services

| Component | Required for digest dev | Notes |
|-----------|-------------------------|--------|
| Node.js 20+ | Yes | CI uses Node 20; Cloud VM has Node 22 |
| `scripts/` npm deps | Yes | Install from repo root via update script |
| Outbound HTTPS | Yes | `prepare-digest.js` fetches feeds and prompts from GitHub raw URLs |
| LLM agent | For full product E2E | Remix step is agent-driven per `SKILL.md` |
| `generate-feed.js` | Maintainer only | Needs `X_BEARER_TOKEN` and `POD2TXT_API_KEY` |

### Commands (from repo root)

```bash
cd scripts && npm install          # dependencies (also VM update script)
cd scripts && node prepare-digest.js   # core pipeline: JSON on stdout
cd scripts && npm run prepare-digest   # same via npm (npm may print extra lines if piped)
cd scripts && node deliver.js --message "..."   # stdout delivery (default)
```

Optional user config: `~/.follow-builders/config.json` and `~/.follow-builders/.env` (Telegram/Resend only).

### Gotchas

- **No lint/test scripts** — validation is running `prepare-digest.js` and checking `status: "ok"` in the JSON output.
- **`prepare-digest.js` always pulls remote feeds** from `raw.githubusercontent.com/zarazhangrui/follow-builders/main/…`, not local `feed-*.json` in the workspace. Local feed files are for committed/published state and CI.
- The JSON may include non-fatal `errors` (e.g. a single podcast transcript 404) while `status` remains `ok`.
- When piping `npm run prepare-digest` into another tool, run `node prepare-digest.js` directly to avoid npm’s stdout banner breaking JSON parsers.
- **`generate-feed.js`** is for maintainers updating feeds; do not expect it to work without secrets.

See `README.md` and `SKILL.md` for the full agent onboarding and digest workflow.
