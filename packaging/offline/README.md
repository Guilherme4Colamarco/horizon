# Horizon Offline release packages

Run the **Horizon Offline packages** GitHub workflow with numeric SemVer and
`publish=true`. Every platform must succeed before publication. The workflow
uses GitHub-hosted runners, builds the upstream launcher from source, unchanged,
and publishes `SHA256SUMS` with the release (`SHA256SUMS.sig` too when the
`release` environment has a `RELEASE_SIGNING_KEY`).

Formats: Linux x86_64 tar.gz, AppImage, Debian amd64 deb, Void x86_64 glibc XBPS,
AerynOS x86_64 Stone; Windows x64/ARM64 portable EXE, setup EXE and ZIP;
macOS Intel/Apple Silicon ZIP and DMG. macOS apps are ad-hoc signed and not
notarized. Void musl is not supported by these glibc builds.

Microsoft sign-in works exactly as upstream: the launcher plays only with an
account that owns Minecraft: Java Edition, and keeps the sign-in in the system
keyring. A build needs the fork's **own** Azure app, approved by Mojang, in the
repository variable `HORIZON_MSA_CLIENT_ID` (docs/microsoft-account.md). Horizon's
client ID may not be used (docs/forking.md#microsoft-sign-in-in-a-fork). Without it
the launcher says sign-in is not configured and can't start the game, so a
publishing run refuses to start.

The launcher self-updates from upstream Horizon's signed releases, like the
official build. No Minecraft files are bundled. Package format checks do not
establish gameplay on every target.

`deb.sh BINARY VERSION OUTDIR` requires dpkg-deb.
`void.sh BINARY VERSION OUTDIR` uses xbps-create/xbps-rindex or a Void OCI container.
For Stone see ../aerynos/README.md.
