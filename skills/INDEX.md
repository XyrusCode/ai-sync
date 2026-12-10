# Skills Catalog & Management Guide

This document is the canonical index of the skills that live in this repository.

---

## Architecture & Policy

- **First-Party Authored Skills**: Authored skills created specifically for this workflow live directly in `skills/` in this repository:
  - [`screencast-tutorial`](screencast-tutorial/SKILL.md) — Generic narrated web walkthrough automation pipeline (Playwright + TTS + FFmpeg + YouTube).
  - [`context-rot-prevention`](context-rot-prevention/SKILL.md) — Work splitting and nested session management for long sessions.
  - [`de-claude`](de-claude/SKILL.md) — Removes Claude/AI conversational boilerplate and tells.
  - [`conversation-history`](conversation-history/SKILL.md) — Decision logging and cross-agent context reduction.
  - [`mobile-device-control`](mobile-device-control/SKILL.md) — Android/iOS device control through the `mobile-mcp` server.
  - [`job-search-and-apply`](job-search-and-apply/SKILL.md) — Job-board search and tailored application drafting workflow.
  - [`xyrus-runes`](xyrus-runes/SKILL.md) — Rune app UI: replacing Rune's default look with an explicit design-token and component system.
- **External & Vendor Skills**: **Never commit external skill trees directly into this repository.** External skills have their own upstream repositories; vendoring them here breaks their update paths (`skills update`, git tracking, or npm releases). Manage and install them globally or per-project with the `skills` CLI. Vendor skills that were previously committed here are logged in [`REMOVED-SKILLS.md`](REMOVED-SKILLS.md).

---

## Installing & Updating Skills

Use the `skills` CLI to discover, install and update external skills:

```bash
# Search for skills
skills find <query>

# Install a skill package globally for all agents
skills add <package> -g --all

# Update installed skills to the latest upstream versions
skills update -g

# List installed skills
skills list -g
```

---

## Adding New Skills

When creating a new custom skill:
1. Initialize with `skills init <skill-name>` or scaffold a folder under `skills/<skill-name>/`.
2. Provide a valid `SKILL.md` with standard YAML frontmatter (`name` and `description`).
3. Ensure no local secrets, `.env` files, or compiled binaries (`*.exe`) are committed.
