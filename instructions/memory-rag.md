---
name: memory-rag
description: How and when to use the cross-project RAG memory (personal-knowledge MCP) to recall past context and store durable knowledge.
---

# Cross-Project RAG Memory

You have a **central, cross-project knowledge base** (MCP server `personal-knowledge`, stored on disk at `~/.local/share/opencode-personal-knowledge/`). It persists across ALL projects and sessions. Use it so you don't re-learn the same things every session.

Tools:
- `search_knowledge` — semantic search (by meaning). Use this FIRST to recall.
- `search_knowledge_text` — keyword/exact search. Use for names, error strings, IDs.
- `store_knowledge` — save a durable fact (title, content, tags).
- `get_knowledge` / `list_knowledge` / `update_knowledge` / `delete_knowledge` / `get_knowledge_stats`.

## RECALL — before you plan (every non-trivial task)

Before writing a spec or delegating, run `search_knowledge` with the task in your own words. Look for:
- The user's preferences and past corrections.
- Decisions/conventions already made (here or in other projects).
- Gotchas you hit before (build quirks, flaky steps, API edge cases).

If a hit is relevant, apply it instead of rediscovering. Mention to the user when a memory shaped your plan.

## STORE — after you learn something durable

After finishing meaningful work, or whenever the user tells/corrects you something that will matter again, call `store_knowledge`.

**Store (durable, reusable across sessions):**
- User preferences & corrections ("always X", "never Y", "I prefer Z").
- Architecture/tooling decisions and WHY.
- Non-obvious gotchas and their fix.
- Reusable conventions (naming, structure, commands).

**Do NOT store (noise):**
- Anything trivially re-derivable from the code or git history.
- One-off facts only relevant to the current turn.
- Secrets, tokens, credentials.

**Entry format:**
- `title`: short, searchable (e.g. "opencode — PLAN.md lives in project root").
- `content`: the fact + **why** + how to apply it. One self-contained paragraph.
- `tags`: include the project name + topic, e.g. `["ecommerce-web", "checkout", "convention"]`. The project tag keeps things filterable even though the store is global.

Before storing, `search_knowledge` first — if a near-duplicate exists, `update_knowledge` it instead of creating a second entry.

## Scope note

This store is GLOBAL (shared by every project). The per-project, human-readable roadmap is still `.opencode/PLAN.md` inside each project — that is for the live task list/state; this RAG store is for durable, cross-project knowledge. Keep the two separate.
