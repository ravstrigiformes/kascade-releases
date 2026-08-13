# Kascade — release artifacts

This repository holds the **published installers** for [Kascade](https://github.com/ravstrigiformes/kascade),
a Windows-first infinite canvas of live terminal nodes. It contains **no source code**; the source
repository is private.

Every installed Kascade polls exactly one URL for updates:

```
https://github.com/ravstrigiformes/kascade-releases/releases/latest/download/latest.json
```

## What a release here contains

| Asset | Role |
|---|---|
| `Kascade_<version>_x64-setup.exe` | the NSIS installer |
| `Kascade_<version>_x64-setup.exe.sig` | its minisign signature, verified by the in-app updater |
| `latest.json` | the update manifest the app polls |

Releases here are published as **normal releases** (not pre-releases), because
`/releases/latest` excludes pre-releases and the app depends on that URL resolving.

## Two things to know before installing

- **Windows SmartScreen will warn you.** These installers are signed with
  [minisign](https://jedisct1.github.io/minisign/), which proves an update came from the Kascade
  signing key — it is *not* Authenticode code signing and does not remove the
  "Windows protected your PC" prompt.
- **The alpha line is pre-1.0-quality software** despite the version numbers. Expect rough edges.

## `.rig` versions are not releases

A version carrying the `rig` pre-release identifier (e.g. `1.1.0-alpha.99.rig`) is a **test
artifact** used to prove the update path end-to-end against this real repository. The shipped
updater refuses to offer them by design. If you see one here, it is leftover test scaffolding —
ignore it.

## Issues

Please file bugs on the [main repository's issue tracker](https://github.com/ravstrigiformes/kascade/issues).
