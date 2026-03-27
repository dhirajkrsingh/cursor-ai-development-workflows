# Cursor Prompt Library Across The SDLC

## 1. Codebase Discovery

```text
Inspect the current repository and identify the files, symbols, and runtime path most relevant to [task].
Return only confirmed findings and list unknowns separately.
```

## 2. Planning Before Editing

```text
Using the confirmed findings, create an ordered implementation plan with dependencies, risks, and verification steps.
Do not edit files yet.
```

## 3. Focused Implementation

```text
Implement the smallest safe change needed for [task] in the confirmed files only.
Do not introduce new packages, abstractions, or files unless the evidence shows they are necessary.
```

## 4. Root-Cause Debugging

```text
Diagnose the root cause of [failure].
Return: root cause, evidence, alternative hypotheses, minimal fix, validation plan.
If the evidence is insufficient, say what is missing.
```

## 5. Test Generation

```text
Based on the current behavior and change scope, add focused regression tests.
Prefer the existing test framework and style.
Do not invent test utilities that are not already present.
```

## 6. Code Review

```text
Review the change for bugs, regressions, and missing tests.
Return findings first, ordered by severity, with concrete evidence.
```

## 7. Documentation Update

```text
Update the docs to reflect the actual implementation and behavior of the changed code.
Do not describe functionality that is not present in the current repo.
```