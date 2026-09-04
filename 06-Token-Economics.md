# Token Economics

Reference page for the cost segment. Nothing to run — this is here so you can come
back to it.

## The ratio

For tool-heavy agentic work, input tokens outnumber output tokens by roughly **three
orders of magnitude**. A session with ten tool calls might generate 500 output tokens
while consuming around 800,000 input tokens — because every call resends the system
prompt, all your tool schemas, and the whole conversation so far.

Two consequences:

**Always-on context is paid per turn, not per session.**

```
Your always-on steering (from the audit):    ______ tokens
× every turn of a 20-turn session
= ______ tokens spent before the agent reads one line of your code
```

**History grows quadratically.** Turn 20 carries turns 1–19 with it. Cumulative
input scales with n², not n. Most people budget as though it were linear.

## Why stability beats brevity

Cached input bills at roughly **a tenth** of standard input, so you break even after
a single reuse and everything after that is around 90% off. A 2026 cross-provider
evaluation measured **41–80% cost reduction** on long-horizon agentic tasks, plus
13–31% faster time-to-first-token.

The catch is that caching depends on the *prefix* being unchanged. Anything volatile
near the front invalidates the cache for everything after it.

```
CACHE-FRIENDLY                        CACHE-HOSTILE
stable prefix, volatile tail          volatile content near the front

  system prompt        ┐              timestamps inside steering files
  tool schemas         ├─ frozen      a changelog at the top of a rules file
  steering / rules     ┘              run IDs, ticket numbers, "today's date"
  ──────────────────────
  task content         ┐
  file contents        ├─ volatile
  conversation         ┘
```

**So a one-line edit near the front of your context can cost more than a
thousand-line addition at the end.** Position matters more than size, and almost
everyone optimises for size.

This is why the steering audit asked when you last edited each file. Rules should be
boring. Boring is a cost property, not just a hygiene one.

## The governance paradox

Worth naming plainly: steering files, specs in context, reviewer agents with the spec
loaded — everything that makes agentic development reliable is always-on context.
**The machinery that makes this safe is the machinery that makes it expensive.**

The answer is not less governance. It is *stable, audited* governance:

| Cheap | Expensive |
|---|---|
| Correct, small, unchanged for months — cached on every request | Edited weekly, contains a changelog, sits at the front |

Same content. Completely different economics.

## The metric that matters

**Cost per token is not your metric. Cost per merged PR is.**

They point in opposite directions more often than you would expect. A cheaper model
that needs three iterations and a rework cycle costs more per merged PR than an
expensive one that lands first time.

Which is why rework rate is on your baseline card — that is the denominator.
Optimising the numerator alone is how teams save money on tokens and lose it on
delivery.

## Levers, in rough order of impact

| Lever | What it does |
|---|---|
| **Prefix stability** | Keep the invariant part invariant. Biggest single win. |
| **Steering hygiene** | Delete what doesn't change behaviour. It's multiplied by turn count. |
| **Reasoning effort** | `low` → `max`. Lower levels use fewer credits. Pin per model in workspace settings — see [Copy-Paste Reference](13-Copy-Paste-Reference). |
| **Tool inventory** | Every tool schema is in context every turn, called or not. |
| **Bounded tool output** | An unbounded response enters history and is re-sent on every later turn. |
| **On-demand over always-loaded** | Skills and Powers load on demand; MCP servers are always loaded. |
| **`.kiroignore`** | Keeps build output, fixtures, and generated code out of candidate context. |
| **Model / effort matched to task** | Don't use maximum reasoning for a rename. |

## Compaction

When a session approaches the context limit, Kiro summarises older history so the
session can continue. It preserves your goals, decisions, modified file paths,
constraints, and next steps; it compresses tool-call detail, intermediate reasoning,
and resolved errors.

Two things to know:

- **It is lossy and one-way.** You cannot recover the full history within that
  session. Export first if you need it.
- **A constraint typed into chat is transient. A constraint in a spec or steering
  file survives compaction by design.** If the agent "forgets" something important,
  the real question is why that thing only ever existed in the chat.

There is a **context usage meter** in every surface — IDE, CLI, Web, Mobile. It is
free, live, and almost nobody looks at it.

## On prices

We deliberately aren't putting price figures on slides. The billing model changed
materially inside a year — the older "spec request vs. vibe request" model is gone,
replaced by fractional credits — and you'll still find the old model quoted all over
the internet.

Structure transfers; price points rot. For current numbers, go to the source:

- Pricing — https://kiro.dev/pricing/
- Billing and credits — https://kiro.dev/docs/billing/
- Reasoning effort — https://kiro.dev/docs/models/effort/
- Compaction — https://kiro.dev/docs/compaction/

For what it costs *you*, use items 6 and 7 on your [Baseline Card](07-Baseline-Card)
and compare at the 30-day check-in. That number is worth more than any figure we
could quote at you.
