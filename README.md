# adhd

**Short, skimmable Claude replies. No walls of text.**

A small skill for Claude Code. Type `/adhd` and every reply for the rest of the session is written to be read in about 10 seconds. `/adhd max` goes even shorter.

**[Get it in Claude's plugin directory](https://claude.ai/customize/plugins/id/50283072-36e7-4786-917e-514b1f54ff8e%40anthropic-plugin-directory?via=directory)** or see [other ways to install](https://github.com/Paulie-Aditya/adhd-skill/blob/docs/INSTALL.md).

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

It's a small test, graded by Claude. See the [method, prompts and limits](https://github.com/Paulie-Aditya/adhd-skill/blob/docs/BENCHMARK.md).

## Example

**Question:** How should I price a small SaaS tool for freelancers?

The reply without the skill was 408 words. This is the full reply with `/adhd max`:

> **Charge one flat plan at about $15/month**, or $150/year, with a 14-day free trial and no free tier.
> - **Adjust:** go to $25+ if it saves billable hours or helps them get paid; raise the price for new signups if almost nobody objects.
>
> What does your tool do?

## Good to know

- **Instructions only.** The skill is one Markdown file. It runs nothing, sends nothing and collects nothing.
- **Not medical advice.** It's a reply style, made for people who skim.
- **Want more structure?** [i-have-adhd](https://github.com/ayghri/i-have-adhd) is a separate, longer skill with more rules, including time estimates.

## License

[MIT](LICENSE)
