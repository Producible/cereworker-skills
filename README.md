# CereWorker Skill Registry

Reusable skill files for [CereWorker](https://github.com/Producible/CereWorker) — a dual-LLM autonomous agent.

## What are skills?

Skills are `SKILL.md` files that teach CereWorker how to use specific tools, APIs, and workflows. When CereWorker encounters an unfamiliar task, it searches this registry for a matching skill before researching from scratch.

## Available Skills

| Skill | Description |
|-------|-------------|
| [git](skills/git/SKILL.md) | Git version control operations |
| [github](skills/github/SKILL.md) | GitHub operations via `gh` CLI |
| [docker](skills/docker/SKILL.md) | Docker container management |
| [http-api](skills/http-api/SKILL.md) | HTTP API calls via httpFetch |
| [twitter-x](skills/twitter-x/SKILL.md) | Post tweets and read timeline via X API v2 |
| [web-research](skills/web-research/SKILL.md) | Web research via webSearch |
| [cron-task](skills/cron-task/SKILL.md) | Best practices for recurring autonomous tasks |

## How CereWorker discovers skills

1. Checks locally installed skills in `~/.cereworker/skills/`
2. Searches this registry via GitHub API
3. Downloads matching skills and caches them locally

## SKILL.md format

```markdown
---
name: my-skill
description: "One-line description of what this skill does."
metadata:
  cereworker:
    emoji: "\U0001F527"
    requires:
      bins: ["tool-name"]
      tools: ["httpFetch"]
    install:
      - kind: brew
        formula: tool-name
        bins: ["tool-name"]
---

# Skill Name

Instructions for CereWorker on how to use this tool/API.

## Common Commands

\```bash
example-command --flag value
\```
```

### Fields

- **name**: Unique skill identifier
- **description**: One-line summary (used for matching)
- **metadata.cereworker.requires.bins**: CLI tools that must be installed
- **metadata.cereworker.requires.tools**: CereWorker tools that must be available
- **metadata.cereworker.install**: Auto-install instructions (brew, apt, etc.)

## Contributing

1. Create `skills/<name>/SKILL.md` following the format above
2. Test the skill by placing it in `~/.cereworker/skills/<name>/SKILL.md` and running CereWorker
3. Submit a PR

Skills should be concise, practical, and focused on a single tool or workflow.
