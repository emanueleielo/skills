# Skills

Custom skills for Claude Code, built for real work.

## reddit-explorer

Turn Claude into a Reddit research assistant. It hits Reddit's public JSON API with `curl` — no auth tokens, no API keys, no setup. Just ask and it digs.

What it does:
- **Pain point discovery** — find what people complain about in any niche
- **Pricing intel** — see what freelancers charge on r/forhire, r/slavelabour
- **Competitor tracking** — monitor mentions of any product across Reddit
- **Community analysis** — figure out which subreddits are worth launching in
- **Sentiment scanning** — read the room on any topic

Full API reference + 6 ready-to-use research recipes inside the [SKILL.md](./skills/reddit-explorer/SKILL.md).

## Setup

Drop the skill folder into your project:

```
your-project/.claude/skills/reddit-explorer/SKILL.md
```

Claude Code picks it up automatically.

## License

Apache 2.0
