---
description: "dummy-models — shows or sets the primary model (strongest, used in reviews) and the secondary (authoring) model used by the dummy flow phases in this CLI"
argument-hint: "[<primary> <secondary>]"
---

Arguments: $ARGUMENTS

Script: `{{DUMMY_HOME}}/scripts/dummy-models`

- No arguments → run `{{DUMMY_HOME}}/scripts/dummy-models show`, display the result, and ask the user which primary and secondary models they want. Do not choose for them.
- Two arguments → run `{{DUMMY_HOME}}/scripts/dummy-models set --target claude <primary> <secondary>` and show the output.
- `reset` → run `{{DUMMY_HOME}}/scripts/dummy-models reset --target claude`.
- If the user asks for another CLI or "all", replace `--target claude` with `--target <target>` or `--target default`.

Pass IDs exactly as the user typed them; the script does not validate model existence. After `set` or `reset`, warn that a new session is required for agents to reload.
