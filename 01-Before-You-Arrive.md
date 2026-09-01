# Before You Arrive

**Do this at least 48 hours before the workshop.** It takes about 10 minutes.
If something fails, reply to the workshop invite — we can fix it in advance, but
not at 09:00 on the day.

Roughly half of all workshop time lost is lost to setup. This page is how we avoid that.

## 1. Checklist

| # | Requirement | How to check |
|---|---|---|
| 1 | Kiro IDE or CLI installed | `kiro --version` prints a version |
| 2 | Signed in | Status bar shows "Signed in" |
| 3 | Active subscription (Pro / Pro+ / Power) | Settings → Account |
| 4 | Node.js 20 or later | `node --version` |
| 5 | Git working | `git --version` |
| 6 | Network access to Kiro | A test prompt returns a response |
| 7 | **A work repo you can build** | see section 3 — this one matters most |
| 8 | Access to your team's backlog | Jira / Linear / GitHub Issues |

## 2. Automated check

Save as `preflight.sh`, then `chmod +x preflight.sh && ./preflight.sh`

```bash
#!/bin/bash
echo "=== Kiro L400 Pre-Flight ==="

echo -n "Kiro CLI:   "
command -v kiro &>/dev/null && kiro --version || echo "MISSING — install from https://kiro.dev"

echo -n "kiro.dev:   "
curl -s --max-time 5 https://kiro.dev >/dev/null && echo "reachable" || echo "BLOCKED — check proxy/VPN/firewall"

echo -n "Node.js:    "; node --version 2>/dev/null || echo "MISSING"
echo -n "Git:        "; git --version

echo ""
echo "Now open Kiro, send any prompt, and confirm you get a response."
```

If `kiro.dev` is blocked, your IT team may need to allowlist `kiro.dev`, `*.kiro.dev`,
and CloudFront CDN domains, and add certificate exceptions for SSL inspection
(ZScaler, Netskope, and similar).

## 3. Your own repo — the important one

In the afternoon you'll spend 45 uninterrupted minutes working a real item from your
own backlog. That only works if your repo is ready.

Pick the repo you'll use, then confirm **all three**:

- [ ] `git pull` succeeds
- [ ] install and build succeed (`npm ci && npm run build`, or your equivalent)
- [ ] your test suite runs in **under 2 minutes**

Then pick a candidate work item — a bug with a clear reproduction, a small refactor,
or a well-scoped feature. Something you could plausibly finish in an afternoon.

**If any of the three fail, or you can't find a suitable item, reply to the invite.**
We have a prepared repository and pre-scoped items you can use instead. That's a
normal choice, not a fallback of last resort — several people take it every time.

## 4. Nice to have

- A second monitor, or space to keep this wiki beside your IDE
- Your `.kiro/steering/` directory, if you have one — you'll audit it in the morning
