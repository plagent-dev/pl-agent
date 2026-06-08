# [Milestone] — [Name]

<!-- PMAI writes this file to docs/plans/active/plan.md. -->
<!-- The plan must be self-contained enough for EngAI to execute after reading kickoff-prompt.md. -->
<!-- PLAI reviews this before EngAI starts. Developer approves the kickoff. -->

---

## Developer Summary

### Scope
<!-- Plain-language description of what this milestone changes. -->

### Out of Scope
<!-- Explicit non-goals. This prevents scope expansion during execution. -->

### Checkpoints
<!-- List checkpoint names and expected STOP gates. -->

| Checkpoint | Purpose | STOP Required |
|------------|---------|---------------|
| A | | Yes |

---

## Project Context

| Item | Value |
|------|-------|
| Project short name | |
| Working repo | |
| Branch | |
| Mode | Guided |
| Payload version | |
| Next.js version | |

---

## Source of Truth

<!-- For existing pages/features, name the production files EngAI must read first. -->
<!-- For new work, say "New design/new feature — no existing production baseline." -->

---

## Required Pre-Reads

EngAI must read these before changing files:

- `docs/plans/active/plan.md`
- `docs/plans/active/plan_state.json`
- `docs/plans/active/kickoff-prompt.md`
- `.claude/CLAUDE.md`
- `docs/plans/templates/STOP_TEMPLATE.md`
- [project-specific files]

For Payload structural work, PMAI must also require:

- official `payload` skill
- Context7/current Payload docs check
- `cms-migration` skill when source CMS or CSV/JSON migration is involved

---

## Agent Usage Map

| Task | Agent | Invocation |
|------|-------|------------|
| Framework compliance at final STOP | framework-auditor | subagent dispatch |

---

## Checkpoint A — [Name]

### Goal
<!-- One concrete outcome. -->

### Allowed Files
<!-- Must match plan_state.json. -->

- 

### Required Skills
<!-- Must match plan_state.json. -->
<!-- Use `payload` for Payload schemas/fields/hooks/access/query/migration work. -->
<!-- Use `cms-migration` for CMS, CSV, or JSON migration work. -->

- 

### Tasks

1. 

### Verify Gates

- Project build command (e.g., `pnpm build` or `npm run build`)
- TypeScript check, if separate from build
- test/parity commands required by this project
- `scripts/validate-plan-state.sh docs/plans/active/plan_state.json`

### STOP Requirements

At STOP, EngAI must:

1. Write `docs/handoff/active/stop-output.md`.
2. Present the full Developer Summary in terminal/chat.
3. Include environment state, verify gates, reviewer status, and scorecard.
4. Wait for Developer approval before continuing.

---

## Final Ship Requirements

Before milestone ship:

1. All verify gates pass.
2. All STOP corrections are resolved or explicitly deferred by Developer.
3. `docs/CHANGELOG.md` updated.
4. `docs/PROJECT_STATUS.md` updated.
5. `docs/internal/SESSION_HANDOFF.md` updated if future sessions need context.
6. Active plan and handoff files archived under milestone folders.
7. Final branch status reported.
