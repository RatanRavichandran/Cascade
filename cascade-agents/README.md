# Cascade agents

This optional Python service runs the Band agents that handle Ripple Analysis. Each room gets repository context from the Cascade dashboard API.

## Configure and run

1. Install Python 3.12 and uv.
2. Register ten External Agents in Band using the display names below.
3. From this directory, copy `.env.example` to `.env` and set `OPENAI_API_KEY` and `CASCADE_API_BASE`. For local development, use `http://localhost:3000`.
4. Copy `agent_config.example.yaml` to `agent_config.yaml`. Enter each registered agent's UUID and API key.
5. In the dashboard's `.env.local`, configure GitHub sign-in and the Band variables below. Restart the dashboard after editing its environment.

| Band display name | YAML key | Dashboard environment variable |
| --- | --- | --- |
| Orchestrator | `orchestrator` | `BAND_ORCHESTRATOR_KEY` (API key) |
| Facilitator | `facilitator` | `BAND_FACILITATOR_ID` |
| Ripple Analyst | `ripple_analyst` | `BAND_RIPPLE_ANALYST_ID` |
| Test Debugger | `test_debugger` | `BAND_TEST_DEBUGGER_ID` |
| Change Intake | `change_intake` | `BAND_CHANGE_INTAKE_ID` |
| Requirement & Spec | `requirement_spec` | `BAND_REQUIREMENT_SPEC_ID` |
| Engineering Impact | `engineering_impact` | `BAND_ENGINEERING_IMPACT_ID` |
| Test Impact | `test_impact` | `BAND_TEST_IMPACT_ID` |
| Stakeholder Approval | `stakeholder_approval` | `BAND_STAKEHOLDER_APPROVAL_ID` |
| Change Plan | `change_plan` | `BAND_CHANGE_PLAN_ID` |

Use the UUID for each dashboard variable ending in `_ID`. Both local configuration files are gitignored.

```sh
uv sync --locked
uv run python verify_setup.py
uv run python -m cascade_agents.main
```

The health endpoint is [http://localhost:10000/healthz](http://localhost:10000/healthz). In Cascade, sign in, analyze a repository, then launch a request from **Ripple Analysis**. The Orchestrator creates and seeds the room. The Python service runs the other nine agents.

For Docker, run `docker compose up --build` after configuring the two local files. For Render, choose the `cascade-agents` root directory and Docker runtime, supply `agent_config.yaml` as a secret file, configure the service environment, and set the health check path to `/healthz`.

## Repository context

The Facilitator routes requests for change impact or failing tests. The specialists use graph digests to find relevant artifacts and relationships. The change-planning agents produce requirements, engineering, testing, approval, and implementation guidance. Treat any suspected root cause as a hypothesis and verify it in the repository.

To inspect the digest for an already analyzed repository, run `uv run python -m cascade_agents.graph_digest <repoId>`.

[Back to Cascade](../README.md)
