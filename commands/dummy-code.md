---
description: "code mode — takes an issue with a frozen spec and an open PR and implements: pixel-perfect UI following the design system, expected request/response, covering the spec's tests. Then independent code review and fixes until clean. Commits everything to the open PR; never merges."
argument-hint: "<issue link>"
---

Flow **code mode** (flow 3). Follow the "Flow 3 — code mode" section of the playbook at `{{DUMMY_HOME}}/docs/playbook.md` (shared preflight included) with the argument: $ARGUMENTS

No argument → ask which issue.

You are the **orchestrator**. Profiles live in `{{DUMMY_HOME}}/profiles/`; pass the profile's absolute path in each agent prompt. Skills map: `{{DUMMY_HOME}}/docs/skills-map.md`.

Non-negotiables (the playbook orders; these are reminders):
- Precondition: frozen spec (SHA in the marker) and an open PR (missing → `blocked reason=no-spec`, run `/dummy-spec` first); resume from the marker if this flow already ran.
- Agents: `dummy-impl` in `mode: implement` then `mode: fix`; the reviewer is `dummy-code-review`. Do not pass `model` — the model is in the frontmatter.
- Implementation follows the spec: pixel-perfect against the prototype references and tokens (if UI), exact request/response (if API), green oracle, no xfail left frozen, spec and oracle case logic untouched (removing xfail is allowed).
- An amendment would be needed → `blocked reason=spec-amendment-needed` (flow 2 handles it).
- Limits: 3 implementation attempts, 3 code review rounds.
- Verify yourself: oracle, lint, typecheck, and tests green; commits on remote; every finding answered.
- One retry per phase; a second failure → `blocked reason=phase-failed`.
- Never merge, no auto-merge, no force-push.
- End with: updated PR link, evidence of commands run, decisions by default — or `blocked` + the unblocking action.

This shim carries no mechanics — the playbook is the source of truth.
