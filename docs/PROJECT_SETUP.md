# Project Setup Guide

> How to set up a fresh Payload CMS project for PL Agent.
> This is the canonical cold-start checklist for the project-side docs, handoff, planning, and AI-role workflow.

---

## Core Principle

Every PL Agent project starts by installing the workflow before building the product.

The first milestone should make the project operable for PLAI, PMAI, and EngAI: plans have a home, handoffs have a home, templates are available in the repo, hooks and scripts can validate execution, and the Developer can approve work without becoming the file transport layer.

---

## Required M00 Structure

Create this structure inside the working Payload repository before product work begins:

```text
docs/
  plans/
    active/
      plan.md
      plan_state.json
      kickoff-prompt.md
    archive/
    audits/
    templates/
      HANDOFF_TEMPLATE.md
      KICKOFF_TEMPLATE.md
      PLAN_TEMPLATE.md
      PLAI_REVIEW_TEMPLATE.md
      PMAI_DIRECTION_TEMPLATE.md
      STOP_TEMPLATE.md
      plan_state.template.json
  handoff/
    active/
      stop-output.md
      plai-review.md
      pmai-direction.md
      HANDOFF_NOTES.md
    archive/
  internal/
    SESSION_HANDOFF.md
  CHANGELOG.md
  KNOWN_ISSUES.md
  PROJECT_STATUS.md
  STYLE_GUIDE.md
.claude/
  CLAUDE.md
  agents/
  hooks/
  skills/
scripts/
  preflight.sh
  validate-plan-state.sh
screenshots/
  pl-review/
```

### Required at M00

M00 must create:

- `docs/plans/active/`
- `docs/plans/archive/`
- `docs/plans/audits/`
- `docs/plans/templates/`
- `docs/handoff/active/`
- `docs/handoff/archive/`
- `docs/internal/SESSION_HANDOFF.md`
- `docs/CHANGELOG.md`
- `docs/KNOWN_ISSUES.md`
- `docs/PROJECT_STATUS.md`
- `.claude/CLAUDE.md`
- `.claude/hooks/`
- `.claude/agents/`
- `scripts/preflight.sh`
- `scripts/validate-plan-state.sh`

### Required by First Visual/Product Milestone

Create these before the first UI/design milestone:

- `docs/STYLE_GUIDE.md`
- `screenshots/pl-review/`
- `.claude/skills/`

### Optional or Later

Create these only when the project needs them:

- `docs/content/governance/`
- `docs/content/briefs/`
- `docs/content/seeds/`
- `docs/lighthouse/`
- `docs/csv-samples/`
- additional screenshot folders outside `screenshots/pl-review/`

---

## Template Installation

Copy framework templates into the project repo:

```text
templates/HANDOFF_TEMPLATE.md          -> docs/plans/templates/HANDOFF_TEMPLATE.md
templates/KICKOFF_TEMPLATE.md          -> docs/plans/templates/KICKOFF_TEMPLATE.md
templates/PLAN_TEMPLATE.md             -> docs/plans/templates/PLAN_TEMPLATE.md
templates/PLAI_REVIEW_TEMPLATE.md      -> docs/plans/templates/PLAI_REVIEW_TEMPLATE.md
templates/PMAI_DIRECTION_TEMPLATE.md   -> docs/plans/templates/PMAI_DIRECTION_TEMPLATE.md
templates/STOP_TEMPLATE.md             -> docs/plans/templates/STOP_TEMPLATE.md
templates/plan_state.template.json     -> docs/plans/templates/plan_state.template.json
templates/CLAUDE_TEMPLATE.md           -> docs/plans/templates/CLAUDE_TEMPLATE.md
templates/SKILL_REQUIREMENTS_TEMPLATE.md -> docs/plans/templates/SKILL_REQUIREMENTS_TEMPLATE.md
```

Paths are relative to the PL Agent repo root. PMAI reads these via the `pl-agent` MCP and writes them into the project via the project MCP during M00.

---

## Active Milestone Lifecycle

Active milestone files live in:

```text
docs/plans/active/
  plan.md
  plan_state.json
  kickoff-prompt.md
```

Ownership:

| File | Owner | Purpose |
|------|-------|---------|
| `plan.md` | PMAI | Human-readable milestone plan and checkpoint scope |
| `plan_state.json` | PMAI initially, EngAI during execution | Runtime state: checkpoint, allowed files, required skills, reviewer status, approvals |
| `kickoff-prompt.md` | PMAI | Self-contained instructions EngAI reads to start the milestone |

Workflow:

1. Developer gives direction to PLAI.
2. PLAI writes or updates `docs/handoff/active/pmai-direction.md` when PMAI needs planning direction.
3. PMAI reads current docs and writes the three active plan files.
4. PLAI reviews the plan before EngAI starts.
5. Developer approves the kickoff.
6. EngAI reads `docs/plans/active/kickoff-prompt.md` and executes the milestone.
7. At milestone ship, EngAI archives active plan files to:

```text
docs/plans/archive/MXX-short-name/
  plan.md
  plan_state.json
  kickoff-prompt.md
```

Use lowercase milestone folder names with the milestone number first, for example:

```text
docs/plans/archive/M00-project-setup/
docs/plans/archive/M01-foundation/
```

After archiving, active files may be cleared or replaced for the next milestone.

---

## Handoff Lifecycle

Active handoff files live in:

```text
docs/handoff/active/
  stop-output.md
  plai-review.md
  pmai-direction.md
  HANDOFF_NOTES.md
```

Ownership:

| File | Owner | Purpose |
|------|-------|---------|
| `stop-output.md` | EngAI | Current checkpoint STOP output |
| `plai-review.md` | PLAI | PLAI review of EngAI STOP output or PMAI plan |
| `pmai-direction.md` | PLAI | Direction for PMAI before planning or re-planning |
| `HANDOFF_NOTES.md` | EngAI | Milestone ship handoff for future PLAI/PMAI/EngAI sessions |

Rules:

- `stop-output.md` is overwritten at each checkpoint STOP.
- `plai-review.md` is overwritten when PLAI writes a new review.
- `pmai-direction.md` is overwritten when PLAI gives updated planning direction.
- `HANDOFF_NOTES.md` is rewritten at milestone ship.
- Chat remains the Developer's primary visibility surface. Any AI that writes one of these files must summarize what changed in chat.

At milestone ship, EngAI archives active handoff files to:

```text
docs/handoff/archive/MXX-short-name/
  stop-output.md
  plai-review.md
  pmai-direction.md
  HANDOFF_NOTES.md
```

If a milestone has multiple STOP outputs worth preserving, EngAI should archive checkpoint-specific copies:

```text
docs/handoff/archive/MXX-short-name/
  stop-output-A.md
  stop-output-B.md
  stop-output-C.md
```

---

## Git Tracking Rules

PL Agent workflow files are committed review artifacts.

Commit:

- `docs/plans/active/*`
- `docs/plans/archive/**`
- `docs/plans/audits/**`
- `docs/plans/templates/**`
- `docs/handoff/active/*`
- `docs/handoff/archive/**`
- `docs/internal/SESSION_HANDOFF.md`
- `docs/CHANGELOG.md`
- `docs/KNOWN_ISSUES.md`
- `docs/PROJECT_STATUS.md`
- `docs/STYLE_GUIDE.md`
- `.claude/**`
- `scripts/preflight.sh`
- `scripts/validate-plan-state.sh`

Gitignore:

```gitignore
docs/handoff/**/*.zip
docs/lighthouse/**/*.report.html
screenshots/
```

Exception: if `screenshots/pl-review/` is needed as a committed review artifact for a specific milestone, PMAI must state that in the plan and EngAI must keep images compressed.

Never commit:

- `.env`
- raw secrets
- database dumps with production data
- private credentials
- uncompressed browser/video captures unless explicitly approved

---

## M00 Project Setup Milestone

Every new PL Agent project should begin with M00. M00 has a unique ownership split — PMAI does part of the work via MCP before EngAI starts.

### What PMAI does via MCP (before EngAI starts):

- Creates the `docs/` directory structure (plans, handoff, internal, templates)
- Reads templates from the `pl-agent` MCP and writes them into `docs/plans/templates/`
- Writes initial `docs/CHANGELOG.md`, `docs/KNOWN_ISSUES.md`, `docs/PROJECT_STATUS.md`
- Writes `docs/internal/SESSION_HANDOFF.md`
- Writes the M00 plan files (`plan.md`, `plan_state.json`, `kickoff-prompt.md`)

### What EngAI does during M00 execution:

- Creates `.claude/CLAUDE.md` with project-specific rules
- Creates `.claude/commands/kickoff.md` containing: `Read and follow all instructions in docs/plans/active/kickoff-prompt.md`
- Creates `.claude/hooks/` directory and baseline hook scripts
- Creates `.claude/agents/` directory and agent definition files
- Creates `scripts/preflight.sh` and `scripts/validate-plan-state.sh`
- Creates `screenshots/` directory (gitignored)
- Updates the showcase's `site.config.ts` with the project name, brand colors, and logo (requires `--add-dir` access to the showcase)
- Verifies official Payload skills are installed, or asks the Developer to install them
- For projects with visual work, verifies the `frontend-design` skill is installed, or asks the Developer to install it (see `SKILL_REQUIREMENTS_TEMPLATE.md`)
- Verifies the dev environment starts
- Confirms git branch/status conventions
- Commits everything

### Why this split exists:

EngAI (Claude Code) does not have access to the PL Agent framework folder. It cannot read the templates or framework docs directly. PMAI (Claude Desktop) has access to both the `pl-agent` MCP and the project MCP, so it can copy templates from the framework into the project before EngAI starts.

### M00 must NOT:

- Build product features
- Make design decisions beyond creating placeholder styleguide structure
- Create production content
- Add Payload collections unless the project scaffold requires a minimal existing baseline
- Deploy
- Perform database deletion or destructive reset without explicit Developer action

### Where baseline files come from

The PL Agent framework ships documentation, templates, and guides — not executable scripts or hook files. During M00, EngAI generates the following project-specific files from the specs in the framework docs:

- `.claude/CLAUDE.md` — project rules (generated from `templates/CLAUDE_TEMPLATE.md` + project-specific context gathered by PLAI)
- `.claude/commands/kickoff.md` — the `/kickoff` slash command
- `.claude/hooks/` — git hooks (generated from the Hook Specifications section in `docs/AGENT_GUIDE.md`)
- `.claude/agents/` — agent definitions (generated from the Core Agents section in `docs/AGENT_GUIDE.md`)
- `scripts/preflight.sh` — environment validation. Checks:
  1. `docs/plans/active/plan.md` exists
  2. `docs/plans/active/plan_state.json` exists
  3. `plan_state.json` is valid JSON
  4. `required_skills` field exists (top-level or per-checkpoint)
  5. Git is on a feature branch (not main)
  Exit codes: 0 = all pass, 1 = one or more failed.
- `scripts/validate-plan-state.sh` — plan_state schema validation. Checks:
  - `plan_id`, `framework_version`, `change_type`, `current_checkpoint` are non-empty strings
  - `mode` is "guided" or "lite_guided"
  - `checkpoints` is an object; each checkpoint has `status`, `allowed_files` (array), `required_skills` (array)
  - `flags` is an object with `schema_change`, `seed_change`, `destructive`, `framework_change` as booleans
  - `reviewers` is an object; each reviewer has `required` (boolean), `status`, `result`
  - `handoff_required` is boolean
  - `scorecard` is an object with numeric values
  Exit codes: 0 = valid, 1 = invalid or missing.

This is deliberate. Each project has different collections, rules, and constraints. EngAI generates files tailored to the project rather than copying generic templates that would need immediate modification.

### M00 kickoff:

M00 uses the paste method because `.claude/commands/kickoff.md` doesn't exist yet — M00 creates it. The Developer pastes: `Read and follow all instructions in docs/plans/active/kickoff-prompt.md`. From M01 onward, the Developer uses `/kickoff`.

---

## MCP Setup

Each project gets its own MCP filesystem server, named by project short name.

Use the project short name as the MCP server name. Example:

```text
project-short-name
```

Claude Desktop example:

```json
{
  "mcpServers": {
    "project-short-name": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/absolute/path/to/project/docs",
        "/absolute/path/to/project/.claude",
        "/absolute/path/to/project/screenshots/pl-review",
        "/absolute/path/to/project/scripts"
      ]
    }
  }
}
```

Codex config example:

```toml
[mcp_servers.project_short_name]
command = "npx"
args = [
  "-y",
  "@modelcontextprotocol/server-filesystem",
  "/absolute/path/to/project/docs",
  "/absolute/path/to/project/.claude",
  "/absolute/path/to/project/screenshots/pl-review",
  "/absolute/path/to/project/scripts"
]
startup_timeout_sec = 30.0
tool_timeout_sec = 180.0
```

PLAI and PMAI both run in Claude Desktop. Both have access to the `pl-agent` MCP (for framework docs and templates) and the project MCP (for project docs). PMAI needs scoped write access to project `docs/` because it writes active plan files.

Do not expose:

- `src/`
- `.env`
- `.next/`
- `node_modules/`
- the full home directory

EngAI works in Claude Code with normal repo access. MCP is for planning, review, and handoff, not for replacing EngAI's code execution role.

For moving the workflow to a new workstation, see `WORKSTATION_SETUP.md`.

---

## Role Responsibilities

Do not collapse roles.

| Role | Responsibility |
|------|----------------|
| Developer | Owns product direction and approvals. Only human approval gate. |
| PLAI | Strategic lead. Reviews plans and STOP outputs, writes PMAI direction, maintains process quality and framework docs. |
| PMAI | Project manager. Writes milestone plans, `plan_state.json`, and kickoff prompts. |
| EngAI | Engineering execution. Writes code, runs tests, commits, pushes, and presents STOP outputs. |

PLAI and PMAI run in Claude Desktop. EngAI runs in Claude Code. The Developer may optionally use Codex (OpenAI) as a supplementary tool for independent code review, content generation, or debugging — but Codex is not a framework role.

---

## Payload CMS Baseline

For new Payload CMS + Next.js projects, establish these rules from day one:

1. **Use Postgres from day one.** Avoid SQLite-to-Postgres migration work unless the project is explicitly disposable.
2. **Use migrations for production.** Do not rely on `push: true` in production.
3. **Create `/api/healthz` early.** Deployment healthchecks must not depend on Payload or the database.
4. **Avoid build-time database access.** Dynamic routes that query Payload should not query the database during `next build`; start with `generateStaticParams` returning `[]` where appropriate.
5. **Create a seed system from the start.** A clean DB plus seed should reproduce the current project state.
6. **Track schema and seed together.** Schema changes that affect content must update the living seed in the same milestone.
7. **Create `docs/STYLE_GUIDE.md` before visual work.** Visual milestones must use the styleguide and record design learnings. PLAI establishes it by asking the Developer what design inputs they have (an existing site, a logo, a screenshot, a mockup, or nothing yet) and drafting from those — see "Establishing the Style Guide" in `PLAI_GUIDE.md`. There is no generic template; the styleguide starts from the Developer's actual references.
8. **Run a dedicated security milestone early.** CSP, admin auth, CSRF, GraphQL exposure, API access, dependency audit, and secret history checks should not be handled piecemeal.
9. **Use Context7 before complex Payload code.** Collection schemas, nested fields, access control, admin components, and migrations should be checked against current Payload docs.
10. **Install official Payload skills for coding agents.** Use `PAYLOAD_SKILLS.md` to require the `payload` and `cms-migration` skills in the right checkpoints.
11. **Install the `frontend-design` skill before visual work.** Anthropic's official design skill is required by the framework's design agents. It is installed, not generated by skill-creator. See the "Externally-Provided Skills" section of `SKILL_REQUIREMENTS_TEMPLATE.md` for the manual-download and plugin-marketplace options.
12. **Keep deployment as a planned milestone.** Coolify, Postgres, storage, migrations, healthchecks, and environment variables should be planned together. See `DEPLOYMENT_GUIDE.md` for the full deployment checklist and lessons learned.

---

## Showcase (nxt-example) Setup

nxt-example is a static Next.js sandbox where EngAI builds and previews UI blocks before promoting them to the working directory. It is NOT a Payload project — it's a standalone visual catalog.

### Why the showcase exists

- Building blocks directly in the working directory risks breaking existing pages during development
- The showcase lets EngAI iterate freely without affecting production code
- Visual review happens on the showcase before code is promoted
- Blocks are built in the showcase, reviewed, then promoted to the working directory in a controlled commit

### Setup

Clone the showcase template into your project folder:

```bash
cd ~/Developer/Projects/2026/{Project Name}
git clone https://github.com/plagent-dev/nxt-example-template nxt-example
cd nxt-example
npm install
```

Verify it runs:

```bash
npm run dev
```

You should see the Block Showcase catalog in your browser. No database needed — the showcase is fully static.

### Version pinning

The showcase must match the working directory's Next.js version. After cloning, rename `VERSION_LOCK.template.md` to `VERSION_LOCK.md` and fill in:

```markdown
# Version Lock
Working repo: {repo-name}
Next.js: {version}
Last synced: {date}
```

Before every visual/block milestone, PLAI checks `VERSION_LOCK.md` against the working directory's `package.json`. If versions have drifted, PMAI includes a version-sync step in the plan and EngAI updates the showcase's Next.js version.

### Promoting blocks from showcase to working directory

1. EngAI builds the block in the showcase using the 4-file convention (Component.tsx, types.ts, meta.ts, fixtures.tsx)
2. Developer reviews visually in the showcase
3. PLAI approves the design
4. EngAI copies the block files to the working directory and adapts imports for Payload CMS data
5. EngAI verifies the block renders correctly in the working directory
6. This is a checkpoint-level task, not a casual copy

### When the showcase is NOT needed

- Code-only milestones (ISR, hooks, API endpoints, seed changes)
- Config/deployment milestones
- Content-only milestones
- If the project has no custom blocks yet (M00, M01 foundation work)

The showcase is needed when building new visual components, pages, or blocks.

The showcase template README at `https://github.com/plagent-dev/nxt-example-template` documents the full showcase architecture: categories (Layout, Blocks, Collections, Pages, Admin), menu registration via `showcase-pages.ts`, the 4-file block convention (Component.tsx, types.ts, meta.ts, fixtures.tsx), interactive playground controls, and the promotion workflow.

### Showcase is editable during building, read-only during promotion

During showcase-building milestones, EngAI writes to the showcase. During promotion milestones (moving blocks to the working directory), the showcase is read-only reference — EngAI reads from it but only writes to the working directory.

**EngAI always opens from the working directory, never from the showcase directly.** The showcase is accessed via `--add-dir` during showcase-building milestones. Plans, kickoff, and all PL Agent infrastructure stay in the working directory.

---

## Reference Repo (pay-demo) Setup

pay-demo is Payload's official demo/template project. It is a read-only reference — never copy code from it blindly.

### Setup

Clone or browse the official Payload website template at the same major version as your project:

```bash
git clone https://github.com/payloadcms/payload.git --depth 1
# Reference is at: payload/templates/website/
```

Or browse on GitHub without cloning.

### Usage rules

- EngAI can reference pay-demo patterns via `--add-dir` when launching Claude Code
- pay-demo has demo branding, placeholder content, and patterns that may not match your project
- EngAI must adapt patterns to the project's conventions, not copy verbatim
- pay-demo is useful for: "how does Payload handle X?" — not for "copy this component"
- Do not maintain your own fork of pay-demo — it goes stale. Browse the upstream when needed.

### When to consult pay-demo

- Setting up a new collection or global for the first time
- Understanding Payload admin component patterns
- Checking how the official demo handles auth, access control, or plugins
- Comparing your seed structure against the demo's seed

---

## Seed System

Every PL Agent project must have a reproducible seed system from day one. A clean database plus seed should recreate the entire project content state.

### What the seed system provides

- **Reproducibility:** Drop the database, reseed, and get the exact same content back
- **Testing:** Staging can be wiped and reseeded for clean testing at any time
- **Onboarding:** A new developer can set up the project without manual content entry
- **Content versioning:** Seed data lives in code, so content changes are tracked in git

### Seed architecture (recommended pattern)

```text
src/endpoints/seed/
  index.ts          # Main seed route handler
  domains.ts        # Domain seed data
  services.ts       # Service seed data
  pages.ts          # Page seed data
  globals.ts        # Global settings seed data
  media.ts          # Media references
  ...
```

- Seed route at `/next/seed` — clears all content, then recreates from code
- Gated by `STAGING_SEED_ALLOWED` env var — must NOT be accessible in production after initial bootstrap
- Seed data is TypeScript — type-checked against your collection schemas
- Media files referenced by seed live in `public/` or external storage (GCS)

### Seed lifecycle

| Phase | Seed role |
|-------|----------|
| Initial development | Primary content source — seed after every schema change |
| First production deploy | Bootstrap production content once |
| After production launch | Never reseed production. Seed is for staging/local reset only. |
| Content updates | Admin edits in production. Seed updated in code for staging reproducibility. |

### Seed rules

1. **Schema and seed travel together.** If a milestone adds a new collection field, the seed must populate it in the same milestone.
2. **Seed must be idempotent.** Running seed on an empty database produces the correct state. Running seed twice should not create duplicates (wipe first, then create).
3. **CSV import complements seed.** For bulk content updates (domain prices, descriptions), build admin CSV upload tools. These are for production content management, not for replacing the seed system.
4. **Codex content integration pattern.** For large content batches: write a brief → send to Codex → Codex returns structured output → EngAI integrates into seed via a deterministic script. Proven pattern on replay.jp.
5. **Production seed is a one-time operation.** After the first production bootstrap, the seed endpoint should be locked (remove `STAGING_SEED_ALLOWED` env var from production).

---

## PLAI First Session Guide

The complete step-by-step guide for PLAI's first interaction with a new project is in `docs/PLAI_GUIDE.md`. It covers stages 1–15: introduction, project questions, prerequisites check, creating the working directory, database setup, GitHub, MCP configuration, cloning the showcase, cloning pay-demo, installing Payload skills, collecting reference materials, writing M00 direction, PMAI handoff, plan review, and EngAI kickoff.

PLAI_GUIDE.md is the canonical first-session flow. Do not duplicate it here.

---

## Open Questions for New Projects

PLAI should ask these before PMAI writes the first product milestone:

1. Is this definitely a Payload CMS project?
2. What is the project short name?
3. What repo path is the working directory?
4. Will there be a showcase/reference repo?
5. Will it deploy on the same Hetzner/Coolify setup as existing projects?
6. What domain will it use?
7. Is the site Japanese-only, English-only, or bilingual?
8. Does the project need Council of Reeds or another external architecture/design review process?
9. What is the first shippable product milestone after M00?
10. What should be explicitly out of scope for the first milestone?

These questions do not block writing the framework setup docs. They block product planning.
