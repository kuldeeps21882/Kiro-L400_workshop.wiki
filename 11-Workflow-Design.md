# Workflow Design

**15 minutes.** Pairs. Paper or whiteboard — no IDE needed.

## Step 1 — Pick a real workflow (3 min)

Something your team actually does:

- PR review pipeline — lint, security scan, logic review, approval
- Bug fix — diagnose, spec, implement, test, document
- Migration — analyse, plan, execute, validate, rollback test
- Release — changelog, version, build, test, deploy, notify

## Step 2 — Design it (8 min)

```
□ Which pattern?
    fan-out/fan-in · pipeline · reviewer-implementer · specialist router

□ Name each agent role

□ Tools per agent — minimum viable. What does each one NOT get?

□ Mark human checkpoints with ⚠️ — before anything irreversible

□ Which of the three observability levels would you log, and why?
    decisions · tool calls · context

□ Where could attacker-influenced content enter this pipeline?
```

That last line is from the previous exercise. It belongs in every workflow design
you do from now on.

## Step 3 — Pitch it (4 min)

60 seconds. Two pairs present. The room's job is to find the missing human checkpoint.

## Questions you'll be asked

- If agent B produces wrong output, how does agent C know?
- This fails at 2am. What do you read first?
- Could this be two agents instead of five?
- Which agent in this pipeline reads untrusted input?
