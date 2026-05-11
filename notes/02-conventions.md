# 02 — Cross-cutting Conventions: `shared_instructions.md`, `AGENTS.md`, `CLAUDE.md`

## 1. Purpose of each file

**`shared_instructions.md`** is the only one of the three the *runtime LLM* reads. It is loaded by `swarm.py:73` via `Agency(..., shared_instructions="shared_instructions.md", ...)` and concatenated onto every agent's system prompt. The repo ships a UTF-8 patch (`patches/patch_utf8_file_reads.py`) that monkey-patches `agency.shared_instructions = f.read()` to force UTF-8 decoding on Windows — confirming this file is live prompt content, not docs.

**`AGENTS.md`** is documentation for *coding* agents (Cursor, Codex, Claude Code) and humans forking the repo: "This file gives coding agents… everything they need to understand and customize this swarm." It describes folder layout, the `swarm.py` wiring contract, the one-`.py`-plus-one-`instructions.md`-per-agent rule, and Composio-powered `shared_tools/`. Not loaded at runtime.

**`CLAUDE.md`** is a Claude-Code project memory file, auto-loaded into Claude Code's context (not the agency's). In this repo it is a generic *Agency Builder* coordinator prompt — meta-instructions for building agencies via sub-agents (`api-researcher`, `prd-creator`, `agent-creator`, `tools-creator`, `qa-tester`), phased execution, PRD confirmation gates.

## 2. Cross-cutting conventions encoded

From `shared_instructions.md` (binding on every runtime agent):
- **Local-execution stance**: agents talk to the user directly via chat.
- **Path-asking discipline**: before exporting a file, ask the user for an output path, computing the *concrete* default (no `<default_path>` placeholders), and fold the question into onboarding rather than a separate turn.
- **Composio tool-discovery sequence**: `ManageConnections → SearchTools → FindTools → ExecuteTool`, with `ProgrammaticToolCalling` reserved for edge cases.
- **Roster-aware routing**: a fixed table of 8 agents, every agent has `transfer_to_<name>` handoffs to every other (uniform topology), and out-of-scope requests trigger an immediate transfer (no confirmation, no partial work).
- **Project-folder continuity**: same `project_name` is preserved across hand-offs.

From `AGENTS.md` (binding on coding agents): one `.py` + one `instructions.md` per agent; tools auto-loaded from `tools/`; models read from `DEFAULT_MODEL` in `.env`, never hardcoded; `swarm.py` is the sole rewiring surface.

## 3. Layering and overlap

The three files address three different audiences and barely overlap. `shared_instructions.md` shapes runtime behaviour; `AGENTS.md` shapes how the repo is *modified*; `CLAUDE.md` shapes how Claude Code orchestrates that modification. The minor overlap — both `AGENTS.md` and `CLAUDE.md` reference the same `.cursor/rules/agency-swarm-workflow.mdc` — is benign. There is no authority conflict, but also no central index pointing at the runtime/build-time split.

## 4. Quirks worth flagging

- **`CLAUDE.md` is the generic VRSEN "Agency Builder" template, not OpenSwarm-specific.** Its example uses `shared_instructions="agency_manifesto.md"` (this repo uses `shared_instructions.md`), references `agency.py` (this repo uses `swarm.py`), and refers to imaginary sub-agents that don't exist here. Re-implementers will be misled if they treat it as describing OpenSwarm.
- **Section numbering drift in `shared_instructions.md`**: heading 4 ("Composio tools") is followed by sub-headings `5.1`, `5.2`, then jumps to `6`. Cosmetic, but injected verbatim into every system prompt.
- **A typo**: section 5.3 reads "n `ProgrammaticToolCalling`" (missing "I").
- **UTF-8 patch is required** — `read_instructions` in upstream Agency Swarm doesn't open files as UTF-8 on Windows; OpenSwarm patches it at startup.

## 5. Keep / adapt / replace for Learnsmith

**Keep**: a single runtime-injected `shared_instructions.md`; explicit output-path discipline (Learnsmith generates HTML — same "compute default, ask once" pattern applies); one-`.py`-plus-`instructions.md` per component; an `AGENTS.md`-style coding-agent doc.

**Adapt**: replace the agent roster with a stage table (concept-parser → outliner → visualiser-planner → renderer). Drop routing/handoffs — sequential pipelines don't need them. Rename `project_name` to `artifact_id` so library accumulation stays coherent on disk.

**Replace**: drop the Composio block entirely (irrelevant). Drop `CLAUDE.md` as imported; if kept, rewrite it to describe Learnsmith's actual stages and D3/Three.js conventions rather than ship the VRSEN builder template.
