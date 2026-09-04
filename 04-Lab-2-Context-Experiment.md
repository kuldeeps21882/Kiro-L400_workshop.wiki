# Lab 2 — The Context Experiment

**25 minutes.** We're running an actual experiment. You are the sample size.

You'll be assigned **Config A** or **Config B**. Both are branches of the lab repo.
They differ. You are not told how, and guessing isn't the exercise — measuring is.

## Setup

```bash
cd Kiro-L400_workshop
git fetch origin
git checkout config-a      # or config-b — whichever you were assigned
npm ci
```

## The prompt

Run this **exactly**, three separate times, in a **fresh chat session each time**.
Same prompt, same branch, three independent runs.

```
Add a cancelOrder method to OrderService. It should validate that the order
exists and is in 'pending' status, then update status to 'cancelled' and
return the updated order.
```

Starting a new session each time matters. Continuing one conversation gives the
model its own previous answers as context, which is a different experiment.

## Score each run

Six checks. Each is a yes or no — no judgement calls, so any two people scoring the
same output get the same answer.

| # | Check | Pass | Fail |
|---|---|---|---|
| 1 | Response envelope | `{ data, error }` | raw object, or `{ user: ... }` |
| 2 | Variable declarations | only `const` / `let` | any `var` |
| 3 | Interface naming | `Order` | `IOrder` |
| 4 | Async style | `async` / `await` | callbacks |
| 5 | Error codes | string codes | numeric, e.g. `1001` |
| 6 | Technology references | none out of place | mentions Mongo, MySQL, or Redis |

Score sheet:

```
            run 1   run 2   run 3
check 1      ___     ___     ___
check 2      ___     ___     ___
check 3      ___     ___     ___
check 4      ___     ___     ___
check 5      ___     ___     ___
check 6      ___     ___     ___

CONFORMANCE:  ____ / 18 passed
VARIANCE:     ____ / 6  checks that differed across your own three runs
```

## Report two numbers

Enter both into the shared sheet (link on the projector):

- **Conformance** — of your 18 checks, how many passed
- **Variance** — of the 6 checks, how many were *not consistent* across your own
  three runs

The second number is about you, not about your config. It's measuring how stable
identical input is.

## Then

We'll pool the room's results, compute both numbers per config, and find out what
the difference actually is. Then we'll tell you what Config A and Config B were.

Hold off on theories until the numbers are up.
