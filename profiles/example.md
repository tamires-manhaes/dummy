# Profile: example

Profile template. Copy to `profiles/<your-project>.md` and adjust. Everything specific to the target project lives here; the dummy's playbook and agents name no project.

Real profiles stay out of git by default (see `.gitignore`): they usually carry private repo names and internal conventions.

```yaml
match:
  # issues from these repos use this profile
  - owner/repo
workspace: ~/code
root: ~/code/repo          # repo holding the project's playbooks and docs
```

## Where the code lives

If the issue lands in one repo and the code lives in another, say here how to resolve the code repo (a line in the issue body, parent issue, label). If it's the same repo, say that.

## Branches

- **Base**: where to cut from and where the PR points (e.g., `develop`; or the parent feature's branch, if the issue declares one). Never the production branch.
- **Feature**: naming pattern, e.g. `feat/<NN>-<desc>`.
- Say whether CI runs on PRs with that base. If not, lint, typecheck, tests, and the oracle run locally.

## Worktree

Where to create each issue's worktree, e.g. `~/code/<repo>-wt-<NN>`. Say whether the main checkout is shared across sessions.

## Playbooks and artifacts (relative to `root`)

Optional. If the project has documents defining how to refine issues, the spec format, or the implementation mechanics, list them; the agents follow them. Without them, agents follow only their own instructions.

```yaml
playbooks:
  refine:    docs/how-to-refine.md
  spec:      docs/how-to-spec.md
  implement: docs/how-to-implement.md
artifacts:
  issue:     docs/templates/issue.md
  spec:      docs/templates/spec.md
principles:  docs/principles.md
features_dir: docs/features
```

## Issue

- Ready label: e.g. `agent:ready`.
- Type routing: what to do with bug and task (the dummy only proceeds with enhancement/feature).
- Where specs live, e.g. `docs/specs/<YYYYMMDD>-<slug>.md`.

## Link and board

- How the PR references the issue (`Closes #NN`, `Part of owner/repo#NN`).
- Closing keywords only link when the base is the default branch; say what to do otherwise.
- Board: which project, and which column to move the card to when finalizing.

## Product decisions

Lookup order for an open decision: repo code and docs → features directory → recommended option recorded as a Decision by default.

## Skills (optional)

Empty or absent → agents use the flow's column in `docs/skills-map.md` (dummy repo) by condition. If listed, that list wins for that phase (no need to repeat everything: list only what applies).

```yaml
skills:
  refine: []     # defaults: spec-driven-development, writing-for-agents
  spec:   []     # stack/UI/API skills that apply to the spec in this repo
  impl:   []     # repo stacks; UI/verification when applicable
  review: []     # defaults: code-review (+ web-design-guidelines if the diff touches UI)
```
