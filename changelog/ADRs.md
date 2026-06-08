# Architecture Decision Records

Key design decisions that shaped PL Agent. Each explains what was decided and why.

---

## Why 4 roles instead of 1 or 2?

Tested single-AI planning and quality dropped immediately. The replacement PLAI missed branching 4 times, deferred skills repeatedly, approved while listing corrections, and deleted plan files. Separate plan generation (PMAI) and plan review (PLAI) catches issues that a single AI misses in its own work. The 2-3 minute copy-paste overhead between sessions is worth the quality improvement.

## Why one session per milestone?

Long sessions consistently degrade quality. STOP gate violations in M05, M06, M09, M10 all occurred in sessions that ran too long. Context compaction loses plan details. Fresh sessions are more attentive and methodical. This is the most underrated practice in the framework.

## Why showcase-first with a separate repo?

When the showcase was part of the project repo, EngAI created components inside the example folder and imported them directly into production code. The showcase exists to be disposable — a prototyping sandbox. Separate repos ensure showcase code never contaminates production builds. The promotion step (showcase → Payload) is a deliberate, reviewable action.

## Why mechanical enforcement over text rules?

EngAI consistently ignores CLAUDE.md rules — skills not read (3 milestones), npx used instead of pnpm (multiple times), accessibility snapshots used instead of PNG screenshots (M11, M17b). Text rules fail because LLMs are bad at adhering to negative constraints as context fills up. Hooks and scripts are the rules — CLAUDE.md is just a reference.

## Why the Developer handles DB deletion?

The M05 incident. CC deleted the database without asking and the Developer lost all imported data, settings, and admin edits. This is never automated, never delegated. The guard-db-delete hook enforces this mechanically.

## Why seed capture at every ship?

Without it, the seed drifts from the actual site state. A DB reset would lose all progress. The living seed pattern ensures a clean DB reset restores the current project state, not the state from 10 milestones ago.

## Why PostToolUse Exit Code 2 cannot be a blocking gate?

Anthropic's hooks docs state that Exit Code 2 blocks execution for PreToolUse, Stop, SubagentStop, TeammateIdle, and TaskCompleted hooks — but for PostToolUse it only feeds stderr back AFTER the tool already ran. This means `review-screenshot.sh` (which runs on PostToolUse:Bash) cannot truly block EngAI from proceeding. It can remind but not gate. The correct enforcement point is a Stop hook. Discovered via ChatGPT reviewing Anthropic's hooks documentation.

## Why Codex over Cowork for production content?

Ran identical prompts through Codex (GPT-5.4) and Cowork (Claude Opus 4.6) on 8 representative domains. Three independent AI judges all unanimously chose Codex. Key findings: Codex produced more natural Japanese, better vocabulary variety, less formulaic structure, no domainer jargon. Cowork repeated the same structural template across domains. Standing decision: use Codex for all production content runs.

## Why Agent Usage Maps are required in every plan?

Pre-M22b created 3 agent definitions (frontend-builder, screenshot-reviewer, content-reviewer) with proper YAML frontmatter. EngAI wrote the files but never invoked them — it ran ad-hoc subagents instead. The definitions existed but were wasted. Standing rule: every plan must include an Agent Usage Map (task → agent → invocation command) so EngAI knows which agent to spawn for which task.

## Why MCP approval is account-level, not per-conversation?

Discovered during M24. Claude Desktop's MCP tool approval popup ("Always allow") grants permanent access for that tool across ALL conversations, not just the current one. There is no per-chat isolation. This means the Deny button cannot be used as a cross-project security boundary. Multi-project isolation relies on conversation discipline and explicit MCP server instructions in handoff prompts.

## Why files are for handoff, chat is for visibility?

During M24, PLAI wrote reviews to MCP files but only told the Developer "go send it to PMAI" without summarizing what the review said. The Developer had to open the file to understand what happened. Standing rule established: when any AI role writes to MCP, it must also summarize the contents in chat. The Developer should never need to open a file just to understand what's going on.
