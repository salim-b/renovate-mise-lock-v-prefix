# Renovate rewrites a bare `mise` pin with the release tag's `v` prefix when a `mise.lock` is present

Minimal reproduction for https://github.com/renovatebot/renovate/discussions/48961.

## Files

- `mise.toml` pins `jactionlint` to `2.7.1` (bare spelling).
- `mise.lock` is reduced from `mise lock` output and locks `jactionlint` at `2.7.1`; mise records the bare version, while the release tag is `v2.7.1`. Renovate reads only the lock's `version`.
- `renovate.json` uses `config:recommended`.

## Current behavior

Renovate updates the pin to the newest release, using the release tag's `v` prefix:

```diff
-jactionlint = { version = "2.7.1", workflow = "release.yaml" }
+jactionlint = { version = "v2.7.2", workflow = "release.yaml" }
```

`2.7.2` was the newest release when this repository was created (2026-12-14).

Removing `mise.lock` (same `mise.toml`, same pin) makes Renovate write `2.7.2`.

## Expected behavior

The new value keeps the manifest's spelling: `2.7.1` → `2.7.2`.

## Reproduce locally

```bash
GITHUB_TOKEN="$(gh auth token)" LOG_LEVEL=debug \
  npx --yes renovate@45.30.1 --platform=local 2>&1 | tee /tmp/renovate-mise-lock.log

grep -o '"newValue":[^,}]*' /tmp/renovate-mise-lock.log
# actual:   "newValue":"v2.7.2"
# expected: "newValue":"2.7.2"
```

Reproduced with Renovate 45.30.1 (Mend-hosted and CLI); the same behavior is on `main` and in 45.35.0.
