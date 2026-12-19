# AI Dev Team

A small, token-efficient team of AI agents for [Claude Code](https://code.claude.com). Clone it, describe your idea, and build it one tested slice at a time.

## Quick start

You need [Git](https://git-scm.com) and Claude Code.

1. Click **Use this template** on GitHub to create your own repository.
2. Clone it and start Claude:

```bash
git clone https://github.com/<your-username>/AI-Dev-Team.git
cd AI-Dev-Team
claude
```

3. Type `/start`.

If you named your repository something else, use that name instead of `AI-Dev-Team`.

## Commands

| Command | What it does |
|---|---|
| `/start` | Resumes where you left off, or asks 3 questions for a new project |
| `/idea` | Writes a one-page plan in `docs/SPEC.md` and waits for your approval |
| `/build` | Builds the next slice, tests it, reviews it and commits |
| `/ship` | Full pre-launch audit and readiness report |

## Agents

| Agent | Model | Job |
|---|---|---|
| `idea-architect` | Haiku | Turns rough ideas into a roadmap |
| `team-builder` | Haiku | Creates extra specialists when your project needs them |
| `engineer` | Sonnet | Builds one slice with tests |
| `ui-ux-designer` | Sonnet | Accessible, responsive interfaces |
| `qa-security-reviewer` | Haiku | Read-only audit for bugs and leaked secrets |

If a newly created agent doesn't show up, restart Claude Code.

## Saving tokens on the Pro plan

- Run `/clear` after each milestone. `docs/HANDOFF.md` keeps your place.
- Keep slices small.
- Check usage with `/usage`.
- Disconnect MCP servers you aren't using with `/mcp`.
- Do tiny edits in the main chat instead of spawning agents.

## Safety

`.claude/settings.json` blocks reading `.env` files and some destructive commands, and asks before pushing or deleting. These rules match command patterns, so they are a guardrail and not a sandbox. Read what you approve.

## License

[MIT](LICENSE)
