# Cyole's Skills

A personal collection of [Agent Skills](https://agentskills.io/home) reflecting Cyole's preferences, experience, and best practices, along with usage documentation for the tools. Adapted from [antfu/skills](https://github.com/antfu/skills).

## Installation

To install skills from this repo directly, use the [skills](https://github.com/vercel-labs/skills) CLI:

```bash
pnpx skills add cyole/skills --skill='*'
```

or to install all of them globally:

```bash
pnpx skills add cyole/skills --skill='*' -g
```

## Skills

This repo includes skills from different sources with different scopes.

### Hand-maintained Skills

> Opinionated

Manually maintained with preferred tools, setup conventions, and workflows.

| Skill | Description |
|-------|-------------|
| [cyole](skills/cyole) | Cyole's preferences and best practices for app/library projects (eslint, pnpm, vitest, vue, etc.) |
| [cyole-cloudflare](skills/cyole-cloudflare) | Manage Cloudflare domains/DNS/SSL/cache, R2, D1, KV, Workers, Pages, Tunnels, and Images via the unified `cf` CLI (v1.1.0+) |
| [cyole-create-pr](skills/cyole-create-pr) | Open reviewable PRs: Conventional Commits title, evidence-based body, before/after screenshots via `gh --attach` (adapted from [moeru-ai/airi](https://github.com/moeru-ai/airi/blob/main/.agents/skills/create-pr/SKILL.md)) |
| [cyole-query](skills/cyole-query) | Interview the user about a plan or decision in rounds via the agent's question tool until reaching shared understanding (adapted from [mattpocock/skills](https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md)) |
| [cyole-repo-security](skills/cyole-repo-security) | Audit, harden, and triage GitHub repository and organization security: Actions workflows, secrets and environments, repo and org rulesets, member/collaborator permissions, 2FA/PAT/OAuth policies, npm Trusted Publishing (OIDC) branch binding, supply-chain defaults, and stolen-token workflow exfiltration incidents |
| [cyole-simplify](skills/cyole-simplify) | Simplify the current PR or changes with an ablation study: keep only what is proven needed, with just-right abstraction, minimal, robust, and universal code |
| [cyole-upgrade-deps](skills/cyole-upgrade-deps) | Upgrade dependencies with taze: migrate majors from their changelogs, ask before user-facing breaking changes, dedupe the lockfile, verify checks, and open a PR |

### Skills Generated from Official Documentation

> Unopinionated but with tilted focus (e.g. TypeScript, ESM, Composition API, and other modern stacks)

Generated from official documentation.

| Skill | Description | Source |
|-------|-------------|--------|
| [vue](skills/vue) | Vue.js core - reactivity, components, composition API | [vuejs/docs](https://github.com/vuejs/docs) |
| [nuxt](skills/nuxt) | Nuxt framework - file-based routing, server routes, modules | [nuxt/nuxt](https://github.com/nuxt/nuxt) |
| [pinia](skills/pinia) | Pinia - intuitive, type-safe state management for Vue | [vuejs/pinia](https://github.com/vuejs/pinia) |
| [vite](skills/vite) | Vite build tool - config, plugins, SSR, library mode | [vitejs/vite](https://github.com/vitejs/vite) |
| [vitepress](skills/vitepress) | VitePress - static site generator powered by Vite | [vuejs/vitepress](https://github.com/vuejs/vitepress) |
| [vitest](skills/vitest) | Vitest - unit testing framework powered by Vite | [vitest-dev/vitest](https://github.com/vitest-dev/vitest) |
| [unocss](skills/unocss) | UnoCSS - atomic CSS engine, presets, transformers | [unocss/unocss](https://github.com/unocss/unocss) |
| [pnpm](skills/pnpm) | pnpm - fast, disk space efficient package manager | [pnpm/pnpm.io](https://github.com/pnpm/pnpm.io) |
| [nitro](skills/nitro) | Nitro - framework-agnostic server toolkit | [nitrojs/nitro](https://github.com/nitrojs/nitro) |
| [tsdown](skills/tsdown) | tsdown - library bundler powered by Rolldown and Oxc | [rolldown/tsdown](https://github.com/rolldown/tsdown) |

## Generate Your Own Skills

Fork this project to create your own customized skill collection.

1. Fork or clone this repository
2. Install dependencies: `pnpm install`
3. Update `meta.ts` with your own projects and skill sources
4. Run `pnpm start cleanup` to remove existing sources and skills
5. Run `pnpm start init` to clone the sources
6. Run `pnpm start sync` to pull the latest source docs
7. Ask your agent to `Generate skills for \<project\>` (recommended one at a time to manage token usage)

See [AGENTS.md](AGENTS.md) for detailed generation guidelines.

## License

Skills and the scripts in this repository are [MIT](LICENSE) licensed.
