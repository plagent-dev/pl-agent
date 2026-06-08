# Agent Guide

> How to create, configure, and use agents in PL Agent.
> Agents are specialized sub-AIs that EngAI spawns for specific tasks.

---

## What Are Agents?

Agents are markdown files in `.claude/agents/` that define a specialized role for EngAI to dispatch. Each agent has its own skills, file access rules, and isolation settings. EngAI spawns agents instead of doing everything ad-hoc.

**Why agents matter:** EngAI without agents defaults to generic solutions. A frontend-builder agent loads design skills and produces better UI. A content-reviewer agent catches language issues EngAI misses. Agents enforce specialization.

---

## MUST DO — Skill Usage Rules

**Loading a skill is NOT the same as using it.** This is the most common process violation across all milestones.

### The Problem

EngAI loads `Skill(frontend-design)` at session start, then writes code without applying the skill's design thinking process. The result: generic layouts that don't follow the styleguide. When asked "did you use the frontend-design skill?" the answer is "I loaded it but didn't actively use its guidance."

**Loading a skill means reading the file. Using a skill means applying its thinking process before writing code.**

### MUST DO for Every Visual Task

Before writing ANY component, page, or visual code, EngAI MUST:

1. **Load the skill** — read the skill file (`Skill(frontend-design)`)
2. **Load the styleguide** — read `docs/STYLE_GUIDE.md` sections relevant to the current task
3. **Do the design thinking** — write out the design thinking process BEFORE writing code:
   - What is the purpose of this page/component?
   - What is the tone? (premium, editorial, utility, etc.)
   - What structural pattern from the styleguide applies?
   - What anti-patterns must be avoided?
   - What are the typography, color, and spacing decisions?
4. **Then write code** — with the design thinking as the guide
5. **Self-review against the skill** — after writing, check the output against the skill's criteria before presenting

### MUST DO for Every Checkpoint with Visual Work

At every checkpoint that produces visual output:

1. **Read the styleguide AGAIN** — not from memory, from disk. Context compaction may have lost it.
2. **Read the relevant Tailwind UI references** listed in the plan for that page — BEFORE building
3. **Apply the frontend-design skill's design thinking process** — write it out in terminal
4. **Run the design-director agent** on the output BEFORE presenting to Developer
5. **In the STOP output, report:** "frontend-design skill actively used: yes/no" — if no, explain why

### What "Actively Used" Means

| Behavior | Loaded? | Used? |
|----------|---------|-------|
| Read the skill file at session start | Yes | No |
| Read the skill file AND followed its rules while coding | Yes | Yes |
| Wrote design thinking before coding | — | Yes |
| Skipped design thinking, wrote code, then checked against styleguide | Yes | No — checking after is reviewing, not using |
| Applied typography scale, color system, section rhythm from styleguide while writing code | — | Yes |
| Used default gray-50 backgrounds and bordered cards, then fixed when reviewer caught it | Yes | No — the skill should prevent these, not catch them |

### Standing Rule

**If EngAI cannot demonstrate that it applied the design thinking process before writing code, the checkpoint is a process violation.** The STOP output must include the design thinking notes. "I loaded the skill" is not evidence of usage. "Here is my design thinking: purpose, tone, pattern, anti-patterns avoided" is evidence.

---

## Agent Definition Format

Each agent is a `.md` file in `.claude/agents/`:

```markdown
---
skills:
  - frontend-design
  - verify
isolation: worktree
---

# Frontend Builder

You are a frontend UI specialist. Your job is to build and refine
UI components following the project's design system.

## Rules
- Load the frontend-design skill before any UI work
- Follow STYLE_GUIDE.md for all design decisions
- Take screenshots after every visual change
- Never use gray-50 as a default background solution

## Access
Agent("frontend-builder", allow: ["src/components/**", "src/app/**"])
```

### Required Fields

| Field | Description |
|-------|-------------|
| `skills:` | YAML frontmatter. List of skill directories to load. |
| `isolation:` | YAML frontmatter. Always `worktree` — agents run in isolated worktrees. |
| Agent() allowlist | Which files the agent can read/write. |

---

## Core Agents

These agents are recommended for most PL Agent projects:

### frontend-builder
**Purpose:** All UI component work — building, styling, refining.
**Skills:** frontend-design, verify
**Model:** `inherit` (MUST use Opus — Sonnet pattern-matches from stock templates instead of interpreting the styleguide)
**When:** Any task involving visual components, CSS, layouts, responsive design.
**Key rule:** Must load AND ACTIVELY USE frontend-design skill before writing any component code. Must write design thinking before coding.

### screenshot-reviewer
**Purpose:** Visual verification of rendered pages.
**Skills:** frontend-design
**When:** At every STOP gate that involves UI changes.
**Limitation:** Evaluates rendering correctness, not design quality. Use design-director for quality assessment.

### Screenshot Convention

Every project has a `screenshots/` folder at the working directory root, added to `.gitignore`.

**Folder naming:** Folders are named by milestone and checkpoint: `m25d-B/`, `m29c-a-blocks/`, `m31-color-contrast/`.

**Before/after comparison:** Use `before/` and `after/` subfolders when changes need visual comparison.

**Taking screenshots:** Use the Playwright npm library (not Playwright MCP — banned for memory issues):
```bash
npx playwright screenshot http://localhost:{dev-server-port}/page-name screenshots/{milestone}-{checkpoint}/page-name.png --viewport-size=1280,800
```

**Standard viewports:**
- Desktop: 1280x800
- Mobile: 390x844 (when mobile review is needed)

**What the screenshot-reviewer checks:**
- Does the page render without broken layouts?
- Are images loading correctly?
- Is text readable and not overflowing?
- Are interactive elements visible (buttons, links, forms)?
- Do responsive breakpoints work correctly?

**Screenshots in STOP output:** Reference screenshots in the STOP output under the "Screenshots for Review" section. Don't commit screenshots to git — they're gitignored. They exist for the review session only.

### content-reviewer
**Purpose:** Content quality, language consistency, attribution audit.
**Skills:** content-writing
**When:** Any task involving text content, translations, editorial copy.
**Key rule:** Catches English text in Japanese-only contexts, attribution violations, content governance issues.

### framework-auditor
**Purpose:** Verifies framework compliance — CLAUDE.md rules, hook configs, plan_state validity.
**Skills:** (none — reads framework files directly)
**When:** Required at the final STOP of every milestone.

### payload-reference-checker
**Purpose:** Validates Payload collection configs — access control, field definitions, API endpoints.
**Skills:** payload, spec
**When:** Any milestone that changes collection schemas or access control.
**Key rule:** Uses official Payload skills for implementation patterns and Context7 MCP for current Payload API reference.

### design-director
**Purpose:** Evaluates design against design principles, not just rendering.
**Skills:** frontend-design
**When:** Design milestones. Evaluates whether the design is good, not just whether it renders.

### style-guide-enforcer
**Purpose:** Validates work follows the project's STYLE_GUIDE.md.
**Skills:** frontend-design
**When:** Any visual work. Mechanically enforces the style guide.

---

## Agent Usage Map

Every milestone plan must include an Agent Usage Map:

```markdown
| Task | Agent | Invocation |
|------|-------|------------|
| All UI/component fixes | frontend-builder | subagent dispatch |
| Screenshot review at STOP gates | screenshot-reviewer | subagent dispatch |
| Content audit | content-reviewer | subagent dispatch |
| Framework audit at final STOP | framework-auditor | subagent dispatch |
| Collection config verification | payload-reference-checker | subagent dispatch |
```

**Standing rule:** For any task listed in the Agent Usage Map, EngAI MUST spawn the mapped agent. No ad-hoc work when an agent is mapped. This prevents EngAI from reverting to generic solutions.

---

## Codex Plugin — Cross-AI Review (Optional)

If the `codex` plugin is installed (`/codex:setup` confirms ready), EngAI can use it for independent code review alongside the existing design agents. Codex reviews CODE quality; the design agents review VISUAL quality. This is optional — not every project will have Codex installed.

### When to use

| Command | Use case | Mode |
|---------|----------|------|
| Codex review | After building, before presenting a STOP. Independent code review on branch diff. | Background |
| Codex adversarial review | Schema work, structural changes, design tradeoffs. Challenges assumptions and failure modes. | Background |
| Codex rescue | Debugging only — parity failures, build errors, test failures. | Background |
| Codex status + result | Check on background Codex jobs. | Inline |

**Invocation:** Slash commands (`/codex:review`) work when typed at the Claude Code prompt but NOT from within tool calls. EngAI must use the companion script directly:
```bash
node "$HOME/.claude/plugins/cache/openai-codex/codex/1.0.1/scripts/codex-companion.mjs" adversarial-review --background --json 2>&1
node "$HOME/.claude/plugins/cache/openai-codex/codex/1.0.1/scripts/codex-companion.mjs" review --background --json 2>&1
```
For rescue tasks, use `Skill(codex:rescue)` which loads the codex-cli-runtime skill.
Always run `/codex:setup` first to verify Codex is authenticated and ready.

### When NOT to use

- Do NOT enable the review gate (`--enable-review-gate`) — creates expensive Claude/Codex loops that drain usage.
- Do NOT use `/codex:rescue` to write production code — Codex is a reviewer/debugger in this workflow, not a builder.
- Do NOT block on Codex results — always use `--background` and check results before presenting.

### Integration with STOP flow

1. EngAI finishes building
2. Run `/codex:review --background` (or `/codex:adversarial-review --background` for schema/structural work)
3. Take screenshots, run design agents in parallel
4. Check `/codex:status` — if complete, include findings in STOP output
5. If Codex is still running, present STOP with note: "Codex review in progress — will include results when available"
6. Present STOP to Developer

Codex findings go in the STOP output under **Section 8: Codex Review** — summary of findings, whether any issues need addressing before ship.

### Recommended usage per checkpoint type

- **Schema/block creation:** Codex adversarial review — challenge the schema design
- **Page promotion (showcase → production):** Codex review — catch broken queries, missing imports, Payload API misuse
- **Final verify + ship:** Codex adversarial review — full branch adversarial review
- **Parity/build failures:** Codex rescue — investigate specific test failures

---

## Next.js Syntax Audit (MANDATORY at every final STOP)

> This audit is required on every project regardless of whether Codex is used. It is not part of the optional Codex workflow above.

Run these grep commands at the same time as the style-guide-enforcer:
```bash
grep -rn '<a ' src/ --include='*.tsx' --include='*.ts'
grep -rn '<img ' src/ --include='*.tsx' --include='*.ts'
grep -rn "from 'next/router'" src/ --include='*.tsx' --include='*.ts'
```
Any hits are violations. `<a>` → `<Link>`, `<img>` → `<Image>`, `next/router` → `next/navigation`. Only exceptions: `tel:`/`mailto:` for `<a>`, JSON-LD for `<script>`.

---

## Creating New Agents

### When to create an agent

- A type of work keeps producing mediocre results without specialization
- A review task needs consistent evaluation criteria
- A skill needs to be loaded automatically for certain file types

### Steps

1. Create `.claude/agents/[agent-name].md`
2. Define skills in YAML frontmatter
3. Set `isolation: worktree`
4. Write clear rules and constraints
5. Define Agent() allowlist for file access
6. Add to the Agent Usage Map in the next milestone plan
7. Test in one milestone before making it standard

### Common Mistakes

- **Agent too broad:** "Do everything UI-related" — agents should have focused responsibilities
- **No skill loading:** Agent definition doesn't specify skills — agent runs without specialized knowledge
- **Missing from Agent Usage Map:** Agent exists but plan doesn't map tasks to it — EngAI does work ad-hoc
- **Agent failure fallback:** EngAI uses agent once, it doesn't solve the problem completely, then EngAI reverts to ad-hoc. Rule: stay with the agent or escalate to Developer. Don't silently revert.
- **Skill loaded but not used:** EngAI reads the skill file but doesn't apply its design thinking process. Loading ≠ using. The design thinking must happen BEFORE code is written.
- **Wrong model on design agents:** Agents that build or review visual UI must use `model: inherit` (Opus) not `model: sonnet`. Sonnet pattern-matches from stock/templates instead of creatively interpreting the styleguide. frontend-builder and screenshot-reviewer are critical — they must run on the same model as the parent session.

---

## Hook Specifications

Hooks are shell scripts in `.claude/hooks/` that run automatically during EngAI execution. They mechanically enforce rules that text documentation alone can't enforce.

**Exit code convention:** 0 = allow/non-blocking, 2 = block the tool call (stderr message shown to the agent).

**EngAI generates these during M00 from these specifications. The framework ships specs, not executable scripts.**

### Shared Library

| | |
|---|---|
| **File** | `_plan_state.sh` |
| **Event** | None — sourced by other hooks |
| **Purpose** | Provides jq helpers to read plan_state.json (mode, checkpoint, change_type, flags, allowed_files) |
| **Exit codes** | return/exit 2 if jq missing; otherwise sourced |
| **Framework-standard** | Yes |

### PreToolUse Hooks (Bash)

Registration order: guard-db-delete → guard-push-main → verify-before-push → working-dir-guard → guard-npx

| | |
|---|---|
| **File** | `guard-db-delete.sh` |
| **Event** | PreToolUse (Bash) |
| **Purpose** | Blocks `rm *.db`, `sqlite3 ... DROP/DELETE`, and other destructive database operations. Developer must delete databases manually. |
| **Exit codes** | 0 = allow, 2 = destructive DB operation blocked |
| **Framework-standard** | Yes |

| | |
|---|---|
| **File** | `guard-push-main.sh` |
| **Event** | PreToolUse (Bash) |
| **Purpose** | Blocks `git push` to main unless the last action on main was a merge (checked via reflog). Allows branch deletes. Detects both explicit (`git push origin main`) and implicit (bare `git push` on main branch) cases. |
| **Exit codes** | 0 = allow, 2 = direct push to main blocked |
| **Framework-standard** | Yes |

| | |
|---|---|
| **File** | `verify-before-push.sh` |
| **Event** | PreToolUse (Bash) |
| **Purpose** | Before any `git push`: validates plan_state.json (if present) then runs the project's verify command. Allows `--delete` (branch cleanup). |
| **Exit codes** | 0 = allow, 2 = invalid plan_state or verify command fails |
| **Framework-standard** | Yes |

| | |
|---|---|
| **File** | `working-dir-guard.sh` |
| **Event** | PreToolUse (Bash) |
| **Purpose** | Blocks build/dev/git/package-manager commands run in or targeting reference repos. Checks hook cwd + command text for `cd`, `pushd`, `git -C`, `--dir`, `--prefix` pointing at reference directories. Reference repo names are configured per project. |
| **Exit codes** | 0 = allow, 2 = command targets reference repo |
| **Framework-standard** | Yes (repo names parameterized per project) |

| | |
|---|---|
| **File** | `guard-npx.sh` |
| **Event** | PreToolUse (Bash) |
| **Purpose** | Enforces the project's chosen package manager. Blocks the alternate package manager except for allowed exceptions (e.g., `npx playwright screenshot`). |
| **Exit codes** | 0 = allow, 2 = wrong package manager used |
| **Framework-standard** | Yes |

### PreToolUse Hooks (Write|Edit)

| | |
|---|---|
| **File** | `checkpoint-reminder.sh` |
| **Event** | PreToolUse (Write\|Edit) |
| **Purpose** | Counts edits in a temp file; every 15th edit shows a non-blocking reminder. Blocks if current checkpoint status = `stopped` (EngAI is past a STOP gate and hasn't received Developer approval). |
| **Exit codes** | 0 = allow/reminder, 2 = past STOP gate (blocks further edits) |
| **Framework-standard** | Yes |

### PostToolUse Hooks (Write|Edit)

| | |
|---|---|
| **File** | `check-types-after-edit.sh` |
| **Event** | PostToolUse (Write\|Edit) |
| **Purpose** | Runs `tsc --noEmit` after `.ts`/`.tsx` file edits. Skips: showcase directory, generated files (`payload-types.ts`, `importMap.js`, `.d.ts`), and `lite_guided` mode. |
| **Exit codes** | 0 = ok/skip, 2 = type errors found (blocks) |
| **Framework-standard** | Yes (skip patterns configured per project) |

### PostToolUse Hooks (Bash)

| | |
|---|---|
| **File** | `review-screenshot.sh` |
| **Event** | PostToolUse (Bash) |
| **Purpose** | Detects `playwright screenshot` commands. After a screenshot is taken, blocks with a reminder to load the frontend-design skill and review the screenshot before presenting the STOP. |
| **Exit codes** | 0 = allow, 2 = screenshot taken (forces skill-load reminder) |
| **Framework-standard** | Yes |

### SessionStart Hooks

| | |
|---|---|
| **File** | `session-context.sh` |
| **Event** | SessionStart |
| **Purpose** | Injects context at session start: current branch, database existence, plan-on-disk status, last commit summary, plan_state summary and validity check. Clears the edit counter used by checkpoint-reminder. |
| **Exit codes** | Always exit 0 (emits JSON context) |
| **Framework-standard** | Yes |

---

## Skill Requirements

Agents reference skills from `.claude/skills/`. Skills are generated per-project via the skill-creator plugin — the framework ships requirement briefs at `templates/SKILL_REQUIREMENTS_TEMPLATE.md`, which PMAI copies into the project as `docs/plans/templates/SKILL_REQUIREMENTS_TEMPLATE.md` during M00. EngAI reads the project-local copy.

### Framework-Standard Skills

Every PL Agent project should generate these via skill-creator during M00 or the first product milestone:

| Skill | Purpose |
|-------|---------|
| `build` | Checkpoint execute → verify → commit → STOP cycle |
| `verify` | 3-tier verification gates (quick/full/framework) |
| `collection-review` | Audit Payload collections against 7 quality dimensions |
| `spec` | Templates for specifying collections/blocks/pages/SEO |

### Project-Specific Skills

Generated when the project needs them:

| Skill | When to generate |
|-------|------------------|
| `content-writing` | Project has content needing consistent voice/quality |
| `single-language-site` | Frontend and admin use different languages |
| `version-guard` | Specific dependency versions must be maintained |
| `pitfalls` | Recurring codebase mistakes become clear after a few milestones |
| `showcase-setup` | Project uses nxt-example for UI prototyping |
| `showcase-verify` | Quality gate before block promotion |
| `promote-to-payload` | Moving showcase blocks to the working directory |

These are generated from the briefs in `templates/SKILL_REQUIREMENTS_TEMPLATE.md`. skill-creator tailors them to the project's codebase.

At project setup, run skill-creator against the codebase to generate project-specific skills. At every milestone kickoff, PLAI evaluates whether new skills are needed for the work type.

## Official Payload Skills

Payload projects should have the official `payloadcms/skills` package installed in the coding-agent environment:

```bash
npx skills add payloadcms/skills
```

For any checkpoint that changes Payload schemas, fields, hooks, access control, queries, migrations, or plugin configuration, PMAI must include `payload` in `required_skills`.

For CMS migration checkpoints, PMAI must include `cms-migration` in `required_skills`.

Because PL Agent projects may block ad-hoc `npx`, installation is normally a Developer/workstation setup action. EngAI verifies skill availability during kickoff.

Payload skills do not replace Context7. Use the skill for workflow and implementation patterns, then verify current API details with Context7 or official Payload docs. See `PAYLOAD_SKILLS.md`.
