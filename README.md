# Agent Skills

A collection of skills and commands for AI coding agents — [Claude Code](https://docs.anthropic.com/en/docs/claude-code), Cursor, Windsurf, and other [Agent Skills](https://agentskills.io/)-compatible tools.

## Skills

| Skill | Description |
|-------|-------------|
| [justify-changes](skills/justify-changes/) | Self-critical analysis of code decisions — enforces honest justification of architectural and implementation choices, rejected alternatives, and weakness identification |

## Commands

| Command | Description |
|---------|-------------|
| [/justify](commands/justify.md) | Deep self-critical justification of all code changes in the current branch |
| [/sync](commands/sync.md) | Synchronize current branch with master, with conflict resolution |
| [/wil](commands/wil.md) | "What I Learned" — extract lessons from the current session into project memory |

## Installation

### Claude Code

Install a specific skill:

```bash
npx skills add slayer/agent-skills
```

Or manually — copy the skill directory into `~/.claude/skills/` and the command files into `~/.claude/commands/`.

### Other agents

Each skill follows the [Agent Skills](https://agentskills.io/) format: a `SKILL.md` file with YAML frontmatter (`name`, `description`) and markdown instructions. Commands are standalone markdown files that can be adapted to your agent's command format.

## Structure

```
skills/
  justify-changes/
    SKILL.md          # Skill definition (loaded by agents on demand)
commands/
  justify.md          # /justify command
  sync.md             # /sync command
  wil.md              # /wil command
```

## License

MIT
