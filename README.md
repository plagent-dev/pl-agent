# PL Agent

A structured multi-AI development framework for building Payload CMS + Next.js projects.

PL Agent coordinates three AI roles — a **Project Lead** (PLAI), a **Project Manager** (PMAI), and an **Engineer** (EngAI) — with you as the Developer making every approval decision. Each AI has a focused job: PLAI leads and reviews, PMAI writes plans, EngAI builds the code.

The framework enforces quality through milestone plans, checkpoint gates, automated verification, and mandatory reviews. Nothing ships without your approval.

---

## Quickstart

### 1. Clone PL Agent

Clone this repo into a permanent location on your machine. This is used across all your projects — you only do this once.

```bash
git clone https://github.com/plagent-dev/pl-agent ~/Documents/Projects/PL_Agent
```

Store it wherever you like, but keep it separate from your project folders.

### 2. Add PL Agent to your MCP

PLAI and PMAI need access to the framework docs. Add it to your Claude Desktop MCP config.

**Important:** Don't edit the JSON manually if you're unsure. Open Claude Desktop, paste your full current MCP config JSON, and ask Claude to add the `pl-agent` entry. It will return the full updated file. This prevents accidentally breaking existing MCP servers.

The entry to add:

```json
{
  "pl-agent": {
    "command": "npx",
    "args": [
      "-y",
      "@modelcontextprotocol/server-filesystem",
      "/full/path/to/your/PL_Agent"
    ]
  }
}
```

Replace the path with wherever you cloned PL Agent. Restart Claude Desktop after saving.

### 3. Create your project folder

```bash
mkdir -p ~/Developer/Projects/2026/My-Project
```

### 4. Start PLAI

Open a new Claude Desktop chat and say:

> I am creating a new PL Agent project. Read `docs/PLAI_GUIDE.md` from the pl-agent MCP first. The project folder is at ~/Developer/Projects/2026/My-Project

PLAI will introduce itself and walk you through everything from here — creating the working directory, setting up the database, connecting MCP, cloning the showcase, and planning your first milestone. One step at a time.

---

## What's Inside

```
docs/                    Framework documentation
  PLAI_GUIDE.md          Start here — how PLAI leads projects
  PMAI_GUIDE.md          How PMAI writes milestone plans
  PROJECT_SETUP.md       Project structure, M00, Payload baseline
  DEPLOYMENT_GUIDE.md    Coolify + Hetzner + Cloudflare deployment
  AGENT_GUIDE.md         EngAI agents, skills, and hook specifications
  COMMUNICATION_RULES.md Handoff rules, STOP presentation, design loop
  GLOSSARY.md            Roles, terminology, workflow concepts
  MCP_SETUP.md           MCP filesystem server configuration
  WORKSTATION_SETUP.md   Portable setup for new machines
  PAYLOAD_SKILLS.md      Official Payload skills for EngAI
  SECURITY_BASELINE.md   Security checklist for Payload projects

templates/               Plan, kickoff, STOP, handoff, and review templates
changelog/               Framework version history
```

---

## How It Works

```
Developer: "I want to build X"
    ↓
PLAI: gathers context, writes direction brief
    ↓
PMAI: reads direction, writes milestone plan (plan.md + plan_state.json + kickoff-prompt.md)
    ↓
PLAI: reviews plan, approves or corrects
    ↓
Developer: opens Claude Code → /rename → /kickoff
    ↓
EngAI: executes checkpoints, stops at each gate for Developer approval
    ↓
Developer: approves each checkpoint, milestone ships
    ↓
PLAI: reviews handoff, writes direction for next milestone
    ↓
Repeat
```

---

## The AI Roles

| Role | Tool | Job |
|------|------|-----|
| **PLAI** (Project Lead AI) | Claude Desktop | Leads and reviews. Writes direction briefs. Reviews plans and STOP outputs. Maintains framework docs. |
| **PMAI** (Project Manager AI) | Claude Desktop | Plans milestones. Writes plan.md, plan_state.json, and kickoff-prompt.md. Applies PLAI corrections. |
| **EngAI** (Engineering AI) | Claude Code | Builds the code. Executes checkpoint plans. Stops at gates for approval. Commits and pushes. |
| **Developer** (You) | Everything | Final decision maker. Approves every STOP gate. Provides credentials. Deploys. The only human in the loop. |

---

## Project Folder Structure

After PLAI walks you through setup, your project folder looks like this:

```
My-Project/
  nxtpay-my-project/     Working directory (the real Payload CMS project)
  nxt-example/            Showcase (visual sandbox for building UI blocks)
  pay-demo/               Payload demo (read-only reference)
```

---

## Showcase Template

A static Next.js component showcase for building and previewing UI blocks before promoting them to your working directory.

**Template:** [github.com/plagent-dev/nxt-example-template](https://github.com/plagent-dev/nxt-example-template)

PLAI will guide you through cloning and setting it up during project setup.

---

## Requirements

- **Claude Desktop** with MCP support (for PLAI and PMAI)
- **Claude Code** (for EngAI)
- **Node.js** 20+ and a package manager (**pnpm** or **npm**)
- **PostgreSQL** (local for development)
- **Git** and a GitHub account

---

## Built With

PL Agent was developed and battle-tested building [replay.jp](https://replay.jp) — a Japanese premium domain portfolio site built with Payload CMS 3 and Next.js 16. Over 31 milestones shipped using this framework.

---

## License

MIT
