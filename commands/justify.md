# Justify Your Changes

Perform a deep, self-critical justification of all code changes in the current branch or working tree. Use the `justify-changes` skill.

## Steps

1. Determine what to analyze:
   - If there are unstaged/staged changes: use `git diff` / `git diff --cached`
   - If changes are already committed: use `git diff master...HEAD` (or appropriate base branch)
   - Read surrounding code for context

2. Spawn one or more subagents (one per domain if changes span multiple areas) with the self-critical reviewer prompt from the `justify-changes` skill.

3. Each subagent must:
   - Treat the code as if written by someone else — no defensiveness
   - For EACH significant decision, produce: what was done, why, alternatives not taken, honest assessment, confidence level
   - Flag at least one genuinely questionable decision
   - Include an "If I were starting over" section that does NOT say "I'd do the same thing"

4. Present the combined justification report to the user.

## Important Notes

- This is NOT a code quality review — it's a decision justification exercise
- Be genuinely critical, not congratulatory
- Cover both architectural decisions AND implementation details
- Every decision must include rejected alternatives and trade-offs
