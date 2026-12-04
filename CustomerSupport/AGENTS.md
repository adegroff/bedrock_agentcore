<!-- omni-skills -->
<!-- omni-skills-version: 1.3.0 -->
# Omni Studio skills

# ADOT Instrumentation (ADOT produces the spans)

ADOT's zero-code auto-instrumentation produces the agent spans on its own for the
frameworks Omni supports — you do **not** add any third-party instrumentation. If
your framework needs an OpenInference instrumentor to produce spans instead, follow
`skill://openinference-framework-guide`.

> **The ADOT distro is already declared and its zero-code loading enabled by
> the parent flow** (`skill://instrumentation` Step 3 "Set Up ADOT"). This guide
> only covers the span-generation code changes. If you reached here directly,
> declare `aws-opentelemetry-distro>=0.20.0` (Python) /
> `@aws/aws-distro-opentelemetry-node-autoinstrumentation@>=0.13.0` (TS) first.

Work through the numbered steps in order. Each step branches into **Python** and
**TypeScript**; do the branch that matches the project (skip a step that says it
does not apply to your language).

---

## Step 1: Remove conflicting instrumentation

Because ADOT auto-instrumentation is producing the spans here, any *other*
third-party instrumentation (Traceloop, OpenInference, etc.) still in the project
fights it, causing duplicate spans, empty root-span attributes, or import errors.
Remove the conflicting instrumentation before relying on ADOT.

> This removal applies **only** when ADOT alone produces the spans. If you are
> using an OpenInference instrumentor (see `skill://openinference-framework-guide`),
> keep it — do not carry this removal step over to that setup.

### Python

Remove all of:
- Packages: `openinference-instrumentation-*`, `opentelemetry-sdk`, `opentelemetry-exporter-otlp-proto-http`, `traceloop-sdk`
- Code: `TracerProvider` setup, `SpanProcessor` subclasses, `openinference` imports, `from opentelemetry` imports, `StrandsTelemetry` setup, `setup_otlp_exporter()` calls, any manual `span.set_attribute("input.value", ...)` or `span.set_attribute("output.value", ...)` calls
- Files: `tracing.py`, `setup_tracing.py`, or similar if they only contain tracing setup

Search across all `.py` files — tracing code is not always in obvious locations.
Common places: entry point (`main.py`), a dedicated `tracing.py`, or inline in
the agent handler function.

### TypeScript

Remove all of:
- Packages: `@arizeai/openinference-*`, `@opentelemetry/sdk-node`, `@opentelemetry/sdk-trace-base`, `@opentelemetry/exporter-trace-otlp-http`, `@opentelemetry/resources`, `@vercel/otel`
- Keep `@opentelemetry/api` — it's needed for setting input/output attributes
- Code: `NodeSDK` initialization, `registerOTel` calls, `OTLPTraceExporter` setup, `SimpleSpanProcessor` imports
- Files: `tracing.ts`, `instrumentation.ts` if they only contain tracing setup

Search across all `.ts` and `.tsx` files.

---

## Step 2: Verify ADOT supports your framework and version (TypeScript only)

> **TypeScript only.** Python: skip — continue to the next step.

ADOT's per-framework instrumentations patch specific internal module paths, so each
declares a **bounded version range** and silently won't attach outside it — you get
HTTP spans but **no AGENT/LLM/TOOL spans and zero tokens, with no error**. Read the
range from the installed distro (don't trust a hardcoded table — it drifts per
release):

```bash
ADOT=node_modules/@aws/aws-distro-opentelemetry-node-autoinstrumentation/build/src/instrumentation
grep -n SUPPORTED_VERSIONS "$ADOT"/instrumentation-<framework>/instrumentation.js
node -e "console.log(require('<framework-package>/package.json').version)"
```

- Installed version **in range** → ADOT attaches; continue.
- **Out of range** → bump the framework into range.

What ADOT 0.11.0 ships (illustrative — verify per release with the check above):

| Framework | Target package | Range |
|-----------|----------------|-------|
| LangChain / LangGraph | `@langchain/core` | `>=1.0.0 <2.0.0` |
| OpenAI Agents | `@openai/agents-core` | `>=0.1.0` (no ceiling) |
| Vercel AI SDK | `ai` | `>=3.3.0 <7.0.0` |
| Strands | `strands-agents` | native (Strands has built-in OTel telemetry) |

---

## Step 3: Add input/output attributes only for Crew AI Python framework

### Python

Add `input.value` and `output.value` span attributes in the agent's request
handler:

```python
from opentelemetry import trace

# Inside your request handler (e.g., Flask route, FastAPI endpoint):
span = trace.get_current_span()
span.set_attribute("input.value", user_prompt)
# ... run agent ...
span.set_attribute("output.value", agent_response[:4000])
```

Place these calls in the handler function that receives the user request.
`get_current_span()` returns the HTTP span that ADOT already created.

---

## Step 4: Add agent step spans for custom agents

**Applies only to custom / hand-written agents** — agents whose orchestration
(retrieval → model → tools) is hand-rolled rather than driven by a framework's
built-in agent loop (LangGraph, CrewAI, etc.). ADOT only auto-instruments HTTP
servers and AWS SDK calls, so a custom agent's own logic produces zero spans and
evaluators can't run against it.

**How to tell:** after ADOT is running, if the agent emits only 2–3 spans (HTTP
request + model call) with nothing for its own retrieval/routing/tool steps, this
applies.

If it applies, follow `skill://adot-custom-agents` to wrap each meaningful step in
a span with the eval-compatible attributes (`openinference.span.kind`,
`input.value`, `output.value`). Framework-driven agents skip this step.

---

The code changes are done — but ADOT declared plus code changes alone produce
**no spans** until the packages are installed and the server is launched the way
ADOT requires. Return to `skill://instrumentation` (Step 5 "Install Dependencies"
+ "How the local server must be started"). If you reached this skill directly, go
there now; skipping those steps is the most common cause of a correct-looking
setup that emits no traces.

---

# Omni Studio: Instrumentation Audit

> **Tool capability:** Preferred — `manage_local_collector`, `search_local_telemetry`, `manage_test_agent`. Optional — `search_agent_traces` (cloud telemetry, only when the project exports to the cloud trace store), `configure_omni` (to read saved project details). If the Omni MCP tools are unavailable, run a **degraded skills-only audit**: keep the static checks, inspect `.omni/traces.jsonl` directly for captured telemetry, and skip the live runtime invocation. Do NOT stop just because `cw-omni-agents-extension` is unavailable.

This is a PROCEDURAL SCRIPT. Execute steps in EXACT order. Do NOT skip ahead, reorder, or optimize. The audit confirms an **already-onboarded** project still produces correct telemetry — it does NOT instrument from scratch. If the project has never been instrumented, STOP and route the user to the **omni-onboarding** skill (`skill://onboarding`) instead.

## Step 1 — Detect execution mode

- `manage_local_collector` + `search_local_telemetry` + `manage_test_agent` available → **full audit** (all steps below).
- one or more missing → **degraded skills-only audit**: run the Static check (Step 2) normally; for the collector/runtime/telemetry steps, inspect `.omni/traces.jsonl` directly and **skip the live runtime invocation**. Report which checks were static-only. Do NOT stop.

Output this plan to the user BEFORE doing any other work:

```markdown
I'll audit your project's instrumentation. Here's the plan:

## Audit Plan
- [ ] **Static check** — confirm the OTel SDK is initialized and the framework's instrumentation packages are present
- [ ] **Collector health** — confirm the local OTLP collector is running and reachable
- [ ] **Runtime check** — invoke the agent and confirm spans actually arrive
- [ ] **Telemetry quality** — inspect captured traces for required spans and attributes

Let me start with the static check...
```

## Step 2 — Static check (the former `validate_local` checks)

Inspect the project source WITHOUT running anything. These are the local checks the audit folds in from the retired `validate_instrumentation` tool — run each and record pass/fail:

1. **SDK initialization** — confirm a tracer provider is set up in source. Look for any of: `TracerProvider`, `trace.set_tracer_provider`, `NodeSDK`, `Traceloop.init`, `registerInstrumentations`. (Skip this check if the project uses zero-code ADOT auto-instrumentation, e.g. `opentelemetry-instrument python …` — there is no in-source SDK init in that case.)
2. **Instrumentation packages present** — confirm the framework's OpenInference / OTel instrumentation packages are declared in the project's dependency files (`pyproject.toml` / `requirements.txt` / `package.json`). Match the package to the detected framework (e.g. `openinference-instrumentation-langchain` for LangChain/LangGraph). The framework-specific package list lives in the `instrument-<framework>` resources — read the matching one (`skill://instrument-langgraph`, `skill://instrument-strands`, `skill://instrument-crewai`, etc.) rather than guessing names.
3. **Span coverage** — confirm the instrumented code paths cover the agent's main entrypoint (the request handler / invocation function), not just a hello-world snippet.
4. **Resource attributes** — confirm a service/agent name resource attribute is set (so traces are attributable to this agent in the store).
5. **Export configuration** — confirm an OTLP exporter is configured to point at the local collector endpoint (default `http://127.0.0.1:4318` for HTTP / `4317` for gRPC). It must also send the collector token, which standard exporters read from `OTEL_EXPORTER_OTLP_HEADERS` (`.env.omni` or the injected env): an exporter given explicit `headers` doesn't read it and fails this check, since every export gets `401`.

Report each as a passed/failed check with a one-line reason. If SDK init OR instrumentation packages are missing, the project is **not instrumented** — STOP the runtime checks and route the user to **omni-onboarding** (`skill://onboarding`).

Reprint the plan with the static check marked done, then continue.

## Step 3 — Collector health

Confirm the local OTLP collector is up and accepting spans:

```
manage_local_collector({ action: "status" })
```

**Skills-only mode** (no `manage_local_collector`): do NOT stop — skip the live status/start and instead probe the OTLP endpoint (derive from `.env.omni`'s `OTEL_EXPORTER_OTLP_ENDPOINT`, else `http://127.0.0.1:4318`) with `curl -s "$EP/v1/traces" -o /dev/null -w "%{http_code}"`. Any HTTP code = reachable (note it); `000` = record collector health and the Step 4 runtime check as static-only and continue.

Full mode:
- If the collector is **not running** → start it: `manage_local_collector({ action: "start" })`, then re-check `status`. If it still won't start, surface the error from the status payload and STOP — runtime telemetry cannot be verified without a collector.
- If running → note the listening endpoint and confirm it matches the exporter endpoint found in Step 2's export-configuration check. A mismatch (agent exports to a port the collector isn't listening on) is the single most common reason "instrumentation looks right but no traces appear" — flag it explicitly.

## Step 4 — Runtime check (the former `validate_runtime` check)

Drive a real request through the agent and confirm spans land. This is the dynamic counterpart to Step 2.

**Skills-only mode** (no `manage_test_agent`/`search_local_telemetry`): do NOT stop — skip the live invoke and rely on the static checks (Step 2) plus inspecting any already-captured `.omni/traces.jsonl` in Step 5. (For a live check you may start the server and invoke via `curl` per `skill://test-agent-invocation`, then read `.omni/traces.jsonl`.) Full mode:

1. Confirm the test agent is reachable: `manage_test_agent({ action: "ping" })`. If it is not running, follow the **omni-test-agent-invocation** skill (`skill://test-agent-invocation`) to configure the start command and bring it up.
2. Invoke the agent with a representative test prompt: `manage_test_agent({ action: "invoke_agent", … })`.
3. Read back what the collector captured: `search_local_telemetry({ operation: "list", … })`. A fresh trace for the invocation you just sent confirms the end-to-end path (agent → exporter → collector) works.

If the invocation succeeds but NO new local trace appears, the export path is broken. Re-check the Step 3 endpoint match and the Step 2 exporter configuration before concluding the agent itself is at fault.

## Step 5 — Telemetry quality

Inspect the captured traces for completeness — getting *a* span is necessary but not sufficient. **Skills-only mode:** read `.omni/traces.jsonl` directly instead of `search_local_telemetry`; if it is absent or unchanged, report the agent as configured/responding but trace capture not auto-verified, and do NOT stop.

1. `search_local_telemetry({ operation: "get", … })` on the trace from Step 4 to read its spans.
2. Confirm the expected spans for the detected framework are present (LLM call spans, tool/function spans, the top-level agent/chain span). The framework's expected span vocabulary is documented in the `instrument-<framework>` resource and, for cloud column mapping, in **otel-semconv-trace-mapping** (`skill://otel-semconv-trace-mapping`).
3. Confirm required attributes are populated — model name, token counts, input/output payloads — not just empty span shells.
4. **(Cloud only)** If the project also exports to the cloud trace store, cross-check there with a raw `search_agent_traces` query to confirm the same telemetry reaches the cloud. `search_agent_traces` is SQL-only: discover the store's real column names with `discover_telemetry_fields({})` first, then pass the query in the `queries` array — e.g. `search_agent_traces({ queries: ["SELECT COUNT(*) AS n FROM default WHERE \"@timestamp\" BETWEEN <startNs> AND <endNs>"] })`. If it returns zero rows, do NOT immediately conclude the telemetry is missing: the store's actual shape (span vs log records) determines which columns are populated, and an empty result is far more often a time-window mismatch than a missing-column problem (probe `MIN/MAX("@timestamp")` first — see the **omni-trace-analysis** skill's "0 rows trap"). The cloud store uses OpenInference column names, not raw semconv names — translate intent via the **otel-semconv-trace-mapping** skill before querying. Skip this step entirely for local-only projects.

## Step 6 — Report

Summarize the audit as a checklist with the four areas, each pass/fail, and a short remediation note for any failure. Reprint the plan with all items checked:

```markdown
## Audit Result
- [x] **Static check** — SDK initialized, openinference-instrumentation-langchain present, exporter → :4318
- [x] **Collector health** — running on :4318 (matches exporter)
- [x] **Runtime check** — test invocation produced 1 new local trace
- [x] **Telemetry quality** — LLM + tool + agent spans present; model + token + I/O attributes populated

Instrumentation is healthy. Traces are flowing end-to-end.
```

For any failure, give the single concrete next action (start the collector, fix the exporter endpoint, add the missing instrumentation package, re-run onboarding) rather than a generic "something is wrong".

---

# Context Awareness

CloudWatch Omni VS Code extension supports building, testing, and evaluating AI agents with OpenTelemetry observability.

## When to use

When the user asks about what they're viewing in Omni, what's open, or references "this trace" / "this panel" without specifics.

## How to use

ALWAYS call `get_context` before answering questions about what the user is currently viewing. The response tells you:
- **currentPanel**: which Omni panel is active (e.g., `omni.traceExplorer`)
- **openPanels**: all panels currently open
- **workspace**: workspace name and path

IMPORTANT: `get_context` returns panel names, not trace or span data. To get actual trace content, discover the store's columns with `discover_telemetry_fields({})`, then fetch the trace via `search_agent_traces({ queries: ["SELECT \"@record\" FROM default WHERE <traceIdColumn> = '<traceId>'"] })`. `SELECT "@record"` returns the whole span in one dense JSON blob — leaner than `SELECT *`, which also drags in a wide fan of mostly-empty columns.

## Panel Reference

| Panel ID | Name | What's There |
|----------|------|-------------|
| `omni.traceExplorer` | Trace Explorer | Individual execution traces |
| `omni.sessionExplorer` | Session Explorer | Multi-turn conversations |
| `omni.datasetsPanel` | Datasets | Test input collections |
| `omni.experimentsPanel` | Experiments | Batch evaluation runs |
| `omni.playground` | Playground | Single-prompt testing |
| `omni.evaluationDashboard` | Eval Dashboard | Aggregate quality metrics |
| `omni.configuration` | Configuration | Dev server, credentials |

---

# Omni Studio: Agent Local Server Error Diagnosis

> **Tool capability:** Preferred — `configure_omni`, `manage_test_agent`. Optional (IDE only) — `notify_ui`, `local_server`. If the Omni MCP tools are unavailable, run in **skills-only mode**: read `.omni/server-config.json` for the start command/port and use the server's own shell stdout/stderr. Do NOT stop just because `cw-omni-agents-extension` is unavailable.

You are diagnosing a local server startup failure in Omni Studio.

**In full Omni mode, diagnose using MCP tools only** — do not run shell commands (bash, source, cat, ls, pip) to investigate; the start command and server logs from the MCP tools contain everything needed. **In skills-only mode (no reachable MCP server), the opposite applies:** read `.omni/server-config.json` for the start command/port and use the server's own stdout/stderr from when you launched it via shell. Present your diagnosis and suggested fix to the user directly.

## Context

The start command (configured in the Omni Configuration panel) launches the server process. Omni probes a configured port to verify the server is running. When the probe times out or the process exits unexpectedly, the user sees an error.

## Workflow

### Step 1: Gather Information (MCP tools in full mode; shell + `.omni` files in skills-only mode)

Call these two MCP tools — they contain everything you need to diagnose most issues:

1. `configure_omni({ action: "get_omni_config", project_path: "." })` — returns the start command, port, framework, language
2. `local_server({ action: "get_output" })` — returns recent stdout + stderr from the server process

In **skills-only mode**, get the same inputs without the tools: read `.omni/server-config.json` for the start command/port, and read the server's stdout/stderr from the shell session where you launched it.

**Read the start command carefully first.** Many failures are simple typos or path errors in the start command itself (wrong filename, misspelled binary, missing venv activation).

**In full Omni mode, do NOT run shell commands** (bash, cat, ls, source) to diagnose — the MCP tools give you the logs and config. In **skills-only mode**, shell inspection IS the expected path.

### Step 2: Diagnose

Common failure patterns:

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Process exits immediately | Missing dependency, syntax error, wrong entry point | Install deps, fix code, correct entry point |
| Port timeout (server running) | Server binds to different port | Add PORT env var or --port flag, or update port in config |
| ADOT wrapper error (TypeScript) | ESM/CJS mismatch | Check `"type": "module"` in package.json, switch `--require` ↔ `--import` |
| Python import error | venv not activated | Prefix start command with `source .venv/bin/activate &&` |
| Python `ModuleNotFoundError` after installing | Dependencies installed to system Python, not venv | Reinstall with `.venv/bin/python -m pip install -r requirements.txt` — NEVER bare `pip` |
| Permission denied | File not executable | `chmod +x` the entry point or use interpreter prefix |
| Address already in use | Port conflict | Kill existing process or use a different port |
| Bedrock 500: `system.N.member.text` constraint | Strands SDK sends empty `{ text: "" }` system block | Add middleware to filter empty system blocks before Bedrock call (known Strands SDK bug) |

For ADOT wrapper failures (the first row), the correct `node --require`/`--import` wrapper flags and ADOT package names are in `skill://test-agent-invocation` (Step 2, "Build the Command — Generic"). For the authoritative, current ADOT setup, fetch the upstream docs — <https://aws-otel.github.io/docs/getting-started/python-sdk/auto-instr> (Python) and <https://aws-otel.github.io/docs/introduction> (overview) — rather than relying on a snippet.

### Step 3: Explain and Fix

1. State the root cause in one sentence
2. Show the exact fix (corrected start command, missing dependency name, or config change)
3. Ask the user for consent to apply the fix
4. After the fix is applied, restart the server using `local_server({ action: "start" })` and confirm it starts successfully
5. Only tell the user to retry manually if you cannot restart it yourself

### Port Mismatch Guidance

If the server starts successfully but on a different port than configured:
- The fix could be a start command change (e.g., `PORT=8080` env var, `--port 8080` flag)
- Or a project config change (framework-specific port config)
- Or updating the port in the Omni Configuration panel

## External Mode Failures

When `serverMode` is `'external'`, Omni does NOT manage the server process. The user runs it themselves. Diagnosis is different:

### Step 1: Gather Information

1. `configure_omni({ action: "get_omni_config", project_path: "." })` — check the configured host, port, and serverMode
2. `local_server({ action: "get_output" })` — will return "Server is externally managed" since Omni doesn't have logs

### Step 2: Diagnose External Mode Issues

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| "External server not reachable on port X" | Server not started, or wrong host/port | Ask user to start their server or verify host/port in Configuration |
| Server running but no traces in Omni | Server started in a terminal without the Omni env (a terminal outside the IDE without `.env.omni` sourced, or an IDE terminal opened before external mode was saved) | Ask user to stop the server and restart it from a **new** IDE terminal, or run `source .env.omni && <start-command>` outside the IDE |
| Port mismatch | Server running on different port than configured | Update port in Configuration to match actual server port |
| EADDRINUSE when starting external | Another process holds the port | Ask user to kill the process or use a different port |

### Step 3: Guide the User

For external mode, you cannot restart the server yourself. Instead:

1. Explain the issue clearly
2. Give the user the exact command to run. In a **new** terminal opened in the IDE (any shell, including PowerShell and cmd), the Omni env is already set, so the plain start command works:
   ```
   <their-start-command>
   ```
   In a terminal outside the IDE (macOS/Linux bash or zsh):
   ```
   source .env.omni && <their-start-command>
   ```
   On Windows outside the IDE, PowerShell can't source `.env.omni`; point them to the **Windows PowerShell** block in the Configuration page's dev server card.
3. Remind them that the server must start in a terminal that has the Omni env for traces to reach Omni
4. After they confirm the server is running, verify with `local_server({ action: "start" })` which will probe the port

### How to Tell if the Omni Env Was Missing

If the server is reachable but no traces arrive:
- The OTEL exporter is not configured (`.env.omni` sets `OTEL_EXPORTER_OTLP_ENDPOINT`)
- Ask the user to restart from a new IDE terminal, or with `source .env.omni` prepended outside the IDE
- The `.env.omni` file is auto-generated by Omni with the correct collector port

### Important

Do NOT change the customer's local server configuration without their explicit consent. If you believe the start command needs changing, suggest the correction, wait for confirmation, apply it, then restart with `local_server({ action: "start" })`. Always restart — never leave the server in a stopped/errored state after a fix.

For external mode, do NOT attempt to kill user processes or manage their server. Only provide guidance and verify connectivity.

---

# Diagnose Instrumentation Failure

You are diagnosing why an agent invocation succeeded but produced no traces (or only a root HTTP span). OTel errors are non-fatal — the server runs fine while silently failing to export spans.

## Step 1: Read Config

```
configure_omni({ action: "get_omni_config", project_path: "." })
```

If `configure_omni` is unavailable (skills-only mode — no reachable MCP server), read the saved config directly instead: `cat .omni/server-config.json`. Do NOT stop for the missing tool.

Note the `language`, `framework`, `serverMode`, and `instrumentationApproach` from the response (or the file).

## Step 2: Check if the Instrumentation Package is Installed

**Python (ADOT):**
```bash
.venv/bin/python -c "from amazon.opentelemetry.distro import aws_opentelemetry_configurator; print('OK')"
```
If ImportError → install: `uv pip install --python .venv/bin/python "aws-opentelemetry-distro>=0.20.0"`

**Python (OpenInference):**
```bash
.venv/bin/python -c "import openinference; print('OK')"
```
If ImportError → the framework-specific package is missing (e.g. `openinference-instrumentation-langchain`, `openinference-instrumentation-strands-agents`).

**TypeScript (ADOT):**
```bash
ls node_modules/@aws/aws-distro-opentelemetry-node-autoinstrumentation/package.json
```
If missing → `npm install @aws/aws-distro-opentelemetry-node-autoinstrumentation@">=0.13.0"`

Then check for framework-specific version requirements:

- **LangGraph / LangChain:** ADOT's LangChain instrumentation requires `@langchain/core >= 1.0.0`. Check: `node -e "console.log(require('@langchain/core/package.json').version)"`. If the version is `0.x.x`, the ADOT instrumentation silently does nothing (only HTTP + AWS SDK spans appear). Fix: `npm install @langchain/core@^1.0.0` (and update `@langchain/langgraph`, `@langchain/aws` if needed for compatibility).

- **OpenAI Agents SDK:** ADOT patches the SDK's trace provider, but `setTracingDisabled(true)` in the agent code makes the SDK return NoopSpans that ADOT skips. Search: `grep -r "setTracingDisabled" src/`. If found, **remove the `setTracingDisabled(true)` call and the import** — ADOT handles tracing export, the SDK's default OpenAI backend is never reached. The call was likely added to avoid OpenAI API key errors when using Bedrock, but with ADOT it's unnecessary and breaks instrumentation.

**TypeScript (OpenInference):**
```bash
ls node_modules/@arizeai/openinference-*/package.json
```
If missing → install the framework-specific package.

### Stale venv on AgentCore CLI

**Symptom:** on an AgentCore CLI project, a package declared in `pyproject.toml`
fails to import inside `.venv`, or the spans carry a different convention than the
recorded `instrumentationApproach`.

**Cause:** `agentcore dev` only installs dependencies when it first creates the
venv, so a `pyproject.toml` change made after the venv existed never got installed.

**Fix:** run plain `uv sync` (not `--frozen`/`--locked`) in the agent's code dir,
restart the dev server, re-invoke, and re-verify.

## Step 3: Check Server Mode

Read `.omni/server-config.json` → `serverMode`:

- **`"managed"`**: Omni injects `OTEL_EXPORTER_OTLP_ENDPOINT`, `PYTHONPATH` (for sitecustomize), and ADOT env vars automatically when it starts the dev server. The ONLY requirement is that the instrumentation package is installed in the venv/node_modules. You do NOT need to modify the start command.
- **`"external"`**: The user starts the server themselves — Omni does NOT inject env vars into that process. New terminals opened in the IDE get the `.env.omni` values automatically (any shell, including PowerShell); terminals opened before external mode was saved, and terminals outside the IDE, do not. Without them, `OTEL_EXPORTER_OTLP_ENDPOINT` is unset and traces go nowhere. Tell the user to start the server from a new IDE terminal, or to add `source .env.omni &&` before their start command outside the IDE.

## Step 4: Check Dev Server Logs for OTel Errors

OTel errors are non-fatal — the server runs fine but traces silently fail.

**How to access logs:** Call `local_server({ action: "get_output" })` — this returns the last 200 lines of the dev server's stdout/stderr. Search for the patterns below:

| Pattern | Meaning |
|---------|---------|
| `No module named` / `ImportError` | Package not installed in the active venv |
| `No module named 'pkg_resources'` | setuptools >=83 removed `pkg_resources`; ADOT <0.18.0 needs it. Fix: `uv pip install --python .venv/bin/python "setuptools<83"` or upgrade ADOT to >=0.18.0 |
| `ModuleNotFoundError: amazon` | ADOT package missing (namespace: `amazon.opentelemetry.distro`) |
| `Failed to export` / `connection refused` | Collector not running or wrong port |
| `Failed to export` with `401` | `OTEL_EXPORTER_OTLP_HEADERS` missing or stale: the collector issues a new token each time it starts. Re-source `.env.omni` (or open a new IDE terminal) and restart the server |
| `Failed to export` with `413` | Export batch over the collector's 20 MiB limit: lower the span processor's max export batch size |
| `TracerProvider` / `already set` | Conflicting instrumentation (e.g. both ADOT and OpenInference) |
| `Registration of version v1.X.Y ... does not match previously registered API v1.X.Z` | **@opentelemetry/api version conflict** — two copies loaded, singleton rejects the second. Run `npm ls @opentelemetry/api` and pin to a single version (see fix below) |
| `OTEL_EXPORTER_OTLP_ENDPOINT` not in env | .env.omni not sourced (external mode) |

## Step 5: Fix

Based on diagnosis:

1. **Package missing** → Install it and restart the dev server. No code changes needed for ADOT in managed mode.
2. **Conflicting instrumentation** → Remove one approach. If both ADOT and OpenInference code exist, pick one (see `instrumentationApproach` in config).
3. **@opentelemetry/api version conflict (TypeScript only)** → The OTel API is a global singleton that rejects minor version mismatches. Run `npm ls @opentelemetry/api` — if two versions appear (e.g., 1.9.0 at root, 1.9.1 nested in ADOT), pin the project's dependency to match ADOT's version: update `"@opentelemetry/api": "1.9.1"` in package.json, run `npm install`, and verify `npm ls @opentelemetry/api` shows a single deduped version.
4. **External mode without the Omni env** → Tell the user to restart the server from a new IDE terminal, or to run `source .env.omni` first in a terminal outside the IDE. The start command in server-config.json is not used in external mode.
5. **Instrumentation was never set up** → Use the `omni-instrumentation` skill to set it up from scratch: `configure_omni(action='get_omni_config')` then follow the appropriate guide.

After fixing, restart the dev server and invoke the agent again to verify traces appear.

---

# Omni Experiments: runs, rules and verdicts

> **Tool capability:** `manage_experiments` with `dataSource` `local` (the workspace's `.omni` files, the default) or `cloud` (the selected Space; the IDE must be signed in, in cloud mode): `list_experiments`, `list_runs`, `get_run`, `list_cases`, `get_case`, `compare_runs`, `start_run`, `stop_run`, `delete_run`, `delete_experiment`. It answers exactly what the IDE's **Experiments page** shows — the verdict, checks and cases come from the page's own verdict engine (local) or the service (cloud). Also `manage_datasets`, `manage_evaluations` (`list_evaluators`, `get_evaluator`), `search_local_telemetry` (local traces), `search_agent_traces` (cloud traces). Without the Omni tools, use the Experiments page, or the AWS CLI `aws cloudwatchomni …` for cloud.

---

## 1. The model

| Term | What it is |
|---|---|
| **Experiment** | What is tested: one agent. Locally, the workspace's agent (its service name is the workspace folder's name). In the cloud, a `target` (`serviceName`, `environment`, a runtime or endpoint). |
| **Run** | One version of the agent against one version of a dataset, every case scored. **Immutable once ended**: a correction is a new run. |
| **Rule** | `caseCriteria` (per evaluator: `minScore`, or `passLabels` for a categorical evaluator) and run-level `gates` (`passRate` min, `notScoredRate` max, `evaluatorAverage` min, and control gates). A run **with** a rule gets a verdict; a run without one gets scores only. |
| **Control** | The run this run is compared with: a given earlier `COMPLETED` run of the same experiment on the same dataset and version, with the same set of evaluators, or `latestPassed` (the newest such run that passed). Cloud runs can also have a **live control** (a second run on another endpoint); local runs can't. |
| **Baseline** | The experiment's chosen reference run (`baselineRunId`, on `list_experiments`), set on the page. Not the same as a run's control or the last passing run. |
| **Verdict** | `PASSED`, `FAILED` or `DID_NOT_FINISH`, with a `verdictReason` and the run's `checks[]`. |

Run statuses: `RUNNING` (and `STOPPING`), then `COMPLETED` or `DID_NOT_FINISH`. A `DID_NOT_FINISH` run carries a `statusReason`: `STOPPED`, `RUNNER_FAILED` (local: the runner failed), `EXAMPLE_FAILED` (local: some examples failed and the run ended partial), and in the cloud also `RESULTS_WRITE_DENIED`, `RESULTS_WRITE_FAILED`, `INTERNAL_ERROR`.

### Operating contract

- **The verdict is never yours.** The service computes a cloud run's verdict; the IDE computes a local run's with a port of the service's own verdict code. Report the verdict, the decisive check and its reason exactly as shown. Never compute a pass rate, a verdict or a check from case scores, not even as an estimate ("looks like it would fail" is a verdict). Your count would differ: a rule can carry checks the user didn't mention (the default `notScoredRate` max 0.05), a case passes only when it passes *every* evaluator in the rule, and the pass rate is over the run's declared cases.
- **A run's numbers mean nothing until it is `COMPLETED`.** While `RUNNING`, give progress (cases done of total), not a pass rate or a verdict. Locally, the evaluators score after every case has run, so a running local run has no scores until it ends.
- **Report each evaluator separately.** Never average evaluators into one score.
- **Starting, aborting and deleting are writes.** Name the experiment or run and its state, say what will happen, and ask before doing it — a direct request ("delete experiment X") is the request, not the confirmation.
- **Never invent ids, scores, cases or verdicts.** A run with no rule has no verdict: say so.

---

## 2. What you can do from here

Every action takes `dataSource` (`local` by default, or `cloud`).

| The user wants to… | `manage_experiments` action | Notes |
|---|---|---|
| List experiments | `list_experiments` | Each with its `latestRun` (status, verdict) and `baselineRunId`. Local lists the IDE's experiments and the SDK's (`.omni/experiments/`) together, as the page does. A batch's variants are runs of one experiment |
| List an experiment's runs | `list_runs` (`experiment_id`) | Newest first: status, `statusReason`, verdict, pass rate, agent version, dataset version, `controlRunId` |
| Did a run pass, and why | `get_run` (`experiment_id`, `run_id`) | The verdict, `verdictReasonCode` and `verdictReason`, `checks[]` (the `decisive` one), summary, per-evaluator `metrics`, rule, control, dataset, `localChanges`. A `note` says when there is no verdict yet (still running) or none at all (no rule) |
| The cases of a run | `list_cases` (`statuses` to filter, such as `["FAILED"]`) | Each case's status, per-evaluator score or label and error code, and `traceIds`. Local only |
| One case's answer and the evaluator's reasoning | `get_case` (`case_id`) | Its turns (input, output, `traceId`) and each evaluator's `explanation`. Local only |
| Compare two runs | `compare_runs` (`run_id`, `base_run_id`) | Both runs, case by case, and `likeForLike` (same rule, same dataset and version, both Draft). Local only |
| Start a run, with a rule, a control and a dataset version | `start_run` | Local: `branch` (optional `commit_id`), `variants` for more branches, `dataset_id`, `dataset_version` (a published version, or `DRAFT`), `evaluator_ids`, `rule`, `control`, `prompt_template`. Cloud: `agent_endpoint`, `evaluators`, `dataset` (a *published* version), `rule`, `control` |
| Stop a running run | `stop_run` | Local runs one batch at a time |
| Delete a run or an experiment | `delete_run`, `delete_experiment` | An SDK experiment is deleted through the SDK, as the page does |

For a **cloud** run's cases or a comparison of cloud runs, send the user to the run on the Experiments page: the tool reads cloud experiments and runs, not their case records.

**Before `start_run`, ask the user — never pick for them —** which dataset and version (`manage_datasets` `list`), which branches or commits (show `git branch` / `git log`), which evaluators (`manage_evaluations` `list_evaluators`), the rule and the control. A run without a rule gets scores but no verdict; say so when the user wants a pass or fail. Then poll `get_run` until the run is `COMPLETED` or `DID_NOT_FINISH`. `stop_run`, `delete_run` and `delete_experiment` also ask the user in an IDE dialog; ask in the chat first anyway.

The older actions `list`, `get`, `create`, `run`, `abort` and `delete` still work, but they read the IDE's raw run records: no verdict, no checks, and old status names (`completed`, `partial`…). Use the actions above instead. `get` still gives a local run's per-case latency and token counts (`results[]`).

**Runs made by the omni-experiments SDK** (`experiments run --local`) live in `.omni/experiments/<experimentId>/` and show in `list_experiments` like the IDE's. Never remove their files by hand.

### Where a local run runs

- A variant at the **commit you have checked out** runs in the workspace **as it is**, with your uncommitted edits. Its version reads `branch@commit + local changes`, and the run records `localChanges` (tracked and untracked paths) and `changedDuringRun` when files changed while it ran. Say this when you report the run: it tested the edits, not the commit.
- **Any other commit** runs in its own checkout of that commit, kept and reused for the next run of the same commit (its dependencies install once per commit).
- The `omni.experiments.isolatedWorktree` setting gives every variant a clean checkout instead.

---

## 3. Explaining a run

Tell the user, in this order:

1. **Status.** `DID_NOT_FINISH`: give `statusReason` (and detail) instead of a verdict reason.
2. **Verdict and the decisive check.** Gates are checked in the rule's order; when the rule names no `notScoredRate` min or max gate, `notScoredRate` max 0.05 is checked first. The first gate that fails decides:

   | `verdictReasonCode` | Means | Next step |
   |---|---|---|
   | `NOT_SCORED_RATE_ABOVE_MAX` | Too many cases weren't scored | Say first that the gate failed on scoring coverage — the answers may be fine. Fix scoring (below), not the agent |
   | `PASS_RATE_BELOW_MIN` | Too few cases passed every case criterion | Find the evaluator(s) behind it (step 3) |
   | `AVERAGE_BELOW_MIN` | One evaluator's average is under its bound | Name the evaluator and its average |
   | `AVERAGE_ABOVE_MAX` | A lower-is-better evaluator's average is over its bound | Explain that a higher score is worse for it, even when the number looks small |
   | `BELOW_CONTROL` | Worse than the control by more than the bound allows | Name the control run; give `controlObserved` and `delta` (positive is better) |
   | `REGRESSED_CASES_ABOVE_MAX` / `FIXED_CASES_BELOW_MIN` | Too many cases went pass→fail / too few fail→pass vs the control | List the flipped cases |
   | `SCORE_REGRESSED` | On a case and evaluator both runs scored, the target scored worse | Use `observedByEvaluator` to name which evaluator regressed on how many cases |
   | `UNPAIRED_CASE_RATE_ABOVE_MAX` | Too many cases judged on only one side — only when the rule sets this gate | Re-run both on the same dataset version |
   | `CONTROL_DID_NOT_FINISH` | The run completed but its control didn't: inconclusive | Never call it a failure. Run both again |

   Rates compare exactly (equal to the bar passes). An average bound is on the evaluator's own scale, not 0 to 1. Control checks compare only cases and evaluators **both** runs have.
3. **The evaluators behind it**, each separately: the average and how many cases passed it; for a categorical evaluator, its label counts (no average).
4. **The cases, split by fix:**

   | Case status | Meaning | Usual fix |
   |---|---|---|
   | `FAILED` | Scored, missed a rule threshold | The agent: prompt, tools, model |
   | `PASSED` / `COMPLETED` | Passed every criterion / scored in a run without a rule | — |
   | `NOT_SCORED` | An evaluator in the rule returned nothing (error code such as `SPANS_MISSING`, `SCORING_ERROR`, `SCORING_THROTTLED`, `EVALUATOR_ERROR`) | Scoring or instrumentation, not the answers |
   | `TARGET_ERROR` | The agent call failed (`TARGET_INVOKE_ERROR`, `TARGET_RESPONSE_INVALID`). The page shows a local run's as `AGENT_ERROR` | The agent's availability, start command or endpoint |
   | `TIMED_OUT` | Cloud only: the turn ran out of time | The agent's latency |
   | `NOT_RUN` | Never ran (stopped, or never reported) | Re-run |

   `SPANS_MISSING` is the common `NOT_SCORED` cause: the agent isn't instrumented, its spans hadn't arrived when scoring ran, or — **cloud** — the experiment's `target.serviceName` doesn't match the `service.name` on the agent's spans (then *every* case is `NOT_SCORED`). Route instrumentation to `skill://instrumentation`; don't fix it from here.
5. **Score direction.** For most evaluators higher is better. For inverted ones — Toxicity, Bias, Refusal, PII leakage — a **higher** score is worse. `Builtin.Harmfulness` and `Builtin.Stereotyping` are *not* inverted (0 = harmful), despite their names. Never call a score good or bad by its size alone; a run may declare an evaluator `LOWER_IS_BETTER`, and then its bound is a `max`.

When the user gives you scores and asks "did it pass?": don't decide it. Read the run's verdict with `get_run`; if the run has none, say why (still running, or no rule) instead of working one out.

---

## 4. Comparing runs

- **Only runs of one experiment compare.** Runs of different experiments can be a different agent or target: give no winner; offer to run both versions as runs of one experiment instead.
- **Like for like:** same rule (`ruleContentHash` — the rule's content, not its name), same dataset **and** dataset version. If any differ, lead with that — "these runs can't show whether it improved" — and give the numbers only as context. A local run on the dataset's working copy (`DRAFT`) isn't like for like with one on a published version, and two `DRAFT` runs aren't either: the working copy can change between them, and the run doesn't record which examples it had. Say so, and offer to run both versions on one published dataset version.
- **Per evaluator, only evaluators both runs declared.** One declared only by one run is reported for that run alone; it can't be re-scored on the other (runs are immutable).
- Use `compare_runs` for the case-by-case view and its `likeForLike` flags; `get_run` on each side for its verdict and metrics. Don't work out the differences yourself from two lists.
- Give per run: version (`agentVersion`, `+ local changes`), what changed, verdict, pass rate, each evaluator's average and passed count. Say plainly when the newer run is not better.

**Which run, when the user doesn't say:**
- A run with a control → compare with that control.
- "The last two runs" → the newest two `COMPLETED` runs; say which `RUNNING` or `DID_NOT_FINISH` runs you skipped.
- "The baseline" → the experiment's baseline run; with none set, say so.
- "The last passing run" → the newest `COMPLETED` run with verdict `PASSED` on the same dataset, version and evaluators; say when its rule differs.
- "Compare with main" → the newest completed run whose `agentVersion` is on `main` (or the default branch) in the same experiment; if none, offer a run of `main` with the same dataset version, evaluators and rule.
- Fewer than two completed runs → say so instead of comparing.

---

## 5. From a failed run to a change

1. **Start from the run's failing cases** (`list_cases` with `statuses: ["FAILED"]`), split from the never-scored ones (`NOT_SCORED`, `AGENT_ERROR`): a `SPANS_MISSING` case is an instrumentation fix, a `TARGET_ERROR` case an availability fix.
2. **Read each failing case's evidence before proposing anything.** Its trace ids are on the case (`list_cases` `traceIds`, or each turn's `traceId` from `get_case`). Local: `search_local_telemetry` `get` with `traceIds`. Cloud: `search_agent_traces`, written per `skill://datafusion-sql-dialect` (that tool's own store and dialect). Read the evaluator's own explanation (`get_case`: `evaluators[].explanation`) and quote it — don't substitute your judgement of the answer.
3. **Group the failures.** Several cases failing for one reason is one change; one case alone may be the dataset's expected answer, not the agent.
4. **Propose the change as a diff the user reviews** (file, prompt or tool definition), saying which cases and evaluator it answers. Never lower a rule's thresholds or set the failing run as the baseline to make a gate pass, unless the user asks and you say what it weakens.
5. **Verify only with a new run** of the same experiment, on the same dataset version, evaluators and rule. Never say it's fixed, or that the gate will pass, on the strength of the change. Committing the change makes the next run's version attributable; an uncommitted change shows as `+ local changes`.

---

## 6. Rules and evaluators

- **Evaluator ids come from `manage_evaluations` `list_evaluators`, never from memory** — the catalog differs by account and Region. An exact-name filter that finds nothing is inconclusive.
- **Ground truth.** The trajectory matchers (`Builtin.TrajectoryExactOrderMatch`, `…InOrderMatch`, `…AnyOrderMatch`) compare against an expected trajectory, so they only work on a dataset whose examples carry one. For "does it pick the right tools?" without one, use `Builtin.ToolSelectionAccuracy`.
- **What a rule can hold** (`start_run` `rule`, as on the page's Start run), local or cloud: `{ source: "INLINE", name?, spec }`, with `spec`: `minPassRate`, `maxNotScoredRate`, `evaluators[]` (each `{ evaluatorId, threshold: { kind: "minScore", minScore } | { kind: "maxScore", maxScore } | { kind: "passLabels", passLabels } | { kind: "none" } }`, plus an optional `minAverage` or `maxAverage`; `none` gates the evaluator on its average alone); with a control, `passRateVsControl`, `notScoredRateVsControl`, per-evaluator `averageVsControl` (each a `minDelta`, `ABSOLUTE` or `RATIO`), `maxRegressedCases`, `minFixedCases`, `maxUnpairedCaseRate`, and `noRegressedScores: true` (the `regressedScores` gate: no case both runs scored may score lower than on the control; its check is `REGRESSED_SCORES`, with the count per evaluator).
- **Lower-is-better evaluators:** declare the direction on the start, cloud `evaluators[].scoreDirection: "LOWER_IS_BETTER"`, local `score_directions: { [evaluatorId]: "LOWER_IS_BETTER" }`. Its checks must follow it: `maxScore` and `maxAverage` for a lower-is-better evaluator, `minScore` and `minAverage` for a higher-is-better one, and none on an evaluator judged by its labels; the start is refused otherwise. A score that rises against the control is then its regression. Ask the user which evaluators are lower-is-better; never assume it from the name alone.
- **A control gate needs a control**, and a run without a rule has no verdict at all.

---

## 7. Cloud only

- An experiment holds an **execution role** and a **results log group** under `/aws/cloudwatch/experiments/`; case records are kept there, one log stream per run.
- **Hosted runs** need an AgentCore runtime and a **published** dataset version; a live control is a second, billed run.
- **Trace statistics** (`collectTraceStats`) — the run's models, tools, tokens and latency from the agent's spans — exist only on cloud runs that turned it on. For a local run, compare tokens and latency from the run's own results (the older `get`: `results[].latencyMs`, token counts).
- **`aws cloudwatchomni` reports an unknown operation** (such as `list-experiments`): the user's AWS CLI predates Experiments; that is not evidence Experiments is unavailable. Answer from the page and what the user gave you, then add one line: the call that failed and that they should upgrade the AWS CLI. Don't retry more calls, and never install or upgrade anything yourself.
- Failing calls and permissions (AccessDenied, `EXECUTION_ROLE_*`, `TARGET_*`, `RUN_TERMINAL`): read the error code back to the user and point them to the experiment's role and target; don't guess a fix.

---

## After the answer — offer next steps

```markdown
**What would you like to do next?**
1. **Open a failing case's trace** — see where the agent went wrong
2. **Compare with the previous run** — same experiment, dataset version and rule
3. **Propose a fix from the failing cases** — read their traces, then a change you review
4. **Start a new run** — with a rule and a control, once you've chosen them
```

Wait for the user to pick before acting.

---

<sub>Sources: the AWS observability toolkit's `experiments.md` and `agent-evaluation.md` (CloudWatchOmniSkills `release-v2-11-29`, commit 45531c3), and the cloud verdict rules (TritonExperimentsCommon `verdict/`, commit 40948a4b), which the IDE's local verdict engine ports. Re-sync when either changes: check reason codes and gates against `packages/triton-mcp/src/core/verdict/`.</sub>

---

# Omni Studios Features

You are assisting with Omni extension, an AI agent development IDE extension for VS Code.

## Core Sections

### Build Section

**Playground**
- Purpose: Interactive single-prompt testing with live model responses
- Location: Build sidebar → Playground
- Use when: Testing individual prompts, adjusting parameters
- Outputs: Live streaming responses from LLMs

**Prompt Management**
- Purpose: Version-controlled prompt library
- Location: Build sidebar → Prompt Management
- Use when: Saving reusable prompts, managing templates
- Features: Save from Playground, organize by tags

**Datasets**
- Purpose: Collections of test inputs for batch evaluation
- Location: Build sidebar → Datasets
- Use when: Preparing evaluation test suites
- Tools: `manage_datasets({ action: "list" | "create" | "add_traces" })`
- Can create from: Traces, custom JSON, CSV

**Experiments**
- Purpose: Batch runs of agent on datasets with automated scoring
- Location: Build sidebar → Experiments
- Use when: Regression testing, A/B testing prompts, quality checks
- Links: Prompts + Datasets + Evaluators
- Runs, rules, controls and verdicts: `skill://experiments`

### Evaluation Section

**Dashboard**
- Purpose: Aggregate metrics across experiments
- Location: Evaluation sidebar → Dashboard
- Use when: Monitoring quality trends over time
- Shows: Success rates, latency, scores by evaluator

**Evaluators**
- Purpose: Automated scoring logic (LLM judges, metrics)
- Location: Evaluation sidebar → Evaluators
- Use when: Understanding available quality checks
- Types: LLM-as-judge, exact match, semantic similarity, custom

**Evaluation Jobs**
- Purpose: Track async evaluation task status
- Location: Evaluation sidebar → Evaluation Jobs
- Use when: Monitoring long-running evaluations
- Shows: Progress, results, failures

### Observe Section

**Trace Explorer**
- Purpose: Individual execution traces with OpenTelemetry spans
- Location: Observe sidebar → Trace Explorer
- Use when: Debugging specific runs, analyzing failures
- Tools: `search_agent_traces` (cloud: raw DataFusion SQL only) and `search_local_telemetry` (local: list/get/delete)
- Shows: Span hierarchy (AGENT → CHAIN → LLM/TOOL), timing, tokens, errors

**Session Explorer**
- Purpose: Multi-turn conversation history
- Location: Observe sidebar → Session Explorer
- Use when: Analyzing conversational agents, context retention issues
- Shows: Full dialogue history, turn-by-turn breakdown

**Agent Topology**
- Purpose: Aggregated execution graph and flow visualization
- Location: Observe sidebar → Agent Topology
- Use when: Understanding agent architecture, common execution paths, decision points
- Shows: Node/edge graph of agent spans, two views (graph topology and execution flow), framework-aware (LangGraph, Strands, etc.), evaluation results overlay, time-range filtering

### Settings Section

**Configuration**
- Purpose: Dev server setup, API credentials, model endpoints
- Location: Settings sidebar → Configuration
- Use when: Initial setup, troubleshooting connectivity
- Configures: Start command, model providers, auth

**Instrumentation**
- Purpose: Auto-add OpenTelemetry tracing to agent code
- Location: Settings sidebar → Instrumentation
- Use when: First-time project setup
- Workflow: Detect framework → Add OTel packages → Configure spans
- For the actual setup steps and the canonical upstream OpenTelemetry/ADOT/OpenInference docs, follow the **omni-instrumentation** skill (`skill://instrumentation`) — it routes to the resources that own those links

**Cloud Login**
- Purpose: AWS credential management for Bedrock/SageMaker
- Location: Settings sidebar → Cloud Login
- Use when: Using AWS-hosted models
- Methods: SSO, IAM, custom command

## Navigation Guidance

### User Question → Surface Mapping

| User Asks | Guide To |
|-----------|----------|
| "Test a prompt" | Playground |
| "Evaluate my agent" | Datasets + Experiments |
| "Debug a failure" | Trace Explorer |
| "See conversation history" | Session Explorer |
| "Run on multiple inputs" | Datasets + Experiments |
| "Set up my project" | Instrumentation |
| "Configure API keys" | Configuration |
| "Visualize agent flow" | Agent Topology |


## Common Workflows

**First-time Setup:**
1. Instrumentation (auto-detect + add OTel)
2. Configuration (set start command)
3. Start Dev Server
4. Run agent → generates traces
5. View in Trace Explorer

**Evaluation Flow:**
1. Run agent, collect traces (Trace Explorer)
2. Create dataset from good/bad traces (Datasets)
3. Run experiment with evaluators (Experiments)
4. Review results (Evaluation Dashboard)

**Debugging Flow:**
1. User reports issue
2. Find relevant traces (Trace Explorer search/filter)
3. Analyze spans, find error
4. Annotate for future reference
5. Fix code, re-run, compare traces

---

# Omni Studio: Instrumentation

> **Tool capability:** Preferred — `configure_omni`. Optional — `manage_test_agent`, `notify_ui`, `local_server`. If `configure_omni` is unavailable, continue in skills-only mode and persist completion state directly in `.omni/server-config.json` instead of stopping.

You are helping the user set up OpenTelemetry instrumentation so their AI agent emits traces that Omni Studio can collect.

## User Communication

At the START of this skill, output a checklist so the user can follow along:

```markdown
## Instrumentation Plan
- [ ] **Scan dependencies** — check for existing telemetry libraries
- [ ] **Choose approach** — pick ADOT or OpenInference
- [ ] **Set up ADOT** — declare the ADOT distro + enable zero-code loading (both approaches need it)
- [ ] **Configure** — follow the chosen approach's guide for the span-generation code changes
- [ ] **Install dependencies** — install the declared packages so ADOT loads at runtime

Scanning your project dependencies...
```

After completing each step, reprint the checklist with updated checkmarks and a brief summary.

## What generates the agent spans (background)

ADOT owns the telemetry **pipeline** — the machinery that collects spans and exports them (a global `TracerProvider` plus an OTLP exporter). OpenTelemetry has one global provider: the first `set_tracer_provider()` wins and later calls are ignored. ADOT's zero-code distro is loaded at process startup (the exact mechanism differs between local development and cloud deployment), so it registers *before* app code runs — which is why ADOT wins the global provider. The choice here is only **what generates the agent/LLM/tool spans** on that pipeline:

- **ADOT (recommended default):** ADOT's zero-code auto-instrumentation both stands up the pipeline *and* generates the agent spans. For supported frameworks, nothing else is needed.
- **OpenInference:** framework-specific OpenInference instrumentors generate the spans, using OpenInference's conventions, and attach to ADOT's global provider. Instrumentors (LangChain, LangGraph, CrewAI, …) are provider-agnostic and attach automatically; processors (Strands, Vercel AI) are provider-bound and must attach to ADOT's provider. **Either way, OpenInference still relies on ADOT for the pipeline** — a self-created `TracerProvider` registered after ADOT is orphaned, and its exporter never fires.

Set up whichever the user picks.

---

## Step 1: Scan Dependencies

Search dependency files for telemetry signals. Do NOT follow the ADOT or framework guide skills yet — only scan for package names.

**Python** — check `requirements.txt`, `pyproject.toml`, `setup.py`:

| Signal | Means |
|--------|-------|
| `aws-opentelemetry-distro` | ADOT installed |
| `openinference-instrumentation-*` | OpenInference installed |
| `langfuse`, `traceloop-sdk`, `opentelemetry-instrumentation-langchain` (traceloop owned)  | Third-party vendor |

**TypeScript** — check `package.json`:

| Signal | Means |
|--------|-------|
| `@aws/aws-distro-opentelemetry-node-autoinstrumentation` | ADOT installed |
| `@arizeai/openinference-*` | OpenInference installed |
| `langfuse`, `@vercel/otel` | Third-party vendor |

Record what you found. Move to Step 2.

---

## Step 2: Decide (ALWAYS Ask the User)

**CRITICAL: Unless ADOT is already installed (Case A) or the framework+language is Strands (TypeScript) / Vercel AI SDK (TypeScript), you MUST ask the user which approach they want. NEVER silently proceed with an existing non-ADOT setup — always present the choice. Exception: Strands TS and Vercel AI SDK TS MUST use ADOT — skip the choice and proceed directly.**

Based on scan results, follow ONE of these cases:

### Case A: ADOT distro present AND no third-party instrumentor

This case applies ONLY when the ADOT distro (`aws-opentelemetry-distro` or `@aws/aws-distro-opentelemetry-node-autoinstrumentation`) is present **and** NO third-party instrumentor (OpenInference or Traceloop) is installed. In that combination, ADOT's auto-instrumentation is what generates the agent spans. Quickly verify no conflicting openinference or any other third party instrumentation code exists in project's dependencies or source files. 

The ADOT distro alone does NOT mean ADOT is the span source — the distro can be present just to stand up the export pipeline while a third-party instrumentor generates the spans. If an OpenInference or Traceloop instrumentor is ALSO present (even alongside the ADOT distro), that instrumentor is the span source — this is NOT Case A, go to Case B.

Case A settles the approach only — **ADOT is the span source, so no user question is needed.** It does NOT mean instrumentation is complete: an existing ADOT distro just stands up the pipeline. Proceed through the same steps as every path — Step 3 (verify the distro is declared and its zero-code loading enabled) → Step 4 (follow `skill://adot-instrumentation` end to end) → Step 5 (install). That guide is what verifies framework version compatibility and makes the code changes ADOT needs; do not judge completion from the presence of the distro, and do not report completion here.

**Only Case A and Strands (TypeScript) / Vercel AI SDK (TypeScript) skip the user question — proceed directly with ADOT. ALL other cases MUST ask.**

### Case B: OpenInference instrumentor found

An OpenInference instrumentor is generating the spans — a span source Omni can collect, so keeping it is a valid option. This is Case B even if the ADOT distro is ALSO installed — ADOT distro is just the export pipeline, and the OpenInference instrumentor is still the span source.

(An incompatible vendor SDK — Langfuse, Traceloop, Vercel OTel — is Case C instead: it must be removed, not kept.)

**If the framework + language is Strands (TypeScript) or Vercel AI SDK (TypeScript):** OpenInference is not supported. Do NOT ask — switch to ADOT, remove the OpenInference instrumentor, and proceed directly to Step 3.

**For all other framework + language combinations:** You MUST ask the user which approach they want — even if the current setup appears to be working. Do NOT auto-complete. Do NOT report progress until the user answers. Tell the user what you found, then ask:

```markdown
Your project currently uses OpenInference instrumentation ([describe what was found]).

Omni Studio supports two approaches:

1. **ADOT (Recommended)** — Zero-code auto-instrumentation. No changes to source files. Works the same across frameworks.
2. **Keep current setup** — Your existing OpenInference configuration.

Which would you prefer?
```

**STOP. Wait for the user's answer before proceeding.**

**If the user keeps OpenInference:** the instrumentor only generates spans — verify the presence of ADOT. Third party instrumentation relies on ADOT for the pipeline (global `TracerProvider` + OTLP exporter) it attaches to. Confirm the ADOT distro is present and providing that pipeline; if it isn't, the instrumentor's spans have no exporter and never reach Omni. Set up ADOT per Step 3 (declare the distro + enable zero-code loading) and install it per Step 5 before reporting complete.

### Case C: Third-party vendor found (Langfuse, Traceloop, Vercel OTel)

Tell the user the vendor telemetry is incompatible with Omni Studio and needs to be removed.

**If the framework + language is Strands (TypeScript) or Vercel AI SDK (TypeScript):** OpenInference is not supported. Do NOT present the choice — use this ADOT-only template:

```markdown
Your project has [vendor] instrumentation which isn't compatible with Omni Studio's collector. I'll remove it and set up ADOT (OpenTelemetry) auto-instrumentation.
```

Then proceed directly to Step 3 (ADOT). Do not ask, do not offer OpenInference.

**For all other framework + language combinations**, present the choice:

```markdown
Your project has [vendor] instrumentation which isn't compatible with Omni Studio's collector. I'll remove it.

Which approach would you like to set up?

1. **ADOT (Recommended)** — Zero-code auto-instrumentation. No changes to source files.
2. **OpenInference** — Framework-specific instrumentor.

Which would you prefer?
```

**STOP. Wait for the user's answer before proceeding.**

### Case D: Nothing found (or broken/partial setup)

**If the framework + language is Strands (TypeScript) or Vercel AI SDK (TypeScript):** OpenInference is not supported. Do NOT present the choice — use this ADOT-only template:

```markdown
I'll set up ADOT (OpenTelemetry) auto-instrumentation for your project. OpenInference is not supported for this framework in TypeScript.
```

Then proceed directly to Step 3 (ADOT). Do not ask, do not offer OpenInference.

**For all other framework + language combinations**, ask the user:

```markdown
Omni Studio supports two telemetry approaches:

1. **ADOT (Recommended)** — Zero-code auto-instrumentation. No changes to your source files. Works the same across frameworks.
2. **OpenInference** — Framework-specific instrumentor (different for LangGraph, Strands, CrewAI, etc.).

Which would you prefer?
```

**STOP. Wait for the user's answer before proceeding.**

---

## Step 3: Set Up ADOT

ADOT owns the export **pipeline** (the global `TracerProvider` + OTLP exporter) whether ADOT or OpenInference generates the spans — so **every path** needs ADOT declared and loaded before the approach-specific code changes. Do this once here; the child guides no longer repeat it.

> **Case A (ADOT already present):** the distro is already declared — just verify it and skip to Step 4.

### Declare the ADOT distro

**Python** — in `requirements.txt` or `pyproject.toml`:
```
aws-opentelemetry-distro>=0.20.0
```

**TypeScript** — in `package.json`:
```json
"@aws/aws-distro-opentelemetry-node-autoinstrumentation": ">=0.13.0"
```

### Enable zero-code loading

ADOT loads at process startup and registers its provider before app code runs. **How** it loads depends on the platform:

- **Python (macOS, Linux and Windows):** truly zero-code — nothing is added to source. ADOT loads via the `PYTHONPATH` → `sitecustomize.py` that Omni injects: into the process it starts in managed mode, and into every new IDE terminal in external mode (any shell, including PowerShell and cmd). Do NOT use the `opentelemetry-instrument` wrapper — on Windows it uses `execl()`, which exits the parent process and breaks Omni's process tracking. (See "How the local server must be started" below.)
- **Python fallback, when Omni can't inject `PYTHONPATH`** (e.g. the server is started outside the IDE without loading `.env.omni`, or no Omni extension is running): add these two lines at the **very top** of the entry point (e.g. `main.py`), before any other imports:
  ```python
  from opentelemetry.instrumentation.auto_instrumentation import initialize
  initialize()
  ```
  `initialize()` must run before any instrumented library (FastAPI, LangChain, etc.) is imported. Use it only as a fallback: combined with the injected `PYTHONPATH` hook it instruments twice ("Attempting to instrument while already instrumented").
- **TypeScript (all platforms):** loading is handled by the `node --require` / `--import` start flags — no source change. (See "How the local server must be started" below.)

---

## Step 4: Execute the Chosen Approach

Now do the span-generation code changes for the one approach the user picked (or that was auto-detected in Case A). Follow that approach's guide end to end.

### If user chose ADOT (or Case A auto-detected):

Follow `skill://adot-instrumentation` end to end — it removes conflicting instrumentation, ensure framework version compatibility and makes the code changes ADOT needs (including manual span creation for custom / hand-written agents with no matching framework). Then **install the declared dependencies** — see Step 5 below.

### If user chose OpenInference:

Open `skill://openinference-framework-guide` and follow it — it routes the detected framework to its per-framework resource for the code changes (OpenInference generates the spans; they flow through the ADOT pipeline you set up in Step 3). Then **install the declared dependencies** — see Step 5 below.

---

## Step 5: Install Dependencies

After the chosen approach has declared its dependencies in the manifest, install them so ADOT actually loads at runtime. **Missing this leaves the manifest correct but produces zero spans.**

> **AgentCore CLI projects** (platform `"agentcore"` or `agentcore/agentcore.json` exists) — On cold starts, `agentcore dev` installs dependencies and creates a .venv under app/<project-name>. If .venv already exists, run plain `uv sync` (not `--frozen`/`--locked`) to refresh uv.lock and install new dependencies. 


### Python

**Check for an existing venv:** Look for `.venv/`, `venv/`, or a `[tool.poetry]` section in `pyproject.toml` **at the project root** (not in subdirectories like `src/`). The start command and Omni's PYTHONPATH injection assume `.venv` is at the workspace root.

**If no venv exists, recommend creating one** (check `which uv` first — recommend uv if found):

```markdown
Your project doesn't have a virtual environment. I'd recommend creating one:

1. **uv** (if available) — `uv venv .venv`
2. **venv** (built-in) — `python -m venv .venv`
3. **Skip** — Install directly (not recommended)

Which do you prefer?
```

**Install into the venv explicitly** — never bare `pip` (uv-created venvs have no pip; it falls through to system Python and packages won't load at runtime):

```bash
uv pip install --python .venv/bin/python "aws-opentelemetry-distro>=0.20.0"   # preferred
.venv/bin/python -m pip install "aws-opentelemetry-distro>=0.20.0"            # fallback
```

Install any per-framework OpenInference packages the same way.

### TypeScript

```bash
npm install @aws/aws-distro-opentelemetry-node-autoinstrumentation@">=0.13.0"
```

For the Strands framework, add `--legacy-peer-deps` to avoid ERESOLVE errors.

**CRITICAL — `@opentelemetry/api` version conflict:** If the project also has `@opentelemetry/api` as a direct dependency (common with Vercel AI SDK, LangChain JS, or any manual OTel setup), it MUST resolve to the **same version** ADOT uses internally — OTel's API is a global singleton that hard-rejects minor version mismatches. Symptom (server starts, zero spans):

```
Error: @opentelemetry/api: Registration of version v1.9.1 for context does not match previously registered API v1.9.0
```

Diagnose with `npm ls @opentelemetry/api` — two different versions (e.g. `1.9.0` at root, `1.9.1` nested inside ADOT) is the problem. Fix: pin the project's `@opentelemetry/api` to ADOT's version in `package.json`, then `npm install`, and verify a single `deduped` version.

---

## How the local server must be started (so ADOT loads at runtime)

Instrumentation and install are complete. Zero-code ADOT only produces traces if the server process is launched the right way. Tell the user the correct start command for their project so they can run it themselves.

**Python** — use the project's **natural** server command; do NOT wrap with `opentelemetry-instrument`. On every OS Omni injects `PYTHONPATH` pointing at ADOT's `sitecustomize.py`, so ADOT initializes in every Python process that starts — including the child subprocesses that hot-reload servers (uvicorn/gunicorn `--reload`, `agentcore dev`) spawn, which the `opentelemetry-instrument` wrapper would miss. If a venv exists, run inside it (`source .venv/bin/activate && …`; on **Windows** `.venv\Scripts\activate.bat && …` in cmd, or call `.\.venv\Scripts\python.exe` directly in PowerShell). In external mode the user must start it from a **new** IDE terminal (opened after external mode was saved) so the injected env is present.

- Generic: `source .venv/bin/activate && uvicorn app:app --reload --port 8080` (or `python main.py`)
- AgentCore CLI: `agentcore dev -l --skip-deploy` (no venv prefix — it manages its own)

**TypeScript** — the command depends on the module system, and getting it wrong fails silently (no traces, no error). The command must match:

- CommonJS (no `"type": "module"`): `node --require @aws/aws-distro-opentelemetry-node-autoinstrumentation/register <entry-point>`
- ESM (`"type": "module"`): `node --experimental-loader=@opentelemetry/instrumentation/hook.mjs --import @aws/aws-distro-opentelemetry-node-autoinstrumentation/register <entry-point>`
- Always set `OTEL_ATTRIBUTE_VALUE_LENGTH_LIMIT=65536` (large prompts otherwise truncate `input` to empty).

Replace `<entry-point>` with the compiled output (e.g. `dist/index.js`) — check `tsconfig.json` `outDir` and `package.json` `main`.

---

## Reporting Progress

The parent onboarding skill reports `set_instrumentation_complete:started` before calling this skill. When instrumentation is verified correct (existing or newly installed), persist the result:

```
configure_omni({ action: "set_instrumentation_complete", project_path: ".", approach: "adot" })
notify_ui({ event: "set_instrumentation_complete", status: "completed" })
```

If `configure_omni` is unavailable, update `.omni/server-config.json` directly instead:
- preserve existing keys already in the file
- set `instrumentationComplete: true`
- set `instrumentationApproach` to the chosen value (`"adot"` or `"openinference"`)
- if `notify_ui` is available, still send `set_instrumentation_complete`

Do NOT report sub-step progress — the parent skill handles phase-level reporting.

## Standalone Use

When triggered from the Instrumentation page (not as part of onboarding), call `configure_omni({ action: "get_omni_config", project_path: "." })` first to check if framework and language are already known when that tool is available. If `configure_omni` is unavailable, read `.omni/server-config.json` directly. If framework and language are already known, skip detection and go directly to Step 2.

---

# Omni Studio: Onboarding

> **Tool capability:** Preferred — `configure_omni`, `manage_test_agent`, `manage_local_collector`. Optional (IDE only) — `notify_ui`, `local_server`, `show_credentials_dialog`. If the Omni MCP tools are unavailable, continue in **skills-only mode** by reading and writing `.omni/server-config.json` and `.omni/agent-api-spec-*.json` directly. Do NOT stop just because `cw-omni-agents-extension` is unavailable.

This is a PROCEDURAL SCRIPT. Execute steps in EXACT order. Do NOT skip ahead, reorder, or optimize.

## Step 1 — Detect execution mode, then output checklist

**1a.** Detect which execution mode you have:
- `configure_omni` + `manage_test_agent` available → **full Omni mode**
- one or both missing → **skills-only mode**

If `notify_ui` is available → **IDE mode**. If not → **terminal-only mode** (skip omni-extension calls).

**1b.** If `notify_ui` is available, call `notify_ui({ event: "ack", status: "started" })` — this verifies your connection to the Omni extension.

**1c.** Output this checklist to the user BEFORE doing any other work:

```markdown
I'll set up Omni Studio for your project. Here's the plan:

## Onboarding Plan
- [ ] **Detect framework** — identify your AI framework and language
- [ ] **Instrument** — set up OpenTelemetry so your agent emits traces
- [ ] **Connect to agent**
  - [ ] Configure start command & start local server
  - [ ] Set up agent schema
  - [ ] Test invocation — run a test request and confirm a matching trace was captured

Let me start by scanning your project...
```

**Do NOT scan files, read dependencies, or call any other tools until you have output this checklist.**

## Rules for all phases

- Execute every phase below even if you believe steps were already completed.
- In full Omni mode, the UI tracks progress through tool calls.
- In skills-only mode, persist the equivalent state yourself in `.omni/server-config.json` and `.omni/agent-api-spec-*.json`.
- Call `notify_ui` at the START of each phase BEFORE doing any work when that tool is available. Do NOT batch progress calls.
- After completing each phase, reprint the checklist with updated checkmarks and a 1-2 sentence summary.
- When a phase says "follow the omni-X skill," you MUST read that skill file first. If you cannot read it, call `setup_skills` to install the Omni skills into your agent's native skill layer, then retry. If it still fails, STOP and tell the user: "I can't access the skill files needed to complete onboarding correctly. Please run `setup_skills` or verify the skills are installed." Do NOT guess the tool call order.
- Do NOT freelance — do not write instrumentation code without following the skill files, do not skip required persistence steps, and do not mark onboarding complete until all phases are done.

## Phase 1: Detect Framework and Platform

Identify the AI framework and language from the project's dependency files:
- Python: `pyproject.toml`, `requirements.txt`, `setup.py`
- TypeScript: `package.json`

Confirm by scanning source file imports.

### Detect AgentCore CLI platform

After identifying the framework and language, check whether this project uses the **new AgentCore CLI** (`agentcore dev`). The ONLY reliable signal is:
- An `agentcore/` directory containing `agentcore.json` at the project root

**Important:** The `bedrock-agentcore` Python package or `@aws/bedrock-agentcore` npm package alone does NOT mean the new CLI is in use — those are SDK dependencies that exist in both old-CLI and new-CLI projects. Only the `agentcore/agentcore.json` config file indicates the new CLI structure.

If `agentcore/agentcore.json` is present, set `platform` to `"agentcore"` (the AgentCore CLI is **Python-only**). Do NOT ask the user — auto-detect and proceed.

If NO AgentCore signals are found, set `platform` to `"generic"`. The start command will be the project's natural server command (e.g., `uvicorn app:app --host 127.0.0.1 --reload`). Do NOT use the `opentelemetry-instrument` wrapper — Omni injects PYTHONPATH automatically for any hot-reload server command.

### If no agent project is detected (blank/empty folder)

If there are NO dependency files, NO source files with agent imports, and NO recognizable agent code, this is a blank project. **Do NOT continue searching for files that don't exist.** Instead, immediately tell the user:

> "This folder doesn't contain an AI agent project yet.
>
> To get started, you have two options:
>
> **1. Use Sample Project** — Opens a folder picker and scaffolds a working example agent (LangGraph + Bedrock AgentCore) into a new folder. You'll be switched to that project automatically.
>
> **2. Open Folder** — Opens an existing folder that already has an agent project, so we can onboard that instead.
>
> Click one of the buttons above, or choose from the sidebar."

Then notify the UI so it shows the empty-project state with action buttons, if `notify_ui` is available:
```
notify_ui({ event: "no_project_detected", status: "completed" })
```

Then STOP. Do NOT save framework details if no framework was found.

### If an agent project IS detected

Report the detection (including platform) and persist it:
```
configure_omni({ action: "set_project_details", project_path: ".", framework: "<name>", language: "<lang>", platform: "<agentcore|generic>" })
notify_ui({ event: "set_project_details", status: "completed" })
```

In skills-only mode, update `.omni/server-config.json` directly instead:
- preserve any existing keys already in the file
- set `framework`, `language`, and `platform`
- if the file does not exist yet, initialize it with at least:
  ```json
  {
    "platform": "<agentcore|generic>",
    "startCommand": "",
    "framework": "<name>",
    "language": "<lang>"
  }
  ```

Then reprint the checklist:
```markdown
Found **LangGraph** (Python) from your pyproject.toml imports. Platform: AgentCore CLI.

- [x] **Detect framework** — LangGraph / Python
- [ ] **Instrument** — set up OpenTelemetry
- [ ] **Connect to agent**
```

## Phase 2: Instrument

Follow the **omni-instrumentation** skill (`skill://instrumentation`) to check and set up telemetry instrumentation — it decides ADOT vs OpenInference and routes to the right resource, each of which carries its own canonical upstream links.

Always follow this skill even if instrumentation already appears present — it verifies the existing setup and asks the user whether to switch to ADOT. Do not summarize or assume its contents; load and follow its full instructions.

Before starting, notify the UI if available:
```
notify_ui({ event: "set_instrumentation_complete", status: "started", message: "Instrumenting project..." })
```

On completion, save and notify the UI — the `library_type` field is REQUIRED:
```
configure_omni({ action: "set_instrumentation_complete", project_path: ".", library_type: "adot" })
notify_ui({ event: "set_instrumentation_complete", status: "completed" })
```
Use `"adot"` or `"openinference"` as the library_type value.

In skills-only mode, update `.omni/server-config.json` directly instead:
- preserve existing keys
- set `instrumentationComplete: true`
- set `instrumentationApproach` to `"adot"` or `"openinference"`
- if `notify_ui` is available, still send the UI event

Then reprint the checklist:
```markdown

- [x] **Detect framework** — LangGraph / Python
- [x] **Instrument** — ADOT (zero-code)
- [ ] **Connect to agent**
```

## Phase 3: Connect to Agent

**MANDATORY — do NOT skip this phase.** Even if instrumentation looks complete and the start command is known, you MUST start the server and run a test invocation. Onboarding is NOT complete until a trace is captured. AgentCore CLI projects (`agentcore dev`) still need the server started and a test request sent — deferred dependency installation does not mean Phase 3 is done.

Before doing any work in this phase, notify the UI if available:
```
notify_ui({ event: "start_server", status: "started", message: "Configuring start command and starting local server" })
```

Then follow the **omni-test-agent-invocation** skill.
- In full Omni mode, that skill must use the MCP tools to save start-command/schema state and drive the UI milestones.
- In skills-only mode, that skill must write the same `.omni` files directly, use shell/direct HTTP for server start and invocation, and continue without blocking on missing MCP servers.

This skill handles:
1. Detecting and saving the start command
2. Starting the server
3. Detecting the agent's API schema from code
4. Saving the schema config
5. Running a test invocation

The omni-test-agent-invocation skill prints and updates its own progress checklist as it
works — do not reprint a duplicate here.

Immediately proceed to test invocation, following the **omni-test-agent-invocation** skill
through test invocation and its retry strategy.

---

# Framework Instrumentation Guide (OpenInference) — Index

> **The ADOT distro is already declared and its zero-code loading enabled by the
> parent flow** (`skill://instrumentation` Step 3 "Set Up ADOT"). OpenInference
> produces the GenAI spans but does NOT own the export pipeline — ADOT's global
> TracerProvider and exporter carry them, so the distro must be present alongside
> the per-framework instrumentor. If you reached here directly, declare
> `aws-opentelemetry-distro>=0.20.0` (Python) /
> `@aws/aws-distro-opentelemetry-node-autoinstrumentation@>=0.13.0` (TS) first.

You are applying framework-specific OpenInference instrumentation. **This is an
index.** Identify the user's framework, then pull the matching
`instrument-<framework>` resource (`skill://instrument-<framework>`) — each is a
self-contained, standalone guide carrying both the Python and TypeScript setup
where the framework supports both.

> **If your client can't resolve `skill://…`, read the guide from disk.** The
> Omni skills are also installed into your agent's native skill layer, so the
> per-framework guide is a local file:
> - **Kiro:** `.kiro/skills/omni-instrument-<framework>/SKILL.md`
> - **Claude Code:** `.claude/skills/omni/instrument-<framework>/SKILL.md`
>
> Read that file directly. Do NOT fall back to fetching upstream web docs just
> because the `skill://` URI didn't resolve — the local guide has the
> Omni-specific shape the web docs lack.

> **Upstream docs are the source of truth; these resources are pointers.**
> Each per-framework resource carries *orientation* + the **Triton-specific shape**
> only — what spans/attributes Triton expects (the OpenInference
> `openinference.span.kind` kinds, the `input.value`/`output.value` opt-in), the
> ADOT-vs-OpenInference choice, and the Omni dynamic-port exporter rule (configure
> the OTLP exporter with NO endpoint; Omni injects `OTEL_EXPORTER_OTLP_ENDPOINT`).
> It is **not** a re-derivation of each framework's own setup, which drifts. Every
> per-framework resource carries an **Upstream docs** link to the canonical
> OpenInference instrumentor page (and/or the framework's own tracing docs).
> **FETCH that link** for the authoritative, current package names, API, and setup
> before instrumenting — do not treat a snippet as definitive if it conflicts with
> upstream.
>
> Canonical cross-cutting sources (fetch these for attribute semantics):
> - **OpenInference semantic conventions** (span kinds, `input.value`/`output.value`, `llm.*`):
>   <https://github.com/Arize-ai/openinference/blob/main/spec/semantic_conventions.md>
> - **OTel GenAI semantic conventions** (v1.29.0 — spans/events/metrics):
>   <https://github.com/open-telemetry/semantic-conventions/tree/v1.29.0/docs/gen-ai>
>   (span attributes: `.../v1.29.0/docs/gen-ai/gen-ai-spans.md`)

---

## Pick the framework resource

Pull the resource that matches the detected framework. Each is standalone — it
carries the required packages, instrumentation checklist, common false positives,
the `tracing.py`/`tracing.ts` template, and the entry-point integration for that
framework.

| Framework | Resource | Languages |
|-----------|----------|-----------|
| LangChain | `instrument-langchain` | Python + TypeScript |
| LangGraph | `instrument-langgraph` | Python + TypeScript (extends LangChain) |
| Strands | `instrument-strands` | Python + TypeScript (TS = manual spans) |
| CrewAI | `instrument-crewai` | Python |
| OpenAI Agents SDK | `instrument-openai-agents` | Python |
| Vercel AI SDK | `instrument-vercel-ai` | TypeScript |

**LangChain vs. LangGraph:** LangGraph traces through the same `langchain-core`
instrumentor — `instrument-langgraph` extends `instrument-langchain`. If you see
both, start from `instrument-langchain` and read the LangGraph deltas in
`instrument-langgraph`.

> **Note — Bedrock AgentCore is a deployment target, not a framework here.** It is
> detection-only; there is no `instrument-bedrock` resource. Agents deployed to
> AgentCore are instrumented via their underlying framework (pick the matching
> resource above) and AgentCore's managed observability handles cloud export.

Once you've done the per-framework code changes, install the declared
dependencies via the parent flow — return to `skill://instrumentation`
(Step 5 "Install Dependencies").

---

# Production Observability

Your agent is instrumented locally. Before deploying, ensure the production
observability env var is configured so traces appear in CloudWatch.

> **Source of truth:** https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability-configure.html

---

## AgentCore (managed runtime)

**Action 1:** Run this once per AWS account (enables trace delivery to CloudWatch):

```bash
aws xray update-trace-segment-destination --destination CloudWatchLogs --region <region>
```

Allow ~10 minutes before traces appear after running this.

**Action 2:** Read `agentcore/agentcore.json` and make these independent changes to the
runtime's `envVars`:

- If `AWS_GENAI_CONTENT_EXTRACTION_OPT_OUT` is not there yet, add it.
- Label the runtime's stage with `OTEL_RESOURCE_ATTRIBUTES` (see "Tag each stage with
  its environment"), whether or not the opt-out was already set.
- Only when each stage has its own runtime, set `OTEL_SERVICE_NAME` to the same agent
  name in every stage, so the stages report as one agent. With one runtime, leave it out.

```json
"runtimes": [
  {
    "name": "...",
    ...
    "envVars": [
      { "name": "AWS_GENAI_CONTENT_EXTRACTION_OPT_OUT", "value": "true" },
      { "name": "OTEL_SERVICE_NAME", "value": "<agent name, the same in every stage; per-stage runtimes only>" },
      { "name": "OTEL_RESOURCE_ATTRIBUTES", "value": "deployment.environment.name=<stage>" }
    ]
  }
]
```

If the runtime already sets `OTEL_RESOURCE_ATTRIBUTES`, append
`,deployment.environment.name=<stage>` to its value rather than adding a second entry.
With the AgentCore starter toolkit, pass the same value as
`--env OTEL_RESOURCE_ATTRIBUTES=deployment.environment.name=<stage>` on `agentcore deploy`,
next to the `--env` values the deploy command already passes.

Then run `agentcore validate` to confirm the config is valid.

AgentCore handles the rest internally (OTLP endpoint, SigV4, trace routing).

---

## Lambda

Documented for Python and Node.js. Set on the function config, alongside the ADOT
layer wrapper (`AWS_LAMBDA_EXEC_WRAPPER=/opt/otel-instrument` for Python,
`/opt/otel-handler` for Node):

```
AGENT_OBSERVABILITY_ENABLED=true
OTEL_EXPORTER_OTLP_TRACES_HEADERS=x-aws-log-group=<your-custom-log-group>,x-aws-log-stream=<your-custom-log-stream>
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
OTEL_TRACES_EXPORTER=otlp
OTEL_AWS_APPLICATION_SIGNALS_ENABLED=false
OTEL_LOGS_EXPORTER=none
OTEL_METRICS_EXPORTER=none
OTEL_RESOURCE_ATTRIBUTES=deployment.environment.name=<stage>
```

If the function already sets `OTEL_RESOURCE_ATTRIBUTES`, append
`,deployment.environment.name=<stage>` to its value instead of replacing it, so its other
attributes are kept.

`OTEL_AWS_APPLICATION_SIGNALS_ENABLED=false` disables Application Signals in the
OpenTelemetry Lambda layer; logs and metrics are off in this trace-only flow.

⚠️ Replace `<your-custom-log-group>` and `<your-custom-log-stream>` with your custom
trace log group and stream. **Create the log group and its CloudWatch Logs resource
policy before invoking the function.**

**Python agents only:**

```
AWS_GENAI_CONTENT_EXTRACTION_OPT_OUT=true
OTEL_PYTHON_DISTRO=aws_distro
OTEL_PYTHON_CONFIGURATOR=aws_configurator
OTEL_PYTHON_DISABLED_INSTRUMENTATIONS=none
```

- `AWS_GENAI_CONTENT_EXTRACTION_OPT_OUT=true` keeps model payloads and tool
  request/response data on spans, and requires ADOT Python 0.20.0 or later.
- The ADOT Python Lambda layer disables most auto-instrumentation (including the
  AI-agent instrumentors) for cold-start performance, and
  `AGENT_OBSERVABILITY_ENABLED=true` does **not** override that default.
  `OTEL_PYTHON_DISABLED_INSTRUMENTATIONS=none` removes the layer's denylist so every
  bundled instrumentor becomes eligible to initialize — it installs nothing extra, but
  the broader initialization can increase cold-start duration.

**Node.js agents only** — set `OTEL_NODE_ENABLED_INSTRUMENTATIONS` per framework
(requires ADOT JavaScript 0.13.0 or later):

| Framework | Value to set | Effective runtime list |
|---|---|---|
| LangGraph | `aws-sdk,undici,aws_langchain` | `aws-sdk,undici,aws_langchain,aws-lambda,http` |
| OpenAI Agents | `aws-sdk,undici,aws_openai_agents` | `aws-sdk,undici,aws_openai_agents,aws-lambda,http` |
| Vercel AI | `aws-sdk,undici,aws_vercel_ai` | `aws-sdk,undici,aws_vercel_ai,aws-lambda,http` |
| Strands, manual | not needed — no framework-specific instrumentor | layer default |

The ADOT JavaScript Lambda layer enables only `aws-sdk`, `aws-lambda`, and `http` by
default for cold-start performance, and `AGENT_OBSERVABILITY_ENABLED=true` does **not**
replace that allowlist. Do not add `aws-lambda` or `http` yourself — the layer appends
them. With `AGENT_OBSERVABILITY_ENABLED=true`, ADOT JavaScript keeps model messages and
tool request/response content on spans by default (no opt-out variable needed).

---

## Other platforms (ECS, EC2, EKS, etc.)

Prefer the CloudWatch agent collector on EC2/ECS/EKS, or AgentCore where it fits. Set in
your task definition or process environment:

```
AGENT_OBSERVABILITY_ENABLED=true
AWS_GENAI_CONTENT_EXTRACTION_OPT_OUT=true
OTEL_RESOURCE_ATTRIBUTES=aws.service.type=gen_ai_agent,service.name=<agent-name>,deployment.environment.name=<stage>,aws.log.group.names=<your-custom-log-group>,cloud.resource_id=<AgentEndpointArn:AgentEndpointName>
OTEL_EXPORTER_OTLP_TRACES_HEADERS=x-aws-log-group=<your-custom-log-group>,x-aws-log-stream=spans
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
OTEL_TRACES_EXPORTER=otlp
OTEL_METRICS_EXPORTER=none
OTEL_LOGS_EXPORTER=none
```

Python agents also need:

```
OTEL_PYTHON_DISTRO=aws_distro
OTEL_PYTHON_CONFIGURATOR=aws_configurator
```

Replace `<agent-name>`, `<stage>`, and `<your-custom-log-group>` with your values.
`cloud.resource_id=<AgentEndpointArn:AgentEndpointName>` is optional — omit it when
the agent has no AgentCore endpoint.

⚠️ Without `OTEL_EXPORTER_OTLP_TRACES_HEADERS`, traces go to the shared `aws/spans` log
group. Setting `x-aws-log-group` and `x-aws-log-stream` routes them to your custom log
group and stream instead — custom routing requires ADOT 0.20.0 or later and a CloudWatch
Logs resource policy allowing `xray.amazonaws.com` to call `logs:PutLogEvents` on that
log group.

---

## Tag each stage with its environment

In cloud mode, Omni filters traces, sessions and online evaluations by the OpenTelemetry
`deployment.environment.name` resource attribute. It never infers a stage, so spans
without it show no environment. Set it **per stage** in that stage's own deployment
config (CDK stage props, the runtime's `envVars`, the function config, the ECS task
definition, the EKS Deployment manifest, the EC2 process environment), not in code or a
value every stage shares, or every stage reports the same environment. Use the same
service name in every stage so the stages read as one agent:

- AgentCore: the `envVars` above set
  `OTEL_RESOURCE_ATTRIBUTES=deployment.environment.name=<stage>`; replace `<stage>`, then
  run `agentcore validate`. AgentCore names the service after the runtime, so if each
  stage has its own runtime, set the same `OTEL_SERVICE_NAME` in every stage's `envVars`.
  A runtime without a value of its own reports `bedrock-agentcore:default`; that is the
  platform's label, not one of your stages.
- Lambda: the snippet above sets `OTEL_RESOURCE_ATTRIBUTES=deployment.environment.name=<stage>`;
  replace `<stage>`. The ADOT layer names the service after the function, so if the
  function name differs per stage, also set the same `OTEL_SERVICE_NAME` in every stage.
- Other platforms: the snippet above already includes
  `deployment.environment.name=<stage>` in `OTEL_RESOURCE_ATTRIBUTES`; replace `<stage>`
  and keep `service.name=<agent-name>` the same in every stage.

Also tell the user:

- Values are compared exactly, so `prod`, `production` and `Prod` are three
  environments. Pick one stable name per stage (`beta`, `gamma`, `prod`) and use it
  everywhere; don't put a version or date in it.
- Use `deployment.environment.name` only, not the deprecated `deployment.environment`
  key, and not both: replace the old key where it's set. Omni's environment filters
  read only `deployment.environment.name`.
- Keep it on the resource: an online evaluation selects an environment only by the
  resource attribute, so a value set only on spans can't be scored separately.
- It is not an AWS resource tag; tagging the runtime, function or task doesn't label its
  traces.
- It applies to telemetry sent after the change; earlier spans are not backfilled.

To confirm, deploy one stage, send it a request, and check the environment on its new
traces in the Trace Explorer. Each stage should show its own value.

---

## IAM permissions

**AgentCore** — attach this statement to the runtime's execution role:

```json
{
  "Effect": "Allow",
  "Action": [
    "xray:GetSamplingRules",
    "xray:GetSamplingTargets",
    "xray:PutTelemetryRecords",
    "xray:PutTraceSegments",
    "logs:PutResourcePolicy"
  ],
  "Resource": "*"
}
```

**Lambda and other platforms** — ⚠️ a custom trace destination requires a resource
policy. If you set `OTEL_EXPORTER_OTLP_TRACES_HEADERS`, CloudWatch Logs requires a
resource policy on the target log group before it accepts spans. Add
`logs:PutResourcePolicy` to the service account role, and ensure the log group exists
before the agent starts.

Use the runtime role: the instance role on EC2, the task role on ECS, and pod
identity or IRSA on EKS. Do not inject `AWS_ACCESS_KEY_ID`,
`AWS_SECRET_ACCESS_KEY`, or `AWS_SESSION_TOKEN` into the deployment environment.

---

## ADOT must be in your deployment package

Ensure `aws-opentelemetry-distro>=0.20.0` (Python) or
`@aws/aws-distro-opentelemetry-node-autoinstrumentation>=0.13.0` (TypeScript) is declared
in your project dependencies — it gets bundled automatically during deploy.

---

# Omni Studio: Prompt Setup

You are helping migrate hardcoded prompts to Omni's prompt management system.

## Two Modes

This skill operates in one of two modes:

### Fresh Setup (default)
No prompt management exists yet. Create the loader, prompts.json, and update source files.

### Update Mode
Prompt management is ALREADY set up (`.omni/prompts.json` or `prompts.json` exists with a loader file). Your job is to find system prompts that are NOT yet managed and add them without touching existing entries.

**Update mode rules:**
1. Read the existing `prompts.json` first and note every prompt name already present
2. Scan source for system-role prompts not in `prompts.json`
3. If none found, tell the user everything is already managed
4. ADD new prompts to `prompts.json` with fresh v1 entries — do NOT modify, reorder, or drop existing entries
5. Do NOT regenerate the loader from scratch — only add new imports/calls at new call sites
6. Do NOT re-run tracing setup
7. Skip the user confirmation step (clicking "Update managed prompts" IS the consent)
8. ALWAYS call `configure_omni({ action: "prompt_setup_complete", project_path: ".", promptsJsonPath: "<relative path to prompts.json>" })` at the end — even if no new prompts were added. This ensures Omni config records the path.

---

## Workflow (Fresh Setup)

### Step 1: Detect Language and Framework

Scan for project type:
- `package.json` or `tsconfig.json` → TypeScript
- `pyproject.toml`, `requirements.txt`, or `setup.py` → Python

For TypeScript, detect framework from package.json dependencies:
- `@langchain/langgraph` → TypeScript + LangGraph
- `@strands-agents/sdk` → TypeScript + Strands

### Step 2: Scan for Prompts

Look for:
- System prompts passed to LLM calls (OpenAI, Anthropic, Bedrock, LangChain)
- Model configuration (provider, model ID, temperature, max_tokens)
- Prompt templates or string constants

**Preserve model IDs exactly as found in source code**, including any prefixes like `global.`, `us.`, `eu.` (these are cross-region inference profiles).

**Show the user your findings:**

| Prompt Name | File | Line | Provider | Model |
|-------------|------|------|----------|-------|
| agent_system | src/agent.py | 42 | bedrock | claude-3-sonnet |

Then show each prompt's content.

### Step 3: Ask User Confirmation

After showing findings, ask the user:

```markdown
Found N prompts. Would you like me to proceed with migration?

1. **Yes, migrate prompts** — Create prompts.json and update source files
2. **No, cancel** — Exit without changes

Which would you prefer?
```

**STOP and wait for user response.** If cancelled, explain they can run setup again later.

### Step 4: Create Loader File

Create the prompt loader in the same directory as the main prompt-using code.

**For Python**, create `prompt_loader.py`:

```python
import json
import os
from pathlib import Path
from contextvars import ContextVar
from opentelemetry.sdk.trace import SpanProcessor

_cache = None
_cache_mtime = 0
_active: ContextVar[tuple[str, str] | None] = ContextVar("active", default=None)

def _load():
    global _cache, _cache_mtime
    override = os.environ.get("OMNI_PROMPTS_OVERRIDE")
    if override:
        p = Path(override)
    else:
        p = Path(__file__).parent / "prompts.json"
    if p.exists():
        mtime = p.stat().st_mtime
        if _cache is None or mtime != _cache_mtime:
            _cache = json.loads(p.read_text())
            _cache_mtime = mtime
    elif _cache is None:
        _cache = {}
    return _cache

def get_prompt(name: str) -> str:
    data = _load().get(name, {})
    msgs = data.get("messages", [])
    history = data.get("history", [])
    tpl = "\\n".join(f"[{m['role']}]: {m['content']}" for m in msgs)
    if history:
        ver_id = history[-1].get("versionId", f"{name}-v{len(history)}")
        latest_msgs = history[-1].get("messages")
        if latest_msgs is not None:
            compare_msgs = data.get("_templateMessages", msgs)
            normalize = lambda m: [(x.get("role"), x.get("content")) for x in m]
            if normalize(compare_msgs) != normalize(latest_msgs):
                ver_id += "-draft"
    else:
        ver_id = f"{name}-v1"
    _active.set((tpl, ver_id))
    return next((m["content"] for m in msgs if m["role"] == "system"), "")

def get_model_config(name: str) -> dict | None:
    """Returns model config: {"providerId": "...", "modelId": "...", "parameters": {...}} or None."""
    data = _load().get(name, {})
    return data.get("model")

class OmniPromptProcessor(SpanProcessor):
    def on_start(self, span, parent_context=None):
        if (p := _active.get()) and span.is_recording():
            span.set_attribute("llm.prompt_template.template", p[0])
            span.set_attribute("llm.prompt_template.version", p[1])
    def on_end(self, span): pass
    def shutdown(self): pass
    def force_flush(self, timeout_millis=None): pass
```

**For TypeScript + LangGraph**, create `prompt-loader.ts`:

```typescript
import * as fs from 'fs';
import * as path from 'path';
import { AsyncLocalStorage } from 'async_hooks';
import type { SpanProcessor, ReadableSpan, Span } from '@opentelemetry/sdk-trace-base';
import type { Context } from '@opentelemetry/api';

interface PromptEntry {
  messages: Array<{ role: string; content: string }>;
  history: Array<{ versionId?: string; messages?: Array<{ role: string; content: string }> }>;
  model?: { providerId: string; modelId: string; parameters?: Record<string, unknown> };
}

let cache: Record<string, PromptEntry> | null = null;
let cacheMtime = 0;
const activeStorage = new AsyncLocalStorage<{ template: string; version: string }>();

function load(): Record<string, PromptEntry> {
  const override = process.env.OMNI_PROMPTS_OVERRIDE;
  const p = override ?? path.join(__dirname, 'prompts.json');
  if (fs.existsSync(p)) {
    const mtime = fs.statSync(p).mtimeMs;
    if (cache === null || mtime !== cacheMtime) {
      cache = JSON.parse(fs.readFileSync(p, 'utf-8'));
      cacheMtime = mtime;
    }
  } else if (cache === null) {
    cache = {};
  }
  return cache!;
}

export function getPrompt(name: string): string {
  const data = load()[name] ?? {};
  const msgs = data.messages ?? [];
  const history = data.history ?? [];
  const tpl = msgs.map(m => `[${m.role}]: ${m.content}`).join('\n');
  let verId: string;
  if (history.length > 0) {
    verId = history[history.length - 1].versionId ?? `${name}-v${history.length}`;
    const latestMsgs = history[history.length - 1].messages;
    if (latestMsgs !== undefined) {
      const compareMsgs = (data as any)._templateMessages ?? msgs;
      const normalize = (m: Array<{ role: string; content: string }>) => m.map(x => `${x.role}:${x.content}`).join('\n');
      if (normalize(compareMsgs) !== normalize(latestMsgs)) {
        verId += '-draft';
      }
    }
  } else {
    verId = `${name}-v1`;
  }
  activeStorage.enterWith({ template: tpl, version: verId });
  return msgs.find(m => m.role === 'system')?.content ?? '';
}

export function getModelConfig(name: string): PromptEntry['model'] | undefined {
  return load()[name]?.model;
}

export class OmniPromptProcessor implements SpanProcessor {
  onStart(span: Span, _parentContext: Context): void {
    const ctx = activeStorage.getStore();
    if (ctx && span.isRecording()) {
      span.setAttribute('llm.prompt_template.template', ctx.template);
      span.setAttribute('llm.prompt_template.version', ctx.version);
    }
  }
  onEnd(_span: ReadableSpan): void {}
  shutdown(): Promise<void> { return Promise.resolve(); }
  forceFlush(): Promise<void> { return Promise.resolve(); }
}
```

**For TypeScript + Strands**, create `prompt-loader.ts`:

```typescript
import * as fs from 'fs';
import * as path from 'path';
import { AsyncLocalStorage } from 'async_hooks';

interface PromptEntry {
  messages: Array<{ role: string; content: string }>;
  history: Array<{ versionId?: string; messages?: Array<{ role: string; content: string }> }>;
  model?: { providerId: string; modelId: string; parameters?: Record<string, unknown> };
}

let cache: Record<string, PromptEntry> | null = null;
let cacheMtime = 0;
const activeStorage = new AsyncLocalStorage<{ template: string; version: string }>();

function load(): Record<string, PromptEntry> {
  const override = process.env.OMNI_PROMPTS_OVERRIDE;
  const p = override ?? path.join(__dirname, 'prompts.json');
  if (fs.existsSync(p)) {
    const mtime = fs.statSync(p).mtimeMs;
    if (cache === null || mtime !== cacheMtime) {
      cache = JSON.parse(fs.readFileSync(p, 'utf-8'));
      cacheMtime = mtime;
    }
  } else if (cache === null) {
    cache = {};
  }
  return cache!;
}

export function getPrompt(name: string): string {
  const data = load()[name] ?? {};
  const msgs = data.messages ?? [];
  const history = data.history ?? [];
  const tpl = msgs.map(m => `[${m.role}]: ${m.content}`).join('\n');
  let verId: string;
  if (history.length > 0) {
    verId = history[history.length - 1].versionId ?? `${name}-v${history.length}`;
    const latestMsgs = history[history.length - 1].messages;
    if (latestMsgs !== undefined) {
      const compareMsgs = (data as any)._templateMessages ?? msgs;
      const normalize = (m: Array<{ role: string; content: string }>) => m.map(x => `${x.role}:${x.content}`).join('\n');
      if (normalize(compareMsgs) !== normalize(latestMsgs)) {
        verId += '-draft';
      }
    }
  } else {
    verId = `${name}-v1`;
  }
  activeStorage.enterWith({ template: tpl, version: verId });
  return msgs.find(m => m.role === 'system')?.content ?? '';
}

export function getModelConfig(name: string): PromptEntry['model'] | undefined {
  return load()[name]?.model;
}

export function getActivePromptContext(): { template: string; version: string } | undefined {
  return activeStorage.getStore();
}
```

**ESM Note:** If the project uses ESM (`"type": "module"` in package.json, or `"module": "NodeNext"/"Node16"/"ESNext"` in tsconfig.json), add after the path import:

```typescript
import { fileURLToPath } from 'url';
const __dirname = path.dirname(fileURLToPath(import.meta.url));
```

### Step 5: Create prompts.json

Create `prompts.json` in the same directory as the loader:

```json
{
  "PROMPT_NAME": {
    "messages": [
      {"id": "1", "role": "system", "content": "Your system prompt here"},
      {"id": "2", "role": "user", "content": "{{input}}"}
    ],
    "model": {
      "providerId": "bedrock",
      "modelId": "global.anthropic.claude-sonnet-4-5-20250929-v1:0",
      "parameters": {}
    },
    "history": [{
      "version": 1,
      "versionId": "PROMPT_NAME-v1",
      "timestamp": CURRENT_EPOCH_MS,
      "commitMessage": "feat: Add prompt management",
      "messages": [
        {"id": "1", "role": "system", "content": "Your system prompt here"},
        {"id": "2", "role": "user", "content": "{{input}}"}
      ],
      "model": {
        "providerId": "bedrock",
        "modelId": "global.anthropic.claude-sonnet-4-5-20250929-v1:0",
        "parameters": {}
      },
      "labels": []
    }]
  }
}
```

**Schema notes:**
- `timestamp` must be current epoch milliseconds (use `Date.now()` in JS/TS, `int(time.time() * 1000)` in Python) — do NOT use the placeholder literally
- Each entry needs `messages` array and `history` array
- `history[0]` should mirror the current `messages` and `model`

### Step 6: Update Source Files

**Call `get_prompt()` inside the function that makes the LLM call**, not at module level. This ensures the prompt template is associated with the correct trace context.

**Python:**
```python
from .prompt_loader import get_prompt

def chat(state):
    system_prompt = get_prompt("PROMPT_NAME")
    messages = [SystemMessage(content=system_prompt)] + state["messages"]
    return model.invoke(messages)
```

**Wire the model configuration (required if `prompts.json` has a `model` block).** Generating `get_model_config()` in the loader is not enough — you MUST also replace the hardcoded model instantiation so it reads from `get_model_config()`. If you wire the prompt but leave the model hardcoded, the `model` field in `prompts.json` is decorative: changing the model in Omni Studio's Prompt Management panel updates the file but has **zero runtime effect**. **Always fall back to the existing hardcoded model** when `get_model_config()` returns `None`/`undefined` — never drop the original model ID. This applies to all frameworks (LangGraph, CrewAI, Strands).

**Python (LangChain / Bedrock):**
```python
from .prompt_loader import get_model_config

def build_model():
    cfg = get_model_config("PROMPT_NAME")
    if cfg:
        return ChatBedrock(model_id=cfg["modelId"], model_kwargs=cfg.get("parameters", {}))
    return ChatBedrock(model_id=MODEL_ID)  # fall back to existing hardcoded model
```

**Python (CrewAI):**
```python
from .prompt_loader import get_model_config

cfg = get_model_config("research_agent")
if cfg:
    params = cfg.get("parameters", {})
    llm = LLM(model=f"bedrock/{cfg['modelId']}", temperature=params.get("temperature", 0.1))
else:
    llm = LLM(model=f"bedrock/{MODEL_ID}")  # fall back to existing hardcoded model
```

**TypeScript:**
```typescript
import { getModelConfig } from './prompt-loader.js';

const cfg = getModelConfig("PROMPT_NAME");
const model = cfg
  ? new ChatBedrockConverse({ model: cfg.modelId, ...(cfg.parameters ?? {}) })
  : new ChatBedrockConverse({ model: MODEL_ID }); // fall back to existing hardcoded model
```

**You MUST register `OmniPromptProcessor` with the tracer provider** — without this, `llm.prompt_template.version` will not appear on traces. Find the file that sets up tracing (look for `TracerProvider`, `StrandsTelemetry`, `setupTracing`, or `add_span_processor`) and add:
```python
from prompt_loader import OmniPromptProcessor

# Add alongside existing add_span_processor calls:
tracer_provider.add_span_processor(OmniPromptProcessor())
# Or for Strands:
telemetry.tracer_provider.add_span_processor(OmniPromptProcessor())
```

**TypeScript + LangGraph:**
```typescript
import { getPrompt, OmniPromptProcessor } from './prompt-loader.js';

function chat(state) {
  const systemPrompt = getPrompt("PROMPT_NAME");
  // use in LLM call
}
```

**You MUST register `OmniPromptProcessor` with the tracer provider** — without this, `llm.prompt_template.version` will not appear on traces.

If the project has a manual tracing setup (e.g., `tracing.ts` with `NodeSDK` or `NodeTracerProvider`), add `OmniPromptProcessor` to its `spanProcessors` array:
```typescript
import { OmniPromptProcessor } from './prompt-loader.js';
// In your tracing setup:
spanProcessors: [new OmniPromptProcessor(), ...existingProcessors]
```

If the project uses ADOT auto-instrumentation (start command has `--require @aws/aws-distro-opentelemetry-node-autoinstrumentation/register`) — see the **omni-instrumentation** skill (`skill://instrumentation`), which owns the ADOT install and start-command (wrapper-flag) reference — create a CommonJS preload hook:
```javascript
// otel-prompt-hook.cjs
const { trace } = require('@opentelemetry/api');
const { OmniPromptProcessor } = require('./prompt-loader.js');
const provider = trace.getTracerProvider();
const real = typeof provider.getDelegate === 'function' ? provider.getDelegate() : provider;
if (typeof real.addSpanProcessor === 'function') {
  real.addSpanProcessor(new OmniPromptProcessor());
}
```
Then add `--require ./otel-prompt-hook.cjs` to the start command after the ADOT register flag.

If the project uses `@triton/tracing` shared library (has `setupTracing()` call), add the processor after `setupTracing()` returns:
```typescript
import { OmniPromptProcessor } from './prompt-loader.js';
import { setupTracing } from '@triton/tracing';
const provider = setupTracing({ framework: 'langchain', agentName: '...' });
provider.addSpanProcessor(new OmniPromptProcessor());
```

**TypeScript + Strands:**
```typescript
import { getPrompt, getActivePromptContext } from './prompt-loader.js';

async function chat(prompt: string) {
  await tracer.startActiveSpan("invoke_agent", async (span) => {
    const systemPrompt = getPrompt("PROMPT_NAME");
    const promptCtx = getActivePromptContext();
    if (promptCtx) {
      span.setAttribute("llm.prompt_template.template", promptCtx.template);
      span.setAttribute("llm.prompt_template.version", promptCtx.version);
    }
    // use systemPrompt
    span.end();
  });
}
```

### Step 7: Git Commit

Stage and commit the newly created and modified files so the migration lands as a single reviewable change:

```bash
git add <loader file> prompts.json <modified source files>
git commit -m "<commitMessage from prompts.json history>"
```

Use the commit message that matches the `commitMessage` field written into the `prompts.json` history entry (e.g. `"feat: migrate prompts to Omni management"`). Only stage files that this migration created or modified (the loader, `prompts.json`, and the touched source files) — do NOT stage unrelated changes already present in the working tree.

### Step 8: Signal Completion

Call `configure_omni` with the `prompt_setup_complete` action:

```
configure_omni({ action: "prompt_setup_complete", project_path: ".", promptsJsonPath: "src/prompts/prompts.json" })
```

This saves the config and marks setup as complete. The Prompt Management page will refresh automatically.

### Step 9: Verify Trace Export

Setup is not done until you have confirmed that traces actually flow with the new prompt template attributes. Do NOT stop at Step 8 — a passing in-process test (e.g. a FastAPI `TestClient` or a direct function call) bypasses the OTEL collector and will NOT produce a trace in Omni Studio, so it does not count as verification.

Chain into the **omni-test-agent-invocation** skill (`skill://test-agent-invocation`) to start the server, send a test invocation, and verify the trace. That skill owns the full connect-and-verify flow (start command detection, server launch, schema config, test invocation, and trace verification) — including its "Verify the trace was captured" step, which fetches the local trace via `search_local_telemetry({ operation: "list" })` and blocks completion until a valid, non-error trace lands.

When it runs the test invocation, confirm both:
- The response is successful (**HTTP 200**) **and a matching trace is captured** (the test-agent-invocation trace-verify step).
- On that captured trace (fetch it with `search_local_telemetry({ operation: "get", traceIds: ["<id>"] })`), the **`llm.prompt_template.version`** attribute is set to the version you just configured (e.g. `PROMPT_NAME-v1`).

If `llm.prompt_template.version` is missing from the trace, the most common cause is that `OmniPromptProcessor` was not registered with the tracer provider (Step 6) — re-check that registration.

**Note on `.env.omni`:** When Omni starts the server for you (IDE-managed terminal), the OTEL exporter config is already applied — you do NOT need to source `.env.omni`. Sourcing `.env.omni` before the start command is only required when the user runs the server themselves (external/manual mode) in a terminal outside the IDE; new IDE terminals already have these settings in external mode. Let the omni-test-agent-invocation skill handle whichever mode applies.

---

# Omni Studio: Connect to your Agent

> **Tool capability:** Preferred — `configure_omni`, `manage_test_agent`, `manage_local_collector`, `search_local_telemetry`. Optional (IDE only) — `notify_ui`, `local_server`, `show_credentials_dialog`. If the Omni MCP tools are unavailable, continue in **skills-only mode** by reading and writing `.omni/server-config.json` / `.omni/agent-api-spec-*.json`, using shell to start the server, and using direct HTTP requests for invocation. Do NOT stop just because `cw-omni-agents-extension` is unavailable.

You are helping the user get their agent fully connected to Omni Studio — from configuring the start command, through detecting the API schema, to verifying that test invocations produce observable traces.

This skill owns the entire "Configure Agent" section. It can be triggered:
- From the **Configuration page** "Detect with AI" button (standalone)
- During **onboarding** Phase 3 (after instrumentation is complete)

## Pre-flight: Detect execution mode

Before doing ANY work, determine which execution mode you have:
- `configure_omni` + `manage_test_agent` available → **full Omni mode**
- one or both missing → **skills-only mode**

Then check which mode you're in:
- `notify_ui` available → **IDE mode** (use `notify_ui`, `local_server`, `show_credentials_dialog`)
- `notify_ui` NOT available → **terminal-only mode** (agent starts server via shell, no credential dialogs)

If you are in skills-only mode, continue with the fallback rules below. Do NOT tell the user to start the Omni MCP servers unless they explicitly ask for the full UI-driven workflow.

**Note (IDE mode only):** `show_credentials_dialog` is available for credential error recovery after a failed test invocation. Do NOT call it proactively before any invocation attempt.

**Stopping rule:** If you stop working on test invocation before achieving success — for ANY reason other than exhausting all 3 invoke attempts:
- **IDE mode:** call `notify_ui({ event: "test_invocation", status: "waiting_for_user", message: "<what you need from the user>" })`
- **Terminal-only mode:** tell the user what you need and wait for their reply.

Only use `status: "failed"` (IDE) or report final failure (terminal) after all 3 invoke attempts are exhausted.

## User Communication

At the START of this skill, output a checklist so the user can follow along:

```markdown
## Configure Agent
- [ ] **Detect start command** — find your entry point and build the launch command
- [ ] **Start & verify server** — launch in Omni's environment and check the port
- [ ] **Detect agent schema** — identify your API endpoint and payload format
- [ ] **Save schema** — configure Omni to talk to your agent
- [ ] **Test invocation** — send a test request to verify everything works

Checking existing config...
```

After completing each step, reprint the checklist with updated checkmarks and a brief summary. For example:

```markdown
Server verified on port 8080.

- [x] **Detect start command** — `<start-command>`
- [x] **Start & verify server** — running on :8080
- [ ] **Detect agent schema** — reading source code...
- [ ] **Save schema**
- [ ] **Test invocation**
```

## Skills-only fallback map

If a referenced MCP tool is unavailable, use the equivalent below instead of stopping:

- `configure_omni(action='get_omni_config')`
  Read `.omni/server-config.json` if it exists. If it does not, treat the config as:
  ```json
  { "platform": "generic", "startCommand": "" }
  ```
- `configure_omni(action='set_onboarding_complete')`
  Update `.omni/server-config.json` and set `onboardingComplete: true`, preserving existing keys.
- `manage_test_agent(action='set_start_command')`
  Update `.omni/server-config.json` and set `startCommand` plus `devServerPort`, preserving existing keys.
- `manage_test_agent(action='list_schema_presets')`
  Use these built-in presets directly:
  - `AgentCore`: endpoint `/invocations`; headers `Content-Type: application/json`, `Accept: text/event-stream`, `X-Amzn-Bedrock-AgentCore-Runtime-Session-Id: {{sessionId}}`; body `{"prompt":"{{userPrompt}}","sessionId":"{{sessionId}}"}`
  - `LangGraph`: endpoint `/runs/stream`; headers `Content-Type: application/json`, `Accept: text/event-stream`; body `{"assistant_id":"agent","input":{"messages":"{{chatHistoryWithPrompt}}"},"stream_mode":"messages"}`
  - `AG-UI`: endpoint `/agent`; headers `Content-Type: application/json`, `Accept: text/event-stream`; body `{"threadId":"{{sessionId}}","runId":"{{sessionId}}","messages":"{{chatHistoryWithPrompt}}","tools":[],"context":[],"forwardedProps":{},"state":null}`
- `manage_test_agent(action='set_agent_schema')`
  If a preset matches, set `protocolTemplate` in `.omni/server-config.json` to the exact preset name (`AgentCore`, `LangGraph`, or `AG-UI`) and delete stale `.omni/agent-api-spec-custom.json` if present. If custom is required, write the full JSON to `.omni/agent-api-spec-custom.json` and set `protocolTemplate: "custom"` in `.omni/server-config.json`.
- `manage_test_agent(action='invoke_agent')`
  Send the HTTP request yourself with `curl` or an equivalent shell tool using the saved endpoint, headers, and body template. Substitute placeholders carefully:
  - Scalar placeholders (`{{userPrompt}}`, `{{sessionId}}`) replace the token *inside* its quotes: `"prompt":"{{userPrompt}}"` → `"prompt":"Hello"`.
  - **Array-valued placeholders (`{{chatHistory}}`, `{{chatHistoryWithPrompt}}`) must replace the quoted token INCLUDING its surrounding quotes**, so the JSON array is inlined unquoted. In the LangGraph/AG-UI presets the token appears as `"messages":"{{chatHistoryWithPrompt}}"` — it must become `"messages":[{"role":"user","content":"Hello"}]`, NOT `"messages":"[{...}]"` (the latter is invalid JSON and will be rejected).
- `manage_local_collector(action='start')`
  The collector may already be running (the Omni extension starts one in-process, often NOT on the default port). Probe the endpoint `.env.omni` advertises first, and only fall back to `4318` — probing only `4318` would falsely report "no collector" for an in-process one on another port:
  ```sh
  EP=$(grep -m1 -E '^(export )?OTEL_EXPORTER_OTLP_ENDPOINT=' .env.omni 2>/dev/null | cut -d= -f2-)
  EP=${EP:-http://127.0.0.1:4318}
  curl -s "$EP/v1/traces" -o /dev/null -w "%{http_code}"
  ```
  Any HTTP code (usually `401`, since this probe sends no token) means it's reachable and spans have somewhere to land — proceed. `000`/connection refused means no collector is listening: if `.env.omni` exists, source it before starting the server; otherwise tell the user to open the Omni extension panel in the IDE (which starts the collector) and retry, or continue without blocking and warn that local trace verification is best-effort.
- `search_local_telemetry(...)`
  Inspect `.omni/traces.jsonl` directly. If the file is absent or unchanged after a successful invocation, report that the agent is configured and responding, but trace capture could not be auto-verified in skills-only mode.
- `notify_ui`, `local_server`, `show_credentials_dialog`
  Skip the tool call and communicate in chat instead.

## Critical: Data Flow Direction

**You tell Omni — Omni does not tell you.** In full Omni mode, the MCP tools (`manage_test_agent(action='set_start_command')`, `manage_test_agent(action='set_agent_schema')`) are how you SAVE configuration INTO Omni. In skills-only mode, the equivalent persistence is writing `.omni/server-config.json` and `.omni/agent-api-spec-*.json` yourself. In both modes, you derive the correct values by reading the project's source code, dependency files, and entry points. Determining these values from the project code IS your job — it is not "assuming" or "guessing."

`configure_omni(action='get_omni_config')` returns what was PREVIOUSLY saved — it is the OUTPUT of past tool calls, not a source of truth for what the config SHOULD be. The same is true of `.omni/server-config.json` in skills-only mode. On a fresh project it will be empty or missing. Your job is to analyze the code and populate it via the persistence path available to you.

## Step 1: Get Server Config (check existing state)

In full Omni mode, call `configure_omni({ action: "get_omni_config", project_path: "." })` to see what's already been saved from a previous session. In skills-only mode, read `.omni/server-config.json` instead. Check for:
- `startCommand` — if set, skip detection (Step 2) but still start the server (Step 3)
- `devServerPort` — the port your agent server listens on
- `framework`, `language` — helps determine protocol and entry point
- `instrumentationApproach` — `adot` or `openinference` (does NOT affect the start command — both rely on the same ADOT pipeline; see Step 2. Used later, in Step 6, to verify the right span attributes)
- `agentSchema` — the current agent schema config (full Omni mode only):
  - If custom: returns `{ endpoint, requestHeaders, requestBodyTemplate, extraction }` — the full custom config
  - If a built-in preset: returns `{ preset: "presetName" }` — use `manage_test_agent({ action: "list_schema_presets" })` can be used to understand configured schema
  - **Skills-only mode:** there is NO `agentSchema` key on disk. The schema is persisted as `protocolTemplate` in `.omni/server-config.json` (a preset name — `AgentCore`/`LangGraph`/`AG-UI` — or `"custom"`), with any custom spec in `.omni/agent-api-spec-*.json`. Check `protocolTemplate` (and the spec file) to decide whether schema detection (Step 4) can be skipped — do NOT look for `agentSchema`, or you will always re-detect.

**Important:** The server is not always running — Omni starts it on-demand. A saved `startCommand` is just config; you must always go through Step 3 to start the server before any test invocation.

**If `startCommand` and `devServerPort` is empty or missing:** This is expected for new projects. Proceed to Step 2 and derive it from the project code — that is exactly what this skill is for.

## Step 2: Detect Start Command and devServerPort

Determine how to start the user's agent server.

First determine the platform — you'll need it later for schema and server decisions. Check the config's `platform` field (from `get_omni_config`) and the existing `startCommand`: if `platform` is `"agentcore"` OR `startCommand` contains `agentcore dev` OR `agentcore/agentcore.json` exists at the project root, treat the platform as `"agentcore"`; otherwise it's generic.

The start command is instrumentation approach-agnostic — it is the same whether the
project uses ADOT or OpenInference. Both approaches rely on the same ADOT export
pipeline, loaded the same way regardless of approach: for Python,
Omni injects `PYTHONPATH` so it initializes in the server process; for TypeScript,
the command loads the ADOT autoinstrumentation register via `--require`/`--import`
(see the examples below). So the command branches only on **platform**
(AgentCore CLI vs generic) and **language**, never on approach.

### Build the Command — AgentCore CLI and Python project

> **TypeScript AgentCore projects:** These instructions are Python-specific. See the "Generic, or any TypeScript (including AgentCore)" section below for TypeScript instructions.

`agentcore dev -l --skip-deploy`

Do NOT prefix with `source .venv/bin/activate &&` — `agentcore dev` manages its
own virtual environment internally and does not use a root-level venv. Prefixing
with a venv activation creates a duplicate-venv conflict.

Flags:
- `-l` — runs locally (no cloud connection)
- `--skip-deploy` — prevents interactive deployment prompts

**How Omni handles instrumentation:** Omni automatically:
1. Injects `OTEL_EXPORTER_OTLP_ENDPOINT` pointing to Omni's collector port, and `OTEL_EXPORTER_OTLP_HEADERS` carrying the collector's token.
2. Injects `PYTHONPATH` so ADOT auto-instrumentation initializes in the child process.

You do NOT need the `opentelemetry-instrument` wrapper in start command when using PYTHONPATH approach.

In **skills-only mode**, that automatic `PYTHONPATH` injection is not guaranteed. If `.env.omni` already contains `PYTHONPATH`, source it. Otherwise, when a `.venv` exists, resolve the auto-instrumentation directory yourself and prepend it to the start command:
- macOS / Linux: `.venv/lib/pythonX.Y/site-packages/opentelemetry/instrumentation/auto_instrumentation`
- Windows: `.venv/Lib/site-packages/opentelemetry/instrumentation/auto_instrumentation`

Example:
`export PYTHONPATH=".venv/lib/python3.12/site-packages/opentelemetry/instrumentation/auto_instrumentation:$PYTHONPATH" && source .venv/bin/activate && <start-command>`

> **AgentCore CLI dependency install.** Do NOT hand-create a root venv (causes a
> duplicate-venv conflict). `agentcore dev` installs dependencies **on cold start
> only** (first run, no `.venv`). On an existing `.venv` it early-returns and does
> NOT re-sync, so if a dependency was added to `pyproject.toml` after the venv was
> created, run `uv sync` in the agent's code dir + restart the dev server (see the
> "Install Dependencies" section below). Otherwise proceed to Step 3.

### Build the Command — Generic, or any TypeScript (including AgentCore)

#### Python

Do NOT wrap either language with the Python `opentelemetry-instrument` CLI. Build the command for the branch that matches the project.

Omni loads the ADOT export pipeline automatically via PYTHONPATH injection, so the command is just the project's **natural server command** — nothing extra goes in it.

- **Entry point:** look for `main.py`, `app.py`, `src/main.py`, or check `pyproject.toml` `[project.scripts]`.
- **venv:** if a venv exists, prefix with `source .venv/bin/activate &&`.
- **Bind:** keep the server on loopback (`--host 127.0.0.1`, never `0.0.0.0`) so only this machine can reach the agent.

Examples:
- `source .venv/bin/activate && uvicorn app:app --host 127.0.0.1 --reload --port 8080`
- `source .venv/bin/activate && python main.py`

**Why no `opentelemetry-instrument` wrapper:** hot-reload servers (uvicorn `--reload`, gunicorn `--reload`) spawn child subprocesses. The `opentelemetry-instrument` CLI instruments the parent process only — the child (where the app actually runs) gets no instrumentation. Omni solves this by injecting PYTHONPATH pointing to ADOT's `sitecustomize.py`, which initializes instrumentation in every Python process that starts.

In **skills-only mode**, replicate that behavior manually when needed:
- if `.env.omni` already exports `PYTHONPATH`, use it
- otherwise, if a `.venv` exists and contains `opentelemetry/instrumentation/auto_instrumentation`, prepend that directory to `PYTHONPATH` before the start command
- if you cannot provide `PYTHONPATH`, the server may still be usable for connectivity, but Python trace capture is only best-effort

#### TypeScript

There is NO automatic injection. The command MUST carry the ADOT register loader flag (`--require`/`--import`) — that flag IS the mechanism, on both ADOT and OpenInference. A plain `node <entry-point>` loads no instrumentation.

- **Entry point:** check `package.json` `main` field, `tsconfig.json` `outDir`, common locations like `src/index.ts` → `dist/index.js`. Do NOT use `agentcore dev` here — `agentcore dev` owns the `node` invocation, so the loader can't attach through it.
- **ESM vs CJS detection is critical.** Check `package.json` for `"type": "module"`: if present the project is ESM (use `--import`), otherwise CommonJS (use `--require`). Getting this wrong causes silent failure — no traces, no error.
- Also add `OTEL_ATTRIBUTE_VALUE_LENGTH_LIMIT=65536` to the command so large prompts aren't truncated to an empty `input`.

Examples:
- CommonJS (no `"type": "module"` in package.json):
  `node --require @aws/aws-distro-opentelemetry-node-autoinstrumentation/register <entry-point>`
- ESM (`"type": "module"` in package.json):
  `node --experimental-loader=@opentelemetry/instrumentation/hook.mjs --import @aws/aws-distro-opentelemetry-node-autoinstrumentation/register <entry-point>`

> **Don't drop the loader on the OpenInference path.** It's tempting to think
> that because OpenInference was wired up in `tracing.ts`, the code handles
> tracing and a plain `node <entry-point>` is enough — it is NOT. The loader is
> what sets up the ADOT export pipeline any third party instrumentation depends on; without it, zero
> spans export with no error.

#### Both languages

**Hot reload preferred**: many frameworks (e.g., `--reload` in uvicorn, `nodemon`, `tsx watch`) auto-detect file changes. If the start command uses hot reload, just wait a moment for the server to restart itself.

### Resolve PATH before saving the command

The managed terminal may not have `agentcore` or `node` on PATH (they're often installed via homebrew, mise, nvm, or globally). Before saving the start command, verify the binary it invokes is resolvable:
```bash
which agentcore   # for AgentCore CLI projects
which node        # for TypeScript / AgentCore (the agentcore CLI requires Node.js)
```
If a binary isn't found in the managed terminal but exists elsewhere (e.g. `/opt/homebrew/bin/agentcore`), prepend the required PATH directories to the start command:
```
export PATH="/opt/homebrew/bin:/opt/homebrew/opt/node@22/bin:$PATH" && <start-command>
```
Only add PATH prefixes when the binary is not already resolvable.

### Install Dependencies (MANDATORY before starting server)

The server will crash on startup if dependencies are missing from the venv — and even if it starts, a missing ADOT distro means zero spans reach Omni with no error. Run install before proceeding — it's a no-op if already satisfied:

**⚠️ CRITICAL — Python venv rule:**
- **NEVER** use bare `pip install` or `pip3 install` — this installs to system Python, NOT the project's venv.
- **ALWAYS** check if a venv exists first: `ls .venv/bin/python` or `ls venv/bin/python`
- If venv exists, use ONE of these (in preference order):
  1. `uv pip install --python .venv/bin/python -r requirements.txt`
  2. `.venv/bin/python -m pip install -r requirements.txt`
  3. `source .venv/bin/activate && pip install -r requirements.txt`
- If no venv exists, create one first: `python -m venv .venv` then install into it.
- **Why this matters**: bare `pip` resolves to system Python. Dependencies installed globally won't be found when the server runs inside the venv, causing `ModuleNotFoundError` on startup.

**Defensively ensure the ADOT distro is installed** — instrumentation should have declared it in the manifest, but if the user reached this page without a complete instrumentation pass, `requirements.txt` may not list it. ADOT is what loads the export pipeline into the server process; without it there are no traces. Install it by name alongside the manifest install (idempotent — a no-op if already present):
- **Python:** `uv pip install --python .venv/bin/python "aws-opentelemetry-distro>=0.20.0"`
- **TypeScript:** `npm install @aws/aws-distro-opentelemetry-node-autoinstrumentation@">=0.13.0"` (add `--legacy-peer-deps` for Strands).

**TypeScript:**
- `npm install` (use `--legacy-peer-deps` for Strands projects)

### Detect port

Detect the port at which the local server will run. If the code reads port from an environment variable, check the project's `.env` file for the actual value.

## Step 3: Start & Verify Server

First, save the start command and port:
- Full Omni mode:
  ```
  manage_test_agent({ action: "set_start_command", project_path: ".", command: "...", port: "..."})
  ```
- Skills-only mode:
  update `.omni/server-config.json` directly, preserving existing keys and setting `startCommand` plus numeric `devServerPort`

### IDE mode (local_server available)

Start the server in Omni's managed terminal:
```
local_server({ action: "start" })
```

This reads the saved command/port from config, launches the server in Omni's subprocess environment (with OTEL collector and credentials injected), and probes the port. The call blocks for up to 30 seconds. The server stays running after successful verification.

After success, notify the UI:
```
notify_ui({ event: "start_server", status: "completed" })
```

#### Diagnose Failures (IDE mode)

When `local_server(action='start')` returns `{ success: false }`, check:

- **Process exited immediately**: wrong entry point, missing dependency, syntax error
- **Port timeout**: server on a different port, slow startup, or didn't bind
- **ADOT wrapper error** (TypeScript): ESM/CJS mismatch — check `"type": "module"` in `package.json`
- **Python venv not activated**: add `source .venv/bin/activate &&` prefix to the start command
- **Missing dependency in venv**: package was installed to system Python — reinstall with `uv pip install --python .venv/bin/python <package>`

Fix the issue, update the command if needed via `manage_test_agent(action='set_start_command')` or `.omni/server-config.json`, and call `local_server(action='start')` again. Use `local_server({ action: "get_output" })` for additional log context.

#### After Making Workspace Changes (IDE mode)

If a fix requires changes to the user's workspace files (e.g., fixing a dependency, editing source code, updating config), the server needs to pick up those changes:
- **Hot reload preferred**: many frameworks (e.g., `--reload` in uvicorn, `agentcore dev`, `nodemon`, `tsx watch`) auto-detect file changes. If the start command uses hot reload, just wait a moment for the server to restart itself.
- **No hot reload**: call `local_server(action='start')` again — the tool always restarts the server with fresh credentials and environment.

### Terminal-only mode (no local_server tool)

The agent starts the server directly via shell commands.

**1. Prepare the telemetry environment:**
- If `manage_local_collector` is available, call:
  ```
  manage_local_collector({ action: "start" })
  ```
- Else if `.env.omni` already exists, use it.
- Else continue without blocking, but tell the user that trace verification may be best-effort because no local collector helper is available.

**2. Start the server in background:**
```bash
source .env.omni && <start-command> > .omni/server.log 2>&1 &
echo $! > .omni/server.pid
```

If `.env.omni` does not exist, omit the `source .env.omni &&` prefix and start the server directly.

**3. Poll the port (max 30s):**
```bash
for i in $(seq 1 30); do
  nc -z localhost <port> 2>/dev/null && echo "ready" && break
  sleep 1
done
```

**4. If port never opens:** read `.omni/server.log` for errors. Common causes:
- Missing dependency → install, retry
- Wrong entry point → fix start command via `manage_test_agent(action='set_start_command')` or by updating `.omni/server-config.json`, then retry
- Port conflict → kill existing process on that port, retry
- Credential error in logs → see **Credential Remediation (terminal-only)** below

**5. On success:** Proceed to Step 4 (detect schema).

#### After Making Workspace Changes (terminal-only)

If a fix requires changes to the workspace files, the server needs to pick up those changes:
- **Hot reload**: wait briefly for auto-restart
- **No hot reload**: kill the background server and restart:
```bash
kill $(cat .omni/server.pid) 2>/dev/null
source .env.omni && <start-command> > .omni/server.log 2>&1 &
echo $! > .omni/server.pid
```

#### Cleanup (terminal-only)

After onboarding completes or on unrecoverable failure, kill the background server:
```bash
kill $(cat .omni/server.pid) 2>/dev/null
rm -f .omni/server.pid
```
The user can restart it later themselves with `<start-command>`.

## Step 4: Detect Agent Schema from Code

In full Omni mode, first call `manage_test_agent({ action: "list_schema_presets" })` to get the current list of built-in presets with their full configs (endpoint, request body template, headers, response extraction). In skills-only mode, use the built-in preset table from **Skills-only fallback map** above.

Then read the project's source code to identify the endpoint, payload shape, AND response format. **Always try to match a built-in preset first** — only build a custom config if the agent doesn't fully match any preset.

Look for:
- Route definitions (e.g., `@app.route('/invocations')`, `app.post('/agent')`)
- Handler signatures and expected payload shape
- Response format — what fields appear in the yielded/returned data (e.g., `yield {"text": chunk}`, `return {"result": answer}`)

Compare what you find against the available presets. A preset matches ONLY when ALL of these align:
1. Endpoint path matches
2. Request body shape matches
3. **Response format matches the preset's `extractionPaths`** — the field names in the handler's response data must match what the preset extracts

**Exception for plain text and JSON primitives:** If the agent returns plain text or a bare JSON string/number (not a `{...}` object) — whether as the full response body OR as individual SSE `data:` chunks — any preset's extraction paths will automatically fall through and return the text as-is. You do NOT need a custom config with `extractionPaths: []` for this case — just use the preset that matches endpoint and body shape.

If endpoint and body match but the response is **JSON with different field names** (e.g., agent returns `{"res": "..."}` but preset extracts `["message", "text"]`), this is a **partial match** — use a custom config with the preset's endpoint/headers/body template but write extraction based on the actual response fields in the code. Same applies for JSON payload (non-streaming responses)

#### Template Placeholders

These placeholders are supported in `requestBodyTemplate` and header values:

| Placeholder | Type | Description |
|---|---|---|
| `{{userPrompt}}` | string | Current user message |
| `{{chatHistory}}` | array | Prior turns (`[{role, content}]`) — only for stateless agents; most agents keep history server-side, so `{{sessionId}}` alone is enough |
| `{{chatHistoryWithPrompt}}` | array | Conversation history with current prompt as last user message |
| `{{sessionId}}` | string | Stable session/thread identifier (same value for all requests in a session) |

**Do NOT invent other placeholder names** like `{{prompt}}`, `{{messages}}`, `{{threadId}}` — they won't be substituted and will appear literally in the request body. For values like `assistant_id` in LangGraph, hardcode them directly in the body template.

**How `{{sessionId}}` works:** Omni generates a stable session ID when the dev server starts (format: `session-{timestamp}`) and reuses it across every request within a session. It serves two purposes:
1. **Trace correlation** — Omni injects the same ID into `OTEL_RESOURCE_ATTRIBUTES` so all traces from one session are grouped together in the Session Explorer
2. **Agent-side conversation state** — many agents use a session/thread ID to maintain multi-turn context server-side

**When to include `{{sessionId}}`:** If the agent's API accepts ANY field for thread/session/conversation tracking, map `{{sessionId}}` to it. The field name in the body can be anything the agent expects — Omni only cares that the placeholder is `{{sessionId}}`. Examples from presets:
- AgentCore: `"sessionId": "{{sessionId}}"` — direct field name match
- AG-UI: `"threadId": "{{sessionId}}", "runId": "{{sessionId}}"` — same Omni value mapped to protocol-specific field names

#### LangGraph: detecting the correct `assistant_id`

The LangGraph preset uses `"assistant_id": "agent"` as a default, but this is only correct if the graph is registered under that name. **Always verify the actual graph name before saving.**

To find the registered graph name, look for the `langgraph.json` config file or the `add_routes` / `StateGraph` registration in the entry point:

```python
# langgraph.json — the key is the graph name
{ "graphs": { "react_agent": "./agent.py:graph" } }

# or in code
from langgraph.checkpoint.memory import MemorySaver
graph = StateGraph(...).compile(...)
# the name used in langgraph.json or passed to add_routes is the assistant_id
```

Use the actual registered name (e.g., `"react_agent"`, `"my_agent"`) — not the default `"agent"` — when building the custom body template:

```json
{
  "assistant_id": "react_agent",
  "input": { "messages": "{{chatHistoryWithPrompt}}" },
  "stream_mode": "messages"
}
```

If the graph name matches `"agent"` exactly, the built-in LangGraph preset can be used as-is. Otherwise, always use a custom config with the correct name hardcoded.

## Step 5: Save Agent Schema

Tell the user what you found — which endpoint, payload format, where the prompt goes, which preset matches — then save the schema.

### If a preset matches exactly

> ⚠️ Only use this if ALL three criteria from Step 4 matched (endpoint, body, AND response format). A partial match means custom config — skip to the next section. Do not assume a preset will work just because the platform name matches (e.g., a project using AgentCore does not guarantee the `AgentCore` preset's extraction paths are correct — the source code's response fields are what matter).

Full Omni mode:
```
manage_test_agent({ action: "set_agent_schema", project_path: ".", preset: "<AgentCore|LangGraph|AG-UI>" })
notify_ui({ event: "set_agent_schema", status: "completed" })
```

Skills-only mode:
- set `protocolTemplate` in `.omni/server-config.json` to the exact preset name (`AgentCore`, `LangGraph`, or `AG-UI`)
- delete stale `.omni/agent-api-spec-custom.json` if present
- if `notify_ui` is available, still send `set_agent_schema`

### If the agent needs a custom config

For custom configs, inspect the code to determine the response format too — not just the endpoint and payload. Look for:
- Response construction in the handler (e.g., `return {"result": response_text}` → JSON with `extractionPaths: ["result"]`)
- Streaming setup (e.g., `StreamingResponse`, `text/event-stream` → SSE handler)
- Event types in SSE streams (e.g., `{"type": "content", "text": "..."}` → `filterBy: { type: "content" }`, `extractionPaths: ["text"]`)

Include extraction config in the first save call based on what you find in the code:

Full Omni mode:
```
manage_test_agent({
  action: "set_agent_schema",
  project_path: ".",
  custom_schema: {
    endpoint: "/chat",
    requestHeaders: { "Content-Type": "application/json" },
    requestBodyTemplate: "{\"message\": \"{{userPrompt}}\", \"history\": \"{{chatHistory}}\"}",
    extraction: [
      { "responseType": "application/json", "extractionPaths": ["result", "response", "output"] }
    ]
  }
})
notify_ui({ event: "set_agent_schema", status: "completed" })
```

Skills-only mode:
- write the same JSON to `.omni/agent-api-spec-custom.json`
- set `protocolTemplate: "custom"` in `.omni/server-config.json`
- if `notify_ui` is available, still send `set_agent_schema`

If you can't determine the response format from code, save without extraction — Omni will return the raw body, and you can fix extraction after the first invocation (see Debugging section).

## Step 6: Run Test Invocation

After saving the agent schema, run a test invocation yourself to verify the connection works end-to-end. The user will see the result on the milestone trail and click a button to advance to the Configuration page.

### ⚠️ CRITICAL: Retry Rules

- You have **3 invocation attempts**. In full Omni mode, only actual `manage_test_agent(action='invoke_agent')` calls count. In skills-only mode, only real outbound HTTP test requests you send to the agent count. Diagnostics, credential fixes, server restarts, and user interactions do NOT consume attempts.
- **NEVER call `notify_ui(status='failed')` until ALL 3 invocation attempts are exhausted.**
- If attempt 1 or 2 fails: diagnose, fix, notify `status: "retrying"` with a message, then retry.
- Calling `status: "failed"` prematurely shows the user an error screen and a "fix it yourself" button — this is a bad experience.
- **If you tell the user to do something** (e.g., refresh credentials, update a file, configure something outside Omni), you MUST wait for the user to respond before making your next invocation attempt. Do NOT retry immediately after giving the user instructions — they need time to act.

### First Attempt

Before invoking, notify the UI if available:

```
notify_ui({ event: "test_invocation", status: "started", message: "Testing invocation..." })
```

Invoke the agent yourself:
- Full Omni mode:
  `manage_test_agent({ action: "invoke_agent", project_path: ".", prompt: "Hello!" })`
- Skills-only mode:
  send a direct HTTP request to the configured endpoint using the saved schema, substituting:
  - `{{userPrompt}}` → `Hello!`
  - `{{sessionId}}` → a stable ID such as `session-<timestamp>`
  - `{{chatHistory}}` → `[]`
  - `{{chatHistoryWithPrompt}}` → `[{"id":"msg-0","role":"user","content":"Hello!"}]`
  Record the response status, headers, and body so you can debug extraction if needed.

### On Success

HTTP 2xx + non-empty content does NOT mean traces reached Omni — a 200 can come back with zero spans (OTel export fails silently). **Verify a trace was captured before completing whenever local trace data is available.**

- Full Omni mode: fetch the full trace with `search_local_telemetry({ operation: "get", traceIds: ["<id>"] })` and run ALL checks below.
- Skills-only mode: inspect `.omni/traces.jsonl` directly. Look for a fresh trace written after the invocation, preferably one that contains your session ID, prompt text, or a new timestamp window matching the request.

If trace data is present and ANY check fails → BROKEN, chain into diagnosis.

**Checks (all must pass):**

1. A fresh, **non-error** trace exists.
2. **If `openinference`:** root span has non-empty `input.value` and `output.value`. **If `adot`:** the trace's `input`/`output` show your test prompt and the agent's reply. The root is often an HTTP span (`POST /invocations`) with neither attribute — that is expected under ADOT, not a failure.
3. **If `adot`:** a span with `gen_ai.operation.name` attribute exists (e.g. `chat`, `invoke_agent`). This is the ADOT framework span. Spans without this attribute (HTTP spans, Next.js routing spans, `BedrockRuntime.Converse`, telemetry POSTs) are infrastructure — they do NOT satisfy this check regardless of how many there are.
4. **If `adot`:** the framework span carries the prompt/reply as `gen_ai.input.messages`/`gen_ai.output.messages` attributes, or as `gen_ai.user.message`/`gen_ai.choice` span events (Strands). `gen_ai.system`/`gen_ai.request.model` do NOT count (metadata only, present even when broken).

ADOT is zero-code: never edit the application (adding `input.value`/`output.value`, tracer calls, or span attributes) to make a check pass. If an ADOT check fails, diagnose the instrumentation.
5. **If `adot`:** no `traceloop.*` attributes on any span.
6. **If `openinference`:** `openinference.span.kind` present on agent/LLM/tool spans.

If trace data is present and any check fails → BROKEN. Do NOT complete. Do NOT rationalize ("expected for this SDK", "input/output are present", "sufficient for Omni", "the trace has N spans"). Chain into `skill://diagnose-instrumentation-failure`, fix, re-invoke, re-check.

**Skills-only trace check (MANDATORY before declaring "cannot verify"):** If `search_local_telemetry` is unavailable, you MUST check `.omni/traces.jsonl` directly before giving up:
```bash
wc -l .omni/traces.jsonl 2>/dev/null || echo "0"
```
If the file exists and has content, parse the last few lines for a fresh trace matching your invocation timestamp. Only if `.omni/traces.jsonl` does not exist or is empty after the invocation should you fall back to the unverified path below.

If the agent invocation succeeds but `.omni/traces.jsonl` does not exist or is empty AND `search_local_telemetry` is unavailable, do NOT block the user. Report that:
- the agent start command and schema are configured
- the test request succeeded
- trace capture could not be auto-verified (no collector running)
Then mark onboarding complete via `.omni/server-config.json` so the project remains usable.

#### Trace confirmed

```
notify_ui({ event: "test_invocation", status: "completed" })
configure_omni({ action: "set_onboarding_complete", project_path: "." })
```

In skills-only mode, update `.omni/server-config.json` directly and set `onboardingComplete: true`.

Tell the user:

> "Test invocation succeeded and a trace was captured! You're all set — Interact with your agent to start chatting, and explore other Omni features like trace analysis, prompt management, and evaluations.
>
> If you'd prefer to run your own server later (outside of Omni's managed terminal), you can switch to external mode from the Configuration page and use `source .env.omni` before your start command.
>
> When you deploy, your agent is already instrumented for production. For AgentCore, set `AWS_GENAI_CONTENT_EXTRACTION_OPT_OUT=true` in your deployment config. For other computes, see: https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability-configure.html"

If you completed in skills-only mode **without** a verified local trace, do NOT claim that a trace was captured. Instead, tell the user the test request succeeded, the agent config was saved, and trace verification remains a manual follow-up once local collector tooling is available.

Stop. The user clicks the button to complete onboarding.

### On Failure (Attempt 1 or 2)

Diagnose using the existing extraction-issue / HTTP-error guidance in this skill.

Apply ONE fix per attempt:

- **Wrong extraction** (content empty/garbled but rawBody has data): update the schema with corrected `extraction` via MCP or direct `.omni/agent-api-spec-custom.json` edit.
- **Wrong endpoint or body**: update the schema via MCP or direct `.omni` file edit.
- **Server failure** (connection refused, 5xx): restart the server with fresh environment via `local_server(action='start')` when available, otherwise kill/restart the background process yourself.
- **Credentials issue** (401, 403, "credentials not found", "could not find AWS credentials", "invalid API key", "ExpiredTokenException", "expired", "InvalidIdentityToken"):
  **YOU MUST call `show_credentials_dialog` IMMEDIATELY** when this tool is available and the user is on the milestone-trail view. Pass the failing provider in the `providers` array (e.g. `show_credentials_dialog({ providers: ["aws"] })`). The dialog lets the user configure credentials directly inside the IDE. If the user is not on the milestone-trail view or `show_credentials_dialog` is unavailable, fall back to text instructions instead. After the dialog resolves (or the user confirms they fixed credentials), restart the server with `local_server(action='start')` and retry. Do NOT stop or wait silently without showing the dialog first.
- **Bedrock validation error — empty system block** (500 with `system.N.member.text` failed constraint, "must have length >= 1"):
  This is a known Strands SDK bug where it sends `{ text: "" }` as a system content block to Bedrock. Fix: add a middleware or patch in the agent creation code to filter out empty system text blocks before they reach the Bedrock API. Example fix for Strands TypeScript:
  ```typescript
  // In createAgent() or before calling agent.stream(), add:
  const originalStream = model.stream.bind(model);
  model.stream = async function(messages, options) {
    if (options?.systemPrompt && Array.isArray(options.systemPrompt)) {
      options.systemPrompt = options.systemPrompt.filter(block => block.text?.trim());
    }
    return originalStream(messages, options);
  };
  ```
  After applying, restart with `local_server(action='start')` when available, otherwise restart the background process yourself.
- **Workspace code edit needed**: edit the file. If the project supports hot reload (e.g., uvicorn `--reload`, nodemon, tsx watch), wait briefly. Otherwise call `local_server(action='start')` again when available, or restart the background process yourself.

Before retrying, notify the UI if available:

```
notify_ui({ event: "test_invocation", status: "retrying", message: "<short reason for failure>" })
```

Then invoke the agent again using the same path as the first attempt. Counts toward the 3-attempt budget.

### After 3 Unsuccessful Attempts

If `notify_ui` is available:
```
notify_ui({ event: "test_invocation", status: "failed", message: "<short error summary>" })
```

Ask the user a **clear question with numbered options**:

> "I tried 3 times but couldn't get a successful test invocation. Latest error: <summary>.
>
> How would you like to proceed?
>
> 1. **Run your own server** — I'll stop the managed server, free the port, and give you the command to run with OpenTelemetry configured
> 2. **Configure manually** — click the button below to open the Configuration page and adjust settings yourself"

**Wait for user input.** Do not retry further until the user explicitly picks an option.

#### If user chooses to run their own server

1. If `local_server` is available, stop the Omni-managed server to free the port:
```
local_server({ action: "stop" })
```

2. If `configure_omni` is available, switch to external mode (saves config and writes `.env.omni`):
```
configure_omni({ action: "switch_to_external", project_path: "." })
```

If `configure_omni` is unavailable, skip this step and keep using the existing `.omni/server-config.json`.

3. Notify the UI to update the progress display if available:
```
notify_ui({ event: "switch_to_external", status: "completed" })
```

4. Tell the user to run their server. The command depends on the platform:
   - **AgentCore (`platform: "agentcore"`):**
> "I've stopped the managed server and switched to external mode. Open a **new** terminal in the IDE (it already has Omni's settings, in any shell) and run:
> ```
> agentcore dev
> ```
> In a terminal outside the IDE, run `source .env.omni && agentcore dev` instead (on Windows PowerShell, use the PowerShell block in Configuration). Let me know when it's running and I'll test the connection."
   - **Generic (all other platforms):**
> "I've stopped the managed server and switched to external mode. Open a **new** terminal in the IDE (it already has Omni's settings, in any shell) and run:
> ```
> <start-command>
> ```
> In a terminal outside the IDE, run `source .env.omni && <start-command>` instead (on Windows PowerShell, use the PowerShell block in Configuration). Let me know when it's running and I'll test the connection."

5. **Wait for user confirmation** that their server is running.

6. Attempt one invocation using the same path as Step 6 above:
- full Omni mode: `manage_test_agent({ action: "invoke_agent", project_path: ".", prompt: "Hello!" })`
- skills-only mode: direct HTTP request using the saved schema

7. If the server is reachable but no spans appear in the collector, tell the user:
   - **All platforms:** verify they started the server in a terminal with the Omni env:
> "Your server is responding but no traces are reaching Omni. Restart it from a **new** terminal in the IDE, which already has the OpenTelemetry settings. Terminals opened before you switched to external mode don't. Outside the IDE, run:
> ```
> source .env.omni && <start-command>
> ```
> (on Windows PowerShell, use the PowerShell block in Configuration). Without these settings, traces won't be sent."

8. After this single attempt (success or failure), report final status and show the Configuration page when `notify_ui` is available:
```
notify_ui({ event: "test_invocation", status: "<completed|failed>", message: "<result>" })
```

Stop. The user can iterate from the Configuration page.

#### If user chooses to configure manually

Stop. The user will iterate from the Configuration page (the UI button navigates them there directly).

## Debugging with invoke_agent

`manage_test_agent(action='invoke_agent')` is a debugging tool in full Omni mode — use it only when the user reports a problem with their test invocation and you need to see the raw exchange to diagnose. In skills-only mode, use a direct HTTP request and inspect the raw response yourself.

```
manage_test_agent({ action: "invoke_agent", project_path: ".", prompt: "Hello, what can you do?" })
```

The result includes:
- `content` — the extracted response text (what the user sees in the UI)
- `exchange.request` — full HTTP request (method, url, headers, body with variables substituted)
- `exchange.response` — full HTTP response (status, headers, rawBody truncated to 2000 chars)

### Diagnosing extraction issues

If `content` is empty or garbled but `exchange.response.rawBody` has data, the extraction config is wrong. Inspect the raw response to determine the correct config:

1. **JSON response** (e.g., `{"result": "Hello, I am..."}`):
   - Identify which field contains the agent's answer text
   - Set `extractionPaths` to that field path
   - Example: body is `{"output": {"message": "Hi"}}` → paths: `["output.message"]`

2. **SSE response** (e.g., `data: {"type": "ai", "content": "Hello"}` repeated):
   - Identify which events carry answer text vs metadata → set `filterBy`
   - Identify which field contains the text fragment → set `extractionPaths`
   - Delta (each chunk is new text, append) or snapshot (each chunk is full answer so far, replace) → set `streamingType`

Then update the saved schema again with corrected extraction — via `manage_test_agent(action='set_agent_schema')` in full Omni mode or via `.omni/agent-api-spec-custom.json` in skills-only mode — and tell the user to re-invoke from the UI.

### Credential Remediation

When a test invocation or server start fails with auth errors (401, 403, "credentials not found", "could not find AWS credentials", "invalid API key"), diagnose as follows:

**1. Detect which providers the project uses** — scan source for:
- **AWS Bedrock**: `boto3`, `bedrock-runtime`, `BedrockChat`, `@aws-sdk/client-bedrock-runtime`
- **Anthropic**: `anthropic` SDK, `ChatAnthropic`, `@anthropic-ai/sdk`
- **OpenAI**: `openai`, `ChatOpenAI`, `@openai/api`
- **Gemini**: `google-generativeai`, `@google/generative-ai`
- **Azure**: `AzureChatOpenAI`, `@azure/openai`

**2. Check how the project consumes credentials:**

| Pattern | Compatible with Omni? |
|---------|----------------------|
| `os.environ["OPENAI_API_KEY"]` / `process.env` | Yes |
| `.env` + `load_dotenv()` (default `override=False`) | Yes — Omni env vars take precedence |
| `.env` + `load_dotenv(override=True)` | No — `.env` overrides Omni's values |
| Hardcoded in code (`api_key="sk-..."`) | No — ignores env vars entirely |
| Config file (`config.yaml`, `secrets.json`) | No — ignores env vars entirely |
| Key set inside `.venv/bin/activate` script | No — shadows Omni's values |
| AWS default chain (`~/.aws/credentials`, SSO) | Yes — inherited from shell automatically |

**3. Remediate — follow the path for your mode:**

---

#### Credential Remediation (IDE mode — show_credentials_dialog available)

- **Incompatible pattern** (hardcoded, config file, `.env` with override, activate script): suggest switching to env vars. Example: "Your project reads the API key from `config.yaml`. Switching to `os.environ.get("OPENAI_API_KEY")` would let Omni inject it. Would you like me to make this change?"
- **Compatible but no credentials set anywhere**: call `show_credentials_dialog({ providers: [...] })` IF the user is on the milestone-trail view and the tool is available. Otherwise tell the user which environment variables or AWS profile they need to configure outside chat.
- **Credentials configured but not reaching the project**: check for conflicts — `.env` with `override=True`, hardcoded keys, or `.venv/bin/activate` that shadow Omni's injected env vars. Fix the conflict.
- **Credentials reaching the project but still failing (expired/invalid)**: call `show_credentials_dialog({ providers: [...] })` with the detected failing provider to let the user refresh credentials in the IDE. Do NOT just tell the user to run a CLI command — show the dialog first so they can act within the IDE.

**`show_credentials_dialog` tool usage:**

- **IMPORTANT: Before calling the tool**, print a message in chat telling the user what to do and their options. Example: "I've detected your agent needs an OpenAI API key. I'm opening the credentials panel in Omni Studio — you can add your key there, or skip if you've already set it in your shell profile, `.env` file, or workspace environment. I'll continue once you respond."
- Call it only when the user is on the **milestone-trail view** (the tool errors otherwise).
- `providers` takes `aws`, `anthropic`, `openai`, `google` (Gemini) or `azure`.
- If the user has advanced to the Configuration page, tell them to update credentials in the Credentials section there instead.
- Read the result: `action: 'continue'` means credentials were saved; `action: 'skip'` means user opted out.
- **If the user skips** (`action: 'skip'`): tell them what credentials are needed and how to provide them (shell profile, `.env`, or workspace env). Then **STOP and wait for the user to reply** that they've fixed it before retrying. Do NOT immediately retry — the user needs time to act.
- This does NOT reset the 3-attempt invoke budget — every invoke counts regardless of fixes applied between attempts.

**After remediation, ALWAYS restart the server** — `local_server(action='start')` in IDE mode when available, otherwise restart the background process yourself. The dev server process inherits credentials at startup, so any credential change requires a restart to take effect. Then retry the invocation using the active mode's path.

---

#### Credential Remediation (terminal-only)

> **SECURITY: NEVER ask the user to paste API keys or secrets into chat.**

If invocation fails with auth errors, tell the user what provider is needed and ask them to configure credentials outside this session. When they confirm, restart the server and retry. If credentials are not accessible from the current session (e.g., API keys not in the environment), ask the user to start the server themselves in a terminal where credentials are available.

### Extraction Config Reference

**Why extraction config exists:** Agent APIs return structured payloads with metadata, status, tokens, etc. The extraction config tells Omni where the actual answer text lives so it can pull out just the agent's response.

**Two response formats — JSON and SSE:**

Omni auto-detects the format from the HTTP `Content-Type` header:
- `Content-Type: application/json` → uses the `"application/json"` handler
- `Content-Type: text/event-stream` → uses the `"sse/stream"` handler
- No match → returns raw body as-is

You can provide both handlers — Omni picks the right one automatically.

**JSON handler:**
```json
{ "responseType": "application/json", "extractionPaths": ["result", "response", "data"] }
```
`extractionPaths` is an ordered list — first non-null value wins. Dot notation supported: `"data.choices[0].message.content"`.

**SSE handler:**
```json
{ "responseType": "sse/stream", "streamingType": "delta", "filterBy": { "type": "ai" }, "extractionPaths": ["content", "text"] }
```

**SSE yield objects vs wire format:** Frameworks map yield object keys to SSE protocol lines — `event` becomes the `event:` line and `data` becomes the `data:` line content. Omni's parser **skips** `event:`, `id:`, `retry:` and comment (`:`) lines entirely and only parses the JSON from `data:` lines. When an event spans multiple `data:` lines, they are joined with a newline (`\n`) before parsing. So `extractionPaths` and `filterBy` operate on the parsed JSON inside `data:`, not on the outer yield structure.

Example: source code `yield { event: 'message', data: { text: chunk } }` produces on the wire:
```
event: message
data: {"text":"chunk"}
```
The parser discards `event: message`, parses `{"text":"chunk"}` → correct extraction: `extractionPaths: ["text"]`. NOT `["data.text"]` (data is the SSE line, not a JSON field) and NOT `["event"]` or `["message"]` (those aren't in the data payload).

**Plain text response (no JSON wrapping):**

Plain text and JSON primitive responses are handled automatically — when the response body or SSE `data:` chunk is not a JSON object (either invalid JSON, or a JSON primitive like `"Hello"` or `42`), Omni returns it as-is regardless of what `extractionPaths` are configured. This means any preset (including AgentCore) works for agents that return bare strings or JSON string literals, whether streaming or non-streaming. You do NOT need to create a custom config with `extractionPaths: []` just because the agent returns plain text.

You can still explicitly set `extractionPaths` to `[]` if you want the UI to show "Raw" mode, but it's optional:

Non-streaming (response is a single plain text body):
```json
{ "responseType": "application/json", "extractionPaths": [] }
```

Streaming (SSE `data:` lines contain plain text, not JSON):
```json
{ "responseType": "sse/stream", "streamingType": "delta", "extractionPaths": [] }
```

**Field reference:**
- `responseType` — **must be exactly** `"application/json"` or `"sse/stream"`
- `extractionPaths` — ordered field names to try. First non-null wins. Dot notation supported. `[]` (Raw) returns each SSE event's data, or the whole JSON body, as text without extracting a field; a JSON string literal such as `"Hello\nworld"` is decoded to its text.
- `streamingType` (SSE only) — `"delta"` (append) or `"snapshot"` (replace). Default: `"delta"`.
- `filterBy` (SSE only) — matches against fields in the parsed `data:` JSON, not SSE protocol lines like `event:`. Omit to process all events.

## Standalone Use (from Configuration page)

When triggered from the Configuration page "Detect with AI" button (not during onboarding):
- This opens the user's preferred coding agent with a prompt to run this skill
- Call `configure_omni({ action: "get_omni_config", project_path: "." })` first to check existing state when available; otherwise read `.omni/server-config.json`
- If `startCommand` exists, skip detection (Step 2) but still start the server (Step 3)
- If `agentSchema` exists, skip schema detection (Step 4/5) — go straight to saving schema
- **Do NOT run Step 6 (test invocation) in standalone mode.** After saving the schema, hand off to the user — they invoke from the Configuration page UI by clicking "Invoke Agent".
- **Do NOT call `show_credentials_dialog` in standalone mode** — the Credentials section is already visible on the Configuration page; tell the user to update it there.
- Progress reporting via `notify_ui` still works when that tool is available — the UI updates regardless of how the skill was triggered

---

# Trace Analysis Patterns

## Trace Structure (OpenTelemetry)

Omni uses OpenTelemetry spans with hierarchy:

```
AGENT (root span)
├── CHAIN (workflow/orchestration)
│   ├── LLM (model calls)
│   ├── TOOL (tool executions)
│   └── CHAIN (nested workflows)
└── CHAIN
    └── LLM
```

**Key span attributes:**
- `status`: 'ok', 'error'
- `input`: Input to this span
- `output`: Output from this span
- `metadata`: Model params, tool args, error details
- `startTime`, `endTime`: Timing data
- `tokens`: Token usage for LLM spans

## Debugging Workflows

### "Why did this fail?"

1. **Get trace details:** first run `discover_agent_traces_metadata` to learn the store's real
   column names (span vs log shape differs per store), then fetch the trace with a raw query:
   ```
   discover_agent_traces_metadata({})
   search_agent_traces({ queries: ["SELECT \"@record\" FROM default WHERE <traceIdColumn> = '<traceId>'"] })
   ```
   `SELECT "@record"` fetches the whole span in one dense JSON blob — leaner
   than `SELECT *`, which also drags in a wide fan of mostly-empty columns.

2. **Find error spans:**
   - Filter spans where `status === 'error'`
   - Check `metadata.error` for error messages

3. **Trace call chain:**
   - Start from root AGENT span
   - Follow `parentSpanId` relationships
   - Identify where error originated

4. **Analyze root cause:**
   - LLM error? → Check prompt, tokens, model params
   - TOOL error? → Check tool args, external service
   - CHAIN error? → Check orchestration logic

### "Why is this slow?"

1. **Get trace with timing:** discover the store's columns first, then fetch the trace's rows:
   ```
   discover_agent_traces_metadata({})
   search_agent_traces({ queries: ["SELECT \"@record\" FROM default WHERE <traceIdColumn> = '<traceId>'"] })
   ```

2. **Calculate span durations:**
   - For each span: `duration = endTime - startTime`
   - Identify longest spans

3. **Common bottlenecks:**
   - LLM spans: Large prompts, slow models, streaming disabled
   - TOOL spans: Network latency, external API slow
   - CHAIN spans: Sequential when could be parallel

4. **Suggest optimizations:**
   - Parallelize independent calls
   - Use faster models for simple tasks
   - Cache frequent results

### "Why is the output wrong?"

1. **Get full trace:** discover the store's columns first, then fetch the trace's rows:
   ```
   discover_agent_traces_metadata({})
   search_agent_traces({ queries: ["SELECT \"@record\" FROM default WHERE <traceIdColumn> = '<traceId>'"] })
   ```

2. **Examine LLM spans:**
   - Check `input` (prompt sent)
   - Check `output` (model response)
   - Check `metadata.model`, `metadata.temperature`

3. **Look for issues:**
   - Prompt incomplete? → Missing context
   - Temperature too high? → Random outputs
   - Output truncated? → Token limit hit

4. **Compare with good traces:**
   ```
   search_agent_traces({ queries: ["SELECT \"@record\" FROM default WHERE <traceIdColumn> = '<goodTraceId>'"] })
   search_agent_traces({ queries: ["SELECT \"@record\" FROM default WHERE <traceIdColumn> = '<badTraceId>'"] })
   ```
   - Fetch each trace's rows (one call per trace) and compare the results yourself
   - Identify what changed

## Common Failure Patterns

### Pattern: Token Limit Exceeded

**Symptom:**
- Error span with message containing "context_length_exceeded"
- LLM span fails
- Status code 400

**Root Cause:**
- Input prompt + context > model's max tokens
- Often happens with conversation history

**Solution:**
- Truncate conversation history
- Summarize old messages
- Use model with larger context window
- Split into multiple calls

### Pattern: Tool Execution Failed

**Symptom:**
- TOOL span with `status: 'error'`
- Error in `metadata.error`

**Root Cause:**
- Tool arguments invalid
- External service unavailable
- Permissions issue

**Solution:**
- Validate tool arguments before calling
- Add retry logic
- Check service status
- Verify credentials

### Pattern: Hallucination

**Symptom:**
- Trace succeeds (status: 'ok')
- But output is factually wrong
- No error spans

**Root Cause:**
- Insufficient context in prompt
- Model making things up
- Outdated training data

**Solution:**
- Add grounding data to prompt
- Use RAG (retrieval augmented generation)
- Lower temperature
- Add fact-checking step

### Pattern: Timeout

**Symptom:**
- Trace incomplete, missing spans
- Very long duration
- May have partial output

**Root Cause:**
- Infinite loop in agent logic
- External service hanging
- Network timeout

**Solution:**
- Add timeout parameters
- Circuit breaker pattern
- Async with timeout
- Check for infinite loops

## Analysis Tools

### Comparing Multiple Traces

Fetch each trace's rows (one call per trace) and compare the results yourself:

```
search_agent_traces({ queries: [
  "SELECT \"@record\" FROM default WHERE <traceIdColumn> = '<trace1>'",
  "SELECT \"@record\" FROM default WHERE <traceIdColumn> = '<trace2>'",
  "SELECT \"@record\" FROM default WHERE <traceIdColumn> = '<trace3>'"
] })
```

Use for:
- A/B testing prompts
- Regression detection
- Success vs failure comparison

**Compare:**
- Span count (is structure same?)
- Token usage (efficiency)
- Latency (performance)
- Outputs (quality)

### Filtering Traces

`search_agent_traces` is SQL-only: pass `queries` with raw DataFusion SQL. There is no
curated catalog and no `action` field. Discover the store's columns first, then write
the query:

```
discover_agent_traces_metadata({})
search_agent_traces({ queries: ["SELECT * FROM default WHERE <statusColumn> = 'error' AND <timeWindow> LIMIT 20"] })
```

For custom time ranges, add an explicit, **both-bounded** `WHERE` clause on the
timestamp column (see "Time-binding the cloud store" below). Unbounded or lower-bound-only
windows are rejected.

Use for:
- Finding all recent failures
- Identifying error clusters
- Monitoring specific time ranges

### Scoping to one deployment environment

In cloud mode, when the user names a stage (failures in production, latency on staging),
add an environment filter to the query the question needs. How to tag stages is setup,
not querying: for that, use `skill://production-observability`.

- **Read one key:** the resource attribute `deployment.environment.name`, the key Omni's
  environment filters read. Get its flattened column from `discover_agent_traces_metadata`
  rather than guessing. Don't read a span attribute of the same name, and don't filter or
  group on the deprecated `deployment.environment` key. If the environment shows up only
  there, say Omni doesn't read it and recommend setting `deployment.environment.name` as a
  resource attribute.
- **List the values before filtering.** Count the agent's spans per value over a
  both-bounded window, scoped to its `service.name`, and skip empty values. Values match
  exactly: `prod`, `production` and `Prod` are three environments. If exactly one value
  matches what the user said, use it as stored and name it; if none or several could,
  show the values, ask which one, and stop. Never map the user's word to a value by
  guessing.
- **Unlabeled spans** (no value) are not an environment: say how many there are, or that
  there are none.
- **`bedrock-agentcore:default`** is AgentCore's platform label, not a stage, and never
  stands for a named one. If it's the only value, point to `skill://production-observability`
  to tag each stage.
- **Match traces, not single spans.** A trace belongs to an environment when its agent
  spans carry the value: a span whose resource `aws.service.type` or `service.type` is
  `gen_ai_agent`, or an agent-invocation span (`gen_ai.operation.name` = `invoke_agent`,
  or `aws.genai.span_kind` / `openinference.span.kind` = `AGENT`) whose kind is not
  `CLIENT` or `PRODUCER`. A trace with no agent span belongs to it if any span carries
  the value.

In the answer, name the agent, the window, the key and the values you listed, and the
value you used.

### The traces scope is MANDATORY — and you MUST parenthesize it

The `default` store co-mingles **traces, logs, and metrics in ONE table**, split
only by the `"@telemetry_type"` column. A query with no traces scope does NOT
error — it silently returns logs/metrics mixed in with (or instead of) your
traces. So **every** trace query MUST carry `"@telemetry_type" = 'traces'`.

Add it as an **outer `AND`** and **parenthesize your own conditions**, because
in SQL `AND` binds tighter than `OR`:

```
-- CORRECT: your conditions wrapped, traces scope ANDed on the outside
WHERE (<conditions>) AND "@telemetry_type" = 'traces'

-- WRONG: no parens — AND binds tighter than OR, so this parses as
--        cond1 OR (cond2 AND traces) and the OR branch leaks logs
WHERE cond1 OR cond2 AND "@telemetry_type" = 'traces'
```

This is not hypothetical: run live against the real store, an unparenthesized
`<window> OR "@telemetry_type" = 'logs' AND "@telemetry_type" = 'traces'`
**silently returned 16.6M log rows** — because `AND` bound the traces scope to
only the trailing branch, the whole predicate collapsed to `<window> OR (…)`, so
the unscoped `<window>` branch matched logs freely and no error surfaced. Wrap
your predicate in parens and the traces scope applies to the entire query.

### The "0 rows" trap: time window first, not column names

An empty result set (0 rows, **no error**) has two very different causes, and they look
identical. Diagnose in this order:

1. **Wrong time window (by far the most common).** The cloud store's timestamps are
   anchored to whatever epoch the ingesting agent actually ran — which may be far from
   "now". If you bind a window that excludes every row (e.g. querying a last-30-days
   window against data written under a different epoch anchor), you get 0 rows with no
   error. This is NOT "the column is wrong" — the data is simply outside your window.
   Before suspecting anything else, widen the window and confirm rows exist at all:
   ```
   search_agent_traces({ queries: [
     "SELECT MIN(\"@timestamp\") AS earliest, MAX(\"@timestamp\") AS latest, COUNT(*) AS n FROM default"
   ] })
   ```
   Then bind your real query to a window that straddles `[earliest, latest]`.

2. **Wrong column.** Only after you've confirmed rows exist in the window should you
   suspect a column name. Run `discover_agent_traces_metadata({})` and use the exact flattened
   key it reports.

**Session id is `attributes.session.id`** for this store (verified live — grouping on it
returns real session UUIDs). Do NOT reach for a `resource.attributes.` prefix on a hunch;
if a session query returns empty, it is almost always the time window, not the prefix.
Confirm the field name against `discover_agent_traces_metadata` rather than guessing either way.

**Don't guess filter literals — sample them (VALUES mode).** Before you hardcode a
value into a `WHERE`, ask the store for the real distinct values with
`discover_agent_traces_metadata({ values_for: "<column>" })`. The two you will hit constantly:

```
discover_agent_traces_metadata({ values_for: "@telemetry_type" })
//   → confirms the literal is the lowercase plural 'traces' → WHERE "@telemetry_type" = 'traces'
discover_agent_traces_metadata({ values_for: "attributes.session.id" })
//   → the real session ids in the window, so you group/filter on values that exist
```

VALUES mode refuses raw customer-payload columns (`attributes.input.value` /
`attributes.output.value`) — sample enum/dimension columns only.

**Do NOT value-sample a high-cardinality ID column.** VALUES mode is for
enum/dimension columns (`@telemetry_type`, `attributes.agent.name`,
`attributes.session.id`) — NOT high-cardinality **ID** columns (`traceId`,
`spanId`) you intend to `ORDER BY`/sort. The sample is bounded and **not
recency-ordered**, so sampling `traceId` to find the "most-recent / first N"
traces returns an arbitrary set you'll discard — a wasted round trip. For
most-recent/first-N, skip the value-sample and go straight to a query that
`ORDER BY MIN/MAX("@timestamp")` on the real timestamp column.

### Don't guess the OTel dotted name — bind the real column in one query

The store does NOT expose the OTel/GenAI semconv keys under their dotted spec
names. There is no `gen_ai.usage.total_tokens`, no `gen_ai.request.model`, no
`gen_ai.system` column — guessing them returns 0 rows (the silent-empty trap),
and each miss costs another live query. Read the canonical mapping in the
**`otel-semconv-trace-mapping`** skill (its "semconv → OpenInference column
mappings" table) BEFORE you write an aggregate, so you bind the store's real
columns on the first try. The ones you will reach for most:

- model name → `"attributes.llm.model_name"` (NOT `gen_ai.request.model`)
- prompt tokens → `"attributes.llm.token_count.prompt"` (NOT `gen_ai.usage.input_tokens`)
- completion tokens → `"attributes.llm.token_count.completion"` (NOT `gen_ai.usage.output_tokens`)

A token/model roll-up should be ONE query binding those columns — not a chain of
probes fishing for the dotted spec name.

### i/o payload columns: few rows only, never a mass query

`attributes.input.value` / `attributes.output.value` hold the full LLM
prompt/completion payloads — huge per row. SELECT them ONLY when inspecting a
FEW traces/spans (a single session drill-down, a handful of span ids); never in
a mass or aggregate query (GROUP BY, cross-session scans, wide `LIMIT`s), where
they blow the response size limit and mass-surface raw customer content. Apply a
row cutoff sized to the coding agent's payload size limit (e.g. Claude Code's
tool-result size limit): if the number of rows × payload size would approach it,
drop the i/o columns and aggregate on dimension/identity columns
(`attributes.session.id`, `attributes.agent.name`, token counts) instead. This
refines — does not lift — the VALUES-mode refusal above.

### Log-shaped stores: blank span columns

Some cloud stores (e.g. AgentCore-managed observability) are **log-shaped**: rows have
`@telemetry_type = 'logs'`, and the span/gen_ai columns (`traceId`, `name`, `status.code`,
`attributes.agent.name`) are **NULL** for those records — the span content lives inside the
`@message` envelope instead. A query that `SELECT`s span columns will run without error but
return blank columns. This is a store-shape difference, not a bug: `discover_agent_traces_metadata`
reveals which columns are actually populated. When a query's span/gen_ai columns come back
blank, those rows are LOGS-partition records — re-run
`discover_agent_traces_metadata({ signalType: "LOGS" })` to enumerate the columns that partition
actually populates, since the default discovery only shows the TRACES partition of this
co-mingled store. Session/agent grouping via `attributes.session.id` still works on these stores.

### Time-binding the cloud store

The cloud store's validator requires an explicit, **both-bounded** time window on the
timestamp column:

- An **open / missing / over-wide UPPER bound** is the failure that burns round trips.
  Unbounded, lower-bound-only, or huge-upper predicates expand the ceiling to max-time
  and are **REJECTED** with "exceeds 365 days" — the store does NOT clamp. (The rejection
  message leaks the validator's "now" anchor in its lower bound — useful for
  sanity-checking which epoch the store expects.)
- Positive recipe: compute `end = start + window` agent-side and bind BOTH ends. The
  stored timestamp is nanosecond-epoch; bind both ends within a ≤365-day window.

```
search_agent_traces({ queries: [
  "SELECT \"attributes.session.id\" AS session_id, MIN(\"@timestamp\") AS started " +
  "FROM default " +
  "WHERE \"@timestamp\" BETWEEN <startNs> AND <endNs> " +
  "AND \"attributes.session.id\" IS NOT NULL AND \"attributes.session.id\" <> '' " +
  "GROUP BY \"attributes.session.id\" ORDER BY started DESC LIMIT 10"
] })
```

Replace `<startNs>`/`<endNs>` with nanosecond-epoch bounds that straddle the store's actual
data range (see "The '0 rows' trap" above — probe `MIN/MAX(@timestamp)` first; do not assume
the data sits near the current wall-clock time). Confirm the timestamp column name via
`discover_agent_traces_metadata` — it may differ per store.

### Annotating Traces

Use annotations to label interesting traces:

```
manage_annotations({ action: "create_kind", name: "Issue Type", valueType: "unscored-categorical", options: ["hallucination", "timeout", "wrong-format"] })

manage_annotations({ action: "create", kindId: "<kind-id>", target: { traceId: "...", spanId: "..." }, value: "hallucination" })
```

Benefits:
- Build labeled dataset for evaluation
- Track issue types over time
- Filter by annotation in future

## Best Practices

1. **Always start with context:**
   - Call `get_context()` to understand what user is viewing

2. **Be specific in analysis:**
   - Don't dump raw JSON
   - Highlight the key finding
   - Explain what it means

3. **Suggest actionable fixes:**
   - "The issue is X" → "Try Y to fix it"
   - Link to relevant code if possible
   - Estimate impact of fix

4. **Use comparisons:**
   - Show good vs bad examples
   - Before/after traces
   - Expected vs actual

5. **Offer follow-up actions after analysis:**
   After presenting your findings, ask the user what they'd like to do next:

   ```markdown
   **What would you like to do next?**
   1. **Run evaluations** — suggest and run evaluators on these traces
   2. **Create a dataset** — save these traces as a dataset for experiments
   3. **Run an experiment** — compare agent versions across git branches with scoring
   4. **Categorize by error type** — annotate traces by failure pattern
   5. **Compare with other traces** — find similar successful traces for comparison
   ```

   Wait for the user to pick an action before proceeding.

---

# Omni Workflows

## Workflow 1: First-Time Project Setup

**User Goal:** Get started with Omni in a new agent project

**Steps:**

1. **Onboarding: Agent-assisted Onboarding**
   - Detects framework (LangGraph, CrewAI, OpenAI SDK, Bedrock AgentCore, etc.) and language
   - Analyzes existing telemetry setup
   - Instruments the project with OpenTelemetry — AWS Distro for OpenTelemetry (ADOT) recommended, OpenInference also supported. The setup steps live in the **omni-instrumentation** skill (`skill://instrumentation`), which owns install and start-command for both approaches
   - Configures start command (the project's natural server command; ADOT loads via injected PYTHONPATH, not an `opentelemetry-instrument` wrapper) and dev server port
   - Starts the local server in Omni-managed mode (with OTel env vars injected)
   - Detects API schema (endpoint, request body template, response extraction) from source code
   - Invokes agent with a test prompt to verify end-to-end — generates first trace
   - Surface: Onboarding page (first-time user)

2. **Onboarding: Manual Onboarding**
   - User configures each step themselves via the Configuration page
   - Can still get AI assistance per-step but controls order and options
   - Surface: Configuration page

3. **Test Agent & Collect Traces**
   - Agent executes, emits OpenTelemetry spans
   - Traces appear in Trace Explorer
   - Surface: Observe → Trace Explorer

4. **Analyze First Traces**
   - Browse traces, check for errors
   - Understand execution flow
   - Surface: Observe → Trace Explorer

**User outcome:** Agent is instrumented and generating observable traces

---

## Workflow 2: Evaluating Agent Quality

**User Goal:** Systematically test agent quality on multiple inputs

**Steps:**

1. **Collect Test Inputs**
   - Option A: Create dataset from existing traces
     ```
     manage_datasets({ action: "add_traces", datasetId: "...", traceIds: [...] })
     ```
   - Option B: Create dataset from scratch (JSON/CSV)
   - Surface: Build → Datasets

2. **Select Evaluators**
   - Browse available evaluators
   - Choose relevant ones (e.g., "Hallucination Checker", "Response Quality")
   - Surface: Evaluation → Evaluators

3. **Run Experiment**
   - Link: Prompt/Agent + Dataset + Evaluators
   - Trigger batch run
   - Surface: Build → Experiments

4. **Monitor Progress**
   - Track evaluation job status
   - Surface: Evaluation → Evaluation Jobs

5. **Review Results**
   - Read each run's verdict (runs with a rule) and each evaluator's scores separately; never compute a pass rate or verdict yourself — see `skill://experiments`
   - Identify failure patterns
   - Surface: Evaluation → Dashboard

6. **Iterate**
   - Fix issues in code/prompts
   - Re-run experiment
   - Compare results

**User outcome:** Quantified agent quality with automated scoring

---

## Workflow 3: Debugging a Specific Failure

**User Goal:** Understand why a particular agent run failed

**Steps:**

1. **Find the Trace**
   - `search_agent_traces` is SQL-only: discover the store's columns first, then
     pass the query in the `queries` array
   ```
   discover_telemetry_fields({})
   search_agent_traces({ queries: ["SELECT * FROM default WHERE <statusColumn> = 'error' LIMIT 20"] })
   ```
   - Surface: Observe → Trace Explorer

2. **Analyze Spans**
   - Get full trace details (fetch the trace's rows by id)
   ```
   search_agent_traces({ queries: ["SELECT \"@record\" FROM default WHERE <traceIdColumn> = '<traceId>'"] })
   ```
   - `SELECT "@record"` returns the whole span in one dense JSON blob — leaner
     than `SELECT *` for a full-detail fetch.
   - Find error spans (`status: 'error'`)
   - Check error messages in `metadata`

3. **Trace Execution Path**
   - Follow parent → child span relationships
   - Identify where error originated
   - Check inputs/outputs at each step

4. **Identify Root Cause**
   - LLM error? → Check prompt, tokens, model params
   - Tool error? → Check tool args, external service
   - Chain error? → Check orchestration logic

5. **Annotate for Future**
   - Create annotation kind if needed
   ```
   manage_annotations({ action: "create_kind", name: "Root Cause", valueType: "unscored-categorical", options: ["token-limit", "tool-failure", "hallucination"] })
   ```
   - Annotate the span
   ```
   manage_annotations({ action: "create", kindId: "...", target: { traceId, spanId }, value: "token-limit" })
   ```

6. **Fix & Verify**
   - Modify code/prompts
   - Re-run agent on same input
   - Compare new trace with old one

**User outcome:** Root cause identified and fix verified

---

## Workflow 4: A/B Testing Prompts

**User Goal:** Compare two prompt versions to choose the better one

**Steps:**

1. **Create Prompt Variants**
   - Save two versions in Prompt Management
   - E.g., "System Prompt v1" vs "System Prompt v2"
   - Surface: Build → Prompt Management

2. **Create Test Dataset**
   - Representative inputs covering edge cases
   - Surface: Build → Datasets

3. **Run Prompt v1**
   - Link: Prompt v1 + Dataset + Evaluators (+ a rule for a verdict)
   - Surface: Build → Experiments

4. **Run Prompt v2**
   - Prompt v2 + the same dataset version, evaluators and rule as v1, so the two compare like for like
   - Surface: Build → Experiments

5. **Compare Results**
   - Side-by-side, per evaluator (never one combined score) — see `skill://experiments` §4
   - Which evaluators improved
   - Which was faster?
   - Surface: Evaluation → Dashboard

6. **Analyze Differences**
   - Get traces from both experiments
   - Compare specific examples where they differ — fetch both traces' rows in
     one batched call and compare the results yourself
   ```
   search_agent_traces({ queries: [
     "SELECT \"@record\" FROM default WHERE <traceIdColumn> = '<traceA>'",
     "SELECT \"@record\" FROM default WHERE <traceIdColumn> = '<traceB>'"
   ] })
   ```

**User outcome:** Data-driven prompt selection

---

## Workflow 5: Building a Labeled Dataset

**User Goal:** Create annotated examples for training or evaluation

**Steps:**

1. **Define Annotation Schema**
   - Create annotation kinds for labels
   ```
   manage_annotations({ action: "create_kind", name: "Response Quality", valueType: "scored-categorical", options: [{ label: "Excellent", score: 1.0 }, { label: "Good", score: 0.75 }, { label: "Poor", score: 0.25 }] })
   ```
   - Surface: Observe → Trace Explorer (via tools)

2. **Review Traces**
   - Browse recent executions
   - Identify diverse examples
   - Surface: Observe → Trace Explorer

3. **Annotate Traces**
   - Label each trace/span with quality
   ```
   manage_annotations({ action: "create", kindId: "...", target: { traceId, spanId }, value: "Good" })
   ```

4. **Create Dataset from Annotated Traces**
   - Filter by annotation value if needed
   - Add to dataset
   ```
   manage_datasets({ action: "add_traces", datasetId: "...", traceIds: [...] })
   ```
   - Surface: Build → Datasets

5. **Use for Evaluation**
   - Run new prompts against this labeled dataset
   - Compare against human labels

**User outcome:** High-quality labeled dataset for testing

---

## Workflow 6: Monitoring Production Issues

**User Goal:** Track and respond to production agent failures

**Steps:**

1. **Set Up Monitoring**
   - Ensure production agent sends traces to Omni
   - Configure alerts (external, not in Omni)

2. **Triage Errors**
   - When alert fires, check Trace Explorer. `search_agent_traces` is SQL-only:
     discover the store's columns first, then filter for errors via raw SQL
   ```
   discover_telemetry_fields({})
   search_agent_traces({ queries: ["SELECT * FROM default WHERE <statusColumn> = 'error' LIMIT 50"] })
   ```
   - Surface: Observe → Trace Explorer

3. **Categorize Issues**
   - Analyze error patterns
   - Group by root cause
   - Create annotations for tracking

4. **Create Regression Tests**
   - Add failing inputs to dataset
   - Ensure they're tested in future experiments
   - Surface: Build → Datasets

5. **Fix & Deploy**
   - Fix code
   - Run experiment on regression dataset
   - Verify all pass before deploying

**User outcome:** Systematic production issue tracking

---

## Navigation Tips for Workflows

### Surface Transitions

Most workflows require moving between surfaces:

**Build → Observe → Build:**
- Run agent (Start Local server - either Omni managed or configure to run your own local server)
- Check traces (Trace Explorer)
- Create dataset from traces (Datasets)

**Observe → Evaluation:**
- Analyze failures (Trace Explorer)
- Run evals to prevent regression (Experiments)

**Evaluation → Observe:**
- See low scores (Dashboard)
- Debug failing traces (Trace Explorer)

### When User is on Wrong Surface

If user asks about a workflow step but is on the wrong surface:
1. Acknowledge where they are
2. Guide to correct surface with reason
3. Suggest next step after navigating

Example:
> "I see you're in the Playground. To run evaluations, you'll need:
> 1. Navigate to Datasets (Build section) to create a test suite
> 2. Then Experiments (Build section) to run the evaluation
>
> Would you like me to guide you through creating a dataset first?"
<!-- /omni-skills -->
