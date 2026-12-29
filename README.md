# Workflow

A collection of reusable GitHub Actions workflows. Based on Mise. Inspired by [sxzz/workflows](https://github.com/sxzz/workflows).

## Actions

### Setup Mise

Setup mise environment for your workflow.

#### Cache Support

Cache support is powered by [`actions/cache`](https://github.com/actions/cache).

There are some cache presets supported via the `cache-preset` input:

- `aube` — Caches the store reported by `aube store path`, keyed by OS, architecture and `aube-lock.yaml` or `pnpm-lock.yaml`.
- `nub` — Caches the [nub virtual store](https://nubjs.com/docs/install/virtual-store#one-symlink-per-package) at the path reported by `nub store path`, keyed by OS, architecture and `nub.lock`.
- `eslint` — Caches ESLint's lint cache at the default `.eslintcache` location, keyed by OS, architecture and the dependency lockfile (`aube-lock.yaml`, `pnpm-lock.yaml` or `nub.lock`). Run ESLint with `--cache --cache-strategy content` for stable hits on fresh checkouts.
- `mise-task` — Sets `MISE_TASK_CACHE_DIR` to `${{ runner.temp }}/mise-task-cache` and caches that directory, keyed by OS, architecture, `cache-scope` and job. Requires `cache = { enabled = true }` in your `mise.toml` tasks. mise stores data under `$MISE_TASK_CACHE_DIR/v2`; the preset caches the parent directory.

You can pass a single preset or comma-separated multiple:

```yaml
- uses: lumirelle/workflows/setup-mise@main
  with:
    cache-preset: 'aube,mise-task'
```

Each preset runs as an independent cache step with its own key and path.

For matrix jobs, pass `matrix.runtime` as `cache-scope` so each runtime gets its own mise task cache. Leave it empty for non-matrix jobs:

```yaml
- uses: lumirelle/workflows/setup-mise@main
  with:
    cache-preset: 'aube,mise-task'
    cache-scope: ${{ matrix.runtime }}
```

## Workflows

Every runnable step is optional: pass an empty string for its input to skip it. When a step is the only step of a job, the whole job is skipped (including its setup).

```yaml
jobs:
  ci:
    uses: lumirelle/workflows/.github/workflows/ci.yml@v12
    with:
      check: '' # skip `mise run check`
      test: '' # skip `mise run test`
```

### Job specific cache presets

For the workflow who has more than one jobs inside, there are job specific cache presets.

For example, the CI workflow has two jobs: `check` & `test`. To cache ESLint for the check job only:

```yaml
jobs:
  ci:
    uses: lumirelle/workflows/.github/workflows/ci.yml@v12
    with:
      cache-preset: nub
      check-cache-preset: 'nub,eslint'
```

> [!Note]
> For the workflow who has only one job, `cache-preset` is enough.

### CI

- [ci.yml](./.github/workflows/ci.yml): A workflow for continuous integration, runs `mise run check` & `mise run test` by default
- [ci-autofix.yml](./.github/workflows/ci-autofix.yml): A workflow for continuous integration with autofix, runs `mise run fix` by default
- [ci-coverage.yml](./.github/workflows/ci-coverage.yml): A workflow for continuous integration with code coverage, runs `mise run test --coverage` by default
  - Set `repository` to `owner/repo` to keep running coverage tests on forks but only upload results from the specified repository. By default, all callers upload.

### Dependency Upgrades

Under **Settings → Actions → General → Workflow permissions**, enable **Allow GitHub Actions to create and approve pull requests**.

- [upgrade.yml](./.github/workflows/upgrade.yml): Opens [mise upgrade PRs](https://mise.jdx.dev/dev-tools/upgrade-prs.html).

### Release

Replace `owner/repo` in the [examples](./examples) with your repository name. Copy `ci.yml` alongside `release.yml` so tagged releases run the same CI checks before publishing, and copy `ci-coverage.yml` as well if the release should also run coverage.

- [release.yml](./.github/workflows/release.yml): A workflow for releasing a new version, runs `mise run changelog` && `mise run publish` by default
- [release-commit.yml](./.github/workflows/release-commit.yml): A workflow for generating a release commit, runs `mise run publish-commit` by default. It only runs on pushes to `main` and skips release commits, which are detected by the `chore: release` commit message prefix.
