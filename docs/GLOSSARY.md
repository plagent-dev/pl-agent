# PL Agent Glossary

> Standard terminology used throughout the PL Agent framework.
> First use of any term in a document should be written out in full.

---

## Roles

| Term | Full Name | Description |
|------|-----------|-------------|
| **Developer** | Developer | The human who owns the project. Makes all approval decisions. The only approval gate. |
| **PLAI** | Project Lead AI | Strategic lead. Reviews STOP outputs, writes milestone briefs, maintains framework docs, updates the changelog. Runs in Claude Desktop. |
| **PMAI** | Project Manager AI | Plans milestones. Writes detailed plans, plan_state.json, and kickoff prompts. Runs in Claude Desktop. |
| **EngAI** | Engineering AI | Executes plans. Writes code, runs tests, commits, pushes. Runs in Claude Code (VS Code terminal). One session per milestone. Also referred to as CC (Claude Code). |
| **Codex** | Codex (OpenAI) | Optional supplementary tool. Used for independent code review, content generation, and debugging when EngAI gets stuck. Not a role — a tool the Developer can spin up alongside EngAI when needed. |

---

## Project Structure

| Term | Description |
|------|-------------|
| **Working Directory** | The project repo where all code changes happen. Each project has a short name (e.g., "replayjp"). |
| **Showcase** | The nxt-example repo. Prototyping sandbox for UI components. Build here first, promote to working directory. |
| **Reference** | READ-ONLY repos used for patterns and examples (e.g., pay-demo). Never run build/dev/git in reference repos. |
| **Project Short Name** | A brief identifier for the project used in MCP server naming, session names, and documentation. Set by the Developer during project setup. |

---

## Workflow

| Term | Description |
|------|-------------|
| **Milestone** | A unit of work with a plan, checkpoints, STOP gates, and a ship. Numbered sequentially (M01, M02, etc.). |
| **Checkpoint** | A lettered sub-unit within a milestone (A, B, C). Each ends with a STOP gate requiring Developer approval. |
| **STOP Gate** | A mandatory pause where EngAI presents work for Developer review. Uses the 8-section STOP template. No work continues without approval. |
| **Verify Gates** | Technical checks run before every STOP: build, TypeScript, parity, Vitest, plan_state validation. |
| **Parity** | Playwright tests that verify site functionality. Expressed as X/Y (e.g., 31/31). Baseline must be maintained or improved. |
| **Scorecard** | Per-milestone metrics tracking process violations, escaped defects, reviewer catches, and cycle time. |
| **Ship** | The milestone is complete. All verify gates pass, docs are updated, handoff is created, branch is merged. |

---

## Plans & State

| Term | Description |
|------|-------------|
| **plan_state.json** | Runtime state file tracking current checkpoint, required skills, allowed files, flags, and reviewer results. Read by EngAI at session start. Updated during execution. |
| **CURRENT_PLAN.md** | Legacy name for the active plan. Replaced by `docs/plans/active/plan.md`, which is committed as the current milestone review artifact and archived after ship. |
| **Kickoff Prompt** | The file EngAI reads to start a milestone. Contains all setup instructions, standing rules, and milestone-specific directions. Lives at `docs/plans/active/kickoff-prompt.md`. |
| **Handoff Bus** | The `docs/handoff/active/` directory. Contains committed live handoff files (`stop-output.md`, `plai-review.md`, `pmai-direction.md`, `HANDOFF_NOTES.md`) that AI roles read/write via MCP and archive after ship. |

---

## Modes

| Term | Description |
|------|-------------|
| **Guided** | Default mode. STOP at every checkpoint. Developer reviews each step. Used for any milestone touching schema, seed, framework, routes, or Payload structural files. |
| **Lite Guided** | One checkpoint, one STOP. For low-risk change types (docs-only, copy-only, style-only). |
| **Express** | (Planned v0.7.0+) Autonomous between major checkpoints. Only stops for destructive actions and final ship. Requires zero STOP violations across 3-4 consecutive clean milestones. |

---

## Agents & Skills

| Term | Description |
|------|-------------|
| **Agent** | A specialized sub-AI spawned by EngAI for specific tasks. Defined in `.claude/agents/`. Has its own skills, isolation rules, and file access. |
| **Skill** | A knowledge file that teaches EngAI how to do a specific task. Lives in `.claude/skills/`. Generated per-project via skill-creator, not pre-built. |
| **Agent Usage Map** | A table in every plan mapping tasks → agents → invocation commands. EngAI must follow the map — no ad-hoc work when an agent is mapped. |
| **Skill Requirements** | `.claude/skills/SKILL_REQUIREMENTS.md` — briefs for generating project-specific skills. The framework ships these briefs, not the skills themselves. |

---

## Hooks

| Term | Description |
|------|-------------|
| **Hook** | A shell script that runs automatically at specific points during EngAI execution. Mechanical enforcement of rules that text documentation alone can't enforce. |
| **guard-db-delete** | Blocks database deletion. Developer must do it manually. |
| **guard-push-main** | Allows pushes to main only via merge (reflog check). Blocks direct commits. |
| **guard-npx** | Enforces the project's chosen package manager. Blocks the alternate. |
| **checkpoint-reminder** | Exit Code 2 when past a STOP gate. Reminds EngAI to stop. |
| **session-context** | Injects branch, plan, and state context at session start. |
| **working-dir-guard** | Blocks commands targeting reference repos. |
| **verify-before-push** | Validates plan_state and runs verify before any git push. |
| **check-types-after-edit** | Runs tsc --noEmit after .ts/.tsx edits. Blocks on type errors. |
| **review-screenshot** | Reminds EngAI to load frontend-design skill after taking screenshots. |

---

## Content

| Term | Description |
|------|-------------|
| **Living Seed** | The seed script is updated at every milestone ship to match the current database state. A clean DB + seed always reproduces the current project state. |
| **Content Governance** | Docs that control content quality: voice-brief.md, domain-copy-rubric.md, approved-facts.md, set-thesis-lines.md. |
| **Bake-off** | Blind comparison where multiple AIs generate the same content, 3 judges evaluate without labels, winner runs production batch. |

---

## MCP

| Term | Description |
|------|-------------|
| **MCP** | Model Context Protocol. Allows Claude Desktop to read/write local files. |
| **MCP Server** | A local process that exposes specific directories to Claude Desktop. Configured in `claude_desktop_config.json`. |
| **Handoff Bus** | The `docs/handoff/active/` directory exposed via MCP. AI roles read and write committed handoff artifacts here instead of copy-pasting. |
| **PLAI Review via MCP** | PLAI reads STOP output and writes review directly to the repo — no upload needed. Developer approves, doesn't transport. |

---

## Screenshots

| Term | Description |
|------|-------------|
| **pl-review** | `screenshots/pl-review/` — compressed images for PLAI/PMAI review. Created only when visual review is recommended. |
| **Contact Sheet** | A composite image showing all pages together. Reveals system-level design problems that individual screenshots miss. |
| **Screenshot Protocol** | Max 6 compressed images per subfolder. 800px wide, JPEG quality 60. Descriptive subfolders: before/, after/, round-1/, final/. |
