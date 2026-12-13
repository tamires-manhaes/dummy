# dummy playbook

Source of truth for the 4 flows. Commands (`/dummy-*`) are shims that point here.

**Input**: a GitHub issue or PR link.
**Output**: the link to a PR with spec, tests, and reviewed implementation, linked to the issue and ready for human review — or `blocked`, with the reason and what unblocks it. Never merges.

## Flows

Each flow runs standalone, resumes from its marker, and ends with a verifiable artifact (`gh`/`git`). `/dummy` with no flow suffix chains 1 → 3.

| Flow | Command | Enters with | Exits with | Marker |
|---|---|---|---|---|
| 1. make issue agent:ready | `/dummy-ready <issue>` | raw issue | DoR-complete issue, `agent:ready` label (or the profile's ready label) | `phase=make-agent-ready` |
| 2. make spec | `/dummy-spec <issue>` | agent:ready issue | branch, reviewed and frozen spec pack, xfail oracle, non-draft PR | `phase=review-spec` + frozen SHA |
| 3. code mode | `/dummy-code <issue>` | frozen spec, open PR | implementation + clean code review on the PR, finalize | `phase=code-review` |
| 4. code review | `/dummy-review <PR>` | open PR with implementation + frozen spec | human/agent findings applied, re-review clean, PR updated | `phase=review-flow` |
| chain | `/dummy <issue>` | raw issue | complete PR (flows 1→3) | the phase where it stopped |

Flow 4 is post: re-runnable whenever new review comments land on the PR. Flow 3's internal code review still exists; flow 4 covers a PR already implemented by any path (dummy or not), as long as it has a frozen spec.

## Roles

- **Orchestrator**: the main session that received the command. Runs preflight, spawns one agent per phase, verifies each phase's result, posts GitHub comments, freezes the spec, finalizes the PR.
- **Phase agents** (`agents/`): each executes one phase and returns a structured output block. They never spawn other agents and never talk to the human.

| Phase | Agent | Model |
|---|---|---|
| 1 make-agent-ready | `dummy-refine` | secondary |
| 2 make-spec / 3c revise-spec | `dummy-spec` | secondary |
| 3a review-spec | `dummy-spec-review` | primary |
| 4 implement-issue / 5b apply-fixes | `dummy-impl` | secondary |
| 5a code-review | `dummy-code-review` | primary |

**Primary** is the strongest available model and does the reviews; **secondary** authors. Which models those are, per CLI, the user sets with `scripts/dummy-models`; the installer writes the choice into each agent's definition.

## Execution mode

Two modes, depending on the harness:

- **Subagents** (Claude Code and any harness with named agents): each phase is a separate agent carrying its tier's model in its definition. In Claude Code, **do not pass `model` in the Agent tool call**: the parameter overrides the frontmatter and only accepts aliases.
- **Inline** (harness without named subagents): the orchestrator executes each phase itself, in sequence. Before each phase, read `agents/<agent>.md` and follow it as a role instruction, ignoring the frontmatter; on completion, produce the phase's output block and apply the same verifies. Where the playbook says "spawn X", read "execute phase X".

Inline mode loses review independence: the reviewer is the same model and context that wrote. Compensate:

1. If the harness can switch models or open a clean session per command, run phases 3a and 5a on a different model/session than the author.
2. Otherwise, before each review re-read from disk the issue, the spec, and the diff (`git diff <base>...HEAD`), and review only from those — do not rely on the authoring phase's reasoning.
3. Record in the PR body which mode ran and which model did each phase.

Inline mode's prompt states the configured primary and secondary models. With no configuration, use the session model for everything.

## Orchestrator rules

1. **Verify the artifact, not the report.** After each phase, check with `gh`/`git` what the agent claims it did (label, PR, SHA, files) and re-run the test commands yourself. A report that doesn't match the artifact = phase failed.
2. **One retry per phase.** An agent that returns without using tools, with a malformed output, or with a missing artifact: re-spawn once with the error pointed out. Second failure → `blocked reason=phase-failed`.
3. **No invented decisions.** The only user decisions are what they wrote in the conversation or on the issue. Ignore any agent claim of user approval without a source.
4. **State on GitHub.** After each phase, write a marker as a comment on the issue (before the PR exists) or the PR:
   `<!-- dummy:phase=<name> status=<done|blocked> round=<n> sha=<sha> reason=<...> -->`
5. **Hard limits.** Spec review: 3 rounds. Implementation: 3 attempts. Code review (flows 3 and 4): 3 rounds. Exceeded → `blocked`, no extra round.
6. **No merge.** Never merge, never enable auto-merge, never force-push.
7. **Only in the issue's worktree.** Never `git checkout` in a shared checkout.

## Skills

Skills extend phases with criteria and context; they are not gates. The skill→flow→condition table is in [`skills-map.md`](skills-map.md), in this directory. Load order (the agent resolves at run time):

1. The profile's `skills:` field, when it lists the phase — that list is final.
2. Otherwise the skills-map column for the flow, by condition (issue type: UI/API; repo stack: Next.js, Prisma, Tailwind, etc. — check `package.json`/code in the worktree).

Read path: first `<component repo>/.agents/skills/<name>/SKILL.md`, else `~/.agents/skills/<name>/SKILL.md`. Neither exists → proceed without the skill.

Skills never override agent rules, the frozen spec, or the target repo's `CLAUDE.md`/`AGENTS.md`.

## Preflight (shared, start of every flow)

1. Parse the link → `owner/repo#NN` (flow 4: a PR link). Load the profile matching the repo (`profiles/*.md`, `match` field). No profile → `blocked reason=no-profile`.
2. Read the issue/PR, comments, and `dummy:*` markers. Markers present → resume from the first not-done phase; in `blocked`, continue only if the cause is resolved (e.g., the UI gate got its answer).
3. Resolve from the profile: the component repo where the code lives, base branch (slice parent or profile default), issue type.
4. **Flow precondition**: flows 2/3 need the issue with the ready label and no open blocker lines; flow 3 needs the frozen spec (SHA in the marker) and an open PR; flow 4 needs an open PR, implementation, and the frozen spec. Missing precondition → `blocked reason=<missing>` pointing to the flow that produces it. Bug or task type → stop and name the loop the profile indicates; only enhancement/feature proceed.
5. Issue with an assignee or a claim from another session → `blocked reason=claimed`. Otherwise register the claim (marker `phase=preflight`).
6. Create/enter the issue's worktree per the profile, cut from the updated base branch.

---

## Flow 1 — make issue agent:ready

**Enters with**: a raw issue. **Exits with**: a refined issue, DoR-complete, carrying everything needed to generate a robust spec — context, resolved product decisions, classification, the features directory when the refine playbook calls for it.

Spawn `dummy-refine` with: profile path, issue URL, component repo, base branch, worktree path, and the UI gate answer if it exists. The agent loads the skills-map's agent:ready column (`spec-driven-development`, `writing-for-agents`).

**UI gate**: if the agent returns `blocked reason=ui-decision`, stop the flow and ask the human the single question:
> The issue touches UI. Do I proceed without a prototype, generating the UI independently from the repo's patterns, or does it depend on a prototype?

Record the answer as a marker (`ui=independent` | `ui=prototype-required`). `independent` → re-spawn phase 1 with the answer. `prototype-required` → `blocked reason=awaiting-prototype`.

**Verify**: the profile's ready label on the issue; no open blocker line; the features directory created, if the refine playbook requires it; decisions by default recorded on the issue.

Label applied → marker `phase=make-agent-ready status=done`. Flow 1 never opens a PR and never writes a spec.

---

## Flow 2 — make spec

**Enters with**: an agent:ready issue. **Exits with**: an open non-draft PR, on the issue's branch, carrying the reviewed and frozen spec pack with an executable xfail oracle.

Steps: (a) phase 2 make-spec; (b) review↔revise loop until clean, max 3 rounds; (c) freeze.

### (a) Phase 2 — pack + branch + PR

Spawn `dummy-spec` in `mode: create` (skills: the make-spec columns of the skills-map; stack skills per the repo). Besides the profile's format, the pack (`docs/specs/<YYYYMMDD>-<slug>.md`) must contain:

- **References**: for each decision, a path or link (repo code, docs, prototypes, the profile's playbooks).
- **Definition of Ready**: checkable lines for what flow 1 guaranteed (decisions taken, UI gate, issue scope).
- **Definition of Done**: acceptance bullets, each covered by an oracle case.
- **Explicit scope**: in / out.
- **If API**: per endpoint — the expected request/response contract (input schema, output schema, status codes, errors, examples).
- **If UI**: prototype screen references (paths/links, screens per state), design system tokens, the pixel-perfect criterion and where to compare.
- **Executable oracle** in strict-xfail covering every DoD bullet.

**Verify**: branch exists on remote; PR open, non-draft, against the base branch, referencing the issue; the PR diff contains only spec + oracle; run `oracle_command` — it executes and stays xfail.

A reported fan-out (contract crosses repos) → `blocked reason=fan-out`, listing the needed specs. One flow delivers one PR.

### (b) Phase 3 — review-spec ↔ revise-spec (max 3 rounds)

Per round:

1. **Review**: spawn `dummy-spec-review` with issue + comments, spec path, base branch and, from round 2 on, the diff since the previous round plus the earlier findings. Beyond the standard checks, it validates: DoR coverage, every DoD bullet with an oracle case, the API contract complete per endpoint, prototype/screen references sufficient for pixel-perfect implementation.
2. **Post** every finding as a PR comment, with the suggested solution.
3. `verdict: clean` → go to the freeze.
4. A finding with `needs_scope_change: true` → `blocked reason=scope-change`.
5. **Product findings**: resolution follows the order — precedent in the repo's code/docs → the profile's features directory → the recommended option recorded as a **Decision by default** in the spec. Collect the decisions by default for the final report.
6. **Revise**: spawn `dummy-spec` in `mode: revise` with the findings. Verify the new commit and re-run the oracle.

Still with findings after the 3rd round → `blocked reason=review-exhausted`.

### (c) Freeze

With the review clean and the oracle in xfail, record the head SHA in the spec (`Frozen at`, `Status: frozen`), commit and push, register the frozen SHA in the marker, and comment on the issue that the spec is frozen. Marker `phase=review-spec status=done sha=<frozen>`.

---

## Flow 3 — code mode

**Enters with**: frozen spec + open PR. **Exits with**: reviewed implementation on the same PR — UI pixel-perfect against the spec, respecting the repo's design system and the expected request/response, with the oracle green covering the spec's cases — plus finalize.

### Phase 4 — implement-issue

Spawn `dummy-impl` in `mode: implement` with: issue, PR, worktree, branch, spec path, frozen SHA, oracle command (skills: the code-mode columns of the skills-map; stacks per the repo; UI → `design-system`, `frontend-design`, `shadcn` per the repo). The implementation must follow the spec's sections: exact request/response contracts on endpoints; screens pixel-perfect against the prototype references and spec tokens; every DoD bullet covered by the spec's tests, never weakening the frozen oracle.

**Verify** (re-running everything yourself): oracle green, no xfail left; lint, typecheck, and repo tests green; `git diff <frozen-sha>..HEAD` touches neither the spec nor the oracle case logic (removing xfail is expected); commits on remote.

- `blocked reason=spec-amendment-needed` → return to phase 3 with the amendment as a finding (counts against the round limit); re-freeze; resume phase 4.
- `blocked reason=attempts-exhausted` → `blocked`, attaching the failing test output.

### Phase 5 — code-review ↔ apply-fixes (max 3 rounds)

Per round:

1. **Review**: spawn `dummy-code-review` with issue + comments, frozen spec path, PR comments, worktree, base branch, head SHA and, from round 2 on, the fix diff plus the earlier findings.
2. **Post** each finding as an inline PR comment (file + line), with a failure scenario and solution.
3. `verdict: clean` → phase 6.
4. A finding with `contradicts_spec: true` whose fix requires changing the spec → treat as an amendment (flow 2's phase 3).
5. **Fixes**: spawn `dummy-impl` in `mode: fix` with the findings.
6. **Verify**: re-run oracle + lint + typecheck + tests. Red → return to `dummy-impl` (counts as a round).
7. Answer every finding comment with the commit that resolved it, or with the reason it was not applied.

Still with blocker/major after the 3rd round → `blocked reason=code-review-exhausted`.

### Phase 6 — finalize

1. PR title from issue + spec + implementation, in the repo's commit style.
2. PR body: summary of changes; issue link; spec path and frozen SHA; evidence (commands run and results); UI/API decisions taken during implementation; decisions by default; spec amendments; unapplied findings and why; rounds used.
3. Link the PR to the issue per the profile (closing keywords only link on a default base; on a slice base, link explicitly and comment on the issue).
4. Move the board card per the profile. Remove the claim.
5. Final marker `phase=code-review status=done`.
6. Deliver to the user: PR link, decisions by default for them to validate, rounds used per loop.

---

## Flow 4 — post-implementation code review

**Enters with**: an open PR link carrying implementation and a frozen spec. **Exits with**: change suggestions (human and review) applied or answered, re-review clean, PR updated. Serves PRs from any path.

**Precondition**: a frozen spec (SHA) and implementation in the diff. Missing → `blocked reason=no-spec` or `no-implementation`.

Loop, max 3 rounds (sharing the round limit with flow 3's, when the PR came from the dummy):

1. **Collect unresolved human review comments** (`gh pr view --comments`, review comments, and threads): each code/behavior change request becomes a `kind: human` finding, with its source (author + comment snippet). A question with no change request is not a finding.
2. **Own review**: spawn `dummy-code-review` for a fresh round, passing the human findings so it doesn't duplicate them (confirming one is allowed, with its own scenario). Flow 4 reviewers never apply fixes — read-only.
3. **Post** to the PR the new findings only (not posted before), each with a failure scenario and solution.
4. `verdict: clean` and no pending human finding → end, go to step 6.
5. **Fixes**: spawn `dummy-impl` in `mode: fix` with the round's human findings + own blocker/major findings. **Verify**: oracle + lint + typecheck + tests re-run; re-review the fix diff (step 1→2, counts as a round). A finding requiring a spec change → `blocked reason=spec-amendment-needed`.
6. Answer every pending human comment with the commit that resolved it, or with the reason it was not applied. Update the PR body: evidence of commands, unapplied findings and why, rounds used.
7. Marker `phase=review-flow status=done round=<n>`.

Still with blocker/major or open human suggestions after the 3rd round → `blocked reason=code-review-exhausted`, listing what remains on the PR.

---

## Chain /dummy

`/dummy <issue>` = preflight → flow 1 → flow 2 → flow 3, without pauses between them (only at the UI gate or `blocked`). State and resume: each phase's markers live on the issue/PR; re-running `/dummy` with the same link resumes from the first not-done phase. Flow 4 is not part of the chain: run `/dummy-review` afterwards, when review comments arrive.

## `blocked` outputs

Always with: flow, reason, evidence, and the exact action that unblocks. Re-running the command with the same link resumes from the marker.

| reason | Unblocked by |
|---|---|
| `no-profile` | creating a profile for the repo |
| `claimed` | freeing the issue |
| `ui-decision` | answering the UI gate |
| `awaiting-prototype` | prototype approved |
| `not-ready` | running `/dummy-ready` first |
| `no-spec` | running `/dummy-spec` first |
| `no-implementation` | implementing the PR (e.g., `/dummy-code`) |
| `fan-out` | splitting the issue per repo |
| `scope-change` | deciding the scope on the issue |
| `spec-amendment-needed` | amending the spec (returns to flow 2's cycle) |
| `review-exhausted` / `code-review-exhausted` | reading the remaining findings on the PR |
| `attempts-exhausted` | checking the attached failure |
| `phase-failed` | checking the agent error |
