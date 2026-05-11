# 03 — deep_research anatomy

## 1. File map

- `deep_research/__init__.py` → re-exports `create_deep_research` factory.
- `deep_research/deep_research.py` → 27-line agent factory; sole source of `Agent(...)` config.
- `deep_research/instructions.md` → 105-line system prompt (role, process, output schema).
- `deep_research/tools/__init__.py` → empty stub (`"""Tools for the agent."""`); no agent-owned tools.
- `deep_research/files/` → not present on disk; declared as `files_folder` for Agency Swarm to materialise.

## 2. Agent definition shape

`deep_research/deep_research.py:9-27` constructs an `agency_swarm.Agent` via factory. No subclassing.

```python
return Agent(
    name="Deep Research Agent",
    description="...",
    instructions="./instructions.md",
    files_folder="./files",
    tools=[WebSearchTool(), ScholarSearch, IPythonInterpreter],
    model=get_default_model(),
    model_settings=ModelSettings(
        reasoning=Reasoning(effort="high", summary="auto") if is_openai_provider() else None,
        response_include=["web_search_call.action.sources"] if is_openai_provider() else None,
    ),
    conversation_starters=[...4 prompts...],
)
```

No `send_message_tool_class` — orchestrator-side wiring controls comms (see §5). Provider-aware `model_settings` toggles OpenAI-only reasoning + source surfacing; falls back to `None` for non-OpenAI backends.

## 3. Instructions / system prompt

`instructions.md` follows a Role / Goals / Communication Flows / Process / Output Format / Additional Notes skeleton.

- **Decomposition** (`:17-44`): clarify (3-5 questions if ambiguous) → tool-select (Web vs. Scholar) → run 3-5+ searches → prefer primary sources in a 5-tier hierarchy → record citations → mark unverifiable claims as "Not found".
- **Analysis** (`:46-53`): cluster by theme, derive 2-4 options, formulate recommendation + risks.
- **Output contract** (`:55-95`): six fixed sections — Executive Summary (5-10 bullets), Key Findings (themed), Evidence and Details (`[Source: URL]` inline citations), Options (2-4 with pros/cons/prereqs), Recommendation (3-5 reasons), Risks/Unknowns. No JSON schema; the contract is markdown-shaped.
- **Handoff trigger** (`:13`): non-research tasks (calendar/email/messaging/docs/data) immediately transfer to Virtual Assistant.

## 4. Tools

Three tools, none owned by `deep_research/tools/`:

- **`WebSearchTool()`** — Agency Swarm built-in (instantiated). General web. Native OpenAI websearch hook; surfaces sources via `response_include` when OpenAI provider active.
- **`ScholarSearch`** — `BaseTool` subclass at `virtual_assistant/tools/ScholarSearch.py:10`. Pydantic fields: `query`, `year_from`, `year_to`, `num_results` (1-20), `page`. Wraps SearchAPI.io's `google_scholar` engine. Returns JSON-serialised paper list. Self-imposed once-per-request rate limit via `self.context.get("scholar_search_called")` (`:55-56,154-155`). Passed as a class (not instance) — Agency Swarm handles instantiation.
- **`IPythonInterpreter`** — Agency Swarm built-in. Sandboxed Python REPL; used here for ad-hoc data manipulation.

Tool ownership pattern: `ScholarSearch` lives under `virtual_assistant/tools/` but is reused by `deep_research`. The local `tools/` package is a placeholder.

## 5. Wiring into the orchestrator

`swarm.py:38,49` instantiates `deep_research` and lists it in `all_agents`. Two flow generators (`:56-67`):

- `send_message_flows` — every non-orchestrator agent gets `(orchestrator, agent, SendMessage)`; so `(orchestrator, deep_research, SendMessage)` is auto-included.
- `handoff_flows` — full mesh: `(a > b, Handoff)` for every distinct pair. `deep_research` participates as both sender and receiver to all seven peers.

`orchestrator/instructions.md:63` references it by display name only ("Deep Research Agent: evidence-based research and source-backed analysis") — routing is prose-driven, not registry-driven.

## 6. Keep / adapt / replace for Learnsmith

- **Definition style** — *Keep.* Factory function returning `Agent(...)` with provider-aware `ModelSettings` is clean and testable; matches one-shot pipeline ergonomics.
- **Instructions structure** — *Adapt.* Drop the clarification loop (Learnsmith is one-shot, no back-and-forth). Replace the six-section markdown contract with an HTML/D3/Three.js artefact contract: declare embedded-asset constraints, viz primitives, file-write target. Keep the source-hierarchy + citation rigour.
- **Tool mix** — *Replace mostly.* `WebSearchTool` and `ScholarSearch` are useful for the research phase but Learnsmith needs HTML emission + filesystem writes + library-index update tools. `IPythonInterpreter` is useful for prepping viz data; keep that.
- **Wiring** — *Replace.* Auto-mesh handoffs are overkill for a single-pipeline product. Either run as a standalone agent (no `Agency` wrapper) or use a strict sequential pipeline (`SendMessageHandoff`) of researcher → planner → emitter.
