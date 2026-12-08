# IPSafe

Node.js CommonJS CLI (`bin/ipsafe.js`) and library (`lib/ipsafe.js`) that runs a single HTTP probe (2xx status and optional body match) before executing a command.
Docs: [README](README.md) · [English Guide](docs/README.en.md) · [Logo Usage](docs/01-logo-usage.md) · [Retrospective](Retrospective.md)

## Commands & Pitfalls

- Dual lockfiles (`package-lock.json` + `bun.lock`): use `npm ci` locally; CI uses frozen `bun.lock` with lifecycle scripts blocked—keep both lockfiles synced.
- Verification (`npm run verify`, `npm run test:coverage`, `npm run lint`) runs `scripts/ensure-patches.js` first; Vitest (not Jest) is the test runner.
- Release: local `npm publish` only (no CI publish workflow); `prepublishOnly` runs `npm run verify && npm run verify:packed-install`.

## Invariants

- Single-request probe semantics only (2xx status and optional body match, then exec); no continuous monitoring or geo/proxy verification.
- Default probe URL is `https://www.google.com`; never bake production secrets into `ipsafe.config.json`.
- Keep CommonJS format (`bin/ipsafe.js` CLI, `lib/ipsafe.js` library) with JSDoc `checkJs` types (`tsc --noEmit`).
- Isolate tests with HTTP mocks or an owned loopback receiver; never rely on live external/production URLs as the sole test probe.

## Quality Exceptions

Follows `system1-quality` ([quality-slots.yml](.github/workflows/quality-slots.yml)).

- `L1 Unit` enforces 90% statements/functions/lines and 85% branches (`allowOnly: false`, `passWithNoTests: false`).
- `B1 Build`: `N/A` (plain JS CLI without build step); `L2 Runtime` / `L3 Integration` / `L4 E2E`: `N/A` (no server or browser UI).
- `P1 Package` (`npm run verify:packed-install`) is `enforced` in CI and `prepublishOnly`; no local pre-push hook (`G1`/`G2` run in CI on both lockfiles).
- Release (`npm publish`) is `manual`.
