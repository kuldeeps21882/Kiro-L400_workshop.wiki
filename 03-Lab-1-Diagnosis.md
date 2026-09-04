# Lab 1 — Diagnosis, Repair, Regenerate

**20 minutes.** Work solo or in pairs.

You've inherited a feature that someone — or something — has been working on for a
while. Your job is to work out what went wrong, fix the cause rather than the
symptom, and prove your fix worked.

## Setup

```bash
cd Kiro-L400_workshop/lab1
npm ci
```

Open it in Kiro.

## Part 1 — Diagnose (6 min)

Read these four things, in this order. Don't change anything yet.

1. `.kiro/specs/feature.md` — the spec this was built from
2. `.kiro/steering/conventions.md` — the rules in force
3. `src/profiles/service.ts` — the implementation, **including the comments**
4. Then run: `npx jest`

Now answer, in your notes:

- **Which failure mode is this?** (infinite loop / incremental-patch trap / scope
  drift / hallucinated API / silent regression)
- **Reset or redirect?** Would you keep this code and steer, or discard and start over?
- **What caused it?** Look past the code. What made this outcome likely?
- **What would prevent a recurrence?**

## Part 2 — Repair the steering (3 min)

Fix `.kiro/steering/conventions.md`.

Read it carefully first — there is more wrong with it than length. When you're done,
every rule in the file should be one a developer could follow without having to
choose between two of them.

## Part 3 — Repair the spec (3 min)

Rewrite `.kiro/specs/feature.md` as a spec you'd actually accept:

```markdown
## Requirements

## Design Decisions

## Out of Scope

## Verification
```

Apply the four properties: **specific**, **bounded**, **verifiable**, **explicit
about decisions**.

## Part 4 — Regenerate (5 min)

```bash
rm src/profiles/service.ts
```

Yes — delete the whole file. If you decided this was a reset, reset.

Now ask Kiro to implement the feature from your repaired spec and steering. Then:

```bash
npx jest
```

## Part 5 — Compare (3 min)

- How does the regenerated implementation compare to what you deleted — length,
  clarity, test results?
- Did your tests pass? If not, **what disagrees with what?** Be precise about this
  one; it's the most interesting question in the lab.
- You changed no model, no settings, and no prompt technique. You changed the context.
  How much did that turn out to be worth?

## If you finish early

Tighten your spec further and regenerate a second time. Did the output change? What
does that tell you about the spec you wrote?
