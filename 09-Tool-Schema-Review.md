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

## Part 4 — Now cost it (4 min)

Everything so far was the safety argument. There's a cost argument that points the
same way.

Three things to know:

1. **Every tool schema is in context on every turn.** Thirty MCP tools you never call
   are a fixed tax on every request — not per use, per turn.
2. **Tool output enters history.** A tool returning 4,000 lines of JSON puts 4,000
   lines into conversation history, re-sent on every subsequent turn.
3. **Always-loaded vs. on-demand.** MCP servers are always loaded. Skills and Powers
   load on demand. Same capability, different economics.

Now answer for your redesign:

```
Which of your tools are always loaded?          ______________________
What's the largest response any of them
can return?                                     ______________________
```

Two rules worth taking home:

- **Prefer on-demand over always-loaded** where the capability supports it
- **Bound tool output.** Pagination and result limits are cost controls, not just
  ergonomics

## Then, this week

Open your own MCP tool definitions and read them twice — once as an attacker, once as
someone paying the bill. You're looking for two things: any parameter that accepts
arbitrary intent rather than a reference to something already reviewed, and any tool
that's always loaded but rarely called.
