# Local Setup (this machine)

Everything is installed against a single shared virtualenv at the repo root
(`.venv`, Python 3.12 via uv) instead of per-agent installs — it contains the
union of every `requirements.txt` under `agents/` and `crewai_mcp_course/`.

## Run any Python agent

```bash
cd agents/01-web-research-agent      # or any of the 20 agents / course lessons
../../.venv/bin/python agent.py
```

Or activate once: `source .venv/bin/activate` from the repo root.

## API keys (required before agents produce output)

Each agent folder already has a `.env` copied from its `.env.example` —
open it and replace the placeholders:

- `OPENAI_API_KEY` — needed by all agents (https://platform.openai.com/api-keys)
- `TAVILY_API_KEY` — needed by search-based agents 01, 11, 19 (https://tavily.com)
- `GITHUB_TOKEN` — agent 07 (GitHub issue triager)

## Web app (AI Agents Atlas)

```bash
cd web
npm run dev   # http://localhost:5173 (or --port of your choice)
```

## Notes

- The repo's original pinned versions were mutually incompatible
  (`langgraph==0.2.0` requires `langchain-core<0.3` while the same files pin
  `langchain-core==0.3.0`), so pins were relaxed to `>=` and resolved to
  current versions.
- `agents/04-sql-query-agent/agent.py` was patched for the newer langchain:
  `create_sql_agent` / `SQLDatabaseToolkit` now import from
  `langchain_community.agent_toolkits`, `AgentType` from `langchain_classic`.
