# Payload Skills Guide

> How PL Agent should use the official Payload skills package.
> Source: `payloadcms/skills` on GitHub.

---

## Core Principle

Payload-specific coding work should use official Payload skills in the coding AI environment. Framework rules still apply: skills must be actively used, plans must declare when they are required, and EngAI must report skill usage at STOP gates.

The official package currently provides:

| Skill | Use When |
|-------|----------|
| `payload` | Working with Payload projects: `payload.config.ts`, collections, fields, hooks, access control, queries, plugins, validation errors, relationship queries, transactions, or hook behavior |
| `cms-migration` | Designing Payload collections from source CMS data or migrating content from WordPress, Contentful, Strapi, Sanity, Webflow, CSV, JSON, or another CMS |

---

## Installation

The Developer should install the official skills in the coding-agent environment during workstation or M00 setup:

```bash
npx skills add payloadcms/skills
```

Use the command from the upstream repository README. If the upstream command changes, PLAI should update this guide after verifying the repository.

EngAI should normally verify that the skills are available, not install them. PL Agent projects may block ad-hoc `npx` usage with hooks. If EngAI must run the install command, PMAI must make it an explicit Developer-approved task and the hook configuration must allow that exact command.

Do not paste private project data, secrets, or local machine details into upstream issue reports or framework docs.

---

## Required Usage

PMAI must include the `payload` skill in `required_skills` for any checkpoint that changes or audits:

- `payload.config.ts`
- collection configs
- global configs
- fields
- blocks
- hooks
- access control
- auth
- Local API queries
- REST or GraphQL behavior
- Payload admin components
- database adapters
- migrations
- plugin configuration

PMAI must include the `cms-migration` skill in `required_skills` for any checkpoint that:

- maps legacy CMS data into Payload collections
- imports CSV or JSON content into Payload
- designs collections from external source data
- builds migration scripts
- reconciles rich text or relationship fields from a source CMS

---

## Relationship to Context7

Payload skills do not replace current documentation checks.

For structural Payload work, EngAI should use both:

1. official Payload skills for workflow and implementation patterns
2. Context7 or official Payload docs for current API details

If the skill and current docs disagree, current official docs win. EngAI must report the mismatch in the STOP output and avoid guessing.

---

## Relationship to PL Agent Skills

Official Payload skills are third-party coding skills. They are not a replacement for project-specific PL Agent skills such as:

- `frontend-design`
- `content-writing`
- `verify`
- project-specific styleguide skills

Plans should list both types when needed. Example:

```json
"required_skills": ["payload", "frontend-design", "verify"]
```

Loading a Payload skill is not enough. EngAI must actively use it before writing Payload code and report usage in the STOP output.

---

## Agent Usage

The `payload-reference-checker` agent should use the official `payload` skill when available, plus Context7 for current API verification.

Migration-focused milestones may add a `cms-migration-checker` or map migration tasks to `payload-reference-checker` with the `cms-migration` skill.

PMAI must include the expected agent usage in the Agent Usage Map.

---

## STOP Reporting

For any checkpoint that required Payload skills, EngAI must include in STOP output:

- which Payload skills were loaded
- what specific files or decisions the skills were used for
- whether Context7/current docs were consulted
- any API or pattern mismatch found between skill guidance and current docs
- any schema, migration, or seed follow-up required

If a Payload skill was required but unavailable, EngAI must stop and report the blocker. It must not silently substitute memory or ad-hoc implementation.
