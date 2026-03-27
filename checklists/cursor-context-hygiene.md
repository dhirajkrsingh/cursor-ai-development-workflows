# Cursor Context Hygiene Checklist

## Include

- The exact files or directories relevant to the task
- Error messages, stack traces, failing tests, or diffs
- Runtime constraints, language version, and framework details
- Existing conventions that the change must follow

## Exclude

- Unrelated files that expand the prompt without helping the task
- Aspirational architecture that is not in the repo
- Broad product history when the task is local and technical
- Duplicate context that makes the prompt noisy

## Split The Prompt When

- Discovery and implementation are being mixed together
- The repo context is too large to fit cleanly
- The task has multiple branches or unknown dependencies
- You need one prompt for diagnosis and another for the fix

## Force Stop Conditions

Add explicit language like:

```text
If the repository evidence is insufficient to confirm the correct implementation path, stop and list the missing information instead of guessing.
```

## Good Rule

Every prompt should make it obvious what the model is allowed to know, what it is allowed to change, and what it must do if that knowledge is incomplete.