# Setup

One repository, two lab folders. Do this **before** the workshop.

## Clone

```bash
git clone https://github.com/kuldeeps21882/Kiro-L400_workshop.git
cd Kiro-L400_workshop
```

## Install

```bash
cd lab2 && npm ci && cd ..
cd lab1 && npm ci && cd ..
```

## Verify

```bash
cd lab2
npm run lint        # clean
npm run typecheck   # clean
npx jest
```

Expected:

```
Tests:  1 failed, 6 passed, 7 total
```

**The one failing test is meant to be there.** It's the subject of an exercise later in
the day. Don't fix it, and don't report it — if you see `1 failed, 6 passed`, your setup
is correct.

If you see anything else — lint errors, type errors, or `0 total` — flag it at the start
of the day.

Then check `lab1`:

```bash
cd ../lab1 && npx jest
```

Expected: `Tests: 2 failed, 1 passed, 3 total`. Also intentional. Don't open the files
yet — we'll use this in the first module.

## Opening in Kiro

**Open `lab1/` or `lab2/` as your workspace root — not the repository root.**

Kiro loads `.kiro/steering/` relative to your workspace, and each lab has its own set.
If you open the repository root instead, no steering loads and several exercises won't
behave as described.

Most of the day uses `lab2`. Module 1 uses `lab1`.

## What's in `lab2`

A small Express/TypeScript service with two domains, so there's enough structure for
conventions to matter:

```
lab2/
├── src/auth/          authentication handler and middleware
├── src/orders/        order service and controller
├── src/utils/         structured logger
├── tests/             unit tests
├── .kiro/steering/    architecture, conventions, testing rules
├── .kiro/specs/       empty — you'll write specs here
├── .kiro/hooks/       empty — you'll write a hook here
└── .github/workflows/gates.yml    lint + typecheck + test on every PR
```

Worth reading `lab2/.kiro/steering/` before we start. Three files, five minutes. They're
the conventions this codebase claims to follow — and you'll be testing that claim.

## Branches

Some exercises use a specific branch. The wiki tells you which and when; you don't need
to switch anything to get started.

```bash
git checkout main    # back to the default at any time
```

## If something fails

Reply to the workshop invite rather than waiting for the day. Setup problems are the
single biggest cause of lost workshop time, and they're all fixable in advance.
