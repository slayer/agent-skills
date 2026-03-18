# Agent Skills

A collection of skills and commands for AI coding agents — [Claude Code](https://docs.anthropic.com/en/docs/claude-code), Cursor, Windsurf, and other [Agent Skills](https://agentskills.io/)-compatible tools.

## Skills

| Skill | Description |
|-------|-------------|
| [justify-changes](skills/justify-changes/) | Self-critical analysis of code decisions — enforces honest justification of architectural and implementation choices, rejected alternatives, and weakness identification |

## Commands

### [/justify](commands/justify.md)

Deep self-critical justification of all code changes in the current branch or working tree. Spawns one or more subagents that treat the code as if written by someone else — no defensiveness. For each significant decision, produces: what was done, why, alternatives not taken, honest assessment, and confidence level. Pairs well with the `justify-changes` skill.

### [/sync](commands/sync.md)

Synchronize the current branch with master by fetching and merging `origin/master`. Handles uncommitted changes (stash/commit/abort), detects merge conflicts, and walks through resolution for each conflicted file — analyzing both sides and proposing or asking for guidance.

### [/wil](commands/wil.md)

"What I Learned" — analyzes the current conversation to extract non-obvious lessons: debugging insights, architectural decisions, gotchas, and best practices. Evaluates each for relevance and novelty, then proposes additions to `CLAUDE.md` or project memory (`.claude/rules/`).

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
