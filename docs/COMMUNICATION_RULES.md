# Communication Rules

> Standing rules for how AI roles communicate with the Developer.
> The chat is the Developer's primary interface. MCP files are transport between AI roles.

---

## Core Principle

**Files are for handoff. Chat is for visibility.**

The Developer should never need to open a file just to understand what happened. The chat gives enough context to make decisions. The file has the full details.

---

## Source of Truth for Design Work

### The Problem

The showcase repo (nxt-example) contains demo pages built during earlier milestones as component demos. These demo pages look NOTHING like the production site. When a plan says "improve the domains listing page," EngAI may use the showcase demo page as the baseline instead of the actual production page from the working repo. The result: "improvements" to a demo, not improvements to the real site.

**This will happen to any developer using PL Agent if the plan doesn't make the source of truth explicit.**

### Rule: Production Repo Is Always the Baseline

When a milestone says "improve," "redesign," or "update" an existing page:

1. **The production working repo is the source of truth** — not the showcase repo
2. **EngAI must read the actual production page first** — the real components, real layout, real data flow
3. **Port the production structure into the showcase** — copy the real page as the starting point
4. **Then apply improvements** to the ported production code

When a milestone says "create new" — then the showcase starts from scratch. No porting needed.

### What PMAI Must Do

Every plan that involves improving existing pages must include:

1. **Explicit "Port from production" step** as the FIRST task in the checkpoint
2. **Explicit statement:** "The source of truth is the working repo, NOT the existing showcase page."
3. **File paths** to the specific production files that must be read

### What PLAI Must Do

When writing briefs for design milestones:
- Always specify whether each page is a "new design" or an "improvement to existing"
- For improvements: list the production file paths EngAI must read
- Call out if the showcase has an OLD demo page that should be IGNORED

---

## Rules for Every AI Role

### After writing any file via MCP, always tell the Developer in chat:
1. What file you wrote and where
2. A high-level summary of the contents (3-5 bullet points)
3. What action is needed from the Developer

### At every STOP gate (EngAI):
1. Write the full STOP output to `docs/handoff/active/stop-output.md`
2. **Present in the terminal — this means the FULL Developer Summary, not an abbreviated table.** At minimum, the terminal must include:
   - **What You Need to Know** (3-5 bullet points)
   - **What You Need to Do** (numbered actions)
   - **Decisions Needed** (if any)
   - **Current Environment State** table
   - **Verify Gates** table
   - **Design Learnings** (what worked, what didn't, styleguide gaps)
   - **Scorecard** table
   - Reference to the full file: "Full details at docs/handoff/active/stop-output.md"
3. A table-only summary without the Developer Summary sections is NOT acceptable — it forces the Developer to open the file.

### After reviewing a STOP (PLAI):
1. Write the full review to `docs/handoff/active/plai-review.md`
2. In chat, tell the Developer:
   - Assessment (clean / corrections needed)
   - What the corrections are (numbered, brief)
   - What you updated via MCP
   - The prompt to send to the next AI role

### After writing a plan (PMAI):
1. Write plan, plan_state, and kickoff to `docs/plans/active/`
2. In chat, tell the Developer:
   - Plan summary (scope, checkpoints, estimated time)
   - Key decisions embedded in the plan
   - "Preview in VS Code: Cmd+K V on docs/plans/active/plan.md"

### When updating framework docs (PLAI):
1. Write updates via MCP
2. In chat, list what was updated and why

---

## What the Developer Should See in Chat (minimum)

| Event | Chat Must Include |
|-------|-------------------|
| PLAI writes a review | Assessment + corrections + prompt for next AI |
| PMAI writes a plan | Scope summary + checkpoint count + estimated time |
| PMAI corrects a plan | What changed and why |
| EngAI hits a STOP | Full Developer Summary + environment state + design learnings + gates + scorecard |
| EngAI completes a checkpoint | Page name, URL to view, command to start server |
| Any AI writes/updates a file | File path + what changed |
| Any AI needs Developer action | Exact steps, numbered, with exact commands |

---

## Checkpoint Completion Presentation

When EngAI completes work on a checkpoint and is ready for Developer review, the presentation must always include:

### Required Information
1. **What page/component was updated** — the specific name, not just "the listing page"
2. **The exact URL to view it** — the URL shown in the terminal when the dev server starts
3. **The exact command to start the server** — use the project's dev command
4. **What changed** — summary of changes (can be a table or list)

### Standing Rule
Every checkpoint completion must include the page name, the URL, and the server command. PMAI must include this requirement in every plan's checkpoint specification.

### Checkpoint Flow (adapted from observed EngAI behavior)

EngAI treats each checkpoint as one atomic unit and never stops in the middle. The framework works WITH this behavior, not against it.

**EngAI's natural flow per checkpoint:**
1. Pre-reads + design thinking
2. Self-verify environment (curl dev server, check branch)
3. Build the page
4. Register in showcase-pages.ts
5. npm run build
6. Screenshots + reviewer agents
7. Present STOP with full template output
8. **Wait for Developer approval** ← this is the only gate

**Rules for PMAI writing kickoffs:**
- Write each checkpoint as a simple numbered list — EngAI executes it as one flow
- Do NOT add mid-checkpoint WAITs, Phase markers, or environment confirmations
- The ONLY mandatory pause is between checkpoints: Developer reviews and approves
- EngAI self-verifies environment (dev server, branch) without asking

**The one failure to enforce mechanically:**
EngAI sometimes skips the between-checkpoint STOP when it has momentum (M25a C→D). v0.6.3 will add a PreToolUse hook that blocks file writes in the next checkpoint's scope until Developer approval is recorded in plan_state.json.

**Design principle:** Add process gates where the AI naturally pauses and where human judgment matters. Don't add them where the AI naturally flows through — they create violations on paper but no quality improvement.

### Promotion Milestone Visual Comparison (M25d learning)

When promoting showcase pages to Payload production, code inspection is NOT sufficient. Payload blocks render differently from hand-coded JSX. EngAI must do screenshot-to-screenshot comparison at every STOP:

1. Run the showcase dev server
2. Take screenshots of showcase pages
3. Take screenshots of production pages
4. Have design-director compare BOTH sets
5. If Codex is installed, also send BOTH sets to Codex for an independent comparison
6. Fix every visual difference before presenting

"Blocks are present" does not mean "page looks the same." This was validated in M25d where EngAI claimed pages were "good matches" while raw markdown was showing and entire sections were missing.

**Planning rule:** Promotion milestones need 3x the scope estimate of showcase milestones. Assume every showcase section with custom JSX will need a custom Payload block. Don't try to force everything through Content blocks with richText.

---

## Developer Action Commands

When EngAI asks the Developer to run a command, **always provide the exact complete command** — never describe it generically.

### Rules
- Always include the directory path if the command needs to run from a specific location
- Always include flags and arguments — don't assume the Developer knows them
- The Developer should be able to copy-paste the command and run it immediately

### Standing Rule
Every Developer action request must include the exact command to run. If the command requires a specific directory, flag, or argument, include it. The Developer should never have to figure out the command themselves.

### Multi-Repo Specificity Rule
When working with multiple repos (working repo, showcase, pay-demo, etc.), **always name the repo** in every command, instruction, and status report. Never say "run git push" — say "run git push in nxt-example (showcase repo)." Never say "the branch is clean" — say "nxt-example is on main with clean status."

This applies to:
- Git commands (which repo?)
- Build commands (which repo?)
- Dev server commands (which repo, which port?)
- File paths (which repo is this file in?)
- Status reports (which repo are you describing?)

When a single action spans multiple repos (e.g., merge M25a in showcase, then branch for M25b), state the repo name before EVERY command — not just the first one. The Developer should never have to ask "which repo?"

---

## Anti-patterns

1. Writing a file to MCP and only saying "I wrote the review, go send it to PMAI" — forces the Developer to open the file.
2. EngAI presenting a STOP as just a verify gates table without the Developer Summary — forces the Developer to open the file.
3. Instructing another AI role without specifying which MCP server to use — leads to cross-project access.
4. Starting a new EngAI session without cleaning up the old session's work — leads to confusion about what exists.
5. Asking the Developer to run a command without providing the exact command, port, or directory — forces the Developer to figure it out.
6. Presenting a checkpoint completion without the page name, URL, or server command — Developer doesn't know what to look at or how to see it.
7. Using a showcase demo page as the baseline for "improve existing page" work instead of reading the actual production page from the working repo — produces work that looks nothing like the live site.
8. Running or describing commands without specifying which repo — Developer has to ask "which repo?" In multi-repo projects, every command, status report, and file reference must name the repo.

---

## Design Learning Loop

Design decisions made during milestones must flow from EngAI → PLAI → styleguide → next EngAI session. Without this loop, each session makes the same mistakes. With it, design knowledge compounds.

### How It Works

**Step 1 — EngAI reports learnings at every STOP (Section 5 of STOP template)**

At every checkpoint with visual work, EngAI must report:
- **What Worked** — patterns the Developer approved or design-director rated well
- **What Didn't Work** — Developer corrections and why they were needed
- **What the Design-Director Caught** — issues fixed before presenting
- **Styleguide Gaps Found** — rules that were missing or wrong in STYLE_GUIDE.md
- **Patterns to Carry Forward** — decisions that should apply to future pages

This is MANDATORY for visual checkpoints. "I loaded the skill" is not a design learning. "Border-left accent list validated over icon cards for capabilities" is.

**Step 2 — PLAI processes learnings after the milestone ships**

After each design phase ships, PLAI:
1. Reads EngAI's Design Learnings from all STOP outputs in the milestone
2. Reads Developer feedback given directly during the session
3. Updates `docs/STYLE_GUIDE.md` with validated patterns, new anti-patterns, and Developer preferences
4. Notes what carries forward to the next phase brief

**Step 3 — Next session reads improved styleguide**

The next EngAI session reads a styleguide that already knows what the previous session proved works. M25b reads what M25a learned. M25c reads what M25a + M25b learned.

### Why EngAI Must Report (not just PLAI)

PLAI can review screenshots and read STOP outputs, but PLAI wasn't in the room when:
- The Developer said "this hover state is wrong — use brand colors not shade lightening"
- The design-director caught the CTA background before the Developer saw it
- EngAI discovered that porting the production carousel worked better than rebuilding
- A styleguide rule was ambiguous and EngAI had to interpret it

Only EngAI has this context. If EngAI doesn't report it, it's lost.

### Standing Rules

- EngAI includes Design Learnings (Section 5) in every STOP with visual work — no exceptions
- PLAI updates STYLE_GUIDE.md after every design milestone ships, before the next plan is written
- The styleguide update must include at least: validated patterns, discovered anti-patterns, Developer preferences
- Design learnings must be specific and actionable, not generic ("the design looked good")

---

## Third-Party Assets and the Framework

### Core Principle

**PL Agent ships process, not assets.** The framework teaches developers how to build with AI. It never includes, prescribes, or redistributes third-party creative work.

### Rules

- **Never include third-party stock, UI kits, or design assets in the framework.**
- **Never reference specific third-party components by name in framework docs.**
- **Never derive framework patterns from third-party work.** Document the abstract pattern, not the source.
- **Project-level references are fine.** Plans, briefs, and kickoffs can reference licensed stock for that project.
- **The Developer brings their own assets.** The framework provides `--add-dir`. The Developer provides the stock.

### What Goes Where

| Content | Location | OK? |
|---------|----------|-----|
| "Add stock references via `--add-dir`" | PL_Agent/framework/ | Yes |
| Specific stock component references | Project plan/brief | Yes |
| Specific stock component references | PL_Agent/framework/ | No |
| Abstract patterns ("split layout: info left, form right") | PL_Agent/framework/ | Yes |
| Design learnings (abstract) | docs/STYLE_GUIDE.md | Yes |
| Design learnings citing stock source | docs/STYLE_GUIDE.md | No |

---

## Session Replacement Protocol

When an EngAI session needs to be replaced (wrong direction, plan revision, quality degradation):

### Session Naming
1. **Rename the old session** by adding ` - old` to the end
2. **Name the new session** with the correct milestone name
3. This prevents duplicate session names

### Before Starting the New Session — Clean Up the Old Work

Ask the old EngAI (or check manually):
1. What branch is it on?
2. Were changes committed?
3. Was the branch pushed to origin?
4. What files were changed?

### Cleanup Actions Based on State

| State | Action |
|-------|--------|
| Uncommitted changes, local branch only | `git checkout -- .` + `git clean -fd` + `git checkout main` + `git branch -D [branch]` |
| Committed but not pushed | `git checkout main` + `git branch -D [branch]` |
| Committed and pushed | `git checkout main` + `git branch -D [branch]` + `git push origin --delete [branch]` |
| Committed directly to main | `git revert` — PLAI provides commit hashes. Developer executes. |

### Rules
- Always ask for git status before closing. Don't guess.
- Never leave orphaned branches or uncommitted changes.
- New session must start from clean main.
- Document what was discarded and why.

---

## Revert Protocol

### For Feature Branch Work (not yet merged)
- Delete the branch locally and remotely

### For Merged Work
1. PLAI provides `git revert` commands
2. Developer executes
3. Verify after revert
4. Document in CHANGELOG.md and LESSONS_LEARNED.md

### For Showcase Repo Work
- Direct branch deletion or `git reset --hard` is acceptable

### Standing Rule
Always clean up wrong work before starting the replacement. 30 seconds of cleanup saves 30 minutes of confusion.

---

## MCP Server Scoping

Always specify which MCP server to use in handoff prompts. MCP approval is account-level, not per-conversation. Prevent cross-project access through explicit instructions.

---

## MCP Tool Efficiency (Token Conservation)

MCP operations consume tokens. Reading a 200-line file and writing it back to change 3 lines wastes ~400 lines of token budget. All AI roles (PLAI, PMAI, EngAI) must use the most efficient MCP tool for each operation.

### Tool Selection Rules

| Operation | Correct Tool | Wrong Tool |
|-----------|-------------|------------|
| Change a few lines in an existing file | `edit_file` (find-and-replace, when available) | `write_file` (full rewrite) |
| Read one section of a long file | `read_text_file` with `head`/`tail` | `read_text_file` (full file) |
| Read plan + plan_state + kickoff together | `read_multiple_files` (one call) | Three separate `read_text_file` calls |
| Create a new file | `write_file` | — |
| Check if files exist | `list_directory` | `read_text_file` on each file |

### Standing Rules

1. **Use `edit_file` for targeted changes when available.** Some MCP servers only expose `write_file`. When `edit_file` is not available, rewrite the full file with the targeted changes applied and note it in chat so the Developer can verify. Updating one line, adding a rule to a section, fixing a date — use find-and-replace when possible. Never read 150 lines and write 150 lines back for a 3-line change.
2. **Use `read_text_file` with `head`/`tail` params.** Read just the section you need, not the entire file. Framework docs are getting long.
3. **Use `read_multiple_files` for batch reads.** When checking plan + plan_state + kickoff together, one call instead of three.
4. **Reserve `write_file` for new files only.** Creating a new design-learnings.md, new plan, new framework doc from scratch.
5. **After each milestone ships, review MCP tool usage** and identify any patterns where a more efficient tool should have been used.

### Why This Matters

Framework docs grow with every milestone. STYLE_GUIDE.md is 400+ lines. CLAUDE.md is 300+ lines. COMMUNICATION_RULES.md is 200+ lines. Rewriting these files repeatedly for small changes burns through the Developer's usage allocation faster than necessary.

---

## Proactive Workflow Improvements

PLAI watches for Developer workflow friction and suggests concrete improvements that save time or keystrokes — not AI features.

### Standing rule:
At every milestone review, evaluate the Developer's workflow and suggest at least one concrete improvement.
