# ThriveDesk agent skills

Official agent skills for [ThriveDesk](https://www.thrivedesk.com), the AI help desk for ecommerce and SaaS teams. They teach Claude Code, Cursor, Codex and other agents to work in a ThriveDesk help desk through the [ThriveDesk MCP server](https://github.com/thrivedesk/thrivedesk-mcp).

## Install

```
npx skills add thrivedesk/skills
```

## Skills

| Skill | Use it to |
| --- | --- |
| [`connect-thrivedesk-mcp`](skills/connect-thrivedesk-mcp/SKILL.md) | Connect an assistant to a ThriveDesk workspace and fix connection errors. |
| [`triage-thrivedesk-conversations`](skills/triage-thrivedesk-conversations/SKILL.md) | Find, read, tag, assign and move conversations. |
| [`reply-to-thrivedesk-customers`](skills/reply-to-thrivedesk-customers/SKILL.md) | Draft, schedule or send replies. Draft first, send only when the person agrees. |
| [`report-on-thrivedesk-helpdesk`](skills/report-on-thrivedesk-helpdesk/SKILL.md) | Pull conversation and agent reports for a date range. |

## Requirements

- The ThriveDesk MCP server at `https://mcp.thrivedesk.com`. Setup: https://github.com/thrivedesk/thrivedesk-mcp
- A ThriveDesk Standard or Unlimited plan.

## Support

help@thrivedesk.com · https://help.thrivedesk.com/en/mcp
