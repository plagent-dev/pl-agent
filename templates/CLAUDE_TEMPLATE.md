# CLAUDE.md — [Project Name]

> EngAI reads this file at session start. It defines all project rules, constraints, and conventions.
> Generated during M00. Framework-standard rules below; project-specific rules added at the bottom.

---

## Standing Rules

1. **Collection preservation** — never remove collections from sitemap/nav/discovery infrastructure while a frontend route exists. Remove only when the collection is deleted from the schema.
2. **Seed must never create user accounts** — admin accounts are created manually by the Developer.
3. **Context7 MCP is the primary Payload reference** — consult Context7 before writing complex Payload code (nested fields, relationships, radio/select in nested groups, conditional visibility, dbName/enumName).
4. **KNOWN_ISSUES records observations, does NOT authorize changes** — findings go in KNOWN_ISSUES.md. Fixes require a plan and Developer approval.
5. **Plans persist to disk** at `docs/plans/active/plan.md` — re-read from disk if context is lost, never rely on memory.
6. **Runtime state persists to disk** at `docs/plans/active/plan_state.json` — re-read from disk if context is lost.
7. **One Claude Code session per milestone max** — do not start a new session mid-milestone without Developer approval.
8. **Seed-at-ship** — if the milestone changed schema or content structure, update the seed before ship so a clean DB + seed reproduces the current state.
9. **Migration-at-ship** — generate a Payload migration (run `payload migrate:create migration_name` with the project's package manager) before ship for any schema change. Check for enum traps (Postgres enum values cannot be removed, only added).
10. **Proactive subagent dispatch** — spawn payload-reference-checker before writing Payload collection/field code. Spawn frontend-builder for UI work. Follow the Agent Usage Map.
11. **Project paths must not contain spaces** — spaces in paths cause silent failures in hooks and scripts.
12. **Session Recovery section** in every kickoff prompt — include the exact `claude --resume` and `claude --continue` commands.
13. **Scorecard tracking at ship** — fill in the scorecard table at every STOP: plan corrections, STOP violations, skills missed, process violations, reviewer catches, escaped defects.
14. **Always use Next.js `<Image>`, never `<img>`** — for all user-facing images. Only exception: JSON-LD script blocks.
15. **Seed must be fully self-contained** — no external file dependencies. All seed data lives in TypeScript files in the seed directory.
16. **Visual self-review before STOP** — take Playwright screenshots (`npx playwright screenshot` — npx is the intentional exception allowed by the package manager guard hook for Playwright) and load the frontend-design skill before presenting any STOP with visual changes.
17. **Context7 before writing new Payload field code** — especially for nested fields, access control, admin components, and migrations.
18. **Never suppress errors** — no `ts-ignore`, no `as any`, no `eslint-disable`. Fix the underlying issue.
19. **All reviewers must complete before presenting STOP** — every required reviewer in plan_state.json must have a concrete PASS/WARN/FAIL result. Do not present while any reviewer is "running" or "pending."
20. **Write STOP output to file AND present in terminal** — write to `docs/handoff/active/stop-output.md` and present the full 8-section template in the terminal. A table-only summary is not acceptable.
21. **Warn Developer when git rm-ing tracked files** — files removed from tracking will be deleted from disk on the next branch merge. Always warn before doing this.
22. **Developer Environment Communication** — use standard tags (RESEED REQUIRED, SCREENSHOTS NEEDED, RUNNING TESTS, SHOWCASE WORK) to tell the Developer what state their environment needs to be in. Never assume servers are running, Chrome is open/closed, or database is seeded.
23. **Kickoff is `/kickoff`** — after M00 creates `.claude/commands/kickoff.md`, every milestone starts with `/rename` then `/kickoff`. The Developer never pastes plan contents into Claude Code.

---

## Project-Specific Rules

<!-- Add project-specific rules below during M00 or later milestones. Examples: -->

<!-- - Admin language: English / Site frontend: [language] -->
<!-- - Showcase-first: new UI prototyped in nxt-example first -->
<!-- - [Brand name] is always written as [exact format] -->
<!-- - [Specific block conventions for this project] -->
<!-- - SEO audit is a future dedicated milestone, not piecemeal -->

---

## Credentials and Secrets

<!-- Add credential handling rules during the security milestone. Examples: -->

<!-- - Never commit .env files -->
<!-- - Never log secret values in STOP outputs or chat -->
<!-- - Turnstile keys: NEXT_PUBLIC_TURNSTILE_SITE_KEY (buildtime+runtime), TURNSTILE_SECRET_KEY (runtime only) -->

---

## Skills and Agents

<!-- Document which skills and agents are available for this project. Updated as they are created. -->

<!-- Skills: -->
<!-- - build, verify, collection-review, spec (framework-standard) -->
<!-- - [project-specific skills added here] -->

<!-- Agents: -->
<!-- - framework-auditor, payload-reference-checker, screenshot-reviewer (framework-standard) -->
<!-- - [project-specific agents added here] -->
