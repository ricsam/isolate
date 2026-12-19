# Contributing

## Development

The repository installs its dependencies with [Bun](https://bun.sh) (`bun.lock`). The library, its tests and the
native addon run on Node.js 24.

```sh
git submodule update --init --recursive  # vendor/isolated-vm
bun install                              # also compiles the vendored @ricsam/isolated-vm addon
bun run build
bun run typecheck
bunx playwright install chromium         # once, for the browser tests
bun run test
```

- `vendor/isolated-vm` is a workspace package. Its `install` script builds the addon with `node-gyp` (a pinned
  devDependency) when `bun install` runs; `bun run --cwd vendor/isolated-vm rebuild` rebuilds it and
  `bun run --cwd vendor/isolated-vm test` runs its own tests.
- `bunfig.toml` only installs package versions published at least 3 days ago (`minimumReleaseAge`), except the
  owner's own packages listed in `minimumReleaseAgeExcludes`. `bun install --frozen-lockfile` installs the locked
  versions as they are.
- Releases still publish with the npm CLI: the publish workflow installs with Bun, and `changeset publish` runs
  `npm publish` (trusted publishing with provenance).

## Public API Design Rules

When adding or evolving public APIs in this repository, follow these rules:

1. **One public core contract per feature**
   - Expose one stable options shape for a feature.
   - Avoid parallel public modes that represent the same capability.

2. **Convenience belongs in helpers**
   - Put ergonomic shortcuts in helper constructors/functions.
   - Keep runtime/client options focused on transport-agnostic behavior.

3. **Avoid mutually-exclusive mode fields**
   - Do not put competing mode selectors in one options object (for example, `page` vs `handler`).
   - Prefer a single field in core options, with helpers adapting host-specific inputs.

4. **Keep contracts expandable**
   - Add optional fields when extending behavior.
   - Avoid introducing unions that force callers into divergent code paths.

## Current Legacy Candidates (documented, not yet removed)

- `eval(code, filenameOrOptions)` overload:
  - Preferred API is `eval(code, { filename })`.
- `testEnvironment: boolean | object`:
  - Keep for compatibility for now; revisit in a future cleanup.
