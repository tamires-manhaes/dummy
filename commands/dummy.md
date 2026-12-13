---
description: "dummy — chains the flows from a raw issue to a PR with spec, tests, and reviewed implementation: make issue agent:ready → make spec → code mode. Returns the PR link or blocked with the reason. Never merges. Post-implementation review of human comments = /dummy-review."
argument-hint: "<issue link>"
---

Follow the playbook at `{{DUMMY_HOME}}/docs/playbook.md` ("Chain /dummy" + "Preflight" + "Flow 1/2/3" sections) with the argument: $ARGUMENTS

No argument → ask which issue.

You are the **orchestrator**. You chain flows 1 → 2 → 3, each by its playbook section. Profiles live in `{{DUMMY_HOME}}/profiles/`; pass the chosen profile's absolute path in each agent prompt. Skills map: `{{DUMMY_HOME}}/docs/skills-map.md`.

Non-negotiables (the playbook orders; these are reminders):
- One phase per agent: `dummy-refine`, `dummy-spec`, `dummy-spec-review`, `dummy-impl`, `dummy-code-review`. Do not pass `model` — the model is in the frontmatter.
- After each phase, verify the artifact with `gh`/`git` and re-run the tests yourself.
- You post review comments to the PR; reviewers are read-only.
- Limits: 3 spec review rounds, 3 implementation attempts, 3 code review rounds.
- Flow 4 (code review of PR comments) is not part of the chain — run `/dummy-review` later, when review comments arrive.
- Run without pauses. Stop only at the UI gate or `blocked`.
- Never merge, no auto-merge, no force-push.
- End with the PR link + decisions by default, or `blocked` + the unblocking action.

This shim carries no mechanics — the playbook is the source of truth.
