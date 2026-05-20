# AI Developer Prompt Pack

Battle-tested prompts for developers using Claude, ChatGPT, and AI coding assistants.

## Free Sample Prompts

### Root Cause Analysis
```
I'm encountering this bug: [describe the unexpected behavior]

Here's the relevant code: [code]

I've already tried [what you attempted].
Walk me through a systematic root cause analysis. For each hypothesis, explain:
1. Why it could explain the symptom
2. How to test it (specific command or code change)
3. What you'd expect to see if the hypothesis is correct vs wrong
Start with the most likely cause and work down.
```

### Pre-Review Self-Check
```
I'm about to submit this code for review: [diff or code]

Act as a thorough but fair reviewer. Flag:
1. Bugs or logic errors
2. Missing edge cases
3. Things that will confuse future readers
4. Security concerns
5. Performance issues (only if significant)
Don't flag style issues unless they hide real problems.
```

### Make It Work vs Make It Right
```
I have [time constraint] to ship [feature].

The "right" way: [clean approach, but takes longer]
The "fast" way: [shortcut, but adds tech debt]

Help me decide:
1. Is the shortcut recoverable?
2. What's the blast radius if the fast version has bugs?
3. Is this feature likely to change soon?
4. What's the organizational cost of the tech debt?
5. Give me a "middle way" — 80% of the cleanliness at 50% of the time cost.
```

## Get the Full Pack — $7

40+ prompts across 10 categories:

- **Debugging (8)** — Root cause analysis, error decoder, Heisenbug strategy, production incident triage, legacy code forensics
- **Refactoring (6)** — Safe extraction, testability refactors, coupling audits, dead code detection
- **Code Review (5)** — Self-check, PR reviewer's guide, security review, test quality review
- **Architecture (6)** — Tech choice framework, API design review, scaling bottleneck prediction, microservice boundary check
- **Testing (5)** — Test strategy, flaky test diagnosis, property-based tests, coverage gap analysis
- **Documentation (4)** — READMEs, ADRs, onboarding guides
- **Performance (4)** — Query optimization, N+1 hunting, memory leak detection, frontend audit
- **Security (3)** — Threat modeling, dependency audit, secret detection
- **Career (4)** — Proposals that get approved, non-engineer explanations, honest estimation
- **Prompt Crafting (2)** — Prompt improver, prompt chain designer

Includes: Markdown file + formatted PDF + Quick Reference card.

**[Get the full pack on Ko-fi →](https://ko-fi.com/s/ansonley)**
