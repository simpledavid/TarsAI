# tarscase1 desktop fork

tarscase1 is an independent local desktop fork of Lody, based on commit
`f958e5cd6ac7551a5e2e47b497d44c01caf633c5` (2026-11-29 checkout).
The project lives on `simpledavid/tarscase1` (`main`), with `LodyAI/Lody` tracked
as `upstream`. The first three Tars changesets retain their original trees
and identify the independent Tars automation as author.

## Scope

The first milestone retains the local Electron/CLI/ACP architecture and changes
product identity. It does not include the hosted backend, remote team service,
mobile release, or a migration of earlier Swift Tars data.

| Boundary                | tarscase1 local value                  |
| ----------------------- | -------------------------------------- |
| Display name            | tarscase1                              |
| Desktop version         | 0.1.0                                  |
| Bundle ID               | dev.simpledavid.tars.desktop           |
| Agent data              | ~/.tars                                |
| Electron preferences    | Tars Desktop                           |
| IPC namespace           | tars                                   |
| Default host port       | 17889                                  |
| Resource / local scheme | tars / tars-local                      |
| Update/publish          | Disabled by default; no release target |

These defaults preserve explicit `LODY_DATA_DIR` overrides. Internal package,
environment and MCP/ACP identifiers remain upstream-compatible. Old Lody
session links are readable inside tarscase1 but are not advertised as OS protocols.
The TS and CJS installation readers are kept in parity by the installation test.

The modified files are visible in the fork's Git history and carry modification
notices where the format permits. New tarscase1 icon artwork lives in `branding/`;
upstream copyright, Apache license and third-party notices remain in place.
Native mobile code retains its separate licenses, including AGPL-3.0-only.
The desktop also embeds AGPL-3.0-only Flock WASM. See the
[commercial distribution notes](COMMERCIAL_USE.md) for the verified artifact
and the corresponding-source obligations.

## Desktop appearance

tarscase1 Paper and tarscase1 Orbit supply the light and dark workbench palettes. The
appearance setting also follows the system. The native window, startup shell,
editor, diff viewer and terminal draw from the selected appearance. The folded
T in [branding/tars.svg](branding/tars.svg) is the source artwork for the
app icon, navigation and startup mark. The Aqua Dock option uses the same
silhouette. The four onboarding prints were generated for tarscase1.

The [fork isolation decision](.agents/notes/implemented/architecture/2026-11-29-tars-fork.md)
explains why the product identity is separate while internal package names remain.

The product was renamed from Tars to tarscase1. Existing installations keep the same data, preferences, app ID and link schemes.

## Validation

The desktop is built with Node 24.22.3 and pnpm 10.20.0. Verification on
2026-11-29:

- Type checking, lint, platform/public boundaries and docs checks passed.
- Components: 5,545 passed. CLI: 5,534 passed, 4 skipped.
- Shared/rest packages: 3,905 passed, 11 skipped. Client E2EE: 175 passed.
- Repository script and site-docs suites passed. Electron core suites passed;
  all 124 release-configuration tests passed after selecting the cloud fixture
  for the retained upstream cloud release tests.
- Isolated Electron acceptance: local bootstrap (8 steps) and fixture session
  lifecycle (6 steps) passed, including stopping/deleting the session and releasing
  its agent process.
- Full `pnpm check` was run. Its mobile Android check could not compile with the
  host's only JDK (8); `String.repeat`, `Path.of` and `HexFormat` require newer Java.
  Native mobile builds and operation are outside this milestone.

The host's npm proxy points to an unavailable local port. Validation used
`npm_config_userconfig=/dev/null NPM_CONFIG_USERCONFIG=/dev/null` and unset
`FORCE_COLOR` for deterministic subprocess output; global settings were untouched.

A compiled desktop or fixture-based chat does not prove real Codex account access
or a signed/notarized public release. The final macOS arm64 development artifact is
`apps/electron/dist/mac-arm64/Tars.app` (packaged startup fix `a3f2b77f2`).

Packaged verification passed: app name/version/bundle ID, `tars`/`tars-local`
registration with no Lody update feed, native CLI and SQLite/custody probes,
local workspace named Tars, CLI `running` / `ready` / `owned`, and an editable
chat composer after onboarding. The packaged app exited cleanly. The app uses
an ad-hoc signature and has not been notarized by Apple.

The packaged launch probe used a short `/tmp/tars-smoke-*` data directory;
macOS's Unix socket path limit rejects the longer default temporary-directory
prefix. Packaged preferences use the app's dedicated `Tars Desktop` directory:
the upstream development-only preferences override is intentionally ignored.
The screenshot and synthetic probe report are retained beside this checkout as
`tars-packaged-smoke.png` and `packaged-smoke-result.json`.

The packaged launch exposed a missing local build exclusion: workspace TypeScript
was being required directly from `app.asar/node_modules`. Local and cloud builds
now share the existing workspace dependency inventory, with a failing-then-passing
configuration test and a real packaged launch probe. The development packaging
command uses the existing native-library entitlements for its ad-hoc signature;
default release entitlements stay unchanged.

The distribution-notice update was verified by rebuilding the macOS arm64 app.
All 26 files under its `Contents/Resources/legal` matched their sources byte
for byte, including the Sparkle framework license from its pinned source
revision `b6496a74a087257ef5e6da1c5b29a447a60f5bd7`. The Flock WASM inside
`app.asar` matched the installed dependency. The embedded native probes and
strict code-signature verification passed. The complete mobile-capacitor test
suite passed with a temporary JDK 21, including all 148 Android custody
assertions and the Java/JS interoperability test.

Crapper, Dryer and Mutator are not installed on this host; their metrics and
mutation coverage are not claimed. Existing Vitest, Node tests, type checking,
boundary checks and native Electron acceptance are used instead.
