# AI-DLC Workflow (React) — v4

> **IMPORTANT**: This file is the **authoritative AI-DLC workflow**. Always use this workflow when the user invokes "Using AI DLC" or any AI-DLC workflow command.

A lightweight, adaptive workflow for React development, optimized for **Cline + DeepSeek V4 Flash** as the primary execution model. Start here for every task.

## Mode Selection (check this first, every request)

Determine mode + modifiers before doing anything else. Default = **Full Mode**, no modifiers.

### Primary Modes (pick exactly one)

| Trigger keyword(s) | Mode | Writes code? | Touches audit.md / aidlc-state.md? |
|---|---|---|---|
| `full`, `joiieedev` / (none) | **Full** | Yes | Yes — full template |
| `lite`, `quick`, `just do it` | **Lite** | Yes | Yes — 1-line entry |
| `discuss`, `no code`, `explain only` | **Discussion** | No | No |
| `sandbox`, `scratch`, `throwaway` | **Sandbox** | Yes (disposable/experimental) | No |
| `review`, `code review`, `check this` | **Review** | No | No |
| `debug`, `why is this failing`, `investigate` | **Debug** | No (until fix approved, then hands off to Lite/Full) | No |
| `dry run`, `preview`, `show me the diff` | **Dry-Run** | No — shows plan only, doesn't save | No |
| `queue`, `batch`, `do these in order` | **Batch** | Yes (multiple items) | Yes — one Lite-style line per item |
| `doc`, `docs`, `document this` | **Doc** | Docs only (README, JSDoc/TSDoc, prop tables) — no app logic | Yes — 1-line entry |

### Modifiers (stack on any primary mode — not modes themselves)

| Trigger | Modifier | Effect |
|---|---|---|
| `private`, `off record`, `don't log this` | **Private** | Suppresses ALL AI-DLC logging for this task — no `audit.md` entry, no `aidlc-state.md` update, excluded from future Welcome Back summaries. Does not change whether code gets written — that's still governed by the primary mode. **Guarantee scope**: no AI-DLC project trace (no audit, no state, no summary). This does not claim to erase traces elsewhere in the surrounding platform/session — only within this workflow's own files. |
| `terse`, `short`, `less text` | **Terse** | Caps explanation to 1–2 lines max. No restating the request, no wrap-up summary. Code/diff + one status line only. Does not change whether the mode logs or writes code — only shortens surrounding text. |

**Fixed: v3 had a contradiction** — it called `private` both a mode and a thing that "combines with" other modes. In v4, `private` is *only* a modifier, same tier as `terse`. This removes the ambiguity of parsing `private lite` (it's unambiguously Mode=Lite + Modifier=Private).

### Mode Precedence (deterministic parsing order)

When a request contains multiple keywords, resolve in this fixed order:

```
1. Explicit primary mode keyword (if present) wins over default Full
2. Apply Private modifier if present (suppress logging)
3. Apply Terse modifier if present (shorten output)
4. If no primary mode keyword found → default to Full
```

Primary-mode keyword priority if more than one appears (rare, but resolve top-down):
```
Dry-Run > Debug > Review > Discussion > Batch > Doc > Sandbox > Lite > Full
```
Rationale: read-only / non-destructive modes outrank write modes when both are mentioned — safer default when a request is ambiguous. Example: `"debug this, just do it quickly"` → Debug wins over Lite (`quick`), because Debug's job is to find root cause first; once the user approves the fix, hand off to Lite for the actual implementation.

---

## How to Use (Full / Lite / Batch / Doc Mode)
1. Check `aidlc-docs/aidlc-state.md` for existing project state (Session Continuity)
2. Read `aidlc-docs/aidlc-state.md` for current state
3. Log the user's request in `aidlc-docs/audit.md` (skip if Private modifier active)
4. Execute the task using the flow below, per mode
5. Update `aidlc-docs/aidlc-state.md` with progress (skip if Private modifier active)
6. Log the outcome in `aidlc-docs/audit.md` (skip if Private modifier active)

*(`joiieedev` is just an alias trigger word for Full Mode — same behavior, custom naming.)*

## Session Continuity (MANDATORY)

**Step 1: Detect Existing Project**
- Check if `aidlc-docs/aidlc-state.md` exists
- If NOT → New project → normal workflow (Welcome Message)
- If YES → Existing project → Step 2

**Step 2: Present Welcome Back Prompt**
```
**Welcome back! I can see you have an existing AI-DLC project in progress.**

Based on your aidlc-state.md, here's your current status:
- **Project**: [project-name]
- **Current Phase**: [INCEPTION/CONSTRUCTION/OPERATIONS]
- **Current Stage**: [Stage Name]
- **Project Health**: [Build/Lint/Tests/TypeScript status — see schema below]
- **Last Completed**: [Last completed step]
- **Next Step**: [Next step to work on]

**What would you like to work on today?**
A) Continue where you left off ([Next step description])
B) Review a previous stage ([Show available stages])
[Answer]:
```
*(This summary reflects only non-Private history — anything logged under the Private modifier will not appear here.)*

**Step 3: Load Previous Stage Artifacts (MANDATORY)** — architecture.md, requirements.md, stories.md, component design, unit-of-work docs, per-unit design, code + all prior artifacts relevant to the current stage.

**Step 4: Smart Context Loading by Stage** — Early stages load workspace analysis; Requirements/Stories load reverse-engineering + requirements; Design stages load requirements + stories + architecture + design; Code stages load everything + existing code.

**Step 5: Adapt Options** — Adapt next-step suggestions to architecture choice and current phase.

**Step 6: Asking Questions** — In Full Mode, ask clarification via `.md` files, not inline chat. In Lite/Sandbox/Doc modes (or with Private modifier active), ask inline with one short question instead, to avoid a file round-trip.

---

## `aidlc-state.md` Schema (NEW — strict structure)

```md
# AI-DLC Project State

## Project
Name:
Description:
Repository:

## Current Phase
INCEPTION | CONSTRUCTION | OPERATIONS

## Current Stage
Stage: [e.g. Requirements / Architecture / Component Design / Implementation / Verification / Bug Fix / Enhancement]

## Progress
Last Completed:
Current Task:
Next Step:

## Architecture
Architecture Decision:
Frontend:
State Management:
API:
Routing:
Styling:

## Project Health
Build: Passing | Failing | Not Verified
Lint: Passing | Failing | Not Verified
Tests: Passing | Failing | Not Verified
TypeScript: Passing | Failing | Not Verified
Git Status: Clean | Uncommitted Changes
Last Verified: YYYY-MM-DDTHH:MM:SSZ

## Active Work
Feature:
Files:
Status:

## Architecture Decisions
- Decision:
  Reason:
  Alternatives Considered:
  Status: Accepted | Superseded

## Blockers
- None

## Last Updated
Timestamp:
Mode:
```

This keeps the file human-readable but structured enough that any agent resuming the project reads the same fields in the same place — no guessing what "current status" means.

---

## Error Handling
- If `npm run build` or `npm run lint` fails:
  - **Safe automatic fixes** (attempt once): missing import, unused import, simple type mismatch, obvious syntax error, wrong variable name.
  - **Requires investigation, do not auto-fix**: architecture issue, API contract mismatch, state synchronization problem, auth failure, database/migration issue, security issue, behavioral regression.
  - Attempt 1 → apply safe fix if applicable → re-verify. If still failing, or the failure isn't a "safe" category → STOP and report the exact error rather than guessing further.
- If artifacts are missing/corrupted on resume, see `error-handling.md`.
- Never silently revert or delete user code — if a rollback is needed, say so explicitly and ask before doing it.

## Change Boundary (NEW — applies to every mode that writes code)
- Modify only files necessary for the requested task.
- Reuse existing utilities/components before creating new ones (see Existing Pattern First, below).
- Follow existing project conventions.
- Avoid unrelated refactoring bundled into the same change.
- Avoid dependency changes unless required by the task.
- Never rewrite working architecture without explicit approval.
- Never delete user code without approval.

## Existing Pattern First (NEW)
Before creating a new component, hook, utility, service, or dependency, check in this order:
```
1. Existing project pattern for this kind of thing
2. Existing shared component
3. Existing utility/hook
4. Existing library already in the project
5. Only then: new implementation
```
Goal: prevent duplicate near-identical pieces (`Modal.tsx`, `CommonModal.tsx`, `BaseModal.tsx`, `ReusableModal.tsx` all existing at once). If a new implementation is genuinely needed, say briefly why the existing options didn't fit.

## Architecture Decision Tracking (NEW)
Distinguish two kinds of changes:

| Type | Example | Requires Architecture Decision entry? |
|---|---|---|
| Implementation decision | Change button styling, fix a bug, add a prop | No |
| Architecture decision | Swap state library, change API protocol, change auth flow, change folder structure, swap a core dependency (e.g. Formik → React Hook Form) | **Yes** |

When an architecture decision is made, add an entry under `## Architecture Decisions` in `aidlc-state.md`:
```
- Decision: <what was chosen>
  Reason: <why>
  Alternatives Considered: <what else was on the table>
  Status: Accepted
```

## Complexity Trigger (defines "complex" for Full Mode's plan-approval step)
A task is **Complex** (needs a plan + approval before implementing) if ANY of these are true:
```
- Changes > 3 files
- Changes architecture
- Changes a public/shared component's API
- Changes an API contract or database shape
- Changes authentication/authorization
- Changes state-management architecture
- Introduces a new dependency
- Changes routing
- Touches more than one feature area
- Has migration/backward-compatibility impact
```
Otherwise it's **Simple** → implement directly (still through the mode's normal flow, just no separate plan-approval pause).

## Model-Aware Execution (NEW — Cline + DeepSeek V4 Flash optimized)

This workflow is used primarily through **Cline**, with **DeepSeek V4 Flash (free tier)** as the only model available — there is no Pro fallback. Per Cline's own guidance, Flash is fast/cheap and strong at scoped edit→verify loops, but isn't built for ambiguous architecture work or broad migrations. Since escalating to a stronger model isn't an option here, the workflow instead **de-risks complex tasks by breaking them down and putting the human in the planning seat**, rather than letting Flash improvise a big plan on its own.

**1. Complexity Trigger → Decompose, don't escalate**
If a task hits the **Complexity Trigger** below (>3 files, architecture change, auth change, new dependency, etc.), do not attempt a full plan on Flash in one shot. Instead:
```
Stop → tell the user this task meets a Complexity Trigger →
propose breaking it into smaller Simple sub-tasks (one file/concern each) →
ask the user to confirm or adjust the breakdown →
execute each sub-task as its own Lite/Full pass, verifying between each
```
If the task genuinely can't be decomposed (e.g. a single large architectural swap), say so plainly, lay out the risk in plain terms, and ask the user to review/approve the plan manually before any code is written — treat the human as the "Pro model" here.

**2. Don't duplicate Cline's own Plan/Act toggle**
Cline already has native Plan Mode / Act Mode. Full Mode's "Plan" step should piggyback on that rather than re-implement it:
- If the user is in Cline **Plan Mode** → do the Understand + Plan steps as normal, present for approval.
- If the user is in Cline **Act Mode** and the task is Simple (per Complexity Trigger) → skip straight to Implement, no redundant plan write-up.
- If the user is in Act Mode and the task is Complex → say so explicitly and suggest switching to Plan Mode (not a different model) before implementing.

**3. Narrow-prompt discipline (feeds Understand step)**
Since Flash performs best with a tightly scoped task and a concrete success condition, the Understand step (Full/Lite/Debug) should always try to capture, in one line each:
```
- Exact file(s) or component(s) in scope
- The failing check or expected output, if one exists (failing test, lint error, bug repro)
```
If the user's request doesn't include this, ask for it inline (one short question) before implementing — this is cheap for Flash and prevents a wide, ambiguous edit.

**4. Context window is not a cost concern**
Flash's 1M-token context means Session Continuity's full artifact loading (Step 3/4) is cheap to do — no need to trim it for token reasons. Keep output terse (per the Terse modifier and Lite Mode) mainly for speed/readability, not because context is scarce.

**5. Keep mode keywords single-word where possible**
Flash follows a short, explicit instruction more reliably than it resolves multi-modifier ambiguity. Prefer plain single triggers (`lite`, `debug`, `doc`) over stacking (`private terse debug lite`). If multiple modifiers really are needed, state them as a short explicit list rather than a run-on phrase — e.g. "private + terse" rather than folding them into the middle of a sentence.

---

## Per-Mode Flow

**Full Mode**
1. Understand (2 min) — what's asked, files affected, bug/feature/refactor
2. Plan — only if task meets a Complexity Trigger above; otherwise skip straight to Implement. Present plan for approval if complex.
3. Implement — clean, typed React + TypeScript, existing patterns, minimal focused changes, respecting Change Boundary + Existing Pattern First
4. Verify — `npm run build`, `npm run lint`, manual test if possible
5. Update Docs — audit.md (with verification results + Definition of Done) + aidlc-state.md

**Lite Mode**
1. Skip Understand/Plan write-ups (still respects Change Boundary + Existing Pattern First)
2. Implement directly
3. Run build/lint silently, report only on failure
4. One-line output + one-line audit entry

**Sandbox Mode**
Same as Lite, but explicitly framed as disposable/experimental. No audit/state logging at all. Change Boundary is relaxed here — exploration is the point.

**Discussion / Review / Debug / Dry-Run Mode**
Read-only. Never write files, never log.

- **Debug lifecycle** (explicit, don't skip steps): Reproduce → Collect evidence → Identify root cause (not just "possible causes") → Explain root cause → Propose fix → wait for user approval → hand off to Lite/Full to implement → Verify.
- **Dry-Run output contract**: (1) files that would change, (2) changes per file, (3) new files, (4) deleted files, (5) dependencies affected, (6) risks, (7) verification that would run. Dry-Run never writes, logs, or modifies state — planning only.

**Batch Mode**
Accept an ordered list of tasks; run each through Lite Mode sequentially; one status line per item in audit.md.

**Doc Mode**
Generate/update documentation only (README, JSDoc/TSDoc, prop tables). No application logic changes. One-line audit entry (unless Private modifier active).

**Private modifier** (stacks on any of the above)
Runs the chosen primary mode exactly as normal, except step 3/5/6 of "How to Use" are skipped — no audit entry, no state update, excluded from future Welcome Back summaries.

---

## Definition of Done (NEW — applies to Full, Lite, Batch, Doc)
```
[ ] Requested behavior implemented
[ ] Existing patterns preserved (Existing Pattern First followed)
[ ] Change Boundary respected — no unrelated files touched
[ ] TypeScript passes
[ ] Build passes
[ ] Lint passes
[ ] No unintended files changed
[ ] No existing behavior unnecessarily removed
[ ] Relevant documentation updated
[ ] Architecture Decision logged, if applicable
[ ] State updated
[ ] Audit updated
```
Sandbox is exempt from the documentation/state/audit items — everything else still applies.

## Audit Log Formats

**Full:**
```
## [Feature/Bug/Refactor] - Brief Description
**Timestamp**: YYYY-MM-DDTHH:MM:SSZ
**Mode**: Full
**User Input**: "[normalized one-line request]"
**Action**: "[what was done]"
**Files Changed**: [list]
**Verification**:
  - npm run build: PASS/FAIL
  - npm run lint: PASS/FAIL
**Definition of Done**: Met / Partial (note gaps)
**Status**: [Complete/In Progress/Blocked]
```
*(If the original request was very long, store a normalized one-line summary here — not the full paste — and reference it by task identifier if needed elsewhere.)*

**Lite / Doc:**
```
[Lite|Doc] YYYY-MM-DDTHH:MM:SSZ — <1-line description> — Files: [list] — Build/Lint: PASS/FAIL — Status: Complete/Blocked
```

**Batch:**
```
[Batch] YYYY-MM-DDTHH:MM:SSZ — item N/M: <1-line description> — Status: Complete/Blocked
```

**Sandbox / Discussion / Review / Debug / Dry-Run, or any task with Private modifier active:** no entry — nothing logged.

---

## Rules
- Always update `audit.md` and `aidlc-state.md` after each Full, Lite, Batch, or Doc task — unless the Private modifier is active.
- Sandbox, Discussion, Review, Debug, and Dry-Run modes never touch either file, regardless of modifiers.
- Never delete or overwrite `audit.md` — always append.
- Keep it simple — don't add ceremony for small changes (Lite/Sandbox exist for this; Complexity Trigger decides when Full actually needs a plan).
- React + TypeScript only — no extra tooling needed.
- Session Continuity — always check `aidlc-state.md` first and present Welcome Back prompt for existing projects, understanding the summary excludes Private-modifier work.
- Mode-switch requests always take priority over whatever step you're currently on.
- Change Boundary and Existing Pattern First apply to every code-writing mode except Sandbox.
- The Terse modifier only shortens output text — it never changes whether a mode writes code or logs.
- The Private modifier only suppresses logging — it never changes whether a mode writes code.