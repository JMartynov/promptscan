# GEMINI.md — AI Usage Monitor (ai-usage)

This file gives AI coding agents the context they need to work safely and effectively in this repository.

## Agent TL;DR
- **Focus on Proxy Performance.** The proxy layer should add minimal latency to LLM requests.
- **Maintain API Compatibility.** The proxy must be a drop-in replacement for standard LLM provider APIs (e.g., OpenAI, Anthropic).
- **Verify with Integration Tests.** Always verify proxy forwarding and logging with real or mocked LLM API calls.
- **Secure Credentials.** Never log or store raw API keys. Use environment variables for provider keys.

## 🏗️ Core Philosophy & Architecture
- **Proxy Layer**: A FastAPI-based proxy server using `httpx.AsyncClient` that intercepts, logs, and forwards requests.
- **Observability First**: Tracking token usage, latency, costs, and request/response metadata is the primary goal.
- **Minimalist Dashboard**: A minimalist UI for visualizing usage trends and costs.
- **Data Persistence**: Uses an async relational schema (SQLite via `aiosqlite` for MVP, PostgreSQL for production) via SQLAlchemy to store logs.

## 🛡️ Mandatory Workflows & Mandates

### 🌐 Global Obligatory Steps (Every Task)
Before concluding any task, you MUST:
0.  **Linting**: Run code formatters and linters (e.g., `ruff`, `flake8`, or `black`) to ensure code quality and adherence to style guides.
1.  **Agentic Review**: Perform a self-review of your changes using `git diff`. Analyze the architecture, logic, and style. Fix any issues identified during this review before proceeding.
2.  **Add tests**: Add unit tests for logic and integration tests for proxy/API endpoints using `pytest`.
3.  **Test Validation**: Run `pytest` and ensure ALL tests pass. Never suggest a change that breaks the existing suite.
4.  **Documentation**: Update `README.md` to reflect changes in architecture, API endpoints, or environment variables.
5.  **Manual Verification**: Verify proxy behavior using `curl` or a test script to ensure requests are correctly forwarded and logged.

### 🛠️ Working Principles
- **Incremental Progress**: Work in small, understandable steps. After each change, verify results and adjust if necessary.
- **Strict Scope**: Do NOT make unrelated changes to the code, even if you identify potential improvements. Stay focused on the current task.
- **Proactive Suggestions**: If you identify opportunities for improvement outside of the current task, suggest them to the user instead of implementing them directly.
- **Token Efficiency**: Prefer `tail` or scoped reads/searches for large outputs to maintain context efficiency.

### 1. Modifying the Proxy
- **Compatibility**: Ensure any changes to the proxy do not break the OpenAI/Anthropic API contract. Return the exact upstream response without mutations.
- **Error Handling**: Implement robust error handling for upstream API failures. If the upstream API fails: return exact status code + body, do not crash the server. Log failed requests with error flags.
- **Logging**: Ensure all relevant metadata (model, tokens, cost, latency_ms) is captured.

### 2. Modifying the Database Schema
- **Migrations**: Use Alembic if a migration path is established.
- **Schema Integrity**: Ensure timestamps and total token counts are always accurate. Use async SQLAlchemy (`AsyncSession`) and proper session management (commit/rollback) to prevent database locks.

### 3. Modifying the Dashboard
- **Responsive Design**: Ensure the dashboard remains usable on different screen sizes.
- **Data Visualization**: Use standard libraries for usage charts.

## 🧪 Testing Guidelines
1. **Unit Tests**: Test core logic (e.g., cost calculation, token estimation).
2. **Integration Tests**: Test proxy forwarding to mocked upstream APIs. Ensure test database is isolated and cleaned between tests.
3. **E2E Tests**: Test the full flow from Client App -> Proxy -> Database -> Dashboard.
4. **Mocking**: Use `respx` or `pytest-httpx` to mock LLM provider responses. Do not make real API calls in tests.

## ⚙️ Tooling & Maintenance
- **Development**: Run `uvicorn app.main:app --reload` (or similar, depending on the project structure) to start the proxy.
- **Database**: Tools for inspecting the SQLite database (e.g., `sqlite3`).

## ⚠️ Sensitive Areas
- **Proxy Middleware**: Core logic for interception. Small bugs here can break all forwarded requests.
- **Credential Handling**: Ensure provider API keys are never leaked in logs or dashboard.
- **Cost Calculation**: Financial data must be accurate; verify cost multipliers for different models.