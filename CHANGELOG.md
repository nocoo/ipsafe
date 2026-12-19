# Changelog

All notable changes to this project will be documented in this file.

## [1.0.9] - 2026-12-19

### Changed

- Migrate dev tooling from Vitest/Biome/TypeScript/Husky to Bun 1.5.0 native `bun test`, `bun lint`, `bun fmt`, `bun check`, and `.githooks/pre-commit`.
- Bump `nocoo/base-ci` workflow actions from `v2026.27` to `v2026.28` (`bun-check`, `bun-lint-fmt`, `bun-test`).
- Synchronize `ipsafe.config.json` and `lib/ipsafe.js` default and fallback `User-Agent` strings to `ipsafe/1.0.9`.
