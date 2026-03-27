# Module 1: Discovery And Planning In Cursor

## Why This Stage Matters

Most hallucinations in coding tools happen before code generation. The model starts implementing before it has a stable picture of the repository.

The fix is simple: discovery first, then planning, then edits.

## Discovery Prompt Pattern

```text
You are working in an existing repository.

Task:
Identify the smallest set of files, modules, and execution paths relevant to [feature/bug].

Return:
1. Relevant files
2. Why each file matters
3. Unknowns or gaps in evidence
4. Recommended next step before editing

Constraints:
- Use the current repo only.
- Do not speculate about files that have not been found.
- If multiple candidate paths exist, list them explicitly.
```

## Planning Prompt Pattern

```text
Based on the discovered files and evidence, create an implementation plan.

Return:
1. Ordered steps
2. Dependencies between steps
3. Risks or possible regressions
4. Validation plan

Constraints:
- Keep the plan scoped to the confirmed files.
- Label assumptions separately from repo-backed facts.
- Do not start code changes yet.
```

## Good Developer Habits In Cursor

1. Ask for the smallest relevant file set, not a whole-repo summary.
2. Ask for unknowns explicitly.
3. Force a validation plan before code edits.
4. Require plan steps to reference actual files or functions where possible.

## Common Bad Prompt

```text
Add feature X to this repo.
```

The problem is not just that it is short. The problem is that it collapses discovery, planning, and implementation into one uncontrolled instruction.

## Better Prompt

```text
Before proposing code changes, inspect the repo and identify which files own [feature X].
Then produce a small implementation plan with risks and validation steps.
Do not edit anything yet.
```