# DeskBar
[![CI](https://github.com/dreamiurg/deskbar/actions/workflows/ci.yml/badge.svg)](https://github.com/dreamiurg/deskbar/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> Control a Bluetooth standing desk from the Mac menu bar, and inventory and control desks nearby from an iPhone.

Works with desks using a **Jiecang** controller over Bluetooth (sold under Deskhouse, Uplift, Desky and other brands).
The iPhone app also reads **Linak** desks (IKEA Idåsen and others) and lists any Bluetooth device it can't read yet.

Why I built it, and what it showed about desk security: [Your standing desk is less secure than you think](https://dreamiurg.net/2026/11/13/your-standing-desk-is-less-secure-than-you-think.html).

<p>
  <img src="docs/screenshots/desks.png" width="250" alt="Desks page: pinned desk, desks in range sorted by distance, desks seen earlier">
  <img src="docs/screenshots/desk-card.png" width="250" alt="Expanded desk card with details, Read height and Control">
  <img src="docs/screenshots/map.png" width="250" alt="Map with each desk placed where it sounded closest">
</p>

<sub>Screenshots use the built-in demo data (made-up desks).</sub>

## Mac menu bar app

```bash
./build.sh
```

Builds `~/Applications/DeskBar.app` and starts it. The menu bar shows the desk's height; the menu has Stand / Sit presets,
Stop, "Save Current Height as…", Forget Desk and Open at Login. macOS asks for Bluetooth access on first launch.

## iPhone app

```bash
cd ios && DEVELOPMENT_TEAM=<your team ID> xcodegen && open DeskBar.xcodeproj
```

Generate with your Apple team ID (`DEVELOPMENT_TEAM=ABCDE12345 xcodegen`), then run on a device. What it does:

- **Desks page:** pull down to scan; each desk shows an approximate distance, its height and a short ID. Tap to expand.
- **Height controls:** hold Raise, Lower, Sit or Stand; the desk stops when you lift your finger.
- **Watch mode:** a background scan for desks only, an alert for desks the phone hasn't seen before, and a Live Activity.
- **Map:** each desk pinned where it sounded closest during a scan, with the GPS accuracy as a circle.
- **Export:** CSV of every desk with its height and position.

No desk handy (or running in the Simulator, which has no Bluetooth)? Launch with the argument `-DeskBarDemo YES` to load
made-up desks.

A desk accepts one Bluetooth connection at a time: quit the Mac app before using the phone on the same desk.

## Development

```bash
pre-commit install && pre-commit install --hook-type pre-push
make check
```

Hooks also block personal data written into files: email addresses (other than noreply/example ones) and full MAC
addresses (`scripts/check-privacy.sh`, also run in CI on every PR).

`make check` runs swift-format, SwiftLint, the complexity limits, the logic tests and a typecheck of both apps.
CI runs the parts that work on Linux; builds stay local because macOS runners are expensive.
Every merge to `main` is released automatically: breaking change → major, `feat:` → minor, anything else → patch
(`.github/workflows/release.yml`). Builds stamp in the latest tag, the commit count and the commit hash.

App Store builds (both apps, sandboxed Mac target, no keys in the repo): [docs/APP-STORE.md](docs/APP-STORE.md).

## Acknowledgements

Bluetooth company and service names come from Nordic Semiconductor's
[bluetooth-numbers-database](https://github.com/NordicSemiconductor/bluetooth-numbers-database) (BSD-3-Clause, license in
`ios/DeskBar/BluetoothNumbers/`). Refresh with `scripts/update-bluetooth-numbers.sh`.

## License

[MIT](LICENSE)

---

Made by [@dreamiurg](https://dreamiurg.net) in Seattle. If this saved you some time, you can [buy me a coffee](https://buymeacoffee.com/dreamiurg) or [sponsor me on GitHub](https://github.com/sponsors/dreamiurg).
