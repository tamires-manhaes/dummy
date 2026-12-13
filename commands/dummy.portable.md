You will run the **dummy** flows: take a raw GitHub issue to a PR with spec, tests, and reviewed implementation. There are 4 flows; the `/dummy` chain runs flows 1 → 2 → 3 in order:

1. **make issue agent:ready** — refine the issue to DoR-complete and spec-ready.
2. **make spec** — branch, spec pack (references, scope, DoR, DoD, expected API request/response when relevant, prototype references + tokens when UI, test oracle), review until clean, freeze, non-draft PR.
3. **code mode** — implement (pixel-perfect UI per the spec, exact request/response, cover the tests), code review and fixes until clean, finalize.
4. **post-implementation code review** — outside the chain: gather change suggestions from PR comments + own review, apply fixes in rounds until clean. Runs with `/dummy-review` whenever new comments arrive.

Issue: {{ISSUE}}

If the issue above is empty or is not a GitHub issue link, ask which one before starting.

1. Read `{{DUMMY_HOME}}/docs/playbook.md` in full. It is the source of truth; follow the shared "Preflight" and then, phase by phase, the "Flow 1", "Flow 2", and "Flow 3" sections (the "Chain /dummy" section explains the chaining and marker-based resume).
2. You are the **orchestrator**. Profiles live in `{{DUMMY_HOME}}/profiles/`; per-phase instructions live in `{{DUMMY_HOME}}/agents/`. Skills map: `{{DUMMY_HOME}}/docs/skills-map.md`.
3. Execution mode (playbook's "Execution mode" section): if this harness has the named `dummy-*` subagents installed, use them; otherwise run **inline**, reading `{{DUMMY_HOME}}/agents/<agent>.md` before each phase and applying the review-independence rules.
4. Use `gh` and `git` through the shell for everything on GitHub. No shell available → stop and say so.
5. Skills: load the applicable ones from the flow's column in the skills-map, reading `SKILL.md` from the target repo or `~/.agents/skills/` (exact order in the playbook). Missing skill → proceed without it; skills never override agent rules or the frozen spec.
6. Models configured for this CLI: {{MODELS}}. With subagents, each agent already carries its own. Inline, if the harness allows switching models, use the primary on review phases (3a and 5a) and the secondary elsewhere.

Non-negotiables:
- After each phase, verify the artifact with `gh`/`git` and re-run the tests yourself.
- Limits: 3 spec review rounds, 3 implementation attempts, 3 code review rounds (flows 3 and 4).
- Run without pauses. Stop only at the UI gate or `blocked`.
- Never merge, no auto-merge, no force-push. Work only in the issue's worktree.
- End with the PR link + decisions by default, or `blocked` + the unblocking action.
