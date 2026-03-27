# Module 3: Testing, Review, And Documentation In Cursor

## Testing Prompt Pattern

```text
Add focused tests for the changed behavior using the current repository's existing test framework and style.

Return:
1. Test cases to add
2. Why each test matters
3. Any setup dependencies

Constraints:
- Do not invent new test frameworks or utility layers.
- Prefer regression coverage over generic happy-path padding.
```

## Review Prompt Pattern

```text
Review the change with a bug-finding mindset.
Findings must come first and be ordered by severity.
Each finding must include evidence and likely impact.
If no issues are found, say that explicitly and list any remaining testing gaps.
```

## Documentation Prompt Pattern

```text
Update docs based only on the current implementation or diff.

Return:
1. What changed
2. Which docs need updates
3. Updated text

Constraints:
- Do not describe functionality that is not implemented.
- If behavior is unclear from the code, flag the ambiguity instead of inventing documentation.
```

## Why These Stages Matter

Late-stage prompts are where models often become overly confident. They summarize, document, or bless changes that were never verified. Good prompts at this stage force traceability back to the implementation.

## Rule

If a prompt would let the model describe behavior it never observed, tighten it.