# Changelog

## 2.0.0 (2026-12-22)

-   Renamed package from `obs-client` to `@maks0u/obs-client`
-   Migrated codebase to TypeScript (strict mode, Node 26) with published output and type declarations in `dist/` (`main: dist/index.js`, `types: dist/index.d.ts`)
-   Replaced async calls in constructors with static async `create()` factory methods on `AudioInput`, `Scene`, and `Stream` (constructors and `init()` are now private)
-   Exported shared TypeScript types from `src/types.ts` via the package entry point
-   Added `build`, `prebuild`, `typecheck`, `pretest`, and `format` scripts in `package.json` and updated tests to import from `dist/index.js`
-   Added GitHub Actions workflow (`.github/workflows/npm-publish.yml`) for staged npm publishing via OIDC Trusted Publishing on `v*` tags (`next` for `-rc`, `latest` otherwise)
-   Updated `README.md` with expanded usage documentation
-   Updated dependencies

## 1.2.0 (2025-02-02)

-   Added biome configuration
-   Fixed a bug that caused the connection to fail when init() was called multiple times at once

## 1.1.0 (2024-08-15)

-   Added support for hotkeys
-   Added support for .env file in tests

## 1.0.0 (2024-07-21)

First release
