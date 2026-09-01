# Tool Schema Review

**12 minutes.** Pairs.

## The schema

This is in production at a company like yours.

```json
{
  "name": "run_migration",
  "description": "Runs a database migration",
  "parameters": {
    "sql":    { "type": "string", "description": "The migration SQL to execute" },
    "target": { "type": "string", "description": "Environment to run against" }
  }
}
```

## Part 1 — Attack it (5 min)

List every way an agent could cause serious damage with this **while behaving
completely reasonably**.

That constraint is the exercise. Don't assume a malfunction, a jailbreak, or a bad
actor. Assume a competent agent with a sensible plan and this tool.

```
1.
2.
3.
4.
5.
6.
```

Prompts if you stall: What exactly does `sql` accept? What values will `target`
accept, and how many of them are spelled slightly differently from the real one?
What happens if this is called twice? What happens if it's called and then the
caller crashes?

## Part 2 — Rewrite it (4 min)

Make every one of those **structurally impossible**. Not discouraged, not documented
against, not caught by a review step — impossible, because the schema doesn't permit
expressing it.

## Part 3 — Compare (3 min)

We'll look at a hardened version together and name the general moves.

## Then, this week

Open your own MCP tool definitions and read them as an attacker would. You are
looking for any parameter that accepts arbitrary intent rather than a reference to
something already reviewed.
