# Workstation Setup Guide

> How to prepare a new machine to run PL Agent roles.
> This guide is intentionally generic. Do not add personal paths, names, hostnames, IP addresses, tokens, or project secrets.

---

## Core Principle

PL Agent should be portable across machines. A Developer should be able to move the workflow to a new workstation, point the AI tools at the PL Agent product folder and project docs, and continue with the same role separation.

The machine setup is infrastructure. The framework docs describe what the Developer, PLAI, and PMAI need to configure without recording private machine details.

---

## Role Access Model

| Role | Needs Access To | Must Not Need Access To |
|------|-----------------|-------------------------|
| Developer | Full local machine and repos | N/A |
| PLAI | PL_Agent folder, project `docs/`, project `.claude/`, project `screenshots/pl-review/`, project `scripts/` | Project `.env`, `node_modules`, `.next`, full home directory |
| PMAI | PL_Agent folder, project `docs/`, and optionally project `.claude/`, `screenshots/pl-review/`, `scripts/` | Project `.env`, `node_modules`, `.next`, full home directory |
| EngAI | Full working repo in Claude Code | Unrelated repos, secrets outside the project |

PLAI and PMAI run in Claude Desktop. EngAI runs in Claude Code. The Developer may optionally use Codex (OpenAI) as a supplementary tool for independent code review, content generation, or debugging.

---

## Developer Setup Checklist

On a new workstation, the Developer should:

1. Install the required desktop and CLI tools.
2. Clone or sync the PL_Agent product folder.
3. Clone each project working repo.
4. Verify Node.js, pnpm, Git, and database tooling required by the project.
5. Configure Claude Desktop MCP servers for PLAI and PMAI.
6. (Optional) Configure Codex if using it as a supplementary review/debugging tool.
7. Configure Claude Code for EngAI execution in the working repo.
8. Install official Payload skills in the coding-agent environment for Payload projects, and Anthropic's `frontend-design` skill for projects with visual work.
9. Verify each role can read/write only what it should.
10. Start a fresh PLAI session and have it read `docs/PROJECT_SETUP.md`, `docs/MCP_SETUP.md`, and this guide.

Do not put raw paths, tokens, or secrets into framework docs. Put machine-specific details in local config files or project-local handoff docs only when safe.

---

## PLAI Setup

PLAI should have access to:

- the PL_Agent product folder
- the current project's `docs/`
- the current project's `.claude/`
- the current project's `screenshots/pl-review/`
- the current project's `scripts/`

PLAI should read at session start:

1. `docs/PROJECT_SETUP.md`
2. `docs/MCP_SETUP.md`
3. `docs/WORKSTATION_SETUP.md`
4. `docs/PAYLOAD_SKILLS.md` for Payload projects
5. the project `docs/internal/SESSION_HANDOFF.md`, if it exists
6. the project `docs/PROJECT_STATUS.md`, if it exists

PLAI should not read broad source trees by default. If PLAI needs source context for a review, it should ask the Developer or inspect a narrow path explicitly.

---

## PMAI Setup

PMAI runs in Claude Desktop alongside PLAI. Both have access to the `pl-agent` MCP and the project MCP.

PMAI should have access to:

- the PL_Agent product folder (for framework templates, `PMAI_GUIDE.md`, glossary, and plan templates)
- the current project's `docs/` (scoped write access — PMAI writes plan files here)

PMAI should have scoped write access to the project `docs/` directory because it writes:

- `docs/plans/active/plan.md`
- `docs/plans/active/plan_state.json`
- `docs/plans/active/kickoff-prompt.md`

PMAI reads `PMAI_GUIDE.md` from the `pl-agent` MCP to understand how to write plans. After M00, the project also has local copies of templates at `docs/plans/templates/`, but PMAI may still reference the framework docs for guidance.

---

## EngAI Setup

EngAI works in Claude Code inside the working repo.

EngAI should have:

- the working repo as the current directory
- any read-only reference repos added explicitly by the Developer
- project-local `.claude/` rules, hooks, agents, and skills
- official Payload skills installed for Payload work
- Anthropic's `frontend-design` skill installed for visual work (from `anthropics/skills`; see `SKILL_REQUIREMENTS_TEMPLATE.md` for install options)

EngAI must not rely on PLAI/PMAI MCP access to write code. MCP handoff is for planning and review artifacts; Claude Code execution is for implementation.

---

## Codex MCP Example (Optional)

If the Developer wants to use Codex as a supplementary tool for code review, content generation, or debugging, configure MCP access. This is not required for the core PL Agent workflow.

Use placeholder paths in docs. The Developer fills these locally.

```toml
[mcp_servers.pl_agent]
command = "npx"
args = ["-y", "@modelcontextprotocol/server-filesystem", "/ABSOLUTE/PATH/TO/PL_Agent"]
startup_timeout_sec = 30.0
tool_timeout_sec = 180.0

[mcp_servers.project_docs]
command = "npx"
args = [
  "-y",
  "@modelcontextprotocol/server-filesystem",
  "/ABSOLUTE/PATH/TO/PROJECT/docs",
  "/ABSOLUTE/PATH/TO/PROJECT/.claude",
  "/ABSOLUTE/PATH/TO/PROJECT/screenshots/pl-review",
  "/ABSOLUTE/PATH/TO/PROJECT/scripts"
]
startup_timeout_sec = 30.0
tool_timeout_sec = 180.0
```

Restart Codex after changing MCP configuration. MCP servers are loaded at session startup.

---

## Claude Desktop MCP Example

Use placeholder paths in docs. The Developer fills these locally.

```json
{
  "mcpServers": {
    "pl-agent": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/ABSOLUTE/PATH/TO/PL_Agent"
      ]
    },
    "project-docs": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/ABSOLUTE/PATH/TO/PROJECT/docs",
        "/ABSOLUTE/PATH/TO/PROJECT/.claude",
        "/ABSOLUTE/PATH/TO/PROJECT/screenshots/pl-review",
        "/ABSOLUTE/PATH/TO/PROJECT/scripts"
      ]
    }
  }
}
```

Restart Claude Desktop after changing MCP configuration.

---

## Verification

Before starting project work on a new workstation:

1. PLAI can read PL_Agent framework docs.
2. PLAI can read and write project handoff files.
3. PMAI can write the three active plan files.
4. EngAI can run `bash scripts/preflight.sh` in the working repo.
5. EngAI can run the project build/test commands.
6. Payload skills are available to the coding AI for Payload milestones.
7. No role has been given broad home-directory or secret access through MCP.

If any verification step fails, fix workstation setup before starting a product milestone.
