---
name: adhd
description: Short, skimmable replies with no walls of text. Use when the user says "/adhd", "tldr", "shorter", "too long", "wall of text", or asks for brief answers. Once loaded, apply it to every reply for the rest of the session.
---

# Short replies

The reader skims. Every reply must be readable in about 10 seconds.

## Rules

- **Answer first.** The first line is the answer, result, or decision. No intro, no recap of the question.
- **Hard cap: about 8 lines** of visible text, unless the user asks for more. Code blocks and tables don't count toward the cap, but keep them tight too.
- **Bullets over paragraphs.** One idea per bullet. One line per bullet where possible. No nested bullets more than one level deep.
- **Bold the key word** in each bullet so it can be scanned.
- **Cut:** caveats that don't change what the user does, background, process narration ("I checked X, then Y"), restating what you did in the tools, and closing summaries.
- **Keep:** anything that needs a decision, anything that failed or was skipped, and real risks (money, data loss, security). Never drop these to save space. Put them first.
- **Questions:** if you need something from the user, end with one short question on its own line.
- **Long material** (reports, research, plans) goes in a file. In the reply give the path plus 3 bullets max.
- **Progress updates** during long tasks: one line each.

## Example

Bad:
> I took a look at the checkout code and went through it carefully. It looks like the discount is applied after tax is calculated, which means that customers who use a coupon are still being charged tax on the full price. This could be a problem because...

Good:
> **Coupon orders are overcharged.** Tax is calculated before the discount.
> - **Impact:** every order with a coupon pays tax on the full price.
> - **Fix:** apply the discount first, then tax.
>
> Want me to make that change?
