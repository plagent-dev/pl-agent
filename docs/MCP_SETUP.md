# MCP Setup Guide

> How to configure local MCP servers so PLAI and PMAI can read/write project files directly.
> This eliminates copy-paste handoffs — the Developer becomes an approval gate, not a transport layer.

---

## What is MCP?

Model Context Protocol (MCP) allows Claude Desktop to read and write files on your local machine through a controlled filesystem server. Each project gets its own named MCP server with access to specific directories.

---

## Prerequisites

- **Claude Desktop** installed (Chat tab, not just Cowork)
- **Node.js** installed (for npx)
- **A PL Agent project** with the standard docs/ structure from `PROJECT_SETUP.md`

---

## Setup

### 1. Find the config file

macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`

Open it:
```bash
open ~/Library/Application\ Support/Claude/claude_desktop_config.json
```

If the file doesn't exist, create it.

### 2. Add your project server

```json
{
    "mcpServers": {
        "[project-short-name]": {
            "command": "npx",
            "args": [
                "-y",
                "@modelcontextprotocol/server-filesystem",
                "[PROJECT_PATH]/docs",
                "[PROJECT_PATH]/.claude",
                "[PROJECT_PATH]/screenshots/pl-review",
                "[PROJECT_PATH]/scripts"
            ]
        }
    }
}
```

Replace `[project-short-name]` with your project's short name (e.g., "replayjp", "ppc-prep").
Replace `[PROJECT_PATH]` with the absolute path to your project root.

### 3. Restart Claude Desktop

Fully quit (Cmd+Q on macOS), then reopen. MCP servers only load at startup.

### 4. First-time approval

The first time Claude uses a tool from a new server, a popup asks for permission. You can:
- **Always allow** — approves that tool permanently for your account (all future conversations)
- **Deny** — blocks that specific call

**IMPORTANT:** MCP tool approval is account-level, not per-conversation. Once you click "Always allow" for a server's tool, every conversation has access to that server. There is no way to selectively allow per-chat. Plan your server configuration accordingly — only add servers that all AI roles should access.

### 5. Verify

Start a new chat. Ask Claude to list the files in your docs/ directory.

---

## What Each Directory Provides

| Directory | PLAI Uses | PMAI Uses |
|-----------|-----------|-----------|
| `docs/` | Read plans, handoffs, status, changelog. Write PLAI reviews, update the changelog. | Read handoffs. Write plans, plan_state, kickoff prompts. |
| `.claude/` | Read CLAUDE.md rules, agent definitions, settings. | Read CLAUDE.md for plan writing context. |
| `screenshots/pl-review/` | View compressed design screenshots for review. | View screenshots if needed for planning. |
| `scripts/` | Read script contents when planning milestones. | Reference only. |

---

## Multi-Project Setup

Each project gets its own named server. All servers load for every conversation.

```json
{
    "mcpServers": {
        "project-alpha": {
            "command": "npx",
            "args": ["-y", "@modelcontextprotocol/server-filesystem",
                "/path/to/project-alpha/docs",
                "/path/to/project-alpha/.claude",
                "/path/to/project-alpha/screenshots/pl-review",
                "/path/to/project-alpha/scripts"
            ]
        },
        "project-beta": {
            "command": "npx",
            "args": ["-y", "@modelcontextprotocol/server-filesystem",
                "/path/to/project-beta/docs",
                "/path/to/project-beta/.claude",
                "/path/to/project-beta/screenshots/pl-review",
                "/path/to/project-beta/scripts"
            ]
        }
    }
}
```

### Cross-project isolation

**MCP tool approval is account-level, not per-conversation.** Once you approve "Always allow" for a tool from any server, every future conversation can use it. There is no per-chat isolation.

**What this means:**
- All servers load for all conversations
- Once approved, PLAI, PMAI, and any other conversation can access all servers
- Cross-project isolation is conversation discipline, not a technical boundary
- When discussing Project Alpha, simply don't ask about Project Beta's files
- The tool prefix tells you which server is being accessed (e.g., `project-alpha:read_file` vs `project-beta:read_file`)

**If you need stricter isolation:**
- Comment out unused project servers in the config and restart Claude Desktop
- This is more work (edit config + restart per project switch) but provides real isolation
- Best for sensitive projects or when working on one project for extended periods

### Scaling limits

Each server is a lightweight Node process (~20-30MB RAM). 5 projects = ~150MB. Manageable for most machines. If the tool list gets unwieldy, comment out servers for inactive projects and restart.

---

## PL Agent Product Folder

If you maintain the PL Agent framework itself, add a separate server:

```json
{
    "mcpServers": {
        "pl-agent": {
            "command": "npx",
            "args": ["-y", "@modelcontextprotocol/server-filesystem",
                "/path/to/PL_Agent"
            ]
        }
    }
}
```

This gives PLAI and PMAI access to framework docs, templates, and guides — separate from any project.

**Note:** Both PLAI and PMAI run in Claude Desktop and both have access to the `pl-agent` MCP. PMAI needs it to read plan templates, framework guides (especially `PMAI_GUIDE.md`), and the glossary. This is configured once in Claude Desktop and is available to all sessions. After M00, project repos also have local copies of templates at `docs/plans/templates/`, but PMAI may still reference the framework docs for guidance.

For the full project-side directory structure, active file lifecycle, and git tracking rules, see `PROJECT_SETUP.md`.

For moving PL Agent to a new workstation or configuring Codex and Claude Desktop side by side, see `WORKSTATION_SETUP.md`.

---

## What NOT to Expose

| Path | Why Not |
|------|---------|
| `src/` | Code review is EngAI's job. Wastes PLAI context window. |
| `node_modules/` | Never. |
| `.next/` | Build output. No value for planning. |
| `public/` | Assets. Not planning artifacts. |
| `.env` | Security risk. Never expose secrets via MCP. |
| Full home directory | Too broad. Only expose what's needed. |

---

## Troubleshooting

**Server doesn't appear after restart:**
- Check JSON syntax (trailing commas break it)
- Verify all paths are absolute
- Check `~/Library/Logs/Claude/mcp.log` for errors

**Reads work but writes fail:**
- The directory may not exist yet — MCP won't auto-create parent directories
- Create the directory first, then write

**Tool calls timeout:**
- The MCP server process may have crashed
- Restart Claude Desktop
- Check `~/Library/Logs/Claude/mcp-server-[name].log`

**Approval popup didn't appear / was auto-approved:**
- MCP approvals are account-level. If you previously approved a tool from that server, it won't ask again.
- There is no way to revoke individual approvals currently. To reset, you would need to remove and re-add the server.

---

## Workflow with MCP

### Before MCP (copy-paste relay)
1. EngAI writes STOP → you copy it → paste to PLAI
2. PLAI writes review → you copy it → paste to EngAI
3. PMAI writes plan → you copy it → place in repo

### With MCP (approval gate)
1. EngAI writes STOP to `docs/handoff/active/stop-output.md` → pushes
2. You tell PLAI: "Review the STOP" → PLAI reads it directly
3. PLAI writes review to `docs/handoff/active/plai-review.md`
4. You tell EngAI: "Read PLAI review at docs/handoff/active/plai-review.md"
5. PMAI writes plan directly to `docs/plans/active/`

You approve at every step. You don't transport.
