# pnpm `update` leaves catalog-referencing `overrides` stale in the lockfile

Minimal reproduction for a pnpm bug: when `pnpm.overrides` reference a
[catalog](https://pnpm.io/catalogs) (e.g. `overrides: { foo: 'catalog:' }`),
`pnpm update` bumps the catalog entry but leaves the **resolved** `overrides`
value in `pnpm-lock.yaml` pointing at the old version. The lockfile's `catalogs`
section advances while `overrides` stays stale, so the lockfile becomes
internally inconsistent and a later `pnpm install --frozen-lockfile` fails with
`ERR_PNPM_LOCKFILE_CONFIG_MISMATCH`.

## Versions

- pnpm `11.5.1` (pinned via `packageManager`). The bug reproduces on the whole
  pnpm 11.x line.

## Setup

- `pnpm-workspace.yaml` defines a catalog `is-positive: ^1.0.0` and a
  `catalog:` override (scoped to `demo-parent>is-positive` so it does not shadow
  the direct dependency).
- `package.json` depends on `is-positive: catalog:`.
- The committed `pnpm-lock.yaml` is consistent, so a fresh
  `pnpm install --frozen-lockfile` passes.

## Steps to reproduce

```sh
pnpm install --frozen-lockfile   # passes: lockfile is consistent

pnpm update --latest             # bumps the catalog: is-positive ^1.0.0 -> ^3.1.0
pnpm install --frozen-lockfile   # FAILS
```

## Expected

After `pnpm update --latest` regenerates `pnpm-lock.yaml`, the lockfile should
be internally consistent and `pnpm install --frozen-lockfile` should pass.

## Actual

`pnpm update --latest` writes:

- `pnpm-lock.yaml#catalogs.default.is-positive` -> `{ specifier: ^3.1.0, version: 3.1.0 }` (bumped)
- `pnpm-lock.yaml#overrides['demo-parent>is-positive']` -> `^1.0.0` (**stale**, should be `^3.1.0`)

so `pnpm install --frozen-lockfile` fails:

```
ERR_PNPM_LOCKFILE_CONFIG_MISMATCH  Cannot proceed with the frozen installation.
The current "overrides" configuration doesn't match the value found in the lockfile
```

Running a plain `pnpm install` (non-frozen) afterwards reconciles the lockfile,
which is why this currently "requires re-running install".
