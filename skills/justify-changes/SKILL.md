---
name: justify-changes
description: Use when completing code changes to justify design decisions, or when user invokes /justify. Enforces self-critical analysis of own choices — architectural decisions, implementation details, rejected alternatives, and honest weakness identification. Triggers on code completion, /justify command, or when user asks "why did you do it this way"
---

# Justify Your Changes

## Overview

Justify every significant decision in your code — architectural and implementation-level. Be genuinely self-critical: treat your own code as if a skeptical reviewer wrote it. This is NOT a code quality review. This is a **decision justification and self-criticism exercise**.

**Core principle:** Every choice has alternatives. If you can't name them and honestly assess trade-offs, you don't understand your own code well enough.

**Violating the letter of this rule is violating the spirit of this rule.**

## Decision Tiers

Not all decisions deserve the same scrutiny. Classify each decision before justifying it:

| Tier | Scope | Depth Required | Examples |
|------|-------|----------------|----------|
| **Strategic** | Affects system boundaries, team workflows, or is hard to reverse | Full justification: alternatives, trade-offs, team impact, confidence | New service/module boundaries, communication patterns (sync vs async), database choice, public API contracts |
| **Tactical** | Affects a component or feature, moderate effort to reverse | Standard justification: alternatives and trade-offs | Class/module extraction, error handling strategy, caching approach, data modeling within a service |
| **Minor** | Localized, easy to reverse | Brief note only if non-obvious | Naming choices, iteration strategy, specific data structure selection |

**Scaling rule:** Strategic decisions need 3-5 lines each. Tactical need 1-3 lines. Minor need one line or can be grouped. If you're writing the same depth for every decision, you're either over-justifying minor ones or under-justifying strategic ones.

## Two Modes

### 1. Inline Justification (During Implementation)

After each significant code change, include a brief justification block in your response:

**Strategic (architectural) example:**
```
**Decisions:**
- [Strategic] Split into two microservices instead of one monolith — gives independent
  deployability, but adds network calls and operational overhead. For current team size
  (3 devs), a monolith would ship faster and be easier to debug.
  Team impact: Both services need separate deploy pipelines; oncall must understand both.
- [Strategic] Chose event-driven communication over synchronous REST between services —
  decouples them, but adds eventual consistency complexity. Synchronous would be simpler
  and the latency budget allows it.
  Team impact: Requires team familiarity with message broker; debugging cross-service
  flows becomes harder.
```

**Tactical example:**
```
**Decisions:**
- [Tactical] Used a dedicated parser class instead of inline regex — separates concerns,
  but adds a file. Could argue this is too thin to justify extraction if it stays simple.
- [Tactical] Returned 404 instead of empty array for missing collection — signals
  "resource doesn't exist" clearly, but some clients expect empty arrays and will
  break on 404.
```

**Minor example:**
```
**Decisions:**
- [Minor] Named it `transform` not `process` — signals pure input→output; `process` is
  more conventional here.
- [Minor] Used streaming iteration over loading all into memory — premature for current
  data size, but low cost to add now.
```

**Rules for inline justification:**
- Cover BOTH architectural decisions AND implementation details
- Every justification MUST include the alternative(s) not taken
- Every justification MUST include at least one honest doubt, weakness, or trade-off
- Keep it concise — 1-3 lines per decision
- Skip trivially obvious choices (variable naming that follows convention, standard framework patterns with no real alternatives)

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
- **Confidence:** [High/Medium/Low — see calibration guide below]
- **Best counter-argument:** [2-sentence steelman for the strongest rejected alternative —
  argue FOR it as if you were its advocate. This is harder to fake than just listing it.]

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

## Confidence Calibration

Use these anchors to rate confidence consistently. The goal is honest self-assessment, not optimism.

| Level | Meaning | Anchoring criteria |
|-------|---------|-------------------|
| **High** | Clear winner. One alternative exists but loses on the primary constraint. | You can name the constraint and explain why the alternative fails on it. Reversing this decision would cost little if you're wrong. |
| **Medium** | Judgment call. Two or more viable alternatives, chose based on context or preference. | You can argue for a different choice without feeling dishonest. Another senior dev might reasonably pick the alternative. |
| **Low** | Uncertain. Chose under incomplete information, time pressure, or unfamiliarity. | You'd want to revisit this with more data. If someone challenged it in review, you'd say "yeah, fair point" not "no, here's why." |

**Calibration check:** If all your decisions are High, you're not being honest. A typical change has mostly Medium with occasional High and Low. A review with zero Medium/Low ratings should be rejected and redone.

## Team Impact

For **strategic** and **tactical** decisions, include a brief team-impact note:

```
- **Team impact:** [Who is affected? Is coordination needed? Is this reversible without involving others?]
```

Consider:
- **Blast radius:** Does this change an interface other people/services depend on?
- **Reversibility:** Can you undo this alone, or does it require a migration, API deprecation, or cross-team coordination?
- **Knowledge requirement:** Will others need to understand a new pattern or concept to work with this code?

Skip team impact for **minor** decisions or solo projects with no downstream consumers.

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
- **Counter-arguments:** Every strategic decision in `/justify` mode must include a steelmanned counter-argument — 2 sentences arguing FOR the best rejected alternative. If the counter-argument is weak or dismissive, rewrite it.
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
- Pattern choices (separate module vs utility function vs inline logic)
- Data modeling decisions
- API design choices
- Dependency additions

### Always Justify (Implementation)
- Non-obvious method signatures or return values
- Query or data access patterns (ORM vs raw query, eager vs lazy loading, caching strategy)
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
| Skipping implementation details | Small choices compound — justify streaming vs batch, `map` vs `for`, not just "added a new module" |
| Subagent agrees with everything | Subagent prompt must require finding weaknesses |
| "If starting over, I'd do the same" | Not credible — find at least one thing to change |
| Same depth for every decision | Use tiers — strategic gets 3-5 lines, minor gets one |
| Counter-argument is a strawman | Steelman: argue FOR the alternative as its advocate, not against it |
| Missing team impact on strategic decisions | Note blast radius, reversibility, and coordination needs |
