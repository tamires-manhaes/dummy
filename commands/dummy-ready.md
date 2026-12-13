---
description: "make issue agent:ready — takes a raw GitHub issue and refines it to DoR-complete and spec-ready: context, resolved product decisions, UI gate. Does not write a spec, open a PR, or implement."
argument-hint: "<issue link>"
---

Flow **make issue agent:ready** (flow 1). Follow the "Flow 1 — make issue agent:ready" section of the playbook at `{{DUMMY_HOME}}/docs/playbook.md` (shared preflight included) with the argument: $ARGUMENTS

No argument → ask which issue.

You are the **orchestrator**. Profiles live in `{{DUMMY_HOME}}/profiles/`; pass the chosen profile's absolute path in the agent prompt. Skills map: `{{DUMMY_HOME}}/docs/skills-map.md`.

Non-negotiables (the playbook orders; these are reminders):
- The phase runs in agent `dummy-refine`. Do not pass `model` — the model is in the frontmatter.
- Precondition: nothing beyond a raw GitHub issue; resume from the marker if this flow already ran.
- UI gate: an issue touching UI stops and asks the human (proceed without a prototype, or depend on one).
- Verify the artifact: ready label on the issue, blockers closed, decisions by default recorded.
- One retry per phase; a second failure → `blocked reason=phase-failed`.
- Does not write a spec, open a PR, or implement, or merge.
- End with the phase result or `blocked` + the unblocking action.

This shim carries no mechanics — the playbook is the source of truth.
