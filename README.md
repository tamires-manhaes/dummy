# dummy

A raw GitHub issue to a PR with spec, tests, and reviewed implementation — on any coding agent CLI. 4 flows: each runs standalone and resumes from its marker.

```
/dummy-ready <issue>    # make issue agent:ready — raw issue → DoR-complete
/dummy-spec <issue>     # make spec — branch + reviewed and frozen spec pack, non-draft PR
/dummy-code <issue>     # code mode — implementation + code review on the open PR
/dummy-review <PR>      # post-implementation code review — PR comment suggestions + fixes
/dummy <issue>          # chains flows 1→3, single command
```

Returns the PR link, linked to the issue and ready for human review — or `blocked`, with the reason and what unblocks it. Never merges.

## What it's for

Coding agents are good at writing code and bad at the surrounding discipline: they take a vague issue, start editing immediately, write tests that pass whatever was implemented, and review their own work with the same context that produced it. The result looks done and isn't — unverifiable claims, scope drift, "the agent said tests pass".

dummy turns a single issue into a **verified pipeline of independent agents** with these invariants:

- **Nothing is implemented before the spec is frozen.** The spec pack (context, references, explicit scope, DoR, DoD, API contracts, prototype references) is written, reviewed by a separate model, revised until clean, and only then frozen by SHA. Implementation happens against that SHA.
- **Every acceptance criterion has an executable oracle.** Tests are authored in the spec phase, must *fail* at baseline (strict xfail), and turn green only when the implementation makes them pass. "Done" is defined by a test that existed before the code and is run by you.
- **Whoever reviews never wrote.** Spec review, code review, and post-implementation review run in independent, read-only agents on your strongest model. Findings are posted to the PR; a different agent applies the fixes.
- **The orchestrator verifies artifacts, not claims.** After every phase it re-checks branch/PR/SHA/labels via `gh`/`git` and re-runs the tests itself. A report that doesn't match the artifact fails the phase.
- **You are never asked to trust, only to decide.** Open product decisions become explicit *Decisions by default* recorded in the spec. The only human gates are the UI prototype decision and the final review.
- **It never merges.** No auto-merge, no force-push. The PR is left open, linked to the issue, ready for your review.

Use it when an issue should become a completed, review-ready PR without hand-holding — and skip it for one-line bug fixes or work you want to drive manually.

## With vs. without dummy

Same issue, same coding agent, two different runs:

| | Coding agent **without** dummy | Coding agent **with** dummy |
|---|---|---|
| **Input** | A raw issue (a sentence, a link, a partial idea) | Same raw issue |
| **Start** | The agent starts editing immediately, inventing its own interpretation of scope | Flow 1 refines the issue first: context, existing patterns, resolved product decisions, UI gate — nothing is written until the issue is DoR-complete |
| **Contract** | "Understood what you meant" — implicit, unverifiable | A frozen spec pack: references, in/out scope, DoR, DoD, per-endpoint request/response (API), prototype references + tokens (UI) |
| **Tests** | The agent writes tests *after* the code, tuned to the implementation | An executable oracle is authored *in the spec phase*, must fail at baseline (strict xfail), and turns green as the implementation lands |
| **Review** | The agent reviews its own change in the same context that wrote it ("looks good") | Independent read-only reviewers on the strongest model, up to 3 adversarial rounds each for spec and code, findings tracked on the PR until clean |
| **Product decisions** | Agent picks behavior silently mid-code | Decision-by-default policy: precedent found → cited; none found → chosen and recorded as an explicit Decision by default in the spec, listed at the end |
| **UI** | Agent invents a page; hope it matches your design | Pixel-perfect against prototype references and design system tokens; if the issue touches UI and no prototype exists, the flow stops and asks you once |
| **You find problems later** | Re-prompt and hope; the agent re-writes with no memory of what it promised | `/dummy-review`: collects the PR's human comments + a fresh independent review and applies fixes in bounded rounds, answering every comment |
| **Verification** | Trust the transcript | The orchestrator re-checks every artifact (`gh`/`git`) and re-runs every test itself; the PR body carries the evidence |
| **State** | A long chat you can't resume across sessions | Markers on the issue/PR; re-running the same command resumes from the interrupted phase |
| **Failure mode** | Confident wrong output | `blocked` with the reason, the evidence, and the exact action that unblocks it |

The agent model is the same. What changes is the **process around it**: refine first, specify with an oracle, implement against the frozen spec, review independently, verify artifacts — never merge something nobody checked.

## How it works

Four flows, each standalone and resumable by its marker (`<!-- dummy:phase=… -->` on the issue/PR):

| Flow | Command | Enters with | Exits with |
|---|---|---|---|
| 1. make issue agent:ready | `/dummy-ready` | raw issue | refined issue, DoR-complete, carrying everything for a robust spec |
| 2. make spec | `/dummy-spec` | agent:ready issue | issue branch, spec pack (references, scope, DoR, DoD, API request/response, prototype references for pixel-perfect UI, test oracle), spec review by a sub-agent until clean and frozen, open PR |
| 3. code mode | `/dummy-code` | frozen spec + PR | implementation on the PR — pixel-perfect UI on the design system, request/response contracts, spec test coverage — + code review and fixes |
| 4. code review | `/dummy-review` | implemented PR + frozen spec | change suggestions from PR comments + own review, applied in rounds until clean, fixes committed |

`/dummy <issue>` chains flows 1 → 3 in one command. Flow 4 is a post-phase: re-run it whenever new review comments land on the PR.

Under the hood:

- **The orchestrator** (your main session) runs preflight, spawns one agent per phase, verifies artifacts, posts GitHub comments, freezes the spec. Full mechanics: [`docs/playbook.md`](docs/playbook.md) — the single source of truth every command reads.
- **Five phase agents** (`agents/`, 2 tiers): `dummy-refine`, `dummy-spec`, `dummy-impl` author on the secondary model; `dummy-spec-review` and `dummy-code-review` review read-only on the primary model. Whoever reviews is never the author.
- **Hard limits**: 3 spec review rounds, 3 implementation attempts, 3 code review rounds per PR — then `blocked`, not infinite loops.
- **Flow 4 protocol**: unresolved human review comments become findings `kind: human` (with author + snippet); the independent reviewer runs a fresh round; fixes apply via `dummy-impl` in `mode: fix`; every comment gets an answer — the commit that resolved it or the reason it wasn't applied.
- **Skills** (optional): framework/design/review skills (Next.js, Fastify, Prisma, shadcn, Tailwind, spec-driven development…) calibrate criteria per flow. Skill → flow → condition map: [`docs/skills-map.md`](docs/skills-map.md). Skills never override the frozen spec or the target repo's rules.
- **Profiles** (per target project): repos covered, base branches, worktree location, the project's own playbooks/spec formats, ready label, PR↔issue linking, board. The playbook and agents name no project.

On the happy path the human is only called at the **UI gate**: an issue touching UI stops and asks once — proceed without a prototype (independently generated) or wait for one. Everything else runs without pause.

## Installation

Requirements: `bash` 3.2+, `git`, an authenticated [`gh`](https://cli.github.com/) with access to your repos, and one or more of the supported CLIs with autonomous shell. Optional: Node/npx to install the global skills.

```bash
git clone https://github.com/tamires-manhaes/dummy.git
cd dummy
scripts/install.sh            # installs into the CLIs detected on the machine
```

Other forms:

```bash
scripts/install.sh --list                     # what was detected
scripts/install.sh codex goose                # specific targets
scripts/install.sh all                        # all targets
scripts/install.sh cursor --project ~/code/x  # into the project, not the user
scripts/install.sh --uninstall                # removes everything the installer created
scripts/install.sh --uninstall gemini         # removes one target only
```

Installed files point at this clone's path (`DUMMY_HOME`). Moved the repo → run the installer again. An existing file that is not dummy's is never overwritten without `--force`. Edited `agents/` or `commands/` → `scripts/install.sh --reapply` regenerates everything installed.

### CLI support

| CLI | Target | How to invoke | Mode | What gets installed |
|---|---|---|---|---|
| Claude Code | `claude` | `/dummy <link>` | subagents | `~/.claude/commands/`: `dummy`, `dummy-ready`, `dummy-spec`, `dummy-code`, `dummy-review`, `dummy-models` + 5 agents in `~/.claude/agents/` |
| Codex CLI | `codex` | `$dummy <link>` | subagents | skill in `~/.agents/skills/dummy/` + 5 agents in `~/.codex/agents/` |
| Cursor | `cursor` | `/dummy <link>` | subagents¹ | skill in `~/.cursor/skills/dummy/` + 5 agents in `~/.cursor/agents/` |
| Gemini CLI | `gemini` | `/dummy <link>` | subagents | `~/.gemini/commands/dummy.toml` + 5 agents in `~/.gemini/agents/` |
| OpenCode | `opencode` | `/dummy <link>` | subagents | `~/.config/opencode/commands/dummy.md` + 5 agents in `~/.config/opencode/agents/` |
| Cline | `cline` | `/dummy <link>` | inline | skill in `~/.cline/skills/dummy/` |
| Goose | `goose` | `goose run --recipe … --params issue_url=<link>`² | inline | recipe in `~/.config/goose/recipes/dummy.yaml` |
| Aider | `aider` | `dummy-aider <link>` | **partial**³ | wrapper in `~/.local/bin/dummy-aider` |
| anything else | `generic` | paste the prompt | inline | `dist/dummy.prompt.md` |

¹ The `cursor-agent` (CLI) only reads subagents from the project. To have them in the CLI: `scripts/install.sh cursor --project <repo>`. In the editor, the per-user install suffices.
² To get `/dummy` on Goose, add the snippet the installer prints (`slash_commands`) to `~/.config/goose/config.yaml`. The installer does not edit your config.
³ Aider does not execute shell commands suggested by the model. The wrapper loads everything read-only; shell steps come out as a command list for you. Not an autonomous loop.

With `--project DIR`, paths become project-relative (`DIR/.claude`, `DIR/.agents` + `DIR/.codex`, `DIR/.cursor`, `DIR/.cline`, `DIR/.gemini`, `DIR/.opencode`). Goose, Aider, and `generic` are always per-user.

**Modes** — *subagents* (Claude Code, Codex, Cursor, Gemini, OpenCode): each phase is a separate agent, which is what gives reviews independence. *Inline* (Cline, Goose, Aider, generic): the orchestrator plays each phase itself following `agents/<phase>.md`; reviews lose independence, so the playbook orders re-reading everything from disk and, when the harness allows, running reviews on a different model/session.

### Models

| Tier | Role | Phases |
|---|---|---|
| **primary** | the strongest you have: reviews | `review-spec`, `code-review` |
| **secondary** | authors | `make-agent-ready`, `make-spec`, `implement-issue`, fixes |

```bash
scripts/dummy-models show                                   # what each CLI uses today
scripts/dummy-models set --target claude claude-fable-5-2 claude-opus-4-8
scripts/dummy-models set                                    # asks interactively
scripts/dummy-models reset --target codex
```

On Claude Code: `/dummy-models [<primary> <secondary>]`. Repo defaults ([`config/models.defaults.conf`](config/models.defaults.conf)): Fable 5.2 primary, Opus 4.8 secondary; other CLIs inherit the session model until set. Your choices live in `~/.config/dummy/models.conf`, outside the repo. After `set`/`reset`, installed CLIs regenerate automatically — open a new session to load. Which tier each agent runs lives in the `tier:` field of `agents/*`.

### Skills (optional, recommended)

```bash
# full list at the end of docs/skills-map.md
npx skills add mattpocock/skills --skill code-review -g -y
```

Installed globally into `~/.agents/skills/` (or per-project into `<repo>/.agents/skills/`). Load order per phase: profile `skills:` → target repo → global. Missing skill → the flow proceeds without it. Skills never override the frozen spec or the target repo's `CLAUDE.md`/`AGENTS.md`.

## Configuration

### Profiles

Everything specific to the target project lives in a profile: which repos, base-branch rule, where to create the worktree, the project's playbooks and spec formats, the ready label, how to link the PR and move the board card. Copy [`profiles/example.md`](profiles/example.md) to `profiles/<your-project>.md` and adjust. Real profiles stay out of git (`.gitignore`) because they usually carry private repo names. An issue from a repo with no profile → `blocked reason=no-profile`.

### Resume and blockers

State lives in `<!-- dummy:phase=… -->` markers on the issue and PR. Re-running the command with the same link resumes from the flow's first incomplete phase. Each `blocked` output names the reason, attaches evidence, and states the exact action that unblocks (full table at the end of the playbook): missing profile, claimed issue, UI gate answer, prototype approval, `not-ready`, `no-spec`, `no-implementation`, fan-out, scope change, spec amendment, exhausted review rounds, failing phase.

## Contributing

```
agents/      per-phase instructions; `tier:` in the frontmatter says which model
commands/    dummy.md (chain), ready/spec/code/review.md (flows), dummy-models.md, dummy.portable.md
config/      models.defaults.conf — default models per CLI
docs/        playbook.md (source of truth) and skills-map.md
profiles/    per-target-project configuration
scripts/     install.sh, dummy-models
```

- **The playbook is the contract.** Commands are thin shims; the entire loop mechanics live in `docs/playbook.md`. Behavior changes go there first; keep the shims' "Non-negotiables" consistent with it.
- **Editing anything in `agents/` or `commands/`** must be followed by `scripts/install.sh --reapply` — installed formats are generated from those sources. Keep the installer's per-target generators in sync if you add one.
- **Adding a CLI target**: extend `scripts/install.sh` (`detected()`, an `install_<target>` function, `ALL_TARGETS`, and the uninstall patterns), then document the row in this README's CLI table. The installer targets bash 3.2 (macOS) — no bash 4 features.
- **Adding a skill to the map**: install it (`npx skills add <owner/repo> --skill <name> -g -y`), add a row to `docs/skills-map.md` (with source + flow columns + condition), and include it in that file's install block. Skills are criteria, never gates — don't wire them as preconditions.
- **Structure changes** on agents keep the structured output blocks stable; other tooling parses them.
- **PRs**: keep changes per-file coherent, update both the playbook and affected shims in the same change, and run `bash -n scripts/install.sh scripts/dummy-models`. There is no test suite yet — see Status.

## Status

- Tested: the installer (install, uninstall, `--project`, overwrite guard), `dummy-models` (set, reset, inherit, regeneration), and the syntactic validity of generated files (TOML, YAML, frontmatter).
- **Not yet tested**: a full flow run on any CLI.
- Each CLI's conventions checked against official docs on 2026-11-24. Points the docs don't cover and may vary by version: how Codex, Cursor, and Cline pass text typed after the skill name (the prompt treats it as "the link that came with the command" and asks if it can't find one); Cline's agent format (hence inline); OpenCode's agent schema on versions before config V2.
