# esp32-ota-projects

Public OTA firmware feed for my ESP32 projects. Devices download release
binaries and manifests from this repository over HTTPS, so it is public by
design.

**Nothing sensitive lives here.** No Wi-Fi credentials, tokens, private keys,
personal data, or private source code. Wi-Fi credentials are provisioned on
each device through its own SoftAP captive portal and stored in NVS on the
device only. Project source code stays in private repositories; only built
release binaries, manifests, and docs are published here.

## Projects

| Project | Device | Chip | Manifest | Release asset | Tag |
|---------|--------|------|----------|---------------|-----|
| `lamp` | 120-LED WS2812B lamp | `esp32c3` | [`ota/lamp/manifest.json`](ota/lamp/manifest.json) | `lamp.bin` | `lamp-v<version>` |
| `esp32-radio-max98357a` | ESP32-C3 internet radio (MAX98357A I2S amp) | `esp32c3` | [`ota/esp32-radio-max98357a/manifest.json`](ota/esp32-radio-max98357a/manifest.json) | `esp32-radio-max98357a.bin` | `esp32-radio-max98357a-v<version>` |

## Feed layout

```text
ota/<project>/manifest.json          latest published version for a project
Releases: <project>-v<version>       asset <project>.bin (versioned, immutable)
```

Devices poll the raw manifest for their project (no GitHub API tokens, no rate
limit):

```text
https://raw.githubusercontent.com/wprudencio/esp32-ota-projects/main/ota/<project>/manifest.json
```

The manifest points at the tag-pinned release asset:

```text
https://github.com/wprudencio/esp32-ota-projects/releases/download/<project>-v<version>/<project>.bin
```

### Manifest fields

```json
{
  "project": "lamp",
  "version": "1.0.0",
  "chip": "esp32c3",
  "size": 1246760,
  "sha256": "<64 hex chars>",
  "url": "https://github.com/wprudencio/esp32-ota-projects/releases/download/lamp-v1.0.0/lamp.bin",
  "notes": "lamp 1.0.0"
}
```

| Field | Meaning |
|-------|---------|
| `project` | Project id; firmware rejects a manifest for another project |
| `version` | `major.minor.patch`; firmware only updates to a strictly newer version |
| `chip` | Target chip id (`esp32c3`, `esp32s3`, …); firmware rejects mismatches |
| `size` | Binary size in bytes; required, must equal the response Content-Length |
| `sha256` | SHA-256 of the binary; required, verified before switching the boot slot |
| `url` | HTTPS URL of the release asset on `github.com` (redirects to `release-assets.githubusercontent.com`) |
| `notes` | Short release label |

## Release notes

| Tag | Notes |
|-----|-------|
| `lamp-v1.0.0` | SoftAP Wi-Fi provisioning + OTA client (pure white lamp) |
| `lamp-v1.0.1` | Warm white; firmware-side download bug (`HTTP status -1` on cross-host redirect) — superseded |
| `lamp-v1.0.2` | Fixed OTA client (manual redirect hops, size check, host allowlist), pure white |
| `lamp-v1.0.3` | Warm white, delivered over the air |
| `lamp-v1.0.4` | Green, delivered over the air |
| `lamp-v1.0.5` | Very warm white (candle, RGB 255,145,60), delivered over the air |
| `lamp-v1.0.6` | Deep warm white / amber (RGB 255,105,12), delivered over the air |
| `lamp-v1.0.7` | Palette test: Deep Plum, Neon Green, Hot Pink, Ocean Blue (30 LEDs each), delivered over the air |
| `lamp-v1.1.0` | Wish Devices agent/MCP control: effects (solid/palette/rainbow/chase/breathe/fire/sparkle), color, brightness, speed, identify/reboot, token provisioning via Lamp-Setup portal; default look unchanged |
| `lamp-v1.1.1` | Fix Wish poll payload (data serialization) and use a fresh TLS client per poll; lamp stays online and controllable |
| `lamp-v1.2.0` | 10 new effects: `comet` (white-hot head + fading base-color tail), `twinkle` (soft starfield), `aurora` (green-cyan-violet curtains), `ocean` (blue swell + foam), `plasma` (liquid full color), `candy` (red/cream stripes), `firefly` (blinking amber-green flies), `lightning` (storm clouds + jagged strikes), `matrix` (green digital rain), and `sakura` (Japan-inspired cherry blossoms over indigo dusk); original effects and default look unchanged |
| `lamp-v1.2.1` | WS2812B data pin moved to GPIO5; TTP223 touch sensor on GPIO3: tap cycles orange -> white 100% -> all animations, long press toggles power; web/MCP control stays in sync |
| `lamp-v1.2.2` | Touch presets change immediately on touch-down (no need to release); holding to power off keeps the previous preset |
| `esp32-radio-max98357a-v1.0.0` | ESP32-C3 radio: SoftAP Wi-Fi provisioning + OTA client; first OTA-capable release (needs one USB flash to move to the OTA partition table) |

Tags are immutable — a bad release is fixed forward with a new version.

## How devices update

1. Device reads its project manifest over HTTPS (TLS with a root CA bundle).
2. It checks `project`, `chip`, that `version` is newer, and that `url` is HTTPS.
3. It downloads the binary, streams it into the inactive OTA partition, and
   hashes it. Only when the SHA-256 matches `sha256` does it switch the boot
   partition and restart. Any failure keeps the current firmware running.

## Publishing a release

Releases are produced from each project's private source repository with its
release script (for `lamp`: `scripts/publish-ota.sh`). In short:

1. Bump the firmware version in the private project and build with an OTA
   partition layout.
2. Create release `<project>-v<version>` here with asset `<project>.bin`.
3. Update `ota/<project>/manifest.json` (`version`, `size`, `sha256`, `url`,
   `notes`) and commit it to `main`.

Rules for releases:

- Never reuse or move a tag; publish a new version instead.
- Never commit `*.bin` files to git — binaries live in GitHub Releases only.
- The manifest must match the release asset exactly (`size`, `sha256`, tag).

## License / use

Published for over-the-air updates of my own devices; no warranty of any kind.
