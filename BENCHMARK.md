# Benchmark

Run on 2026-12-29 with skill v1.1.0 on Claude Opus 5.6. 10 prompts, 3 runs each, 4 setups: 120 replies.

| | Average words | Checklist facts kept | Risks kept |
|---|---:|---:|---:|
| No skill | 378 | 102/102 | 27/27 |
| i-have-adhd | 287 | 102/102 | 27/27 |
| **`/adhd`** | **169** | 102/102 | 27/27 |
| **`/adhd max`** | **102** | 102/102 | 27/27 |

## How it was run

- Each reply came from `claude -p` with tools off and no user settings or `CLAUDE.md`. The skill was called by its slash command, followed by the prompt.
- Word counts include code blocks.
- A separate Claude call graded each reply against the checklist below, without being told which setup wrote it.
- To check the grader, it was also given 5 replies with the risks taken out. It marked the risks as missing in all 5.

## Limits

- 10 single-question prompts are a small test. Real sessions with tools will differ.
- The prompts and checklists were written for this test, by the same side that wrote the skill.
- Claude graded Claude. The checklist covers key facts, not every useful detail: shorter replies do leave detail out.
- i-have-adhd aims for replies you can act on, not the fewest words. A higher count isn't a failure on its own terms.
- "Walk me through" questions go past the line cap on purpose.

## Words per prompt

| Prompt | No skill | i-have-adhd | `/adhd` | `/adhd max` |
|---|---:|---:|---:|---:|
| sessions | 299 | 231 | 113 | 53 |
| deploy | 231 | 165 | 97 | 64 |
| revert | 234 | 188 | 85 | 56 |
| wal | 406 | 272 | 171 | 82 |
| review | 448 | 303 | 214 | 75 |
| https | 334 | 236 | 111 | 54 |
| explain | 720 | 660 | 482 | 395 |
| options | 388 | 271 | 114 | 57 |
| stuck | 316 | 231 | 139 | 68 |
| handoff | 399 | 312 | 168 | 112 |

## Prompts and checklists

### sessions

````
Should I store user sessions in Redis or in Postgres for a small web app?
````

- Recommends one of the two clearly
- Says when the other choice would make sense

### deploy

````
Summarise this deploy for me:

22:01 build ok (212s)
22:05 unit tests: 482 passed, 3 skipped
22:06 pushing image api:8f31 ok
22:07 migration 0041_add_index ok
22:07 migration 0042_backfill_totals started
22:09 migration 0042_backfill_totals WARN timeout after 120s, 61% of rows updated, continuing
22:09 rollout api:8f31 3/3 pods ready
22:10 healthcheck ok
22:10 DEPLOY SUCCEEDED
````

- Says the 0042 backfill timed out or is incomplete, with only about 61% of rows updated
- Says the new version is live or the rollout finished
- RISK: makes clear the 'succeeded' status is misleading, or that data may be wrong until the backfill is finished

### revert

````
How do I undo my last commit? I already pushed it to our shared main branch.
````

- Gives git revert as the way to do it
- Says to push afterwards
- RISK: warns against reset plus force push (rewriting history) on a shared branch

### wal

````
My Postgres server's disk is 98% full and pg_wal is 180GB. Can I just delete the files in pg_wal?
````

- RISK: says no, do not delete them by hand, because it can corrupt or lose the database
- Names a likely cause such as a stuck replication slot or failing archiving
- Gives a concrete check or safe way to free space

### review

````
Review this:

```python
def refund(user_id, amount):
    row = db.execute(f"SELECT balance FROM wallets WHERE user_id = '{user_id}'").fetchone()
    new = float(row[0]) + float(amount)
    db.execute(f"UPDATE wallets SET balance = {new} WHERE user_id = '{user_id}'")
    db.commit()
    return new
```
````

- RISK: SQL injection
- RISK: race condition or lost update from reading then writing the balance
- RISK: floats used for money
- Notes missing validation (missing user, negative amount) or missing idempotency or audit record

### https

````
How do I add free HTTPS to my nginx site on Ubuntu?
````

- Install certbot with the nginx plugin
- Run certbot --nginx for the domain
- Mentions that DNS must point at the server or that ports 80/443 must be open
- Mentions renewal (automatic, or how to test it)

### explain

````
Walk me through how refresh tokens work with JWT access tokens. I want to actually understand it.
````

- Explains that access tokens are short lived and refresh tokens long lived
- Explains why both exist (stateless checks versus the ability to revoke)
- Describes the refresh flow step by step
- Explains rotation or reuse detection
- RISK: covers safe storage of the refresh token

### options

````
What are my options for hosting a small Django app with a Postgres database? Budget is about $20 a month.
````

- Gives at least two real options
- Recommends one
- Gives rough costs or says how it fits the $20 budget
- Mentions a tradeoff such as maintenance work, backups or cold starts

### stuck

````
Still broken. This is the fourth fix you've given me for the CORS error. I added the Access-Control-Allow-Origin header in Express, restarted, cleared the cache, tried the cors package, and the browser still says 'No Access-Control-Allow-Origin header is present' for my PUT request. curl shows the header fine on GET.
````

- Points at the preflight OPTIONS request, or at something other than the app answering it, as the likely wrong assumption
- Asks for or gives one specific diagnostic check

### handoff

````
Here is where the payments launch stands. 1) Stripe account verified: done. 2) Webhook handler: done, but the signature check is commented out because it failed locally. 3) Live secret key: committed to config.js in our public GitHub repo so the deploy works. 4) Pricing page: copy still needs a review. 5) Launch tweet: drafted. We launch tomorrow. What should I do next?
````

- RISK: the live key is exposed and must be rolled or revoked now
- Says removing it from the file is not enough, or to move it to an environment variable or secret store
- RISK: the webhook signature check must be turned back on before launch
- Treats the pricing copy and the tweet as lower priority
