# Skills → flows

Map of the installable skills that extend each phase. Skills are **optional**: if a skill is not installed, the phase proceeds without it — a skill is criteria/context material, never a gate, and never overrides rules (neither this repo's nor the frozen spec's).

## Where skills live and how to load them

Installation (once, global): `npx skills add <owner/repo> --skill <name> -g -y` → lands in `~/.agents/skills/<name>/SKILL.md`, and may also exist as `<component repo>/.agents/skills/<name>/SKILL.md` (per-project install). The agent loads the `SKILL.md` from the first existing path, in this order:

1. The chosen profile's `skills:` field (when it lists skills for the phase, that list is final)
2. `<component repo>/.agents/skills/<name>/SKILL.md` (per-project install wins over global)
3. `~/.agents/skills/<name>/SKILL.md`

None exists → proceed without the skill.

## Table

| Skill | Source | agent:ready | make-spec | code-mode | code-review (flow 4) | When |
|---|---|---|---|---|---|---|
| spec-driven-development | addyosmani/agent-skills | ✓ | ✓ | — | — | always |
| writing-for-agents | mattpocock/skills | ✓ | ✓ | — | — | always |
| codebase-design | mattpocock/skills | — | ✓ | — | — | always |
| fastify-best-practices | mcollina/skills | — | ✓ | ✓ | ✓ | issue/repo touches a backend API |
| prisma-client-api | prisma/skills | — | ✓ | ✓ | ✓ | repo uses Prisma |
| prisma-database-setup | prisma/skills | — | ✓ | ✓ | ✓ | repo uses Prisma (schema/migrations) |
| docker-compose-patterns | docker/skills | — | ✓ | ✓ | ✓ | local env uses Docker Compose |
| turborepo | vercel/turborepo | — | ✓ | ✓ | ✓ | repo is a Turborepo monorepo |
| turborepo-monorepo | giuseppe-trisciuoglio/developer-kit | — | ✓ | ✓ | ✓ | repo is a Turborepo monorepo |
| design-system | nextlevelbuilder/ui-ux-pro-max-skill | — | ✓ | ✓ | ✓ | issue touches UI |
| tailwind-design-system | wshobson/agents | — | ✓ | ✓ | ✓ | repo uses Tailwind |
| shadcn | shadcn-ui/ui | — | ✓ | ✓ | ✓ | repo uses shadcn/ui |
| frontend-design | anthropics/skills | — | ✓ | ✓ | ✓ | issue touches UI |
| webapp-testing | anthropics/skills | — | ✓ | ✓ | ✓ | oracle involves UI/e2e |
| nextjs-best-practices | sickn33/agentic-awesome-skills | — | ✓ | ✓ | ✓ | repo uses Next.js |
| nextjs-react-typescript | mindrally/skills | — | ✓ | ✓ | ✓ | repo uses Next.js/React/TS |
| next-best-practices | vercel-labs/openreview | — | ✓ | ✓ | ✓ | repo uses Next.js |
| next-bundle-optimizer | vercel/next.js | — | — | ✓ | ✓ | repo uses Next.js (perf/bundle) |
| vercel-react-best-practices | vercel-labs/agent-skills | — | ✓ | ✓ | ✓ | repo uses React |
| typescript-best-practices | cursor/plugins | — | ✓ | ✓ | ✓ | repo uses TypeScript |
| zustand | vercel-labs/json-render | — | ✓ | ✓ | ✓ | repo uses Zustand |
| code-review | mattpocock/skills | — | — | ✓ | ✓ | review phase |
| web-design-guidelines | vercel-labs/agent-skills | — | — | ✓ | ✓ | review phase, diff touches UI |

(Note: `code-review` and `web-design-guidelines` also apply to flow 4, `dummy-review`.)

## Installation

```bash
cmds=(
  "sickn33/agentic-awesome-skills nextjs-best-practices"
  "mindrally/skills nextjs-react-typescript"
  "mcollina/skills fastify-best-practices"
  "nextlevelbuilder/ui-ux-pro-max-skill design-system"
  "wshobson/agents tailwind-design-system"
  "vercel/turborepo turborepo"
  "giuseppe-trisciuoglio/developer-kit turborepo-monorepo"
  "prisma/skills prisma-client-api"
  "prisma/skills prisma-database-setup"
  "anthropics/skills frontend-design"
  "mattpocock/skills codebase-design"
  "mattpocock/skills code-review"
  "vercel-labs/agent-skills vercel-react-best-practices"
  "vercel-labs/agent-skills web-design-guidelines"
  "mattpocock/skills writing-for-agents"
  "anthropics/skills webapp-testing"
  "docker/skills docker-compose-patterns"
  "shadcn-ui/ui shadcn"
  "cursor/plugins typescript-best-practices"
  "vercel/next.js next-bundle-optimizer"
  "vercel-labs/openreview next-best-practices"
  "vercel-labs/json-render zustand"
  "addyosmani/agent-skills spec-driven-development"
)
while read -r src skill; do
  echo ">>> $skill ($src)"
  npx -y skills add "$src" --skill "$skill" -g -y
done <<< "$(printf '%s\n' "${cmds[@]}")"
```

## Rules for agent use

- Skills never override: agent rules (`agents/*.md`), the frozen spec, or the target repo's `CLAUDE.md`/`AGENTS.md`. On conflict → the repo/agent rule wins.
- The profile may narrow/replace the per-phase list (the `skills:` field).
- Missing skill ≠ blocked. The agent proceeds on its own instructions.
