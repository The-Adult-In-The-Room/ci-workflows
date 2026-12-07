# CI/CD Standards for ci-workflows

This repository (`The-Adult-In-The-Room/ci-workflows`) is the single source of truth for reusable GitHub Actions workflows and composite actions shared across:

- `The-Adult-In-The-Room/blog`
- `The-Adult-In-The-Room/portfolio`
- `The-Adult-In-The-Room/poe2-tools`

Any change here propagates, via immutable semver tags, to every consumer. Treat the interface as a published API.

## Core principles

1. **Consumers pin to immutable semver tags, never branches.** A consumer reference looks like `The-Adult-In-The-Room/ci-workflows/.github/workflows/verify.yml@v2.2.0`.
2. **Internal self-references inside this repo must also be immutable tags or SHAs.** When cutting a release, update all `The-Adult-In-The-Room/ci-workflows/…@<tag>` refs in the same commit.
3. **Check names are a public API.** Keep them stable once consumers depend on them: `CI / lint-and-test`, `CI / acceptance`, `CI / verify`, `CI / deploy`, `CI / smoke`, `CI / rollback`, `CI / regression`, `CI / lighthouse`.
4. **Composite actions must never use relative `uses:` paths.** They run in the consumer's checkout, so `uses: ./...` resolves against the wrong repo.
5. **Artifact names must be filesystem-agnostic.** Never interpolate an input directly into an artifact name; derive a sanitized name in a step and forward `steps.<id>.outputs.<name>`.
6. **Inputs forwarded into execution must be safe to omit.** Every workflow_call input that reaches a `run:` or `with:` must either have a `default` or be `required: true`, and must declare a `type`.
7. **Required secrets must have descriptions.** Consumers cannot guess what to pass.

## Standard consumer shape

Each consumer repo should expose:

- `npm run verify` — typecheck, lint, format, unit tests
- `npm run build` — production build
- `test:e2e:acceptance` — acceptance e2e suite (runs against a local build or dev server)
- `test:e2e:smoke` — smoke e2e suite (run by `deploy-and-smoke.yml` against the deployed URL)
- `test:e2e:regression` — scheduled regression suite against production
- `.nvmrc` — Node version
- Dependabot config that watches `github-actions` and groups `The-Adult-In-The-Room/ci-workflows` bumps separately from third-party actions.

## e2e testing

All e2e jobs use [Lightpanda](https://github.com/lightpanda-io/browser) for fast, consistent headless testing. Since `@lightpanda/browser` v2, the browser binary ships in the package's optional platform dependencies, so consumers get it from `npm ci` with no separate install step.

## Workflows and actions in this repo

Reusable workflows (consumers reference these via `workflow_call`):

| Kind | Name | Path | Purpose |
|------|------|------|---------|
| Composite action | `setup-node` | `.github/actions/setup-node` | Install Node.js from `.nvmrc` and run `npm ci`. |
| Composite action | `playwright-test` | `.github/actions/playwright-test` | Run a Playwright e2e npm script. |
| Reusable workflow | `verify` | `.github/workflows/verify.yml` | PR gate: lint/test + acceptance e2e + optional Lighthouse CI. |
| Reusable workflow | `deploy-and-smoke` | `.github/workflows/deploy-and-smoke.yml` | Deploy to Railway, run smoke e2e tests, and roll back on failure. |
| Reusable workflow | `smoke` | `.github/workflows/smoke.yml` | Smoke e2e tests against a provided base URL. |
| Reusable workflow | `regression` | `.github/workflows/regression.yml` | Scheduled regression tests against a production URL. |
| Reusable workflow | `dependabot-auto-merge` | `.github/workflows/dependabot-auto-merge.yml` | Auto-merge Dependabot PRs after `CI / verify` passes. |
| Reusable workflow | `lighthouse` | `.github/workflows/lighthouse.yml` | Run Lighthouse CI against a build. |

Internal workflows (prefixed with `_`; these run in this repo only and are not part of the public API):

| Name | Path | Purpose |
|------|------|---------|
| `_release` | `.github/workflows/_release.yml` | Cut a semver release: rewrite internal refs, run checks, tag, and push. |
| `_publish-wiki` | `.github/workflows/_publish-wiki.yml` | Sync `wiki/` to the GitHub wiki on push to `main` and on published releases. |
| `_self-check` | `.github/workflows/_self-check.yml` | PR gate for this repo: lint workflows and run the contract checker. |

## Contract validation

Before declaring any change complete, run:

```bash
npm test         # unit tests for the contract rules
npm run contract # validate .github/** against the contract rules
```

The contract checker lives in `scripts/contract-check.ts` and enforces six rules that `actionlint` cannot see. It is a hard gate. Do not bypass it.

## Scripts

All tooling in `scripts/` is TypeScript, executed directly by Node's native type stripping (`node scripts/foo.ts`). Never create `.js`/`.mjs` scripts here — there is no build step and none is wanted. New scripts must follow the conventions of the existing ones:

- Strict TypeScript per `tsconfig.json`; `npm run typecheck` must pass.
- Pure logic lives in exported functions, covered by a colocated `foo.test.ts` run with `node --test` (`npm test`). Only I/O and orchestration stay unexported.
- A main guard (`import.meta.url === pathToFileURL(resolve(process.argv[1])).href`) keeps imports side-effect free so tests can import the module.

## Release process

When cutting a release:

1. Update internal `The-Adult-In-The-Room/ci-workflows/…@<tag>` refs to the new tag in the same commit.
2. Update `wiki/` if the release changes consumer-facing behavior, inputs, or check names. The `_publish-wiki.yml` workflow syncs `wiki/` to the GitHub wiki on every push to `main` and on every published release.
3. Create an exact semver tag, e.g. `v1.0.2` or `v2.0.0`.
4. Never move a tag after publishing.
5. For breaking changes (renamed input, changed default, renamed check), cut a major version (`v2.0.0`) and let consumers opt in via reviewed PRs.

The [Release workflow](https://github.com/The-Adult-In-The-Room/ci-workflows/actions/workflows/_release.yml) automates steps 1–3: it rewrites internal refs, runs the contract check and tests, verifies every ref matches the new tag, then commits, tags, and pushes. See `wiki/Release-Process.md` for CLI usage and the manual fallback.

## Cross-repo consistency

When working in this repo, always ask: "How does this change affect blog, portfolio, and poe2-tools?" If a change requires consumers to update their inputs, scripts, or check names, it is a breaking change and needs a major version bump plus migration notes.

When applying these workflows in a consumer repo, ensure:

- The caller job is named `CI`.
- The reference uses an immutable semver tag.
- The consumer exposes the expected npm scripts and `.nvmrc`.
- Branch protection requires `CI / verify`.
- Dependabot is configured to bump `github-actions` and group `ci-workflows` references.
