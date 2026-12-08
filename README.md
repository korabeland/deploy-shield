# Deploy Shield

[![CI](https://github.com/korabeland/deploy-shield/actions/workflows/ci.yml/badge.svg)](https://github.com/korabeland/deploy-shield/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> Badge URLs above point at `korabeland/deploy-shield`, the template's own repo. **After cloning, update the `OWNER/REPO` in both badge URLs to your new repo** — see the maintainer checklist below.

AI agents meet whatever quality bar you set. The pipeline *is* the bar: Deploy Shield is a reusable **GitHub template repository** for TypeScript monorepos that enforces a layered set of quality gates — pre-commit, pre-push, CI, and nightly — with auto-deploy disabled everywhere so that **CI is the only path to production**. No green, no deploy.

## The four gate tiers

```mermaid
flowchart TD
    A["Tier 1 — Pre-commit\n(lefthook, ~3-5s)\ngitleaks, eslint, prettier,\ndependency-cruiser, shellcheck/yamllint/actionlint"] --> B["Tier 2 — Pre-push\n(lefthook)\ntests, typecheck, jscpd, knip,\nchanged-file coverage, pnpm audit + osv-scanner"]
    B --> C["Tier 3 — CI on PR\n(GitHub Actions, gate aggregator)\n10 checks: lint, typecheck, architecture,\nknip, tests-build, quality, secrets, workflow-lint,\nosv, self-verify"]
    C --> D["Deploy\n(push to this repo's main, CI-only)\nvercel build + vercel deploy --prebuilt"]
    E["Tier 4 — Nightly\n(scheduled)\nsemgrep, stryker mutation, license audit"] -.->|"red run files/updates\na labeled GitHub issue"| F[GitHub Issue]
    C -.->|"deploys stay governed by Tier 3"| E
```

## Quickstart

1. Click **Use this template** on GitHub (or `degit`/clone this repo).
2. Bootstrap the clone:
   ```bash
   scripts/setup.sh
   ```
   or manually:
   ```bash
   mise install && pnpm install && lefthook install
   ```
3. `scripts/setup.sh` also imports the branch-protection ruleset, prompts for Vercel secrets, and creates the nightly-failure label — see [Vercel setup](#vercel-setup) below.

## What runs where

| Tier | Trigger | Jobs |
|---|---|---|
| Pre-commit (`lefthook.yml`) | Every local commit | `gitleaks`, `eslint`, `prettier`, `dependency-cruiser`, `shellcheck` / `yamllint` / `actionlint` (glob-gated) |
| Pre-push (`lefthook.yml`) | Every local push | `test`, `typecheck`, `jscpd`, `knip`, `changed-coverage`, `audit` (`pnpm audit --audit-level high`), `osv-scanner` |
| CI on PR (`.github/workflows/ci.yml`) | Every PR + push to `main` | `lint`, `typecheck`, `architecture`, `knip`, `tests-build`, `quality`, `secrets`, `workflow-lint`, `osv`, `self-verify` — all required via the `gate` aggregator |
| Nightly (`.github/workflows/nightly.yml`) | Scheduled (03:00 UTC) + manual dispatch | `semgrep`, `mutation` (Stryker, per-package matrix), `licenses` — a red run files/updates a deduplicated `nightly-failure` issue |

## Thresholds

Every threshold lives in a visible config file, never hardcoded in a script.

| Threshold | Value | File |
|---|---|---|
| Changed-file coverage | 85% | `package.json` → `deployShield.changedFileCoverage` |
| Duplication | <3% | `.jscpd.json` → `threshold` |
| Mutation score (visible bar) | `high: 80` | `packages/contracts/stryker.config.json`, `services/example-service/stryker.config.json` → `thresholds.high` |
| Mutation score (failure line) | `break: 70` | same files → `thresholds.break` — **documented ratchet: raise `break` 70 → 80 once the score is stable**, matching `high` |
| Dead code (unused files, exports, dependencies) | 0 issues | `knip.jsonc` (entry points per workspace; baseline of known exceptions, each with a reason) |
| Lint warnings | 0 | `lint` script in `package.json` (`eslint . --max-warnings 0`) |
| Dependency audit severity | `high` | `lefthook.yml` pre-push `audit` job (`pnpm audit --audit-level high`) |
| License allowlist | see below | `.github/workflows/nightly.yml` → `licenses` job, `ALLOWED_LICENSES` env |

## Adding a service

Copy `services/example-service` to `services/<your-service>`. A service may import `@deploy-shield/contracts` and its own code — nothing else. `dependency-cruiser` (`.dependency-cruiser.cjs`) enforces this as a hard error: cross-service imports and imports of any `packages/*` other than `contracts` both fail the `architecture` gate. Give the new service its own `stryker.config.json` and `vitest.config.ts`, matching the ones already in `services/example-service`.

Services integrate with each other over HTTP against the shapes published in `packages/contracts`, never by importing each other's source.

## Database-per-service

Database-per-service is a documented **convention**, not something v1's tooling enforces — carried over from SPEC.md. Nothing in the gates checks for it; keep each service's persistence isolated by discipline.

## Vercel setup

- Secrets: `VERCEL_TOKEN` (repo secret). Variables: `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID` — these are identifiers, not credentials, which is why they're variables. `scripts/setup.sh` prompts for all three; non-interactively (agents, CI), set them directly:
  ```bash
  printf '%s' "$VERCEL_TOKEN" | gh secret set VERCEL_TOKEN
  gh variable set VERCEL_ORG_ID --body "<org id>"
  gh variable set VERCEL_PROJECT_ID --body "<project id>"
  ```
- **Where the two IDs come from:** run `npx vercel link --yes --project <name>` inside `services/example-service` — it creates the project if it doesn't exist and writes both IDs to `.vercel/project.json`. Create the token separately at <https://vercel.com/account/tokens>, scoped to the same team that owns the project (an account-scoped token can't reach a team-owned project). Two artifacts the CLI leaves behind are safe to delete: a redundant per-service `.gitignore` (the root one already covers `.vercel/` and `.env*`) and an `.env.local` holding a short-lived OIDC token that CI deploys don't use.
- **The project's Root Directory must be set** to the service path (`services/example-service`). `scripts/setup.sh` does this; there's no CLI flag, so it goes through the REST API. This is load-bearing for pnpm monorepos: the deploy workflow runs the Vercel CLI from the **repo root** rather than passing `--cwd <service>`, because with `--cwd` Vercel resolves workspace symlinks relative to the git root but joins them onto the cwd, yielding a doubled path (`services/example-service/services/example-service/node_modules/…`) and failing every deploy.
- **Never put test files under `api/`.** Vercel compiles every file in that directory into its own serverless function, so a colocated `handlers.test.ts` deploys as a live public endpoint. This repo keeps service tests in `src/` and ships a `.vercelignore` excluding `*.test.ts` as a second guard.
- **Entrypoints must use named HTTP-method exports** (`export function GET(request: Request)`) or `export default { fetch }`. A bare `export default function handler(request)` is read as the legacy `(req, res)` signature: the returned `Response` is discarded, the response is never ended, and every request hangs to a 504. It typechecks and passes unit tests either way — only the smoke test catches it.
- **Previews stay private; CI authenticates.** `scripts/smoke-test.sh` reaches protected deployments with a [Protection Bypass for Automation](https://vercel.com/docs/deployment-protection/methods-to-bypass-deployment-protection/protection-bypass-automation) secret stored as `VERCEL_AUTOMATION_BYPASS_SECRET`. Generate one with `PATCH /v1/projects/{id}/protection-bypass`. Without the secret a protected deployment answers 401/302 and the smoke test fails loudly rather than silently passing.
- **Production is public on Vercel's free plan, and you cannot turn that off.** Setting `deploymentType: "all"` is rejected with `428 invalid_sso_protection`; `all_except_custom_domains` is the ceiling and protects previews only. Assume anything this template deploys to production is world-readable — keep the deployed surface to endpoints you are content to expose, or run the project on a plan that supports production authentication.
- Vercel's **git auto-deploy integration must stay OFF**. `services/example-service/vercel.json` sets `"git": {"deploymentEnabled": false}` declaratively — this survives someone later reconnecting the git integration in the dashboard; the dashboard toggle alone does not.
- Preview deploys run on every PR push; since the Vercel bot doesn't comment on CLI-driven deploys, the workflow posts/updates a sticky PR comment with the preview URL itself.
- Production deploys run only after a successful CI workflow caused by a push to this repository's own `main` branch. Pull request runs cannot deploy. The `workflow_run` trigger keeps "no green, no deploy" structural even for ruleset-bypassing pushes.
- **Org-owned repos**: `gitleaks-action` requires a `GITLEAKS_LICENSE` secret for organization-owned repositories (personal-account repos are exempt). Set it before the `secrets` CI job will run cleanly on an org repo.

## GUI git client PATH gotcha

lefthook hooks launched by GUI git clients (e.g. some IDE integrations, GUI Git apps) often run with a minimal `PATH` that excludes mise's shim directory. If a hook reports a tool as "missing" even though `mise install` succeeded, add mise's shims to that client's `PATH`, or run `eval "$(mise activate zsh)"` (adjust for your shell) in the environment the client launches from.

## Documented limitations

- **No update propagation to clones.** GitHub's template mechanism copies files once, at clone time. There is no mechanism that pushes later template changes into existing clones — releases (`CHANGELOG.md` + GitHub releases) are the only signal that a clone is behind.
- **Branch-protection rulesets need a public repo or a paid plan on private repos.** Classic branch protection has the identical constraint, so there is no free fallback. `scripts/setup.sh` detects the 403/422, warns, and skips that step — every other step still completes.
- **No quality-trend dashboard.** This is the one real loss from not using a hosted product like SonarCloud; metrics exist per-run in CI logs/artifacts only.

## Maintainer checklist (repo metadata, not cloneable)

GitHub template settings don't clone with the repo — re-apply these after "Use this template":

- Mark the new repo as a **Template repository** (or unmark, for a normal downstream project) in Settings.
- Set topics: `template-repository`, `typescript`, `monorepo`, `ci-cd`, `quality-gates`, `ai-generated-code`.
- Set a social-preview image.
- Update the badge `OWNER/REPO` at the top of this README to the new repo's path.
- Keep one deliberately-broken demo PR open (fake secret + cross-service import) showing the red `gate` check as a live demo.
- Cut a GitHub release with a matching `CHANGELOG.md` entry for each version bump.
- Downstream clones: update the `LICENSE` copyright holder if your organization requires it (the template ships MIT under the template author's name).

See [SPEC.md](SPEC.md) for the full design and locked decisions, [AGENTS.md](AGENTS.md) for the rules every downstream agent must follow, and [docs/maintaining.md](docs/maintaining.md) for template-authoring guidance.
