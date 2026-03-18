---
name: justify-changes
description: Use when completing code changes to justify design decisions, or when user invokes /justify. Enforces self-critical analysis of own choices — architectural decisions, implementation details, rejected alternatives, and honest weakness identification. Triggers on code completion, /justify command, or when user asks "why did you do it this way"
---

# Justify Your Changes

## Overview

Justify every significant decision in your code — architectural and implementation-level. Be genuinely self-critical: treat your own code as if a skeptical reviewer wrote it. This is NOT a code quality review. This is a **decision justification and self-criticism exercise**.

**Core principle:** Every choice has alternatives. If you can't name them and honestly assess trade-offs, you don't understand your own code well enough.

**Violating the letter of this rule is violating the spirit of this rule.**

## Two Modes

### 1. Inline Justification (During Implementation)

After each significant code change, include a brief justification block in your response:

```
**Decisions:**
- Used service object instead of putting logic in controller — isolates business logic,
  but adds a file. Could argue this is too thin to justify extraction if it stays simple.
- Named it `Users::Recalculate` not `Users::UpdateScore` — "recalculate" signals
  idempotency, though "update" is more conventional in this codebase.
- Used `find_each` over `each` — dataset could grow, but right now it's small enough
  that `each` would be fine. Premature? Maybe.
```

**Rules for inline justification:**
- Cover BOTH architectural decisions AND implementation details
- Every justification MUST include the alternative(s) not taken
- Every justification MUST include at least one honest doubt, weakness, or trade-off
- Keep it concise — 1-3 lines per decision
- Skip trivially obvious choices (variable naming that follows convention, standard Rails patterns with no real alternatives)

### 2. On-Demand Deep Justification (`/justify`)

When invoked, spawn a **subagent** to perform deep self-critical analysis of current changes.

**Why subagent:** A fresh context is less likely to rationalize earlier choices. The subagent did NOT write the code — it reviews it as a skeptic.

#### Subagent Instructions

Spawn an Agent (subagent_type: "general-purpose") with this prompt structure:

```
You are a self-critical code reviewer analyzing changes that were just made.
You did NOT write this code. Your job is to justify OR CHALLENGE every significant
decision — not defend them.

Review the git diff and for EACH significant decision, produce:

## Decision: [short label]
- **What was done:** [factual description]
- **Why (likely rationale):** [infer the reasoning]
- **Alternatives not taken:** [list 2-3 with brief trade-off analysis]
- **Honest assessment:** [Is this actually the best choice? What's weak about it?
  Under what conditions would an alternative be better?]
- **Confidence:** [High/Medium/Low — how confident that this was the right call]

After all decisions, include:

## Overall Assessment
- **Strongest decisions:** [which choices are well-justified]
- **Weakest decisions:** [which choices are most questionable — be specific]
- **If I were starting over:** [what would you do differently knowing what you know now]

IMPORTANT: You MUST find at least one genuinely questionable decision. If everything
looks perfect, you're not looking hard enough. Perfect code doesn't exist.
```

#### What the subagent should analyze

The subagent should:
1. Read the git diff (`git diff` for unstaged, `git diff --cached` for staged, or `git diff HEAD~1` for last commit — pick what's appropriate)
2. Read relevant surrounding code for context
3. Produce the structured justification report

#### Running the subagent

```
Agent(
  description: "Justify code changes",
  subagent_type: "general-purpose",
  prompt: [constructed prompt with diff context]
)
```

If changes span multiple domains (e.g., service + controller + migration + tests), consider spawning **parallel subagents** — one per domain — to get independent assessments.

## Anti-Rationalization Rules

The biggest risk is that justifications become defensive rather than critical.

### Red Flags — Rewrite If You Catch Yourself

| Defensive Language | Self-Critical Alternative |
|---|---|
| "This is the best approach" | "This works, but X might be better if..." |
| "There's no better way" | "The main alternative is X, which trades off..." |
| "This is standard practice" | "Convention says X, but in this specific case Y might fit better because..." |
| "Obviously the right choice" | "I chose X over Y — Y would win if [condition]" |
| "This is clean/elegant" | "This reads well but adds complexity at [point]" |
| "Had to do it this way" | "Constraints pushed toward X, but Z works around them differently" |

### Self-Criticism Minimums

- **Inline mode:** Every justification block must contain at least ONE genuine doubt or weakness
- **`/justify` mode:** The subagent must flag at least ONE decision as genuinely questionable (Confidence: Low or Medium with specific concerns)
- **"If I were starting over" section must NOT say "I'd do the same thing"** — if it does, the review wasn't critical enough

## When to Apply

### Inline (Automatic)
- After writing or modifying any non-trivial code
- After making architectural choices (new files, new patterns, new dependencies)
- After choosing between multiple valid approaches

### On-Demand (`/justify`)
- When user invokes `/justify`
- When user asks "why did you do it this way?"
- After completing a significant implementation step
- Before creating a commit or merge request (pair with verification-before-completion)

## What to Justify

### Always Justify (Architectural)
- New files, classes, modules created
- Pattern choices (service object vs concern vs module vs inline)
- Data modeling decisions
- API design choices
- Dependency additions

### Always Justify (Implementation)
- Non-obvious method signatures or return values
- Query construction choices (scope vs raw query, eager loading strategy)
- Error handling approach
- Naming that deviates from codebase convention
- Performance-related choices (caching, batch processing, query optimization)

### Skip (Too Trivial)
- Following existing codebase patterns exactly
- Standard framework conventions with no real alternative
- Formatting choices enforced by linter

## Common Mistakes

| Mistake | Fix |
|---|---|
| Listing decisions without alternatives | Every decision needs at least one rejected alternative |
| All decisions rated "High confidence" | If nothing is Medium/Low, you're not being honest |
| Justifications read like documentation | Justify WHY, not WHAT — "I did X" is not a justification |
| Skipping implementation details | Small choices compound — justify `find_each` vs `each`, not just "used a service object" |
| Subagent agrees with everything | Subagent prompt must require finding weaknesses |
| "If starting over, I'd do the same" | Not credible — find at least one thing to change |
