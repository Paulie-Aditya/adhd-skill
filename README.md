# adhd

**Short, skimmable Claude replies. No walls of text.**

A small skill for [Claude Code](https://claude.com/claude-code). Type `/adhd` and every reply for the rest of the session is written to be read in about 10 seconds.

## Install

In Claude Code:

```
/plugin marketplace add Paulie-Aditya/adhd-skill
/plugin install adhd@adhd-skill
```

Then type `/adhd`. Saying "tldr", "shorter" or "wall of text" can also trigger it.

## What changes

- **Answer first.** No intro, no repeating your question.
- **About 8 lines.** Ask for more when you want more.
- **Bullets with bold key words**, so you can scan.
- **Long material goes in a file**, with 3 bullets in the chat.
- **Risks, failures and decisions stay in**, and go first.

## Example

The same question, asked with and without the skill:

> Should I store user sessions in Redis or in Postgres for a small web app?

**Without:** 271 words, including a table schema. **With `/adhd`:** 109 words. This is the full reply:

> **Postgres**, assuming your app already uses it.
>
> - **Simplicity:** there's no extra service to run, pay for, or monitor.
> - **Speed:** an indexed session lookup is typically around a millisecond, plenty for a small app.
> - **Durability:** sessions survive restarts, while Redis can lose them depending on its config.
> - **Cleanup:** Postgres has no built-in expiry, so add an `expires_at` column, check it on every read, and delete old rows with a daily job.
> - **Security:** store a hash of the session token, not the raw token.
>
> **Switch to Redis** if session queries become a measurable load on your database, or you already run Redis for caching or queues.

That's one run of one question, not a benchmark. Your replies will vary.

## Keep it on all the time

The skill lasts for one session. To make it the default, add this to `~/.claude/CLAUDE.md`:

```markdown
# Reply style

Keep every reply short and skimmable:

- Answer first. No intro or recap.
- About 8 lines max, unless I ask for more.
- Bullets, one idea each, bold the key word.
- Long material goes in a file: give the path plus 3 bullets max.
- Never cut decisions I need to make, failures, or money/security risks. Put them first.
```

## Install without the plugin

It's one Markdown file. Copy it into your skills folder:

```
mkdir -p ~/.claude/skills/adhd
curl -fsSL https://raw.githubusercontent.com/Paulie-Aditya/adhd-skill/main/skills/adhd/SKILL.md -o ~/.claude/skills/adhd/SKILL.md
```

To change the rules, edit [`skills/adhd/SKILL.md`](skills/adhd/SKILL.md).

## Good to know

- **Instructions only.** No scripts, hooks, network calls or data collection.
- **Not medical advice.** It's a reply style, made for people who skim.
- **Want more structure?** [i-have-adhd](https://github.com/ayghri/i-have-adhd) is a separate, longer skill that also numbers steps and restates progress.

## License

[MIT](LICENSE)
