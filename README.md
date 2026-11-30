# tarscase1

A local desktop workspace for coding agents, built on [Lody](https://github.com/LodyAI/Lody).

[简体中文](README.zh-CN.md) · [Fork scope and validation](TARS.md)

tarscase1 starts with Lody's local Electron app, embedded CLI, ACP agent adapters,
project/session management, files, diffs and terminal. It is an independent fork.
The hosted Lody backend and private Web application are not included.

[Light workspace](branding/tars-paper-preview.png) · [Dark workspace](branding/tars-orbit-preview.png)

## Development

Use the Node range in `package.json` and pnpm 10.20.0.

```sh
git clone --recurse-submodules https://github.com/simpledavid/tarscase1.git
cd tarscase1
corepack pnpm install --frozen-lockfile
corepack pnpm start:local
```

The local app uses `~/.tars` for agent state and `Tars Desktop` for Electron
preferences. It does not migrate existing Lody or earlier Swift Tars data.
For a disposable development profile:

```sh
LODY_DATA_DIR="$PWD/.tars-dev-data" corepack pnpm start:local
```

`LODY_*`, `@lody/*` and ACP/MCP protocol identifiers remain internal compatibility
names. They do not select Lody's production data directory in the local build.
Desktop resource links use `tars://`; the private local scheme is `tars-local://`.
Automatic updates and publishing are disabled for this initial local distribution.
See the [desktop isolation decision](.agents/notes/implemented/architecture/2026-11-29-tars-fork.md)
for the data paths, protocol names and update settings used by this fork.

## Validation

```sh
corepack pnpm check
corepack pnpm format:check
corepack pnpm build
```

On Windows, `corepack pnpm build:electron:win` creates the installer under
`apps/electron/dist/`. Launch `apps/electron/dist/win-unpacked/tarscase1.exe`
to try the build directly.

For a local Apple Silicon development app after building:

```sh
corepack pnpm --dir apps/electron run package:dev:mac-arm64
```

This produces `apps/electron/dist/mac-arm64/tarscase1.app`. It is ad-hoc signed and
not notarized. The development command allows native library loading without an
Apple Team ID; the default release entitlements remain unchanged.

## License and origin

Based on Lody commit `f958e5cd6ac7551a5e2e47b497d44c01caf633c5`.
tarscase1 licenses its own source code and modifications under [Apache-2.0](LICENSE).
Third-party components retain their own licenses. See the [third-party notices](THIRD_PARTY_NOTICES.md).
Fork changes and verification are documented in [TARS.md](TARS.md).
The desktop embeds AGPL-3.0-only Flock WASM. If you distribute a desktop build,
review the [distribution conditions](COMMERCIAL_USE.md).
The native iOS client comes from Innei and the lody-ios contributors. Android
reuses their protocol runtime. See the [mobile credits and licenses](apps/mobile/README.md#credits-and-origins).
