# STOP [CHECKPOINT] — [Milestone Name]

<!-- EngAI writes this file to docs/handoff/active/stop-output.md at every STOP gate. -->
<!-- All sections are mandatory. Do not abbreviate or skip any section. -->
<!-- All reviewers must complete BEFORE presenting this STOP. -->

---

## Developer Summary

### What You Need to Know
<!-- 3-5 bullet points. Plain language. No jargon.
     What changed, what was found, what matters. -->

### What You Need to Do
<!-- Numbered list. Exact actions.
     "Review X", "Approve Y", "Run Z in GitHub settings"
     Nothing ambiguous. If nothing needed beyond approval, say so. -->

### Decisions Needed
<!-- Numbered list with clear options and EngAI's recommendation.
     If no decisions needed, write "None — proceed to next checkpoint." -->

---

## Current Environment State
<!-- Always tell the Developer what should be running/stopped RIGHT NOW -->

| Component | Status | Action Needed |
|-----------|--------|---------------|
| Dev server | [running/stopped/needs restart] | [none / "Start with the project's dev command"] |
| Chrome | [open OK/must be closed] | [none / "Close Chrome for screenshots"] |
| Database | [seeded/needs reseed/clean] | [none / "Reseed required — see instructions below"] |
| Showcase | [not needed/running/needs start] | [none / "Start showcase dev server"] |

<!-- If RESEED REQUIRED, include exact instructions:
Developer action required:
1. Stop the dev server (Ctrl+C)
2. Reset the Postgres database: `psql -c "DROP DATABASE {db_name};"` then `psql -c "CREATE DATABASE {db_name};"`
3. Run the project's dev command
4. Create your admin account at /admin
5. Click the Seed button in admin
6. Confirm when complete — "Reseeded and ready"
-->

---

## Milestone Context

| Milestone | Status |
|-----------|--------|
| [Previous milestone] | ✅ [One-line summary] |
| **[Current milestone]** | **◼ [One-line current status]** |
| [Next milestone] | ⏳ [One-line description] |
| [Milestone after next] | ⏳ [One-line description] |

---

## 1. What I Did
<!-- Group changes by category (schema, bugs, design, content, etc.).
     Be specific about files changed and why. -->

## 2. Verify Gates

| Gate | Result |
|------|--------|
| Build | |
| TypeScript | |
| Parity | |
| Vitest | |
| plan_state | |

Commits: [hashes]
Branch: [branch name]

## 3. Issues Noticed
<!-- Problems found, regressions, questions, blockers.
     If none, write "None." -->

## 4. Skills & Tools Used

- **Skills loaded:** [list]
- **MCP tools called:** [list with success/failure]
- **Agents used:** [list with task and result]
- **Context7 consulted:** [yes/no, what for]
- **Reference repos:** [list or "none needed"]

## 5. Design Learnings
<!-- MANDATORY for checkpoints with visual work. Skip only for code-only checkpoints. -->

- **What Worked:** <!-- Patterns the Developer approved or design-director rated well -->
- **What Didn't Work:** <!-- Developer corrections and why they were needed -->
- **What the Design-Director Caught:** <!-- Issues fixed before presenting -->
- **Styleguide Gaps Found:** <!-- Rules that were missing or wrong in STYLE_GUIDE.md -->
- **Patterns to Carry Forward:** <!-- Decisions that should apply to future pages -->

<!-- "I loaded the skill" is NOT a design learning. "Border-left accent list validated over icon cards" IS. -->

## 6. Session Retrospective

- **Plan re-reads from disk:** [count]
- **Runtime-state re-reads:** [count]
- **Tool failures:** [list or "none"]
- **Hook blocks:** [list with correct/incorrect]
- **File edits since last STOP:** [count]
- **Workflow friction:** [description or "none"]

## 7. Reviewer Status

| Reviewer | Status | Result | Key Findings |
|----------|--------|--------|-------------|
| | | | |

## 8. Codex Review (optional)
<!-- Include only when Codex review was run for this checkpoint. -->

- **Review type:** [review / adversarial-review / rescue]
- **Status:** [complete / in-progress / not run]
- **Findings:** <!-- Summary of Codex findings -->
- **Issues to address:** <!-- Any issues that need fixing before ship, or "none" -->

---

## Scorecard

| Metric | Value | Notes |
|--------|-------|-------|
| Plan corrections | | |
| STOP violations | | |
| Skills missed | | |
| Process violations | | |
| Reviewer catches | | |
| Escaped defects | | |
| Parity | | |
| Vitest | | |
| Build warnings | | |
| Commits | | |
| Cycle time | | |

---

## Screenshots for Review
<!-- ONLY if visual changes that need PLAI/PMAI review.
     Create screenshots/pl-review/[milestone]-[checkpoint]/ with compressed images.
     Maximum 6 images per subfolder. 800px wide, JPEG quality 60.
     Use descriptive subfolders: before/, after/, round-1/, final/, option-a/ etc.
     List each image and why it needs review. -->

<!-- If no visual changes: "No visual changes this checkpoint." -->
