# [Milestone] — EngAI Kickoff

<!-- PMAI writes this file to docs/plans/active/kickoff-prompt.md -->
<!-- Developer reviews, then starts EngAI. -->
<!-- At M00: Developer pastes "Read and follow all instructions in docs/plans/active/kickoff-prompt.md" because /kickoff doesn't exist yet. -->
<!-- From M01 onward: Developer types /kickoff (which reads this file via .claude/commands/kickoff.md). -->
<!-- This file must be completely self-contained — EngAI reads everything from here. -->

---

## Developer Steps

### 1. Review the plan before kickoff

Preview in VS Code:
```
Cmd+K V    (side-by-side preview)
Cmd+Shift+V (preview in current tab)
```

Files to review:
```
docs/plans/active/plan.md
docs/plans/active/plan_state.json
docs/plans/active/kickoff-prompt.md  (this file)
```

### 2. Launch Claude Code
```bash
cd "[PROJECT_DIR]"
claude --add-dir "../pay-demo"
```

### 3. Rename the session (type this yourself — EngAI cannot do this)
```
/rename [SESSION_NAME]
```

### 4. Start the milestone

**If M00 (first milestone — `/kickoff` doesn't exist yet):**
Paste this single line:
```
Read and follow all instructions in docs/plans/active/kickoff-prompt.md
```

**If M01+ (`/kickoff` command exists):**
```
/kickoff
```

### 5. EngAI runs. You approve at each STOP gate.

---

## Environment State at Kickoff

| Component | Required State | Command |
|-----------|---------------|---------|
| Dev server | [running/stopped] | [project dev command] |
| Chrome | [open OK/must be closed] | |
| Database | [seeded from M[NN]/needs fresh seed] | |
| Showcase | [not needed/needs start] | [showcase dev command] |

---

## Project References

| Name | Repo | Role |
|------|------|------|
| **[PROJECT_SHORT_NAME]** | [working repo] | Working directory — all changes here |
| **pay-demo** | pay-demo | READ-ONLY reference |
| **Showcase** | nxt-example | READ-ONLY reference — prototyping |

---

## EngAI Instructions

<!-- Everything below is read by EngAI when it opens this file. -->

### Setup (do these first, in order)

1. Read the plan at `docs/plans/active/plan.md`
2. Read `docs/plans/active/plan_state.json`
3. Follow the pre-flight reads listed in `.claude/CLAUDE.md`
4. Run `bash scripts/preflight.sh` — validate environment
5. Set PL Agent git config:
   ```bash
   git config user.name "PL Agent"
   git config user.email "[GIT_EMAIL]"
   ```
6. Read ALL required_skills for Checkpoint A from plan_state.json
7. Create feature branch `feature/[BRANCH_NAME]` before any work

### Confirm Plugins/MCPs Loaded
<!-- PMAI fills this per milestone -->
- [ ] Context7 responds
- [ ] Official Payload skills available when `payload` or `cms-migration` appears in required_skills
- [ ] [Other MCPs as needed]
- [ ] Playwright MCP is NOT loaded (permanently banned)

### Agent Usage Map
<!-- PMAI fills this per milestone -->

| Task | Agent | Invocation |
|------|-------|------------|
| | | |

### Standing Rules
- Do NOT proceed past any STOP gate without Developer approval
- Write STOP output to `docs/handoff/active/stop-output.md` AND present in terminal
- Follow the STOP template at `docs/plans/templates/STOP_TEMPLATE.md`
- Zero new warnings: run the project's build command before every commit
- Full 8-section STOP output at every gate — no abbreviations
- All reviewers must complete with concrete PASS/WARN/FAIL before presenting the STOP
- If any instruction in this prompt is impossible to execute, report it immediately — do not silently skip

### Developer Environment Communication (MANDATORY)

**Always tell the Developer what state their environment needs to be in.**
**Never assume servers are running, Chrome is open/closed, or database is seeded.**

Use these exact formats:

**RESEED REQUIRED:**
```
Developer action required:
1. Stop the dev server (Ctrl+C)
2. Reset the Postgres database: `psql -c "DROP DATABASE {db_name};"` then `psql -c "CREATE DATABASE {db_name};"`
3. Run the project's dev command
4. Create your admin account at /admin
5. Click the Seed button in admin
6. Confirm when complete — "Reseeded and ready"
```

**SCREENSHOTS NEEDED:**
```
Developer action required:
1. Close Chrome completely
2. Confirm the dev server is running
3. Confirm when ready — "Chrome closed, dev server running"
```

**RUNNING TESTS:**
```
Developer action required:
1. Make sure the dev server is running
2. Close Chrome (Playwright needs the browser)
3. Confirm when ready — "Ready for tests"
```

**SHOWCASE WORK:**
```
Developer action required:
1. Start the Showcase server from the nxt-example directory
2. Confirm when running — "Showcase running"
```

**Never assume:**
- That the dev server is running — ask
- That Chrome is closed — ask
- That the database is seeded — check or ask
- That the Developer knows what to do — give exact commands

### Milestone-Specific Instructions
<!-- PMAI fills these per milestone -->

### Begin
Start Checkpoint A.

---

## Session Recovery

If your session quits unexpectedly:
```bash
cd "[PROJECT_DIR]"
claude --resume [SESSION_NAME]
```
If resume doesn't work:
```bash
cd "[PROJECT_DIR]"
claude --continue --add-dir "../pay-demo"
```
Plan is on disk at `docs/plans/active/plan.md`
