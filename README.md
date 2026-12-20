# Trukari

**English** · [Bahasa Indonesia](#bahasa-indonesia)

**Free forever. Built in Rust. Lighter on your PC than a browser tab.**

Trukari is a job tracker, VTC platform, and living Freight Exchange for
**Euro Truck Simulator 2** and **American Truck Simulator** on Windows and
Linux (native and Steam Proton). It is free forever, and supporters receive
cosmetics only — never Kariz, advantages, or ranking boosts.

- **Website:** <https://trukari.com>
- **Download:** [Latest release](https://github.com/ariksubagia/aigakira-trukari/releases/latest)
- **Install guide (Windows, Arch, Debian/Ubuntu, Fedora/openSUSE):** [INSTALL.md](INSTALL.md)
- **Status:** <https://trukari.com/status>
- **FAQ:** <https://trukari.com/faq>
- **Support Trukari:** <https://trukari.com/support> (optional donations; no paywall)
- **Changelog:** [CHANGELOG.md](CHANGELOG.md)
- **VTC API docs:** <https://api.trukari.com/docs>
- **Issue tracker:** [Report a bug](https://github.com/ariksubagia/aigakira-trukari/issues/new?template=bug_report.yml) · [Request a feature](https://github.com/ariksubagia/aigakira-trukari/issues/new?template=feature_request.yml)

## What is Trukari?

- **Lightweight companion app and tracker:** written in Rust, uses about
  **50 MB RAM while driving**, queues jobs offline when the server is
  unreachable, and never force-closes your game.
- **Job tracking, history, stats and leaderboards:** automatic ETS2/ATS job
  detection, driving tiers (Casual, Realistic, Pro), profiles and public
  `trukari.com/@handle` pages.
- **VTC platform:** members and roles, applications, announcements,
  achievements, treasury, share policies, tiers and seasonal leagues — managed
  from the companion app or the website.
- **Freight Exchange and Kariz:** monthly market presets, live cargo demand,
  licenses and a cosmetic shop. **Kariz is earned only by driving** and is
  never sold for real money.
- **Overlay, in-game phone and TouchMe:** optional tools that live next to the
  tracker (overlay and phone appear only after you enable them).
- **English and Bahasa Indonesia** from day one.

Trukari is operated by **Aigakira** (Indonesia). See the website
[terms](https://trukari.com/terms) and [privacy policy](https://trukari.com/privacy).

## Screenshots

Screenshots of the companion app, website and Freight Exchange are captured
from the running staging site and the real companion app with real data and
added with the 0.1.0 public launch. No fake or sample-data screenshots are
published.

## Download and install

Get the newest files from the [releases page](https://github.com/ariksubagia/aigakira-trukari/releases/latest).
The release page includes installable packages for every supported platform:

| Platform | Package |
|---|---|
| Windows 10/11 (64-bit) | `Trukari_<version>_x64-setup.exe` installer |
| Arch Linux / Manjaro / CachyOS | `trukari-<version>-1-x86_64.pkg.tar.zst` |
| Debian / Ubuntu / Mint / Pop!_OS | `trukari_<version>_amd64.deb` |
| Fedora / openSUSE / Nobara / RHEL-family | `trukari-<version>-1.x86_64.rpm` |

The releases page also carries the flat files used by the built-in updater
(`trukari-companion-app-*`, `trukari-daemon-*`, `plugin--*`, `overlay--*`,
`VERSION`) and `SHA256SUMS` with its minisign signature. Full steps, including
Windows SmartScreen and signature verification, are in **[INSTALL.md](INSTALL.md)**.

> **Windows SmartScreen:** releases are signed with Trukari's own minisign key
> for the updater, not a commercial Windows Authenticode certificate. Windows
> may show a blue "Windows protected your PC" prompt. Click **More info →
> Run anyway**.

### Verify a release (minisign)

Every release includes `SHA256SUMS` and `SHA256SUMS.minisig`, and each package
has its own `.minisig`. Verify the package before installing:

```bash
minisign -Vm Trukari_0.4.0_x64-setup.exe -P <TRUKARI_RELEASE_PUBLIC_KEY>
```

The official Trukari release public key is published on the release page and
will be filled into this README for the 0.1.0 public launch. Never install a
package whose signature does not verify.

## Support and feedback

- **Bug reports:** use the [bug report template](https://github.com/ariksubagia/aigakira-trukari/issues/new?template=bug_report.yml).
- **Feature requests:** use the [feature request template](https://github.com/ariksubagia/aigakira-trukari/issues/new?template=feature_request.yml).
- **Account, VTC, moderation or job disputes:** use the Support page at
  <https://trukari.com/support>. There is no email support address.
- **Optional donations:** <https://trukari.com/support> — Ko-fi, Patreon,
  GitHub Sponsors, Trakteer and Saweria. Supporters get cosmetic badges and
  cosmetics, never Kariz or gameplay advantages.

This repository contains release notes, guides, screenshots and issue
templates only. It never contains source code, secrets or build scripts.

---

## Bahasa Indonesia

[English](README.md) · **Bahasa Indonesia**

**Gratis selamanya. Dibuat dengan Rust. Lebih ringan dari tab browser.**

Trukari adalah pelacak pekerjaan, platform VTC, dan Bursa Kargo untuk
**Euro Truck Simulator 2** dan **American Truck Simulator** di Windows dan
Linux (native maupun Steam Proton). Gratis selamanya; pendukung hanya
mendapatkan kosmetik — bukan Kariz, keuntungan, atau peningkatan peringkat.

- **Situs web:** <https://trukari.com>
- **Unduh:** [Rilis terbaru](https://github.com/ariksubagia/aigakira-trukari/releases/latest)
- **Panduan pemasangan (Windows, Arch, Debian/Ubuntu, Fedora/openSUSE):** [INSTALL.md](INSTALL.md)
- **Status:** <https://trukari.com/status>
- **FAQ:** <https://trukari.com/faq>
- **Dukung Trukari:** <https://trukari.com/support> (donasi opsional; tanpa paywall)
- **Changelog:** [CHANGELOG.md](CHANGELOG.md)
- **Dokumentasi API VTC:** <https://api.trukari.com/docs>
- **Pelacak masalah:** [Laporkan bug](https://github.com/ariksubagia/aigakira-trukari/issues/new?template=bug_report.yml) · [Minta fitur](https://github.com/ariksubagia/aigakira-trukari/issues/new?template=feature_request.yml)

### Apa itu Trukari?

- **Aplikasi pendamping dan pelacak ringan:** ditulis dengan Rust, memakai
  sekitar **50 MB RAM saat mengemudi**, mengantrekan pekerjaan secara offline
  bila server tidak dapat dijangkau, dan tidak pernah memaksa menutup game.
- **Pelacakan pekerjaan, riwayat, statistik, dan papan peringkat:** deteksi
  pekerjaan ETS2/ATS otomatis, tier mengemudi (Casual, Realistic, Pro), profil,
  dan halaman publik `trukari.com/@handle`.
- **Platform VTC:** anggota dan peran, lamaran, pengumuman, pencapaian, kas,
  kebijakan bagi hasil, tingkat, dan liga musiman — diatur dari aplikasi
  pendamping atau situs web.
- **Bursa Kargo dan Kariz:** preset pasar bulanan, permintaan kargo langsung,
  lisensi, dan toko kosmetik. **Kariz hanya didapat dari mengemudi** dan tidak
  pernah dijual dengan uang asli.
- **Overlay, ponsel dalam game, dan TouchMe:** alat opsional di samping
  pelacak (overlay dan ponsel hanya muncul setelah kamu mengaktifkannya).
- **Bahasa Indonesia dan Inggris** sejak hari pertama.

Trukari dioperasikan oleh **Aigakira** (Indonesia). Lihat
[ketentuan](https://trukari.com/terms) dan [kebijakan privasi](https://trukari.com/privacy)
di situs web.

### Tangkapan layar

Tangkapan layar aplikasi pendamping, situs web, dan Bursa Kargo diambil dari
situs staging yang berjalan dan aplikasi pendamping nyata dengan data asli,
lalu ditambahkan pada peluncuran publik 0.1.0. Tidak ada tangkapan layar data
palsu atau contoh yang dipublikasikan.

### Unduh dan pasang

Ambil berkas terbaru dari [halaman rilis](https://github.com/ariksubagia/aigakira-trukari/releases/latest).
Halaman rilis menyediakan paket pemasangan untuk semua platform yang didukung:

| Platform | Paket |
|---|---|
| Windows 10/11 (64-bit) | installer `Trukari_<versi>_x64-setup.exe` |
| Arch Linux / Manjaro / CachyOS | `trukari-<versi>-1-x86_64.pkg.tar.zst` |
| Debian / Ubuntu / Mint / Pop!_OS | `trukari_<versi>_amd64.deb` |
| Fedora / openSUSE / Nobara / keluarga RHEL | `trukari-<versi>-1.x86_64.rpm` |

Halaman rilis juga memuat berkas datar untuk pembaruan otomatis
(`trukari-companion-app-*`, `trukari-daemon-*`, `plugin--*`, `overlay--*`,
`VERSION`) serta `SHA256SUMS` dengan tanda tangan minisign. Langkah lengkap,
termasuk SmartScreen Windows dan verifikasi tanda tangan, ada di
**[INSTALL.md](INSTALL.md)**.

> **SmartScreen Windows:** rilis ditandatangani dengan kunci minisign Trukari
> sendiri untuk pembaruan otomatis, bukan sertifikat Windows Authenticode
> komersial. Windows dapat menampilkan layar biru "Windows melindungi PC
> Anda". Klik **Info selengkapnya → Jalankan saja**.

### Verifikasi rilis (minisign)

Setiap rilis menyertakan `SHA256SUMS` dan `SHA256SUMS.minisig`, dan setiap
paket memiliki berkas `.minisig` sendiri. Verifikasi paket sebelum memasang:

```bash
minisign -Vm trukari_0.4.0_amd64.deb -P <TRUKARI_RELEASE_PUBLIC_KEY>
```

Kunci publik rilis Trukari diumumkan di halaman rilis dan akan diisi ke README
ini pada peluncuran publik 0.1.0. Jangan pernah memasang paket yang tanda
tangannya tidak valid.

### Bantuan dan masukan

- **Laporan bug:** gunakan [templat laporan bug](https://github.com/ariksubagia/aigakira-trukari/issues/new?template=bug_report.yml).
- **Permintaan fitur:** gunakan [templat permintaan fitur](https://github.com/ariksubagia/aigakira-trukari/issues/new?template=feature_request.yml).
- **Akun, VTC, moderasi, atau sengketa pekerjaan:** gunakan halaman Support di
  <https://trukari.com/support>. Tidak ada alamat email dukungan.
- **Donasi opsional:** <https://trukari.com/support> — Ko-fi, Patreon,
  GitHub Sponsors, Trakteer, dan Saweria. Pendukung mendapatkan lencana dan
  kosmetik, bukan Kariz atau keuntungan bermain.

Repositori ini hanya berisi catatan rilis, panduan, tangkapan layar, dan
templat laporan. Tidak ada kode sumber, rahasia, atau skrip build di sini.
