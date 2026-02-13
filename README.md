# Claude Code Skills

A collection of skills for [Claude Code](https://docs.anthropic.com/en/docs/claude-code).

## What are Skills?

Skills are folders of instructions and resources that Claude loads dynamically to improve performance on specialized tasks. Each skill is a self-contained folder with a `SKILL.md` file that defines what the skill does and how to use it.

Learn more about the skill format in the [official spec](https://github.com/anthropics/skills/blob/main/spec/agent-skills-spec.md).

## Available Skills

| Skill | Description |
|-------|-------------|
| [reddit-explorer](./skills/reddit-explorer/) | Reddit market research via curl. Explores subreddits, searches posts/comments, analyzes competitors, pricing, sentiment, and user pain points. No authentication required. |

## Installation

### Claude Code

Add this repo as a skill source:

```bash
claude skill add --from github:emanueleielo/skills/skills/reddit-explorer
```

Or manually copy `skills/reddit-explorer/SKILL.md` into your project's `.claude/skills/reddit-explorer/` directory.

### Manual Setup

1. Clone this repo or download the skill folder
2. Copy it into your project:
   ```
   your-project/
   └── .claude/
       └── skills/
           └── reddit-explorer/
               └── SKILL.md
   ```
3. Claude Code will automatically detect and use the skill

## Creating Your Own Skills

A minimal skill is just a folder with a `SKILL.md` file:

```yaml
---
name: my-skill
description: What this skill does and when to use it
---

# My Skill

Instructions for Claude go here...
```

See the [skill template](https://github.com/anthropics/skills/tree/main/template) for a complete starting point.

## License

Apache 2.0 - see [LICENSE](./LICENSE) for details.
