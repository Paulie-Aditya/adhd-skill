# adhd

**Short, skimmable Claude replies. No walls of text.**

A small skill for [Claude Code](https://claude.com/claude-code). Type `/adhd` and every reply for the rest of the session is written to be read in about 10 seconds. `/adhd max` goes even shorter.

## Install

In Claude Code:

```
/plugin marketplace add Paulie-Aditya/adhd-skill
/plugin install adhd@adhd-skill
```

## Use

| Type | Get |
|---|---|
| `/adhd` | About 8 lines per reply |
| `/adhd max` | 3 lines per reply |
| `adhd off` | Normal replies again |

It stays on for the whole session. Saying "tldr", "shorter" or "wall of text" can also trigger it.

## What changes

- **Answer first.** No intro, no repeating your question.
- **Bullets with bold key words**, so you can scan.
- **Numbered steps and progress**, like "Step 2 of 4 done".
- **One next step** at the end, if something is left for you.
- **Long material goes in a file**, with 3 bullets in the chat.
- **Risks, failures and decisions stay in**, and go first.
- **Goes longer when it should:** "walk me through" questions, and anything destructive.

## Does it drop anything important?

Not in our test: 10 prompts, 3 runs each, several with risks planted in them.

| | Average words | Risks kept |
|---|---:|---:|
| No skill | 378 | 27/27 |
| `/adhd` | 169 | 27/27 |
| `/adhd max` | 102 | 27/27 |

It's a small test, graded by Claude. Method, prompts and limits are in [BENCHMARK.md](BENCHMARK.md).

## Example

> How do I add free HTTPS to my nginx site on Ubuntu?

The full reply with `/adhd max` (the reply without the skill was 331 words):

> **Use Certbot** (free Let's Encrypt certificates, renews automatically). Swap in your domain:
>
> ```bash
> sudo apt update && sudo apt install -y certbot python3-certbot-nginx
> sudo certbot --nginx -d example.com -d www.example.com
> ```
>
> **First check:** DNS points to this server, ports 80 and 443 are open, and `server_name` in your nginx config matches the domain.
> **Then test renewal:** `sudo certbot renew --dry-run`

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
- **Want more structure?** [i-have-adhd](https://github.com/ayghri/i-have-adhd) is a separate, longer skill with more rules, including time estimates.

## License

[MIT](LICENSE)
