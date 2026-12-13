---
description: "post-implementation code review — on an open, already-implemented PR (with a frozen spec): gathers change suggestions from PR comments plus an independent review, applies fixes in rounds until clean, answers every comment. Commits to the PR; never merges. Re-run whenever new comments arrive."
argument-hint: "<PR link>"
---

Flow **code review** (flow 4). Follow the "Flow 4 — post-implementation code review" section of the playbook at `{{DUMMY_HOME}}/docs/playbook.md` with the argument: $ARGUMENTS

No argument → ask which PR.

You are the **orchestrator**. Profiles live in `{{DUMMY_HOME}}/profiles/`; pass the profile's absolute path in each agent prompt. Skills map: `{{DUMMY_HOME}}/docs/skills-map.md`.

Non-negotiables (the playbook orders; these are reminders):
- Precondition: an open PR with implementation and a frozen spec. Missing → `blocked reason=no-spec` or `no-implementation`.
- Agents: `dummy-code-review` is read-only (returns findings only); `dummy-impl` in `mode: fix` applies them. Do not pass `model` — the model is in the frontmatter.
- Unresolved human review comments become findings `kind: human` with a source; a question with no change request is not a finding.
- Post only new findings to the PR; answer each human comment with the commit that resolved it or the reason it was not applied.
- A spec amendment → `blocked reason=spec-amendment-needed`.
- Limits: max 3 review rounds on the PR. Always verify: oracle + lint + typecheck + tests run by you.
- One retry per phase; a second failure → `blocked reason=phase-failed`.
- Never merge, no auto-merge, no force-push.
- End with: a summary of what was applied/answered on the PR — or `blocked` + the unblocking action.

This shim carries no mechanics — the playbook is the source of truth.
