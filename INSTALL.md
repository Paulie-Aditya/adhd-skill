# Install

## As a plugin

In Claude Code:

```
/plugin marketplace add Paulie-Aditya/adhd-skill
/plugin install adhd@adhd-skill
```

Then type `/adhd`.

## Without the plugin

It's one Markdown file. Save [SKILL.md](https://github.com/Paulie-Aditya/adhd-skill/blob/main/skills/adhd/SKILL.md) as `~/.claude/skills/adhd/SKILL.md`.

## Keep it on all the time

The skill lasts for one session. To make short replies the default, add this to `~/.claude/CLAUDE.md`:

```markdown
# Reply style

Keep every reply short and skimmable:

- Answer first. No intro or recap.
- About 8 lines max, unless I ask for more.
- Bullets, one idea each, bold the key word.
- Long material goes in a file: give the path plus 3 bullets max.
- Never cut decisions I need to make, failures, or money/security risks. Put them first.
```
