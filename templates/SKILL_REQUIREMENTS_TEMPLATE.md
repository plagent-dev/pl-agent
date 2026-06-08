# Skill Requirements

> Requirement briefs for skill-creator. Run skill-creator against these to generate project-specific skill files.
> Generated during M00 or the first product milestone.

---

## Framework-Standard Skills (generate for every project)

### build
Checkpoint execute → verify → commit → STOP cycle. Must know the project's verify command, build command, commit conventions, and STOP template location. Teaches EngAI the mechanical flow of completing a checkpoint.

### verify
3-tier verification gates:
- **Quick:** build + type check
- **Full:** build + type check + parity (Playwright) + unit tests (Vitest)
- **Framework:** plan_state validation + allowed_files check + reviewer gates

Must know the project's specific verify commands and test locations.

### collection-review
Audit Payload collections against 7 dimensions:
1. Access control (public vs authenticated, field-level)
2. Field completeness (required fields, validation, defaults)
3. API exposure (which endpoints are public)
4. Seed coverage (is the collection seeded)
5. Migration status (pending migrations)
6. Admin UI (labels, descriptions, groups)
7. Documentation (is the collection documented in project docs)

### spec
Templates for specifying new collections, blocks, pages, and SEO requirements. Should reference the project's existing patterns so new additions are consistent. Covers field naming, access control patterns, admin grouping, and seed integration.

---

## Externally-Provided Skills (install — do NOT generate with skill-creator)

These skills are maintained outside the project and are installed, not generated. skill-creator does not produce them.

### frontend-design
Anthropic's official design skill. Required by the frontend-builder, screenshot-reviewer, design-director, and style-guide-enforcer agents, and by every visual checkpoint (see AGENT_GUIDE.md "MUST DO — Skill Usage Rules"). Source: `github.com/anthropics/skills` (skill path `skills/frontend-design`).

Install it once per coding-agent environment. Choose whichever method fits the project's setup:

- **Manual download:** copy the `frontend-design` skill folder from `github.com/anthropics/skills/tree/main/skills/frontend-design` into the project's `.claude/skills/frontend-design/`.
- **Claude Code plugin marketplace:**
  ```
  /plugin marketplace add anthropics/skills
  /plugin install example-skills@anthropic-agent-skills
  ```
  `frontend-design` is in the `example-skills` set.

EngAI verifies `frontend-design` is available before visual work. If it is missing, EngAI stops and asks the Developer to install it rather than substituting an ad-hoc design approach.

### payload / cms-migration
Official Payload skills, installed separately. See `PAYLOAD_SKILLS.md`.

---

## Project-Specific Skills (generate when needed)

### content-writing
Editorial voice, language rules, content governance, truth boundaries. Generate when the project has content that needs consistent voice and quality standards.

### single-language-site
Frontend/backend language split rules. Generate when the site serves content in one language but admin/code uses another (e.g., Japanese frontend, English admin).

### version-guard
Dependency version targets and sync rules. Generate when the project has specific version requirements that must be maintained across milestones.

### pitfalls
Known traps and gotchas in the specific codebase. Generate after a few milestones when patterns of recurring mistakes become clear. Updated as new traps are discovered.

### showcase-setup
Showcase-first prototyping workflow. Generate when the project uses the nxt-example showcase for building UI blocks before promotion.

### showcase-verify
Quality gate before promoting blocks from showcase to working directory. Generate alongside showcase-setup.

### promote-to-payload
Move an approved showcase block to the working directory and adapt it for Payload CMS data. Generate when the project has its first block promotion milestone.

---

## How to Generate Skills

1. Install skill-creator if not already available
2. For each skill above, run skill-creator with the requirement brief as input
3. Skill-creator generates the skill file in `.claude/skills/`
4. Verify the generated skill matches the project's conventions
5. Add the skill to the Agent Usage Map in the next milestone plan

## Notes

- Skills are project-specific even when generated from framework-standard briefs. skill-creator tailors them to the project's codebase, conventions, and file paths.
- Payload skills (`payloadcms/skills`) are separate from PL Agent skills. Install Payload skills via `npx skills add payloadcms/skills`. They supplement Context7 for Payload-specific patterns.
- Review generated skills after creation. skill-creator produces good drafts but may miss project-specific conventions that accumulated over milestones.
