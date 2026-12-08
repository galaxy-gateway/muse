# Project Context

This is a rust project using raw-http.


High-impact files (most imported, changes here affect many other files):
- src/app.rs (imported by 1 files)
- src/audio.rs (imported by 1 files)
- src/config.rs (imported by 1 files)
- src/event.rs (imported by 1 files)
- src/media.rs (imported by 1 files)
- src/model.rs (imported by 1 files)
- src/ui.rs (imported by 1 files)
- src/util.rs (imported by 1 files)

Read .codesight/wiki/index.md for orientation (WHERE things live). Then read actual source files before implementing. Wiki articles are navigation aids, not implementation guides.
Read .codesight/CODESIGHT.md for the complete AI context map including all routes, schema, components, libraries, config, middleware, and dependency graph.

## Issue coordination (people and agents)

People and several agents work issues across the galaxy-gateway org. Labels and assignees decide who works on what, so two workers do not pick up the same issue.

- `agent-ok`: a person marked this issue as fine for agents to work.
- `agent:in-progress`: an agent is working on this right now.
- `human`: only people work this issue; agents stay off it.
- `needs-info`: too vague to act on until open questions are answered.

Before you pick up, work on, or open a pull request for an issue, read and follow the full rules in the [galaxy-gateway-issue-labels skill](https://github.com/galaxy-gateway/agent-stuff/blob/main/shared/skills/galaxy-gateway-issue-labels/SKILL.md) in agent-stuff. That file is the only full copy, so it is always current. If you cannot open it, do not work the issue: triage only.
