# SearchApi for CrewAI (integration)

Use SearchApi's real-time SERP data from [CrewAI](https://github.com/crewAIInc/crewAI) without reaching for a competitor.

CrewAI ships search-provider tools for Serper, Exa, Brave, Firecrawl, Linkup and others, but had **no SearchApi coverage** before this. This component is a first-class CrewAI `BaseTool` (`SearchApiDevTool`) that lets a CrewAI agent search SearchApi's **100+ engines** - Google, Google News, Google Shopping, Google Jobs, YouTube, Bing, Baidu and more - and get structured JSON back in each engine's native shape.

## Contents

- `searchapi_dev_tool/searchapi_dev_tool.py` - the `SearchApiDevTool` (a CrewAI `BaseTool`)
- `searchapi_dev_tool/README.md` - usage, config and security notes
- `tests/` - mocked unit tests + a gated live integration test

## Quick start

```python
import os
from crewai import Agent
from searchapi_dev_tool import SearchApiDevTool

os.environ["SEARCHAPI_API_KEY"] = "your-key"  # or pass api_key="..." to the constructor

researcher = Agent(
    role="Market researcher",
    goal="Find the latest product reviews",
    backstory="You gather structured, up-to-date search results.",
    tools=[
        SearchApiDevTool(engine="google_news", n_results=5),
        SearchApiDevTool(engine="google_shopping", n_results=10),
    ],
)
```

Call it directly too:

```python
tool = SearchApiDevTool(engine="google")
results = tool.run(search_query="electric bikes 2026")
print(results["organic_results"])
```

## Engine-per-query routing

The agent picks the engine per query via the `engine` parameter. Currently supported: `google` (default), `google_news`, `google_shopping`, `google_jobs`, `youtube`, `bing`, `baidu`. SearchApi exposes 100+ engines; adding more is as simple as widening the allowlist.

## Security (paid API - deliberate)

- API key is sent only in an `Authorization: Bearer` header - **never** in the URL query string (avoids leaking into access logs / proxies / history).
- Key comes from the `SEARCHAPI_API_KEY` env var or a per-instance `api_key` arg; never hardcoded or logged.
- Redirects are disabled (`allow_redirects=False`) so the credential can never be forwarded to another origin.
- Fixed HTTPS endpoint + 30s timeout; no user-controlled URL (no SSRF surface). Repo `ruff` (bandit `S`) clean.

## Relationship to the upstream CrewAI PR

An equivalent `SearchApiDevTool` is proposed in **crewAIInc/crewAI#10344** (submitted from JPeetz). If SearchApi maintains a dedicated `SearchApiDevTool` here, this mirror is the SearchApi-owned copy of that integration, kept in this self-contained `integrations/crewai/` directory so it can be merged as-is or lifted into a dedicated `searchapi-crewai` repo at the maintainers' discretion.

## Tests

- `tests/searchapi_dev_tool_test.py` - 18 mocked unit cases (no live call, no key needed): engine validation, request params, response truncation, error mapping, auth header, security properties.
- `tests/test_searchapi_dev_tool_integration.py` - live call, `pytest.mark.skipif`-gated on `SEARCHAPI_API_KEY`; runs against the real API when a key is present.

```shell
pip install crewai requests pydantic
pytest integrations/crewai/tests/searchapi_dev_tool_test.py
```

> Setup note: the tool targets CrewAI; `from crewai.tools import BaseTool, EnvVar` must resolve (install `crewai`). On hosts where the full CrewAI env can't build, the mocked tests run against the shipped module with a small stub of `BaseTool`/`EnvVar`; see each test file.
