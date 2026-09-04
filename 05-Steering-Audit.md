# Steering Audit

**5 minutes.** Run this against a **real work repo**, not the lab repo.

Steering files are always-on. Every token in them is spent on every request you make,
whether or not it's relevant to the task. Most people have never measured how much
that is.

## macOS / Linux

```bash
find .kiro/steering -name '*.md' | while read f; do
  w=$(wc -w < "$f"); printf "%6d tokens (~)  %s\n" $((w * 4 / 3)) "$f"
done | sort -rn
echo "-----"
echo "TOTAL always-on: ~$(cat .kiro/steering/*.md | wc -w | awk '{print int($1*4/3)}') tokens"
```

## Windows PowerShell

```powershell
Get-ChildItem .kiro/steering -Filter *.md | ForEach-Object {
  $w = (Get-Content $_.FullName | Measure-Object -Word).Words
  "{0,6} tokens (~)  {1}" -f [int]($w * 4 / 3), $_.Name
} | Sort-Object -Descending
$t = (Get-Content .kiro/steering/*.md | Measure-Object -Word).Words
"-----"; "TOTAL always-on: ~$([int]($t * 4 / 3)) tokens"
```

Word count times 4/3 is a rough token estimate. Good enough to reason about.

## Three questions

1. What's your total? (We'll take a show of hands: over 2k, 5k, 10k?)
2. When did you last actually read the largest file on that list?
3. Is there anything on it that, if deleted, **wouldn't have changed a single output
   you got today**?

Question 3 is the test. Not "is this true" — steering files are usually true. The
test is whether it changes behaviour for the task at hand. True and irrelevant is
still pollution, and you now know roughly what it costs.

## Second column: stability

Now annotate your list with one more thing: **when did you last edit each file?**

```
   tokens   last edited   file
   ______   ___________   ______________________
   ______   ___________   ______________________
   ______   ___________   ______________________
```

Size isn't the only cost property. Hold that thought — the next segment shows why the
file you edit most often is the expensive one, even when it's small.

See [Token Economics](06-Token-Economics) once we've covered it.
