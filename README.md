# Trukari

**Free forever. Built in Rust. Lighter on your PC than a browser tab.**

Trukari is a job tracker, VTC platform, and living Freight Exchange for **Euro Truck Simulator 2** and **American Truck Simulator** on Windows and Linux (native & Proton).

- **Website:** https://trukari.gg
- **Downloads:** [Latest Release](https://github.com/ariksubagia/aigakira-trukari/releases/latest)
- **Languages:** English & Bahasa Indonesia

---

## Install

### Windows
1. Download the `.msi` or `.exe` installer from the [latest release](https://github.com/ariksubagia/aigakira-trukari/releases/latest).
2. Releases are signed with Trukari's own release key (no commercial EV certificate), so Windows SmartScreen may show a blue prompt. Click **More info → Run anyway** to proceed.
3. Launch **Trukari Companion**, sign in with Steam, and follow the onboarding screen to install the game telemetry plugin.

### Arch Linux (`.pkg.tar.zst`)
```bash
sudo pacman -U trukari-*.pkg.tar.zst
```

### Debian / Ubuntu (`.deb`)
```bash
sudo apt install ./trukari_*.deb
```

### Fedora / openSUSE / RHEL (`.rpm`)
```bash
sudo dnf install ./trukari-*.rpm
```

---

## Verify release signatures (minisign)

Every release asset is signed with [minisign](https://jedisct1.github.io/minisign/). Download both the package and its matching `.minisig` file, then verify with Trukari's public key:

```bash
minisign -Vm <package-file> -P <TRUKARI_RELEASE_PUBLIC_KEY>
```

*(The official release public key will be published here with `0.1.0`.)*

---

## Screenshots

Screenshots of the Companion app, Freight Exchange, VTC dashboard, and live map will be added with the `0.1.0` public launch.

---

## Support & Bug Reports

- Found a bug? [Open a bug report](https://github.com/ariksubagia/aigakira-trukari/issues/new?template=bug_report.yml).
- Have an idea? [Open a feature request](https://github.com/ariksubagia/aigakira-trukari/issues/new?template=feature_request.yml).
- Account or job dispute? Use the Support page on **https://trukari.gg**.
