# SniffPup 2.6.0 for Linux

SniffPup is a native GTK4 + libadwaita security scanner that runs on your computer. Run passive security checks on apps you own or have permission to test, review findings by severity, check post-quantum readiness, and share a score without exposing private report details. Watchdog brings uptime and attack alerts together with your scan history.

## Download

Get the latest release from the GitHub release page:

**[SniffPup v2.6.0 release](https://github.com/sniffpup/sniffpup-releases/releases/tag/v2.6.0)**

- `sniffpup_2.6.0_all.deb`: Debian/Ubuntu package
- `sniffpup-2.6.0-linux-bundle.tar.gz`: the package used by the Flatpak/Flathub manifest
- `SHA256SUMS.txt`: SHA-256 checksums for the downloads above

## Install (.deb)

For Ubuntu 24.04+ and Debian 13. The package doesn't depend on CPU architecture, so it works on both amd64 and arm64.

```sh
sudo apt install ./sniffpup_2.6.0_all.deb
```

Then open **SniffPup** from your app grid, or run:

```sh
sniffpup
```

## Verify your download

Put the files you downloaded in the same folder as `SHA256SUMS.txt`, then run:

```sh
sha256sum -c SHA256SUMS.txt
```

## Flatpak / Flathub

A Flathub listing for SniffPup (app ID `com.sniffpup.SniffPup`) is being prepared for submission. SniffPup is not on Flathub yet. This page will be updated when the listing is live.

## Screenshots

![SniffPup scan screen in light mode](screenshots/sniffpup-linux-scan-light.png)

![SniffPup scan screen in dark mode](screenshots/sniffpup-linux-scan-dark.png)

![SniffPup local folder scan](screenshots/sniffpup-linux-folder-light.png)

![SniffPup report vault](screenshots/sniffpup-linux-vault-light.png)

![SniffPup Live Guard](screenshots/sniffpup-linux-guard-dark.png)

## Links

- Website: <https://sniffpup.com>
- Privacy: <https://sniffpup.com/privacy>

## About this repository

This repository hosts official SniffPup release packages and screenshots only. It does not contain source code.

---

© 2026 Ember and Saru LLC. All rights reserved.
