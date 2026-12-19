# IPSafe

Node.js CommonJS CLI (`bin/ipsafe.js`) and library (`lib/ipsafe.js`) that runs a single HTTP probe (2xx status and optional body match) before executing a command.
Docs: [README](README.md) · [English Guide](docs/README.en.md) · [Logo Usage](docs/01-logo-usage.md) · [Retrospective](Retrospective.md)

## Commands & Pitfalls

- Dual lockfiles (`bun.lock` + `package-lock.json`): keep both lockfiles synced (`g2-dependencies` scans both). Dev tooling runs on Bun 1.5.0; `P1: Package` (`verify:packed-install`) still uses Node/npm.
- Local checks: `bun run check` (`bun fmt --check --no-script` + `bun lint --no-script --max-warnings=0` + `bun check --no-script`), `bun run test`, `bun run test:coverage`, `bun run verify`.
- Local hook: `.githooks/pre-commit` (`core.hooksPath = .githooks`) runs staged `bun fmt`/`bun lint`, index-snapshot `bun check` + `bun test --coverage`, and `gitleaks`.
- Release: local `npm publish` only (no CI publish workflow); `prepublishOnly` runs `bun run verify && bun run verify:packed-install`.

## Invariants

- Single-request probe semantics only (2xx status and optional body match, then exec); no continuous monitoring or geo/proxy verification.
- Default probe URL is `https://www.google.com`; never bake production secrets into `ipsafe.config.json`.
- Keep CommonJS format (`bin/ipsafe.js` CLI, `lib/ipsafe.js` library) with JSDoc `checkJs` types (`bun check --no-script`).
- Isolate tests with HTTP mocks or an owned loopback receiver; never rely on live external/production URLs as the sole test probe.

## Quality Exceptions

Follows `system1-quality` ([quality-slots.yml](.github/workflows/quality-slots.yml)).

- `L1 Unit` uses `bun test --coverage` + `base-ci` `lcov_gate.ts` enforcing aggregate 90% lines and 90% functions across `bin/**/*.js` and `lib/**/*.js` (`index.js` and `integrations/claude-code.js` sit outside L1 coverage, matching the prior Vitest config). `bun test` omits `BRF/BRH` branch records in `lcov.info` and ignores `/* v8 ignore else */` comments; `bun lint` enforces `bun:test/no-focused-tests` and `bun:test/no-disabled-tests` (and `bun test` rejects 0 tests).
- `S2 Lint` (`bunfig.toml`): `bun lint` has no Biome `security/noSecrets` rule (covered by `G1: Secrets` `gitleaks`); `css/*`, `html/*`, and `performance/noDelete` are not applicable or absent in `bun lint`.
- `B1 Build`: `N/A` (plain JS CLI without build step); `L2 Runtime` / `L3 Integration` / `L4 E2E`: `N/A` (no server or browser UI).
- `P1 Package` (`npm run verify:packed-install`) is `enforced` in CI and `prepublishOnly`; no local pre-push hook (`G1`/`G2` run in CI on both lockfiles).
- Release (`npm publish`) is `manual`.
