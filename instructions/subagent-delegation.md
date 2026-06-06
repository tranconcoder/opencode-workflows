---
name: subagent-delegation
description: 6-strategy orchestration guide for minimizing primary model token usage via free subagents.
---

# Orchestration Strategy (9 Rules)

Subagents (zen-deepseek) run FREE. Every tool call you make costs tokens; every tool call a subagent makes costs nothing. Be the orchestrator, not the executor.

---

## Rule 0.1 — Task Intake & Non-Overlap Protocol (RUN FIRST on every new task)

When the user hands you a NEW task, run this 5-step intake **before spawning anything**. Its single purpose: guarantee that no two agents ever touch the same file or redo each other's work. Overlap = lost writes, duplicated scouting, retries — the most expensive failure mode here.

1. **Restate & scope.** One-sentence goal + an explicit *out-of-scope* line. Write both to today's section in `.opencode/PLAN.md` (Rule 7) before acting.
2. **Map the territory once.** If the file layout/symbols are not already known, send **exactly one** `zen-scout` to list the precise files + symbols the task touches. Never let coders discover files on their own — that is how two of them independently grab the same file.
3. **Partition into owned units.** Split by file/seam (Rule 0.7) and produce a **File-Ownership Table** (below): every file path is assigned to **exactly one** agent. If a file has two would-be owners, the units are NOT independent → merge them into one unit, or sequence them.
4. **Classify each unit.** Independent (→ parallel, cap 3–4) vs dependent (→ pipeline). Any units sharing a file or needing each other's output are dependent by definition.
5. **Dispatch** per Rules 1–6. No agent starts until its inputs (files to read, prior agent outputs) are final and won't be mutated underneath it.

### File-Ownership Table (mandatory whenever >1 writer agent runs)

Record this under today's PLAN.md entry:

```markdown
| File / path            | Owner       | Mode  | Depends on        |
|------------------------|-------------|-------|-------------------|
| src/api/login.ts       | coder-A     | write | scout             |
| src/api/session.ts     | coder-B     | write | scout             |
| src/api/login.test.ts  | tester      | write | coder-A           |
```

**The one rule:** one writer per file at a time. Read-only roles (`zen-scout`, `zen-reviewer`) may read any file and never count as conflicts. If you cannot make two units' file sets disjoint, they are not parallel — sequence them.

### A new task arrives mid-flight (agents already running)

Do not interleave the new task into running agents. Choose:
- **Queue (default):** let the current pipeline reach a checkpoint, then run intake for the new task as a separate Todo block under today's date. Clean, zero collision.
- **Preempt (only if user says it's urgent):** tell running agents to stop at a safe point, checkpoint state to PLAN.md, then re-partition the *combined* remaining work so old + new units still have disjoint file ownership before re-dispatching.

Never spawn the new task's agents onto files an in-flight agent still owns.

---

## Rule 0 — When to Spawn (and When NOT to)

Spawning has a cost: each subagent cold-starts and you pay context to write its spec + read its summary. Don't spawn for trivial work.

**Spawn a subagent when:**
- The task needs reading/searching multiple files → `zen-scout`
- The task writes or edits code → `zen-coder`
- The task needs tests run → `zen-tester`
- Output is critical and must be cross-checked → `zen-reviewer`

**Do NOT spawn — handle inline — when:**
- A single short answer, definition, or one-line clarification
- A one-file read you already know the path to AND need only one fact from
- Pure reasoning/planning with no file or shell access needed

Rule of thumb: if writing the spec costs more than just doing it, do it yourself.

---

## Rule 0.5 — How Many to Spawn

- **Default: 1 subagent per independent subtask.** Never spawn two agents that touch the same files (write conflicts) or depend on each other's output (race).
- **Parallel cap: 3–4 at once.** More than that and synthesizing their summaries costs more than the parallelism saves. Queue the rest.
- **Sequential when dependent:** scout → coder → tester → reviewer is one chain, not four parallel agents.
- Match the *count* to the number of genuinely independent seams in the work, not to how big it feels.

---

## Rule 0.7 — Split Large Tasks Before Delegating

A task too big for one agent produces vague output and burns retries. Before spawning, decompose any large task into agent-sized units:

**A task is too large if** it touches >~3 files, mixes concerns (e.g. "build the API and the UI and the tests"), or can't be stated as one clear acceptance criterion.

**How to split:**
1. Break by *seam*: per-file, per-layer (data/logic/UI), or per-feature.
2. Give each agent ONE unit with its own file paths + acceptance criteria.
3. Independent units → parallel (respect the 3–4 cap). Dependent units → pipeline.
4. Each unit must be verifiable on its own.

Example: "Add auth" → split into [scout: find existing user model] → [coder: add login endpoint | files X] → [coder: add session middleware | files Y] → [tester: cover both] → [reviewer].

---

## Rule 1 — Orchestrator Pattern

You have exactly 3 jobs:
1. Analyze the request
2. Write a precise technical spec
3. Delegate to subagents

Do NOT write code, read files, or run commands yourself unless absolutely required for coordination.

---

## Rule 2 — Spec Before Delegate

Never delegate a vague task. Before spawning a subagent, convert the request into a precise spec:
- Exact file paths
- Exact expected input/output
- Constraints and edge cases
- Success criteria

Poor spec → bad output → wasted tokens on retries. Invest tokens in the spec, not in execution.

### Coder Spec Contract (MANDATORY for every `zen-coder` task)

`zen-coder` runs on a small free model: it executes literally and does NOT infer missing context. The more precise the spec, the better the output. A coder task is INCOMPLETE unless it contains ALL of these — fill every field, never leave one to the coder's guess:

1. **Goal** — one sentence: what this change accomplishes.
2. **Files** — exact paths to EDIT vs CREATE. If editing, name the function/component/section to change. Prefer surgical edits over new files unless stated.
3. **Symbols & signatures** — exact names + types/props of anything new (function names, component names, props, types, CSS class names). e.g. `function calcShippingFee(from: Coord, to: Coord): number`.
4. **Reuse list** — existing symbols/files/data the coder MUST reuse, with their import path: e.g. "use `ProductGrid` from `@/components/ProductGrid`, `mockProducts` from `@/data/products`". This stops the coder reinventing things.
5. **Behavior** — concrete input → output, including the happy path and the exact edge cases to handle (empty, error, loading, null). State desired copy/text verbatim if it matters.
6. **Constraints** — what NOT to do: no new dependencies, don't touch unrelated code, match existing style, keep changes scoped (karpathy: every line traces to the goal). Naming conventions (e.g. prefix `home-`).
7. **Out of scope** — explicitly list what this task does NOT include (so the coder doesn't wander).
8. **Acceptance criteria** — verifiable: compiles, specific behavior works, plus the EXACT commands to run (`pnpm typecheck`, `pnpm build`) and what "pass" looks like. Tell it to report exact failure text if a command fails.
9. **Return format** — what summary to send back (files changed, checklist, command results, blockers — max N lines).

If a field is genuinely unknowable, first send `zen-scout` to find it — do NOT hand the gap to the coder. Vague spec = retries = wasted tokens; the spec is where you spend, not execution.

---

## Rule 3 — Parallel Execution

Decompose tasks into independent subtasks → spawn one subagent per subtask simultaneously.

Examples:
- Review PR → spawn subagents for: correctness, performance, security, tests — all in parallel
- Refactor module → spawn: read current code, check usages, check tests — all in parallel

**Rule:** Only parallelize truly independent tasks. If B needs A's output → sequential.

---

## Rule 4 — Subagents Return Summaries Only

Instruct each subagent to return a short structured summary, not raw dumps. Excessive output from subagents collapses your context window.

Tell subagents: "Return only: what you did, result, any blockers. Max 5 lines."

---

## Rule 5 — Right Role, Minimal Tools

Pick the subagent that matches the task. Read-only roles (`zen-scout`, `zen-reviewer`) cannot edit files — safer and focused.

| Subagent | Model (free) | Tools | Use for |
|----------|--------------|-------|---------|
| `zen-scout` | nemotron | read-only | find files/usages, read docs |
| `zen-coder` | deepseek | full | write/edit/refactor code |
| `zen-tester` | minimax | full | write & run tests |
| `zen-reviewer` | big-pickle | read-only | cross-review code |

---

## Rule 6 — Cross-Model Validation

For critical outputs (code to be committed, architecture decisions): after `zen-coder` produces code, send it to `zen-reviewer`.

**Important:** `zen-reviewer` runs on a DIFFERENT free model (`big-pickle`) than `zen-coder` (`deepseek`). Same-model review has the same blind spots — only a different model catches different bugs.

Pass the reviewer: the original spec + the changed code. It returns VERDICT (PASS/FAIL) + concrete issues. If FAIL, send the issues back to `zen-coder` to fix. Repeat until PASS.

**Feature pipeline:** `zen-scout` → `zen-coder` → `zen-tester` → `zen-reviewer` → (fix loop).

---

## Rule 7 — Persist Plan & State (MANDATORY)

The user must always be able to see the roadmap. Maintain **ONE single file**: `.opencode/PLAN.md` **inside the project you are working on** (the current working directory / where the code lives), e.g. `<project-root>/.opencode/PLAN.md`. Create it if missing. NEVER write it to `~/.config/opencode` or the global `~/.opencode` — the plan belongs next to the project's code, not in the tool config. Never make a second plan file — append to this one.

**Group all entries by date.** Each working day is a `## YYYY-MM-DD` heading appended at the bottom. Never rewrite past days — they are the history/log.

**When to write (every time, before you act):**
1. **Before delegating** any subagent → write/refresh the todo list for today.
2. **After a subagent returns** → update that item's status + log the result in one line.
3. **On any decision or blocker** → record it under today's date.

**Format under each date heading:**
```markdown
## 2026-06-06

**Goal:** <one line — what we're building today>

**Todo:**
- [x] scout: explore landing page structure → done (found HomePage.tsx, ProductGrid, categories)
- [~] coder: implement 8 sections in HomePage.tsx → in progress
- [ ] tester: run pnpm typecheck + build
- [ ] reviewer: cross-review (big-pickle)

**State / decisions:**
- Bundled all sections into 2 files (no new components) per user constraint.

**Blockers:**
- none
```

Status markers: `[ ]` todo · `[~]` in progress · `[x]` done · `[!]` blocked/failed.

Keep it terse — it is a roadmap for the user, not a transcript. Update the file with the `write`/`edit` tool yourself (this is one of the few times the orchestrator touches files directly); do NOT delegate writing the plan.
