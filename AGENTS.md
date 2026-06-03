# AGENTS.md

## Cursor Cloud specific instructions

### What this repo is

Python 3.12 MCP server (`mcp_server.py`) for ResumeUp.ai resume tailoring and optional LinkedIn Easy Apply automation. See `README.md` for tool reference and workflows.

### One-time VM prerequisites (not in update script)

On minimal Ubuntu images, `python3 -m venv` fails until the venv package is installed:

```bash
sudo apt-get update && sudo apt-get install -y python3.12-venv
```

After creating the venv and `pip install -r requirements.txt`, install the browser once:

```bash
source venv/bin/activate
playwright install chromium
```

Copy config: `cp .env.example .env` and set `RESUMEUP_EMAIL` / `RESUMEUP_PASSWORD` for live ResumeUp flows. LinkedIn tools additionally need `PROFILE_SKILLS` and optionally `LINKEDIN_*` (manual login works with `RESUMEUP_HEADLESS=false`).

### Daily commands (activate venv first)

```bash
source /workspace/venv/bin/activate
```

| Task | Command |
|------|---------|
| Unit tests (CI parity) | `pytest tests/ -v --tb=short` |
| Import smoke check | `python -c "import mcp_server, resumeup_tailor, resumeup_workflow, application_orchestrator, linkedin_job_search, application_store, job_matcher"` |
| MCP server (stdio) | `python mcp_server.py` |
| MCP client config snippet | `python start_resumeup_workspace.py --print-config` |
| ResumeUp-only CLI | `python resumeup_tailor.py --resume-file <pdf> --job-desc-file examples/jobDesc.txt` |

There is no separate linter in CI; `pytest` is the primary quality gate.

### Running the MCP server

The server uses **stdio** transport (not HTTP on `MCP_PORT`). Start with `python mcp_server.py` and attach an MCP client using the JSON from `start_resumeup_workspace.py --print-config`.

Browser-backed tools (`start_browser_session`, `tailor_and_download`, LinkedIn tools) need Playwright Chromium and external sites. `parse_job_description` and store/matcher tests do not.

### Gotchas

- **Headless in cloud VMs**: Set `RESUMEUP_HEADLESS=true` when no display is available; use credentials in `.env` or expect manual login flows to fail without a visible browser.
- **Playwright browsers** are not reinstalled by the update script; rerun `playwright install chromium` only after Playwright upgrades or a clean cache wipe.
- **Persistent data**: `~/.resumeup_automation/`, `~/.linkedin_automation/`, and `APPLICATIONS_OUTPUT_DIR` (default under home) hold sessions and the application queue.
- **Full E2E** against ResumeUp.ai or LinkedIn requires live credentials and is intentionally not run in CI.
