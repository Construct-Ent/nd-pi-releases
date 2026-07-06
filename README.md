# ND-Pi Switcher — release channel

This is the **public download channel** for the ND-Pi Switcher appliance. It contains **no source
code** — only the finished, cryptographically **signed** binaries that appliances pull to update
themselves.

The source lives in a separate private repository. Nothing here is buildable; this repo exists so that
field appliances have one authoritative, anonymous, no-credential place to fetch genuine builds from.

## What's published

Every successful build updates the rolling [`pi-latest`](../../releases/tag/pi-latest) pre-release with:

| Asset | What it is |
|-------|-----------|
| `nd-pi-switcher-pi-tester-latest.tar.gz` | The update payload — appliance binaries + panel + packaging. |
| `nd-pi-switcher-pi-tester-latest.tar.gz.minisig` | Detached signature over the tarball. |
| `BUILD-INFO.txt` | Tiny manifest (`build commit:` / `build date:`) the update check reads. |
| `BUILD-INFO.txt.minisig` | Detached signature over the manifest. |
| `nd-pi-*-linux-aarch64` | The raw aarch64 binaries (convenience). |

Asset URLs are **stable across builds** — the tag and filenames never change; each build re-uploads in
place. So a box only needs one base URL:

```
https://github.com/Construct-Ent/nd-pi-releases/releases/download/pi-latest
```

## Signatures — why "public download" is still safe

Publishing binaries publicly does **not** mean anyone can push an update to a box. Every asset carries a
detached [minisign](https://jedisct1.github.io/minisign/) (ed25519) signature. Before installing
anything, an appliance verifies the download against the release **public key** baked into the app. A
tampered, corrupted, or unsigned artifact is **refused** — the box stays on its current build. The
**secret** signing key exists only inside the private build pipeline; it never touches a repo or a box.

Verify manually:

```sh
minisign -Vm nd-pi-switcher-pi-tester-latest.tar.gz -P <release public key>
```

## Not for redistribution

The binaries here are proprietary. Being downloadable does not grant a license to run, copy, or
distribute them. See [`LICENSE`](LICENSE).
