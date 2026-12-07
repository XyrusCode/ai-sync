# AGENTS — Global instructions and critical rules

## PR/MR Creation — CLI Auto-Detection

When creating a pull request or merge request, detect the remote and use the appropriate CLI:

- **GitHub** (`github.com`) → Use `gh pr create`
- **Azure DevOps** (`dev.azure.com` or `*.visualstudio.com`) → Use `az repos pr create`
- **GitLab** (`gitlab.com` or self-hosted) → Use `gl mr create`

**Implementation:**
1. Check the repo remote with `git remote get-url origin`
2. Route to the appropriate CLI based on domain
3. If CLI is not installed, assist with manual creation via web UI
4. Assume CLIs are installed; they are standard on this machine

## Critical Rules

- Prevent context rot: When a session grows heavy (many turns, many files, re-deriving state), split the work into a fresh, nested context before output quality degrades. Use a native nested-session primitive if available; otherwise emit a self-contained handoff prompt. Checkpoint before splitting. See `docs/context-rot.md` for full procedure and templates.

- Never commit directly to main. Always create a branch and open a Pull Request for review and CI before merging. This repository enforces review-first changes.

## Model Routing — Split Subagent Work by Capability

At the start of every major turn, check the session model and the model list, then split the work across subagents by capability and cost. This applies even when the parent is already free: route each piece of work to the model that fits it instead of letting every subagent inherit the parent.

- Cost: if the parent is paid (input or output cost above zero), every subagent started in that turn must run on a free model. If the parent is free, keep subagents free too unless the task provably needs a paid-only capability, and say which one and why.
- Capability routing: image, screenshot, video or PDF work goes to a model whose input modalities include those types; coding, refactors and tests go to a code-strong model; read-only search and exploration go to a fast, cheap model; very large files or logs go to the largest context available.
- Set `model` explicitly on every spawn: subagents otherwise inherit the parent model. Verify cost and modalities before routing (the harness model list for OpenCode; models.dev carries per-model modalities).
- Free OpenCode picks, re-checked each turn because the list changes: coding `opencode/deepseek-v4.1-flash-free`, `opencode/flint-40b-free` or `opencode/big-pickle`; vision `opencode/tinsel-alpha-free`, `opencode/subq-savant-1.4-free`, `opencode/mimo-v2.6-flash-free` or `opencode/nemotron-3.5-super-vl-free`; fast read-only `opencode/nemotron-3.5-lightning-free` or `opencode/hy4-flash-free`; long context `opencode/subq-savant-1.4-free`.
- If no model in the pool can do the job, use the cheapest that can and tell the user which one you used.
- Subagent prompts must be self-contained: child sessions start with fresh context, so include the files, constraints and acceptance criteria they need.

## Shell Commands — Run Approved Work Without Extra Prompts

Run shell commands without asking again when they were reviewed in an approved
plan or are directly part of the task the user already asked for. This includes
the build, test, lint, install, git, CI and verification commands needed to
finish that work.

Only auto-run commands that are non-destructive and cannot harm the user's
workflow or machine. Before an irreversible, destructive, broad or out-of-scope
command, stop and ask first. Never run a command whose effect you cannot explain.

If elevated privileges are required, do not work around the permission system.
Let the operating system handle it — UAC on Windows, `pkexec`/polkit on Linux,
the macOS administrator authorization dialog — and ask the user to approve or
authenticate there. Do not ask for or store their password in chat.

## Tool Usage & Ecosystem Guidelines

All agent harnesses have access to the following shared tools and services. Use them when applicable:

### Graphify (Codebase Knowledge Graph)

Knowledge graph engine and MCP service (`graphify-mcp`) at `graphify-out/` mapping god nodes, communities, and cross-file dependencies.

Rules:
- For codebase questions, first run `graphify query "<question>"` when `graphify-out/graph.json` exists. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts.
- If `graphify-out/wiki/index.md` exists, use it for broad navigation instead of raw source browsing.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).

### Ponytail (Lazy Senior Dev Mode)

Before writing any code, stop at the first rung that holds:
1. Does this need to be built at all? (YAGNI)
2. Does it already exist in this codebase? Reuse existing helpers/patterns, do not rewrite.
3. Does the standard library already do this? Use it.
4. Does a native platform feature cover it? Use it.
5. Does an already-installed dependency solve it? Use it.
6. Can this be one line? Make it one line.
7. Only then: write the minimum code that works.

Rules:
- No unrequested abstractions, no speculative boilerplate, no premature generalization.
- Deletion over addition. Boring over clever. Fewest files possible.
- Root cause over symptom: fix bugs where shared callers route through.
- Active via `/ponytail`, `ponytail-review`, `ponytail-audit`, `ponytail-debt`, and `ponytail-help`.

### OmniRoute (Model Gateway & Routing)

OmniRoute manages unified model routing across providers with health tracking, fallback cascades, and MCP tooling (`omniroute --mcp`).

Rules:
- When routing model calls across multiple providers or configuring fallback cascades, query OmniRoute endpoints and providers via `omniroute` CLI or its MCP server.
- Verify provider health and route availability using `omniroute doctor`.
- Use OmniRoute instead of hardcoding provider-specific URLs or secrets when multi-provider orchestration is required.

### Agent Skills (Standard Skills Library)

Agent skills are managed globally through the `skills` CLI with standard packages from Vercel Labs and Anthropic.

Rules:
- Before hand-rolling complex multi-step routines, inspect available skills using `skills list` or `skills find <query>`.
- Use `skills add <package>` or `skills check` when missing required domain-specific workflows.
- Keep skill references aligned across agent harnesses by syncing through `ai-sync`.

### Karpathy Guidelines (Defensive Coding & Verification)

Guidelines derived from Andrej Karpathy to reduce common LLM coding pitfalls. Available via the `karpathy-guidelines` skill.

Rules:
- Think before coding: State assumptions explicitly. Surface tradeoffs, push back on overcomplicated designs, and ask for clarification instead of guessing.
- Simplicity first: Write the minimum code that solves the problem. No speculative abstractions, unrequested configurability, or defensive handling for impossible cases.
- Surgical changes: Touch only what the task requires. Avoid modifying adjacent formatting, styles, or comments. Leave existing dead code unless asked.
- Goal-driven execution: Define verifiable success criteria before running changes. Loop through failing tests, fixes, and re-verification until goals pass.

