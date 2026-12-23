# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.11] - 2026-12-23

Automated dependency release; no code changes.

### Changed

- ci: bump github/codeql-action from 4.39.5 to 4.39.6 in the actions-minor-patch group (#80)
- deps: bump @types/node from 26.6.11 to 26.6.12 in the npm-minor-patch group (#79)
- deps: bump the npm-minor-patch group with 3 updates (#81)
- ci: bump github/codeql-action from 4.39.6 to 4.39.7 in the actions-minor-patch group (#82)
- deps: bump hono from 4.13.18 to 4.13.28 (#83)

## [1.0.10] - 2026-12-10

Dependency release; no code changes.

### Security

- deps: bump cross-spawn from 7.0.6 to 7.1.2 (#77), a production dependency,
  clearing a high-severity Dependabot alert

### Changed

- Gate dependency resolution at 3 days (#71, #73)
- deps: bump prettier from 3.9.10 to 3.10.2 in the npm-minor-patch group (#72, #78)
- deps: bump @types/node (#76)
- ci: bump github/codeql-action (#74, #75)

## [1.0.9] - 2026-11-18

Automated dependency release; no code changes.

### Changed

- ci: bump github/codeql-action from 4.39.1 to 4.39.2 in the actions-minor-patch group (#67)
- deps: bump @types/node from 26.6.5 to 26.6.6 in the npm-minor-patch group (#66)
- deps: bump hono from 4.13.13 to 4.13.18 (#68)
- ci: bump github/codeql-action from 4.39.2 to 4.39.3 in the actions-minor-patch group (#69)

## [1.0.8] - 2026-11-04

Automated dependency release; no code changes.

### Changed

- ci: Bump github/codeql-action from 4.38.3 to 4.39.0 in the actions-minor-patch group (#60)
- ci: weekly auto-release of bot-merged dependency updates (#61)
- deps: Bump @hono/node-server from 2.0.11 to 2.1.6 (#62)
- deps: bump @modelcontextprotocol/sdk from 1.32.1 to 1.32.2 in the npm-minor-patch group (#63)
- ci: bump github/codeql-action from 4.39.0 to 4.39.1 in the actions-minor-patch group (#64)

## [1.0.6] - 2026-10-22

Security rebuild; no code, dependency or behavior changes.

### Security

- Rebuilt on the current `cgr.dev/chainguard/node` base, picking up Node.js
  26.12.1 from the October 2026 Node.js security release (four high-severity
  fixes, including the Brotli decoder out-of-bounds write CVE-2026-111497 and
  two TLS hostname-verification bypasses). v1.0.5 was built on 2026-10-20, a
  day before that release.

## [1.0.5] - 2026-10-20

Dependency-refresh release; no behavior or API changes.

### Changed

- `zod` 4.6.5 → 4.6.7 (#56), the one production dependency in the group.
- Dev: `@types/node` 26.6.4 → 26.6.5 and `prettier` 3.9.9 → 3.9.10 (#56).
- CI: `github/codeql-action` 4.38.2 → 4.38.3 (#57).
- CI: the required `scan` check now starts the built image and runs
  `make docker-smoke` (an MCP `initialize`) against it, so an image that builds
  but crashes at startup fails the PR (#58).

## [1.0.4] - 2026-10-13

### Changed

- **Fewer Dependabot PRs.** Each ecosystem (`npm`, `docker`, `github-actions`)
  now groups its minor + patch bumps into a single weekly PR, and a 7-day
  `cooldown` skips releases until they have settled, so a burst of upstream
  releases arrives as one bump to the latest rather than a PR each. Major bumps
  still come as individual PRs, and security updates are not delayed by the
  cooldown.

## [1.0.3] - 2026-10-12

### Changed

- Removed five transitive packages (`fast-uri`, `hono`, `ip-address`,
  `proxy-addr`, `qs`) that #51 had promoted to direct `dependencies` though
  nothing imports them; the lockfile still pins their patched versions (#52).
  `fast-uri@^4` in particular never reached the code it targeted — `ajv` keeps
  its own nested `fast-uri@3.1.8`.
- `package.json` is now `"private": true`. The package is distributed only as a
  Docker image, so this blocks an accidental `npm publish` to the public
  registry (#53).

## [1.0.2] - 2026-10-06

_Recorded retroactively: this release was tagged and published by an automated
dependency-update run from commit `0cc3b0a`, which is not on `main` (#51 was
squash-merged separately), and it skipped this changelog._

### Security

- Transitive dependency updates: `proxy-addr` 2.0.7 → 2.0.8 (critical
  advisory), `hono` 4.13.7 → 4.13.13, `ip-address` 10.7.2 → 10.7.3,
  `fast-uri` 3.1.7 → 3.1.8.

### Changed

- `@modelcontextprotocol/sdk` 1.30.1 → 1.32.1 and `zod` 3 → 4.

## [1.0.1] - 2026-09-29

### Fixed

- The image now reports its real version. `v1.0.0` was tagged from the GitHub
  web UI instead of `make release`, so `package.json` was never bumped and the
  published `1.0.0` images report `0.1.0` from `server_info` and the MCP
  handshake. `package.json` is back in step, and `1.0.1` reports `1.0.1`.

### Added

- The `publish` and `publish-dockerhub` workflows now fail before building if
  the pushed tag doesn't match the `package.json` version, so a release created
  outside `make release` can't publish a mislabeled image.

### Changed

- Approved the `esbuild` and `fsevents` install scripts in `allowScripts`,
  silencing npm's unapproved-install-script warning on `npm ci`.

## [1.0.0] - 2026-09-29

### Known issues

- The published `1.0.0` images report version `0.1.0` (fixed in 1.0.1).

### Changed

- Routine Dependabot bumps, including `@modelcontextprotocol/sdk` `1.30.1`,
  `tsx`, `prettier`, `@types/node`, and GitHub Actions.

### Security

- Bumped the transitive `fast-uri` (via `@modelcontextprotocol/sdk` → `ajv`)
  to `3.1.4`, clearing the high-severity
  [GHSA-v2hh-gcrm-f6hx](https://github.com/advisories/GHSA-v2hh-gcrm-f6hx)
  (host confusion via literal backslash) that was failing the `npm-audit` gate.
- Added a `@hono/node-server` `overrides` entry pinning it to `^2.0.11` to clear
  [GHSA-frvp-7c67-39w9](https://github.com/advisories/GHSA-frvp-7c67-39w9)
  (moderate `serve-static` path traversal). The SDK pins `^1.19.9` and the
  advisory has no patched 1.x line, so the range can only be cleared by moving
  to the 2.x adapter. Safe here — the SDK imports only `getRequestListener`
  (unchanged in 2.x, never the vulnerable `serveStatic`), and 2.x's Node ≥20
  requirement is already met by our `engines`. Temporary until the SDK widens
  its range ([typescript-sdk#2531](https://github.com/modelcontextprotocol/typescript-sdk/issues/2531))
  or we move to SDK v2. `npm audit --omit=dev` now reports 0 vulnerabilities.
- Bumped three more transitive dependencies (all lockfile-only, within their
  parents' existing ranges) to clear a failing `npm-audit` run:
  - `fast-uri` `3.1.4` → `3.1.5` (via `ajv`) for the high-severity
    [GHSA-7p8r-x3mc-p8w7](https://github.com/advisories/GHSA-7p8r-x3mc-p8w7)
    — a follow-on host-confusion bypass (backslash authority introducer) that
    re-flagged the version the previous bump landed on.
  - `ip-address` `10.2.0` → `10.4.0` (via `express-rate-limit`) for the
    high-severity SSRF / trust-boundary bypasses
    [GHSA-mwp4-54f8-5fhr](https://github.com/advisories/GHSA-mwp4-54f8-5fhr),
    [GHSA-4xrf-jv44-h6hh](https://github.com/advisories/GHSA-4xrf-jv44-h6hh),
    and [GHSA-22jq-vg5j-6vgg](https://github.com/advisories/GHSA-22jq-vg5j-6vgg).
  - `hono` `4.12.30` → `4.13.0` for the moderate
    [GHSA-8j4g-w8fx-2239](https://github.com/advisories/GHSA-8j4g-w8fx-2239)
    (ReDoS in the CORS middleware). Below the gate's `--audit-level=high`
    threshold, but it came free with the same lockfile refresh.

  `npm audit` (with and without `--omit=dev`) reports 0 vulnerabilities.

## [0.1.0] - 2026-07-14

### Added

- Initial release: a minimal MCP server built with **TypeScript** and the
  official [`@modelcontextprotocol/sdk`](https://www.npmjs.com/package/@modelcontextprotocol/sdk),
  exposing two tools —
  - `server_info()` — a health/status check reporting the app name, version,
    uptime, supported greeting languages, and default language.
  - `greet(language?, name?)` — a friendly greeting in one of a handful of
    languages (english, spanish, french, german, italian, portuguese, japanese,
    hawaiian), defaulting to English. Accepts a language name, alternate
    spelling, or ISO code (case-insensitive), and an optional `name` to
    personalize the message.
- Serves over **stdio** (default) or **streamable HTTP** (`MCP_TRANSPORT=http`),
  selected at runtime; the MCP endpoint is `/mcp`.
- A test suite driven through an in-memory client
  (`InMemoryTransport.createLinkedPair`) in `tests/server.test.ts`, plus unit
  tests for the greeting resolver/builder in `tests/greetings.test.ts`, run with
  the built-in Node test runner.
- Multi-stage **Docker** build compiling the TypeScript and running it on a
  distroless Chainguard/Wolfi Node base (`cgr.dev/chainguard/node`) that runs as
  a non-root user with no shell or package manager.
- **CI**: a `ci` workflow (prettier check + `tsc` type-check + tests), an
  `npm-audit` workflow scanning the production dependency tree against the npm
  advisory database, an `image-scan` workflow that fails on fixable
  CRITICAL/HIGH image vulnerabilities, a daily `scan-scheduled` re-scan of the
  published `:latest` image, and GHCR + Docker Hub `publish` workflows gated
  behind a pre-push Trivy scan.
- A Dependabot config opening weekly update PRs for npm packages, the Docker
  base image, and GitHub Actions, with low-risk updates auto-merged once CI
  passes.

[unreleased]: https://github.com/mitchallen/mcp-hello-typescript-server/compare/v1.0.11...HEAD
[1.0.11]: https://github.com/mitchallen/mcp-hello-typescript-server/compare/v1.0.10...v1.0.11
[1.0.10]: https://github.com/mitchallen/mcp-hello-typescript-server/compare/v1.0.9...v1.0.10
[1.0.9]: https://github.com/mitchallen/mcp-hello-typescript-server/compare/v1.0.8...v1.0.9
[1.0.8]: https://github.com/mitchallen/mcp-hello-typescript-server/compare/v1.0.7...v1.0.8
[1.0.6]: https://github.com/mitchallen/mcp-hello-typescript-server/compare/v1.0.5...v1.0.6
[1.0.5]: https://github.com/mitchallen/mcp-hello-typescript-server/compare/v1.0.4...v1.0.5
[1.0.4]: https://github.com/mitchallen/mcp-hello-typescript-server/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/mitchallen/mcp-hello-typescript-server/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/mitchallen/mcp-hello-typescript-server/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/mitchallen/mcp-hello-typescript-server/releases/tag/v1.0.1
[1.0.0]: https://github.com/mitchallen/mcp-hello-typescript-server/releases/tag/v1.0.0
[0.1.0]: https://github.com/mitchallen/mcp-hello-typescript-server/releases/tag/v0.1.0
