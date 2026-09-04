# Deep Lab — Full SDD Cycle

**45 minutes. Uninterrupted.** No lecture, no demos. Solo or pairs.

## Pick a track

**Track A — your own repo and your own backlog item.** The default.

**Track B — the lab repo with a pre-scoped item.** Use this if your repo won't
build, you can't reach it, or you don't have a suitable item. It is a completely
normal choice and several people take it every time. The point of the lab is the
cycle, and the cycle is identical.

### Track B items — pick one

Against `kiro-l400-labs` on `main`:

| # | Item | Type |
|---|---|---|
| **B1** | Orders may only be cancelled from `pending`. Add the state machine and reject invalid transitions with a 409. | Feature |
| **B2** | `getOrderSummary` returns a total that ignores quantity when `unitPrice` is zero. Reproduce it, root-cause it, fix it. | Bug |
| **B3** | `loginHandler` mixes validation, authentication, and response shaping. Extract validation without changing behaviour. | Refactor |
| **B4** | Add pagination to `getOrdersByCustomer`, with a documented default and maximum page size. | Feature |

## The cycle

### 0–5 · Pick
One item. Small enough to finish. If you're torn between two, take the smaller one.

### 5–15 · Spec
Write `.kiro/specs/<your-item>.md`:

```markdown
## Requirements
(for a bug: ## Root Cause — what's actually broken, and why)

## Design Decisions

## Out of Scope

## Verification
```

**Out of Scope** is the section everyone skips. Don't. It's the one that prevents
the agent solving three adjacent problems you didn't ask about.

### 15–35 · Implement
Feed the spec to Kiro. Generate. Run your gates.

- Output drifting? → redirect, or reset — and if you reset, **harvest anything
  useful into the spec first**
- Gates failing? → paste the error and let Kiro self-correct
- Stuck twice on the same thing? → stop patching. Re-read your spec. The gap is
  usually there.

### 35–43 · Verify
Run the tests your spec asked for.

Then do one more thing: **generate the whole implementation again from the same
spec, in a fresh session.** Compare the two.

How much did it vary? That's a direct measurement of how tightly your spec
constrains the outcome — the same variance number from this morning, applied to
your own work.

### 43–45 · Note
Write down one thing that was missing from your spec. You'll have found at least one.

### Throughout · watch the context meter

Keep half an eye on the context usage meter in the chat panel:

- Roughly what percentage were you at when you finished?
- **Did compaction fire?** If so, did anything change in the agent's behaviour
  afterwards — did it lose a constraint you'd set earlier?

We'll ask about this in the wrap-up poll. See [Token Economics](06-Token-Economics)
for why it matters.

## What success looks like

A spec, an implementation attempt, and one concrete thing you'd do differently.
Tests passing is a bonus, not the bar.
