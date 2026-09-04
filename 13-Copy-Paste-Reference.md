# Copy-Paste Reference

Everything you'll type today, in one page. Keep this tab open.

## Spec template

```markdown
## Requirements
- [Specific, testable statement]
- [One per line]

## Design Decisions
- [Which library, which file, which pattern — decided here, not by the agent]

## Out of Scope
- [What this does NOT include]
- [What is explicitly excluded]
- [What is a separate task]

## Verification
- [How requirement 1 is tested]
- [Pass/fail criteria]
```

## Bug spec template

```markdown
## Root Cause
- Reproduction: [exact steps]
- Actual behaviour: [what happens]
- Expected behaviour: [what should happen]
- Root cause: [the actual defect, not the symptom]

## Fix Approach
- [The change, and where]

## Out of Scope
- [What must NOT change]

## Verification
- Regression test that fails without the fix and passes with it
```

## The three-prompt debugging sequence

Prompt 1 — diagnose only:

```
Analyze the failing test "<test name>" in <path>. Do NOT change any code yet. Tell me:
1. What does the test expect?
2. What is actually happening?
3. What is your root cause hypothesis, and which function is responsible?
```

Prompt 2 — spec the fix:

```
Based on your diagnosis, write a fix spec. Include:
- The exact change needed and where
- A regression test that would fail without the fix
- What must NOT change, to prevent regressions
```

Prompt 3 — implement:

```
Implement the fix according to the spec you just wrote.
```

The "do NOT change any code yet" in prompt 1 is doing real work. Without it you get
a fix and no diagnosis, and you learn nothing about the cause.

## Implement-from-spec prompt

```
Implement <feature> according to the spec in .kiro/specs/<file>.md.
Create the implementation and its tests.
```

## Hook template

`.kiro/hooks/<name>.md`

```markdown
# <Hook name>

## Trigger
On: pre-commit
When: branch name matches `fix/*` or `bugfix/*`

## Command Check
- Run: `git diff --cached --name-only | grep -q '\.test\.'`
- If no test files staged → BLOCK

## Agent Check
- Does at least one new test specifically reproduce the bug being fixed?
- Does the test name describe the bug scenario, not just "test fix"?
- If either fails → add an inline comment explaining what is missing

## On Block
Message: "Bug fix branches must include a regression test that reproduces the
original bug. Add a test that FAILS without your fix and passes WITH it."
```

## Commands

```bash
# Lab repo gates
npm run lint
npm run typecheck
npm run build
npm test
npx jest <pattern>          # single file or pattern

# Steering audit — see the dedicated section below (it also reports last-edited)

# Branch switching for the labs
git fetch origin
git checkout config-a          # or config-b — Lab 2
git checkout lab-injection     # Lab 3
git checkout main              # back to normal

# Reset a lab if you want a clean run
git checkout -- .
git clean -fd
```

## CI gates — copy into your own repo

`.github/workflows/gates.yml`

```yaml
name: gates
on: [pull_request]
jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20', cache: 'npm' }
      - run: npm ci
      - run: npm run lint
      - run: npm run typecheck
      - run: npm test
```

## Reasoning effort defaults

Lower effort uses fewer credits; higher effort spends more tokens on deeper analysis.
Set it per model so you don't have to think about it every session.

`.kiro/settings/cli.json` — commit this to your repo and it applies to everyone
working in it:

```json
{
  "chat.modelDefaults": {
    "claude-sonnet-4.6": { "output_config": { "effort": "medium" } },
    "claude-opus-4.7":   { "output_config": { "effort": "max" } }
  }
}
```

Precedence: session override (`/effort`) → workspace defaults → user defaults →
built-in.

Adjacent controls:

```json
{
  "chat.modelDefaults": {
    "claude-sonnet-4.6": {
      "thinking": { "type": "disabled" },
      "max_tokens": 32000
    }
  }
}
```

Bump effort up when answers are shallow or edge cases are being missed. Bump down for
quick lookups. Use `max` for security review and hard debugging.

## Steering audit — size and stability

```bash
find .kiro/steering -name '*.md' | while read f; do
  w=$(wc -w < "$f")
  printf "%6d tokens (~)  %s  last edited %s\n" $((w * 4 / 3)) "$f" \
    "$(git log -1 --format=%cs -- "$f" 2>/dev/null || echo 'untracked')"
done | sort -rn
echo "-----"
echo "TOTAL always-on: ~$(cat .kiro/steering/*.md | wc -w | awk '{print int($1*4/3)}') tokens"
```

Two columns matter: **size**, because it's multiplied by every turn, and **stability**,
because edits near the front of your context invalidate the cache for everything after.

## Steering directory pattern

```
.kiro/steering/
├── architecture.md      system design, service boundaries, API contracts
├── conventions.md       naming, style, error handling, git
├── testing.md           strategy, coverage requirements
└── security.md          auth patterns, data handling rules
```

Keep rules here. Keep reference material in RAG. Don't mix them — a changelog in a
steering file costs you tokens on every request and buys you nothing.

## The four spec properties

| Property | The test |
|---|---|
| Specific | Could two engineers read this differently? |
| Bounded | Is what's excluded written down? |
| Verifiable | Can each requirement become a pass/fail test? |
| Explicit about decisions | Are architectural choices stated, not implied? |

## Reversible vs. not

```
AGENT CAN DO FREELY                        HUMAN MUST APPROVE
←──────────────────────────────────────────────────────────────→
  write to a branch      merge to main       deploy to prod
  add a test file        delete files        drop a table
  create a draft PR      publish a package   email customers
  add a comment          change permissions  charge a card
```

If `git` or ctrl-Z undoes it, the agent can do it. If it can't be undone, or users
see it, a human approves it.
