# Setup

Two repositories. Clone both now.

## Lab repository

```bash
git clone https://github.com/kuldeeps21882/kiro-l400-labs.git
cd kiro-l400-labs
npm ci
```

Verify:

```bash
npm run lint        # clean
npm run typecheck   # clean
npx jest
```

Expected test result:

```
Tests:  1 failed, 6 passed, 7 total
```

**The one failing test is meant to be there.** It's the subject of an exercise later
in the day. Don't fix it, and don't report it — if you see `1 failed, 6 passed`,
your setup is correct.

If you see anything else — lint errors, type errors, or `0 total` — flag it at the
start of the day.

## Lab 1 repository

```bash
git clone https://github.com/kuldeeps21882/kiro-l400-lab1.git
```

Don't open it yet. We'll use it in the first module.

## What's in the lab repository

A small Express/TypeScript service with two domains, so there's enough structure
for conventions to matter:

```
src/auth/         authentication handler and middleware
src/orders/       order service and controller
src/utils/        structured logger
tests/            unit tests
.kiro/steering/   architecture, conventions, testing rules
.kiro/specs/      empty — you'll write specs here
.kiro/hooks/      empty — you'll write a hook here
.github/workflows/gates.yml    lint + typecheck + test on every PR
```

Worth reading `.kiro/steering/` before we start. Three files, five minutes. They're
the conventions this codebase claims to follow, and you'll be testing that claim.

## Opening in Kiro

Open the `kiro-l400-labs` folder as your workspace so Kiro picks up `.kiro/steering/`
automatically. If steering isn't loading, you've probably opened a parent or child
directory instead of the repo root.
