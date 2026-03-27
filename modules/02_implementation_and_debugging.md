# Module 2: Implementation And Debugging In Cursor

## Implementation Prompt Pattern

```text
You are making a targeted change in an existing repository.

Task:
Implement [specific change] using the existing conventions in the confirmed files.

Return:
1. Files to edit
2. Minimal change summary
3. Code changes
4. Validation steps

Constraints:
- Do not invent packages, helper layers, or architectural patterns.
- Keep edits minimal unless the evidence proves a larger change is required.
- If a required dependency is not present, stop and report the gap.
```

## Debugging Prompt Pattern

```text
You are debugging a failure in an existing repo.

Given the error, traces, and current code, do the following:
1. Identify the most likely root cause.
2. Provide the evidence that supports it.
3. List 1-2 alternative hypotheses if the evidence is incomplete.
4. Propose the smallest safe fix.
5. Define how to verify the fix.

Constraints:
- Do not jump from symptom to solution without evidence.
- Mark any unverified inference as an assumption.
- Avoid unrelated cleanup.
```

## Review Prompt Pattern

```text
Review the changes with a bug-finding mindset.

Return findings first, ordered by severity.
For each finding include:
1. Why it is a risk
2. Which file/path is affected
3. What behavior could regress

Constraints:
- Focus on correctness, regressions, and missing tests.
- Do not pad the review with generic praise.
```

## What Makes Cursor Safer Here

1. Evidence-first root-cause prompts reduce superficial fixes.
2. Minimal-change constraints reduce unnecessary rewrites.
3. Validation steps reduce false confidence after edits.
4. Explicit stop conditions reduce fabricated dependencies.