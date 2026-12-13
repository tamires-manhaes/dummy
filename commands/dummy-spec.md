---
description: "make spec — takes an agent:ready issue, cuts the branch, generates the spec pack (references, scope, DoR, DoD, expected API request/response, prototype references for pixel-perfect UI, test oracle), reviews it with an independent sub-agent until clean, and freezes it. Ends with an open non-draft PR; does not implement."
argument-hint: "<issue link>"
---

Flow **make spec** (flow 2). Follow the "Flow 2 — make spec" section of the playbook at `{{DUMMY_HOME}}/docs/playbook.md` (shared preflight included) with the argument: $ARGUMENTS

No argument → ask which issue.

You are the **orchestrator**. Profiles live in `{{DUMMY_HOME}}/profiles/`; pass the profile's absolute path in each agent prompt. Skills map: `{{DUMMY_HOME}}/docs/skills-map.md`.

Non-negotiables (the playbook orders; these are reminders):
- Precondition: issue carrying the ready label (missing → run `/dummy-ready` first, or return `blocked reason=not-ready`); resume from the marker if this flow already ran.
- Agents: `dummy-spec` in `mode: create` then `mode: revise`; the reviewer is `dummy-spec-review`. Do not pass `model` — the model is in the frontmatter.
- The pack must contain: references, scope (in/out), DoR, DoD, expected request/response per endpoint if API, prototype references + design system tokens if UI, and an executable strict-xfail oracle that runs and fails at baseline.
- A scope change → `blocked reason=scope-change`.
- Limits: 3 spec review rounds. Clean review → freeze the SHA before ending.
- Verify the artifact: branch on remote, non-draft PR with only spec+oracle, oracle in xfail run by you.
- One retry per phase; a second failure → `blocked reason=phase-failed`.
- Does not implement or merge.
- End with: PR link, spec path, frozen SHA, decisions by default — or `blocked` + the unblocking action.

This shim carries no mechanics — the playbook is the source of truth.
