# 05 — Agency Swarm (parent framework recon)

## 1. What it is

Agency Swarm is a Python multi-agent framework by VRSEN, built on top of the OpenAI Agents SDK ([github.com/VRSEN/agency-swarm](https://github.com/VRSEN/agency-swarm)). Its pitch: model automation as real-world org structures — declare named roles, give each tools and instructions, and explicitly wire who can talk to whom. Positioned against raw OpenAI Assistants (more structure, threads baked in), CrewAI (tighter OpenAI integration, explicit directional flows), and AutoGen / LangGraph (graph or message-bus patterns replaced by a `>` operator and a built-in `send_message` tool). v1.x requires Python 3.12+ and supports non-OpenAI backends via LiteLLM.

## 2. Core abstractions

The user writes:

- **`Agent`** — a thin extension of the openai-agents SDK `Agent`, adding `files_folder`, `tools_folder`, `schemas_folder`, `conversation_starters`, guardrails, and `model_settings` (see [docs](https://agency-swarm.ai/core-framework/agents/overview)).
- **Tools** — either a Pydantic `BaseTool` subclass with an async `run()`, or an `@function_tool` async function taking `(ctx: RunContextWrapper[MasterContext], args: PydanticModel)`. v1.x prefers the decorator for context access ([docs](https://agency-swarm.ai/core-framework/tools/custom-tools/step-by-step-guide)).
- **`Agency`** — orchestrator. Takes positional `entry_points` (user-facing agents), plus `communication_flows`, `shared_instructions` (string or markdown path, prepended to every agent's system prompt), `shared_tools`, `shared_files_folder`, `shared_mcp_servers`, and `load_threads_callback` / `save_threads_callback` for persistence ([docs](https://agency-swarm.ai/core-framework/agencies/overview)).
- **Communication flows** — tuples or `a > b` syntax. A third tuple element selects the tool variant: default `SendMessage` (synchronous task delegation, control returns to sender) or `Handoff` (control transfers, recipient inherits history; `SendMessageHandoff` is a deprecated alias) ([docs](https://agency-swarm.ai/core-framework/agencies/communication-flows)).

The framework provides: per-sender `SendMessage` tool variants whose recipient list is auto-populated from the declared flows, thread persistence wiring, and a TUI/web UI.

## 3. Runtime model

A user message hits an entry-point agent's `get_response()`. The agent runs through the OpenAI Agents SDK loop (model call → tool calls → repeat). Inter-agent calls go through `SendMessage`, which executes inline: it `await`s `recipient_agent.get_response(...)` and returns the recipient's final output as the tool result ([source](https://github.com/VRSEN/agency-swarm/blob/main/src/agency_swarm/tools/send_message.py)). `Handoff` instead transfers control via the SDK's `handoff()` primitive — no return path. Streaming uses `get_response_stream()` and forwards events. State is owned by the SDK's thread machinery and externalised via the load/save callbacks; without them, sessions are in-memory only. Async-first (`agency.get_response`); `get_response_sync` and `agency.tui()` / `copilot_demo()` are wrappers.

## 4. How OpenSwarm extends it

`swarm.py` is mostly vanilla wiring. Eight agents constructed by `create_*` factories, all registered as entry points (`Agency(*all_agents, ...)`), with two flow sets layered: orchestrator → every specialist using `SendMessage`, plus a fully-meshed `Handoff` graph (`a > b` for every pair). It uses `shared_instructions.md`, `load_threads_callback`, and `agency.tui(show_reasoning=True)`. The non-vanilla parts are the four monkey-patches in `patches/` (dual comms, file-attachment refs, IPython/Composio context, UTF-8 file reads) and the orchestrator factory. Individual agents (e.g. `deep_research/deep_research.py`) are stock: `Agent(..., tools=[WebSearchTool(), ScholarSearch, IPythonInterpreter], files_folder=..., conversation_starters=...)` with `ModelSettings(reasoning=...)`. Custom tools live under each agent's `tools/` folder. So: thin specialisation — patches for framework gaps and a hand-built dual-flow topology, otherwise idiomatic v1.x.

## 5. Verdict for Learnsmith

**Poor fit, over-engineered.** Agency Swarm's value — explicit multi-agent topology, persistent threads, send-message governance — is wasted on a one-shot concept-to-artifact pipeline. Learnsmith has no inter-agent dialogue worth governing, no resumable sessions, and no role hierarchy; its steps (plan, research, emit code) funnel through one runner. The `Agency` ceremony, dual `SendMessage`/`Handoff` flows, and SDK threading add surface area without payoff, and filesystem artifact storage sits outside the framework's concerns. Better fits: the openai-agents SDK directly (or Anthropic SDK with prompt caching) for the LLM loop, plus a small custom orchestrator that owns the pipeline state machine and writes artifacts to disk. LangGraph is plausible if branching grows; for a linear pipeline, raw SDK plus a thin runner wins.
