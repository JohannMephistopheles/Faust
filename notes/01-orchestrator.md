# 01 — Orchestrator Routing

## What it does

`swarm.py` is the agency entry point. At import it calls `load_dotenv()`, applies four runtime monkey-patches against `agency_swarm` (`apply_utf8_file_read_patch`, `apply_dual_comms_patch`, `apply_file_attachment_reference_patch`, `apply_ipython_composio_context_patch`), and conditionally configures OpenAI tracing (`swarm.py:11-20`). `create_agency` defers all `agency_swarm` and agent imports to inside the function body (`swarm.py:23-34`) so the patches win the load order.

`create_agency()` instantiates eight agents via `create_*` factories — orchestrator plus seven specialists (virtual_assistant, deep_research, data_analyst, slides, docs, video, image) — then constructs the `Agency` (`swarm.py:36-77`). It builds two flow lists:

- `send_message_flows`: `(orchestrator, specialist, SendMessage)` for every specialist (`swarm.py:56-60`). Only the orchestrator can `SendMessage`.
- `handoff_flows`: `(a > b, Handoff)` for the full Cartesian product minus self-edges (`swarm.py:62-67`). Every agent can hand off to every other.

Both are concatenated into `communication_flows`. `shared_instructions="shared_instructions.md"` injects a global preamble; `load_threads_callback` is plumbed for thread persistence. `__main__` runs `agency.tui(show_reasoning=True, reload=False)` — a TUI is the runtime, not a server.

The orchestrator agent (`orchestrator/orchestrator.py:10-28`) is just an `Agent` with name, description, `instructions="./instructions.md"`, model from `config.get_default_model()`, optional reasoning settings, and four `conversation_starters`. No tools, no custom logic — routing is pure prompt-engineered behaviour. A user message lands on the orchestrator (first positional arg of `Agency`); the LLM reads `instructions.md`, picks `SendMessage` or `Handoff`, and the framework dispatches.

## Key abstractions

- **`Agency`** with positional entry-point agent and `communication_flows` as a heterogeneous list.
- **Three-tuple flow entries** `(sender, receiver, ToolClass)` — non-stock; enabled by `patch_agency_swarm_dual_comms`. Stock agency-swarm only takes 2-tuples.
- **`AgentFlow` chain syntax**: `a > b` returns an `AgentFlow` object that the patched `parse_agent_flows` expands into pairs (`patch_agency_swarm_dual_comms.py:72-80`).
- **`SendMessage` vs `Handoff`** as parallel tool classes installed *per directed pair*. The patch lets one pair carry both tools simultaneously.
- **`shared_instructions`** prepended to every agent's prompt; per-agent `instructions` is a relative path resolved from the agent module.
- **`conversation_starters`** as TUI hints, not routing data.

## Notable details / quirks

1. **Patch-before-import is load-bearing.** All four patches mutate `agency_swarm` internals (e.g. `agency.setup.parse_agent_flows`). Importing any agent factory before patching breaks dual-comms. `create_agency` enforces order via deferred imports.
2. **Routing is prose, not code.** `instructions.md` is the entire dispatch logic — "Handoff for one specialist, SendMessage for two-or-more parallel" — enforced only by LLM compliance. No code-side guard.
3. **N×(N−1) handoff fan-out.** Every agent can transfer to every other, specialist→specialist included (`swarm.py:62-67`). `instructions.md:88-90` tells the *receiving* specialist it may chain `transfer` calls. Orchestrator does not gate-keep once it relinquishes control.
4. **Asymmetric SendMessage.** Only orchestrator gets `SendMessage`; specialists cannot fan out in parallel, forcing parallel work to bottleneck through orchestrator.
5. **Duplicate-flow check** in the patch (`patch_agency_swarm_dual_comms.py:64-68`) raises on repetition.
6. `create_orchestrator()` is pure and idempotent; thread state lives in agency-swarm callbacks.

## Keep / adapt / replace for Learnsmith

- **Agency + multi-flow plumbing** — **Replace.** Learnsmith is one-shot concept→HTML; a single coordinating function calling stages directly is simpler than `Agency`/`communication_flows`. No iterative chat = no Handoff value.
- **Prompt-only routing via `instructions.md`** — **Replace.** Pipeline stages (research → outline → viz-spec → HTML synth) are deterministic; encode as code, not prose. Reserve LLM judgement for content, not control flow.
- **Patch-before-import discipline** — **Adapt.** If we keep agency-swarm anywhere, preserve the deferred-import pattern. Otherwise drop the patches with the framework.
- **`shared_instructions.md` preamble** — **Keep (concept).** A shared "house style + visualisation conventions" prompt across stages is genuinely useful for output coherence.
- **Factory-per-agent (`create_*`)** — **Keep.** Clean separation; map cleanly onto pipeline-stage factories even without `Agency`.
- **TUI runtime (`agency.tui`)** — **Replace.** Learnsmith wants headless invocation + filesystem output; a CLI entry point writing to the library directory is the right shape.
