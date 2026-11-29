---
layout: post
title: "The Harness Is the Product: Why I Built My Own Agentic Workbench"
category: blog
tags:
  - agents
  - llm
  - mcp
  - architecture
  - python
  - local-models
description: How a wish list for an engineer's agent turned into a model-independent harness, and the architectural reasoning behind each piece of the stack.
date: 2026-11-27
dropcap: true
---

Alfred North Whitehead observed that civilization advances by extending the number of operations we can perform without thinking about them. Agents obey the same law. The model is the part that thinks; the harness is everything we would rather the model not spend tokens reasoning about—where files live, how long a stdout dump may be, what happens when a tool call arrives slightly malformed.

I did not set out to build one. I set out to find one.

## The Wish List

The requirement was practical. I wanted an engineering and scientific workbench that could:

1. **Run against any model**, from a frontier cloud API to a 14B parameter model on a single local GPU, without rewriting tools or prompts.
2. **Execute sandboxed analysis code** on a locked-down corporate laptop with zero administrator privileges.
3. **Preserve a replayable audit trail** of every run, because an analysis that cannot be reproduced is an anecdote.
4. **Load domain toolkits**—RFP decomposition, warehouse modeling, financial NPV/IRR checks—only when a task requires them.
5. **Share those skills and tools cleanly** with whatever external agent client becomes standard next.

Over the summer I spent weeks reading harness source code and comparing how each handled tool schemas, context budgets, compaction, and permissions. Every candidate broke down along at least one axis. Some assumed a frontier model and collapsed inside 16k-token windows. Some locked tools away as private Python internals. Others were thoughtful pieces of engineering welded permanently to a single vendor's API.

The pattern across all of them was unmistakable: **every harness encoded a bet about the model, and I wanted to place no such bet.**

So my evaluation notes became a specification, and the specification became a repository.

## Version One: A Monolith That Worked

As a minimum viable product, the first build was deliberately blunt. Fifty-eight tools, from RFP fact extraction to PowerPoint deck generation, resided as methods on one `ToolRegistry`. State lived inside a `.agent/` directory: YAML model profiles, SQLite checkpoints, and an append-only `events.jsonl` log. Models were reached through a workflow gateway at first, then over plain OpenAI-compatible HTTP.

It worked, and it accumulated the exact debts you would expect: two checkpoint writers that occasionally disagreed, three separate copies of the ignored-directory list, and a 914-line `cli.py`. A focused refactoring pass removed the duplicate checkpointer, centralized parameter coercion, and shrank the CLI to 260 lines. Out of that cleanup came a rule every later change obeyed:

> One source of truth per concern, and every concern replaceable without touching the others.

## The Turn: Reading the Failure Logs

The turning point did not come from an architecture diagram. In September, I sat down with the ten most recent `events.jsonl` traces and cataloged every tool execution flagged `is_error=true`. Every failure fell into one of five buckets:

| Failure class | Concrete symptom | Deterministic remedy |
| :--- | :--- | :--- |
| **Type drift** | `"5"` sent for an integer, `"[a, b]"` for a list | JSON-Schema-driven coercion before validation |
| **Token residue** | Stray `<\|"\|>` delimiters leaked inside strings | Artifact normalization and delimiter stripping |
| **Output flooding** | 40,000 characters of raw stdout | Tail-preserving triage plus file offload |
| **Context overflow** | Mid-run crashes on 16k local windows | Geometric token budget ladder |
| **No native tool calling** | Tool intent emitted as plain prose | XML/JSON/Python codec fallback |

Not one of those failures was a reasoning failure. Every single one was an interface failure—and interfaces can be repaired deterministically. Switching to a larger cloud model would only have masked those cracks with extra capacity; fixing the harness eliminated them for every model at once.

That observation became the core design thesis: **treat the model as a capable but erratic collaborator, and move validation, bounding, and recovery into deterministic code.**

## The Mechanics That Actually Mattered

**Coerce before validating.** Each tool's JSON Schema drives a pre-validation pass: strip stray control tokens, parse stringified containers safely via `ast.literal_eval`, and cast compatible primitives before schema checks run. Most local-model "tool calling bugs" disappear at this boundary. It is unglamorous code, and almost certainly the highest-leverage code in the repository.

**Offload instead of truncating.** When command or script output exceeds the active character budget $$M$$, the full text is persisted under `.harness/runs/<run_id>/offloads/step_NNN_tool.txt`, while the model sees only the path plus a structured slice:

$$\text{preview} = \text{head}(0.65\,M) \;\Vert\; \text{marker} \;\Vert\; \text{tail}(0.20\,M)$$

Keeping the tail matters because stack traces, exit summaries, and aggregate totals almost always print last. Script stdout passes through an additional triage filter: the first and last 20 lines, plus up to 12 interior lines matching diagnostic terms such as `error`, `warning`, `p-value`, or `saved`. The signal stays inside the prompt, while every byte of raw output stays one file read away.

**Step down context budgets geometrically.** When a provider returns a context-overflow error, the runtime tightens its working budget and retries up to three times:

$$B_k = B_0 \cdot 0.7^{k}, \quad k \in \{0, 1, 2, 3\}$$

By $$k = 3$$, the prompt budget drops to roughly 34% of its baseline without losing the active goal. Where a local backend lacks native function calling altogether, a codec adapter seamlessly translates calls through structured XML tags, JSON fences, or Python blocks. The model continues working; only the transport shifts underneath it.

**Disclose skills and schemas lazily.** Skills load in three tiers: a lightweight index in the system prompt, the full `SKILL.md` instructions when invoked, and supporting `references/` or `scripts/` only when needed. Tools follow the same discipline. In cloud mode, MCP tool schemas are cached locally and surfaced on demand via `ToolSearch`, preventing fifty-eight tool definitions from crowding every turn.

**Preserve tool-call pairs during compaction.** Conversation compaction searches backward for a safe split boundary so a `ToolResultBlock` is never orphaned from its matching `ToolUseBlock`. Most strict APIs reject orphaned tool results outright; it is the sort of bug you fix once cleanly in the compactor and never debug again.

**Run Python cleanly with zero admin rights.** `RunPython` discovers `uv`, a local `.venv`, Conda/Mamba, or system Python in order, and scrubs provider API keys from child process environment variables. Generated analysis scripts never need credentials they have no business reading.

**Test tools without an LLM.** Dropping a typed Python function into `.harness/local-tools/` exposes it automatically over MCP, while `eh tool new | validate | test | onboard` scaffolds signatures, verifies schemas, and executes units directly—making tools testable software before a model ever touches them.

## 5. The Second Pivot: Standards over Private Abstractions

By late October, the fifth wish-list requirement forced a harder look at the codebase. Could Claude Code, Codex, or another MCP client load my domain tools directly? No. They were private Python classes coupled to one runtime, and skills were bespoke Markdown files no external client knew how to discover. Without meaning to, I had built a harness that locked in its own author.

Version two replaced every bespoke seam with open conventions:

- **Tools** became standalone MCP servers.
- **Skills** became portable `skills/<name>/SKILL.md` bundles.
- **Plugins** became self-contained packages (`.claude-plugin/plugin.json`, `.mcp.json`, `server/`, `skills/`).
- **Configuration** became layered `settings.json` overrides (user, project, local, CLI), backed by a `migrate-legacy` command so v1 workspaces upgraded cleanly.

Switching to open standards also simplified the runtime itself. A plugin toggled off injects zero schemas and zero prompt tokens—meaning tool portability and context discipline turned out to be the same architectural decision.

## The Stack, and What Earned its Leep

| Layer | Rationale |
| :--- | :--- |
| **Python 3.11+ (`uv` workspace)** | Python remains the center of gravity for scientific computing; `uv` provides fast, reproducible environments without admin privileges. |
| **MCP (stdio & Streamable HTTP)** | The only tool protocol with broad cross-client traction; sampling requests route back through whichever model is active. |
| **`SKILL.md` directories** | Plain, version-controlled Markdown bundles that pair naturally with lazy disclosure. |
| **Anthropic-style content blocks** | Text, tool-use, and tool-result blocks serve as a clean intermediate representation—providers translate into it once rather than N×N between each other. |
| **Explicit provider adapters** | OpenAI-compatible HTTP, Ollama (`/api/chat` for `num_ctx`), LM Studio, Unsloth, vLLM, and Gemma 4 each get a thin adapter instead of one leaky wrapper. |
| **Pydantic boundaries** | Settings and tool payloads validate once cleanly at system edges. |
| **SQLite + `events.jsonl` + SHA-256 manifests** | Zero-dependency provenance: logs survive abrupt crashes, and hashes verify exactly which artifacts a run generated. |
| **DuckDB + FastAPI SSE** | Embedded SQL over CSV, Parquet, and Excel without loading everything into pandas, paired with one-way Server-Sent Events rather than stateful WebSockets. |
| **Rich TUI & vanilla-JS workbench** | Shared behavior verified by `test_cli_tui_parity.py` and `test_web_parity.py`, with no JavaScript build pipeline to maintain. |
| **`pytest`, `ruff`, `mypy`, latency/token benchmarks** | Regression suites with baseline thresholds (`MockProvider` plus direct tool tests, 247 tests and counting) keep harness latency and token overhead accountable. |

One small helper deserves mention: `resolve_execution_mode`. It selects `local` automatically for local backends or context windows below 32,000 tokens, switching to compact system prompts, priority tool subsets, and sequential tool execution; above that threshold, it unlocks `cloud` mode with deferred `ToolSearch` discovery and parallel read-only tool calls. One pure function switches runtime behavior without forcing users to tune flags manually.

## Where the Leverage Lives

The core runtime stays deliberately domain-agnostic. Real leverage lives in swap-in MCP plugins: warehouse layout and solution design, RFP fact extraction into a canonical `OpportunityBrief`, financial cost modeling with NPV and IRR, three-tier solution evaluation, and career document analysis. Each is an isolated server toggled on with `eh plugin enable <id>`, paying zero context cost everywhere else.

## Five Lessons Learned

1. **Read your trace logs before upgrading your model.** One afternoon spent classifying actual failure traces saved weeks of prompt engineering.
2. **Fix interface noise in code.** Type coercion, log offloading, and transport codecs cost less—and fail more predictably—than scaling parameters.
3. **Price every abstraction in tokens.** Schemas, system instructions, and tool outputs all spend from the same finite context budget.
4. **Adopt open protocols from day one.** Retrofitting MCP and portable skill directories later meant rewriting every seam twice.
5. **Test the harness without the model.** Separating deterministic harness tests from stochastic model behavior made bugs visible immediately.

I started looking for an off-the-shelf agent and finished with a clearer rule for evaluating them: the model decides *what* to try, while the harness decides *what finishes reliably*.

> A sound harness makes a small model dependable and a frontier model fast.

*Victor Blancada is a data scientist and AI systems leader focused on turning modeling and operations research into reliable software. Visit his LinkedIn page [here](https://www.linkedin.com/in/geloblancada/).*
