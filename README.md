# Workflow

A collection of reusable GitHub Actions workflows for my self. Based on Mise. Inspired by [sxzz/workflows](https://github.com/sxzz/workflows).

To make your own workflows, just fork this.

## Actions

### Setup Mise

Setup [Mise](https://mise.jdx.dev) environment for your workflow.

#### Cache Support

Cache support is powered by [`actions/cache`](https://github.com/actions/cache).

There are some cache presets supported via the `cache-preset` input:

- `aube` — Caches the store reported by `aube store path`, keyed by OS, architecture and `aube-lock.yaml` or `pnpm-lock.yaml`.
- `nub` — Caches the [nub virtual store](https://nubjs.com/docs/install/virtual-store#one-symlink-per-package) at the path reported by `nub store path`, keyed by OS, architecture and `nub.lock`.
- `eslint` — Caches ESLint's lint cache at the default `.eslintcache` location, keyed by OS, architecture and the dependency lockfile (`aube-lock.yaml`, `pnpm-lock.yaml` or `nub.lock`). Run ESLint with `--cache --cache-strategy content` for stable hits on fresh checkouts.
- `mise-task` — Sets `MISE_TASK_CACHE_DIR` to `${{ runner.temp }}/mise-task-cache` and caches that directory, keyed by OS, architecture, `cache-scope` and job. Requires `cache = { enabled = true }` in your `mise.toml` tasks. mise stores data under `$MISE_TASK_CACHE_DIR/v2`; the preset caches the parent directory.

You can pass a single preset or comma-separated multiple:

```yaml
- uses: lumirelle/workflows/setup-mise@v13
  with:
    cache-preset: 'aube,mise-task'
```

Each preset runs as an independent cache step with its own key and path.

For matrix jobs, pass `matrix.runtime` as `cache-scope` so each runtime gets its own mise task cache. Leave it empty for non-matrix jobs:

```yaml
- uses: lumirelle/workflows/setup-mise@v13
  with:
    cache-preset: 'aube,mise-task'
    cache-scope: ${{ matrix.runtime }}
```

## Workflows

Use the [examples guide](examples/README.md) to choose workflows based on your project.

Every runnable step is optional: pass an empty string for its input to skip it. When a step is the only step of a job, the whole job is skipped (including its setup).

```yaml
jobs:
  ci:
    uses: lumirelle/workflows/.github/workflows/ci.yml@v13
    permissions:
      contents: read
    with:
      test: '' # Run checks without the test matrix.
```

### Job-Specific Cache Presets

The CI workflow accepts `check-cache-preset` and `test-cache-preset`. Each falls back to `cache-preset`.

For example, to cache ESLint for the check job only:

```yaml
jobs:
  ci:
    uses: lumirelle/workflows/.github/workflows/ci.yml@v13
    permissions:
      contents: read
    with:
      cache-preset: nub
      check-cache-preset: 'nub,eslint'
```

> [!Note]
> For the workflow who has only one job, `cache-preset` is enough.

### CI & Coverage

- [ci.yml](./.github/workflows/ci.yml): Runs `mise run check` and `mise run test` in parallel by default.
- [coverage.yml](./.github/workflows/coverage.yml): Runs `mise run test --coverage` by default.

### Release

- [release.yml](./.github/workflows/release.yml): Runs `mise run changelog`, `mise run build` & `mise run publish` by default.
- [release-commit.yml](./.github/workflows/release-commit.yml): Runs `mise run build` and `mise run publish-commit` by default.

### Dependency Upgrades

Under **Settings → Actions → General → Workflow permissions**, enable **Allow GitHub Actions to create and approve pull requests**.

- [upgrade.yml](./.github/workflows/upgrade.yml): Opens [mise upgrade PRs](https://mise.jdx.dev/dev-tools/upgrade-prs.html).
