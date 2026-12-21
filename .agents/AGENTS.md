# Agent guide — esp32-ota-projects (PUBLIC repo)

## Hard rule: never store sensitive information

This repository is public. Never write any of the following into it, its git
history, commits, branches, issues, pull requests, docs, scripts, tests, logs,
release notes, or release assets:

- Wi-Fi SSIDs, passwords, passphrases, PSKs
- GitHub tokens, API keys, OAuth secrets, cookies, SSH private keys
- personal data, device flash/NVS dumps, or anything you would not publish
- private project source code or configuration that is not meant to be public

Only these belong here:

- `ota/<project>/manifest.json` — release pointers (project, version, chip,
  size, sha256, https url, notes)
- public docs (`README.md`, `AGENTS.md`, `.agents/`)
- compiled firmware binaries, and only as GitHub Release assets
  (`<project>.bin` on tag `<project>-v<version>`), never committed to git

If a secret ever lands here, rotate it immediately — this repo is public, so
assume it is already compromised.

## What this repo is

The public OTA feed for my ESP32 projects. Device firmware polls:

```text
https://raw.githubusercontent.com/wprudencio/esp32-ota-projects/main/ota/<project>/manifest.json
```

and downloads the tag-pinned asset:

```text
https://github.com/wprudencio/esp32-ota-projects/releases/download/<project>-v<version>/<project>.bin
```

Current projects:

| project | chip | manifest | asset | tag |
|---------|------|----------|-------|-----|
| `lamp` | `esp32c3` | `ota/lamp/manifest.json` | `lamp.bin` | `lamp-v<version>` |
| `esp32-radio-max98357a` | `esp32c3` | `ota/esp32-radio-max98357a/manifest.json` | `esp32-radio-max98357a.bin` | `esp32-radio-max98357a-v<version>` |

Source code for `lamp` and `esp32-radio-max98357a` lives in their private
project repos, not here.

## Release rules

- One tag per version: `<project>-v<version>` (e.g. `lamp-v1.0.0`). Never move
  or reuse a tag; publish a new version instead.
- Release asset name: `<project>.bin` (e.g. `lamp.bin`). Binaries go in GitHub
  Releases only — `.gitignore` keeps `*.bin`, `build/`, `dist/` out of git.
- Manifest fields: `project`, `version` (major.minor.patch), `chip`, `size`,
  `sha256` (lowercase hex of the binary), `url` (https, tag-pinned release
  asset on `github.com`), `notes`. `size` and `sha256` are mandatory and are
  enforced by the firmware (manifest size must equal the response
  Content-Length, hash must equal the streamed binary), so never guess them —
  always take them from the built asset.
- GitHub answers the release asset URL with a 302 to
  `release-assets.githubusercontent.com`; devices follow that manually. Keep
  the manifest `url` on `https://github.com/<owner>/<repo>/releases/download/...`.
- Tags and published assets are immutable: never move/reuse a tag and never
  replace an asset under an existing tag. Fix forward with a new version. Known
  history: `lamp-v1.0.1` shipped a firmware-side download bug; it stays as
  published, fixed in `lamp-v1.0.2`/`lamp-v1.0.3`.
- Update order: create/refresh the release + asset, then update and commit the
  manifest. The manifest must always match the published asset exactly
  (`size` and `sha256`).
- Never publish a binary that was built with embedded credentials or secrets;
  project firmware is built from secret-free source and credentials live in
  device NVS only.
- Keep device manifests small; devices poll the raw manifest URL over HTTPS
  without GitHub API tokens.

## Publishing from the private project repo

For `lamp`, the private repo's `scripts/publish-ota.sh` does everything:
compiles with the OTA partition layout, creates/refreshes the release
`lamp-v<FW_VERSION>` with asset `lamp.bin`, writes `ota/lamp/manifest.json`,
commits and pushes it here. `--prepare` builds and writes the manifest locally
without touching GitHub.
