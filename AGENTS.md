# AGENTS.md

Instructions for AI coding agents that work with this repository.

## What this repository is

Agent skills for ThriveDesk. Each skill is a folder under `skills/` with one `SKILL.md`. There is no code to build or run. The skills use the ThriveDesk MCP server at `https://mcp.thrivedesk.com`; its config and Agent Plugin manifest are in https://github.com/thrivedesk/thrivedesk-mcp.

## Rules for agents that use these skills

- Never ask the person for their ThriveDesk password or an API key for the MCP server.
- Grant and use the least access the task needs.
- Draft first. Send a reply to a customer only when the person agrees. Replies, live chat replies and forwards reach the customer at once; notes and drafts do not.

## Editing this repository

- Each `SKILL.md` needs `name` and `description` frontmatter, and `name` must match its folder.
- The skills are copies. Their source is the ThriveDesk website, which serves them at https://www.thrivedesk.com/.well-known/agent-skills/index.json. Change both copies together.
- Add each new skill to the table in `README.md`.
