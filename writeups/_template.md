# Templates

Copy the relevant block into a new file under `ctf/<game>/` or `contests/<contest>/`.

---

## A. CTF / wargame solution

```markdown
# <Game> — <Level/Challenge name>

- **Date:** YYYY-MM-DD
- **Category:** <reentrancy | access control | oracle | flash loan | delegatecall | arithmetic | ...>
- **Difficulty:** <1–5>

## Objective
What the challenge asks you to achieve (e.g., "drain the contract", "claim ownership").

## Vulnerability
The root cause in plain language. Which line/pattern is broken and why.

## Exploit
Step-by-step. Include the attack contract / cast commands / test.

```solidity
// exploit code or Foundry test
```

## Why it works
The underlying principle — the transferable lesson, not just the mechanics.

## Fix
How the vulnerable contract should have been written.

## Refs
Links to related real-world incidents or Solodit findings.
```

---

## B. Audit finding (contest format)

This is the format contests expect. Practice writing findings this way from day one.

```markdown
## [Severity: High/Medium/Low] <Concise title of the bug>

### Summary
One or two sentences: what is wrong.

### Finding Description
The mechanism of the bug. Which invariant/security guarantee is broken, and how.

### Impact
Concrete consequence: who loses what, under what conditions. Tie to severity.

### Proof of Concept
Minimal reproduction — a Foundry test that demonstrates the exploit.

```solidity
function test_exploit() public { /* ... */ }
```

### Recommended Mitigation
The specific code change that closes it.
```

**Severity rubric (rough):** High = direct loss/lock of funds. Medium = conditional loss or significant griefing. Low = limited impact / requires unusual preconditions. Informational = best-practice, no direct risk.
