# Install Trukari

**English** · [Bahasa Indonesia](#bahasa-indonesia)

This guide installs the Trukari companion app, its tracker daemon and the
ETS2/ATS telemetry plugin. The overlay and in-game phone come with every
package and are enabled from the app.

- **Downloads:** <https://github.com/ariksubagia/aigakira-trukari/releases/latest>
- **Website:** <https://trukari.com>
- **Support (no email):** <https://trukari.com/support> · [Issue tracker](https://github.com/ariksubagia/aigakira-trukari/issues)

## Requirements

- **Windows 10 or 11, 64-bit**, or **Linux x86_64** (native or Steam Proton).
  macOS is not supported.
- **Euro Truck Simulator 2 or American Truck Simulator** (latest version,
  singleplayer or TruckersMP).
- A Steam account (for signing in at <https://trukari.com>).
- An internet connection. Jobs are queued offline and uploaded when the
  server returns.
- About **50 MB RAM while driving** for the tracker/companion stack.

## Choose your package

| System | File on the releases page | Install command |
|---|---|---|
| Windows 10/11 | `Trukari_<version>_x64-setup.exe` | Run the `.exe` installer |
| Arch, Manjaro, CachyOS | `trukari-<version>-1-x86_64.pkg.tar.zst` | `sudo pacman -U ./trukari-<version>-1-x86_64.pkg.tar.zst` |
| Debian, Ubuntu, Mint, Pop!_OS | `trukari_<version>_amd64.deb` | `sudo apt install ./trukari_<version>_amd64.deb` |
| Fedora, Nobara, RHEL-family | `trukari-<version>-1.x86_64.rpm` | `sudo dnf install ./trukari-<version>-1.x86_64.rpm` |
| openSUSE | `trukari-<version>-1.x86_64.rpm` | `sudo zypper install ./trukari-<version>-1.x86_64.rpm` |

The Linux packages put the programs in `/usr/lib/trukari/`, with
`plugin/` and `overlay/` next to them, links `trukari-companion-app` and
`trukari-daemon` in `/usr/bin/`, and a desktop entry and icons in `/usr/share/`.
Start **Trukari** from your application menu or run `trukari-companion-app`.

> Pre-launch builds (`v0.0.x`) may contain only the flat updater files. The
> [flat-file install](#flat-file-install-current-pre-launch-builds) below works
> for those builds; public releases include the packages above.

## Verify the download (minisign)

Every release has `SHA256SUMS` and `SHA256SUMS.minisig`, and every package has
its own `.minisig` file. Both are signed with Trukari's minisign Ed25519 key.
The official public key is published on the release page and will be placed
in this guide and the README for the 0.1.0 launch
(`<TRUKARI_RELEASE_PUBLIC_KEY>` is the documented placeholder until then).

Verify the package itself:

```bash
minisign -Vm Trukari_0.4.0_x64-setup.exe -P <TRUKARI_RELEASE_PUBLIC_KEY>
minisign -Vm trukari_0.4.0_amd64.deb -P <TRUKARI_RELEASE_PUBLIC_KEY>
```

Or verify the checksum list and your downloaded file:

```bash
minisign -Vm SHA256SUMS -P <TRUKARI_RELEASE_PUBLIC_KEY>
sha256sum --ignore-missing -c SHA256SUMS
```

`OK` means the file matches the signed list. A missing or failed signature
means **do not install** the file: download it again from the official releases
page and report it.

## Windows installation

1. Download `Trukari_<version>_x64-setup.exe` from the releases page.
2. Run it. Releases use Trukari's own minisign key, not a commercial Windows
   Authenticode certificate, so Windows may show the blue SmartScreen prompt
   **"Windows protected your PC"**. Click **More info → Run anyway**. Verify
   the minisign signature first if you want to be certain the file is ours.
3. Keep the default per-user folder
   (`%LOCALAPPDATA%\Programs\Trukari`) or choose another folder. No
   administrator rights are needed.
4. The installer creates Start Menu and Desktop shortcuts and an uninstall
   entry. Launch **Trukari** from the Start Menu or the Finish page.
5. Uninstalling removes the programs and shortcuts and keeps your settings and
   queued jobs in `%APPDATA%\trukari`. Delete that folder yourself only if you
   want a full reset.

## Arch Linux installation

```bash
sudo pacman -U ./trukari-<version>-1-x86_64.pkg.tar.zst
trukari-companion-app
```

Dependencies (`glibc`, `gcc-libs`, `fontconfig`, `freetype2`, `libxkbcommon`,
`libx11`, `wayland`) are normal desktop packages and are resolved by `pacman`.
The same package installs on Manjaro, CachyOS and other Arch derivatives.

## Debian / Ubuntu installation

```bash
sudo apt install ./trukari_<version>_amd64.deb
```

(On minimal systems without `apt` for local files: `sudo dpkg -i
./trukari_<version>_amd64.deb`, then `sudo apt-get -f install` if a
dependency is missing.)

Run `trukari-companion-app` from the application menu or a terminal.

## Fedora / openSUSE installation

```bash
# Fedora / Nobara / RHEL-family
sudo dnf install ./trukari-<version>-1.x86_64.rpm

# openSUSE
sudo zypper install ./trukari-<version>-1.x86_64.rpm
```

The package depends on the system libraries `libc`, `libfontconfig`,
`libfreetype` and `libgcc_s`.

## Flat-file install (current pre-launch builds)

Before the first packaged release, the releases page may only have the flat
files used by the updater. A per-user flat install works on Linux and also
lets the in-app updater replace files without root:

```bash
# Download all files of the release into one folder first, then:
install -d "$HOME/.local/share/trukari/plugin" "$HOME/.local/share/trukari/overlay"
install -m 755 trukari-companion-app-linux-x86_64 "$HOME/.local/share/trukari/trukari-companion-app"
install -m 755 trukari-daemon-linux-x86_64 "$HOME/.local/share/trukari/trukari-daemon"
for f in plugin--*; do install -m 644 "$f" "$HOME/.local/share/trukari/plugin/${f#plugin--}"; done
for f in overlay--*; do install -m 644 "$f" "$HOME/.local/share/trukari/overlay/${f#overlay--}"; done
"$HOME/.local/share/trukari/trukari-companion-app"
```

On Windows with flat files only: download all files into
`%LOCALAPPDATA%\Programs\Trukari`, rename the two programs to
`trukari-companion-app.exe` and `trukari-daemon.exe`, put the files from
`plugin--*` into a `plugin` folder and `overlay--*` into an `overlay` folder
(stripping the `plugin--` / `overlay--` prefix), then start
`trukari-companion-app.exe`.

## First launch

1. **Language:** choose English or Bahasa Indonesia.
2. **Steam sign-in:** open the sign-in link; finish in your browser and return
   to the app. Trukari never asks for your Steam password.
3. **Handle:** pick your public handle (`trukari.com/@handle`).
4. **Game & telemetry page:**
   - Close ETS2/ATS before installing a plugin into the game folder.
   - Let the app find the game or use **Add game folder** if Steam is in a
     non-standard place (including Flatpak/Snap libraries).
   - Press **Install/Update** for the telemetry plugin. The app checks the
     file checksum before writing it.
   - Start the game. When ETS2/ATS asks about **Advanced SDK features**,
     accept it. The page shows **Running, plugin connected**.
   - If the game was already open while the plugin was installed, restart the
     game.
5. **Tracker consent:** the tracker starts only after you confirm. While a
   job is running you can close the companion window; the small daemon keeps
   tracking. Starting at login is separate and can be turned off.
6. **Overlay / phone (optional):** on **Game & telemetry**, turn on the overlay
   to install it into the game folder. The in-game phone is part of the same
   optional setup; both are off until you enable them.
7. **VTC:** join a VTC, create one, or keep driving solo. VTC jobs earn Kariz;
   public profiles and VTCs are managed on <https://trukari.com>.
8. **Jobs:** deliver a job in game. It appears in the app history and is
   validated by the server. If you are offline, jobs stay in the local queue.

## Updates

The app checks for a newer release at start, every six hours and with the
**Check for updates** button. Updates are verified against the signed
`SHA256SUMS` list, installed all at once (app, daemon, plugin and overlay) and
rolled back if a new program does not start.

- During an active job the update asks before installing; choose **Later** and
  update after the delivery.
- After installing, choose **Restart Trukari**.
- **Linux packages installed in `/usr/lib/trukari` are root-owned**: the
  in-app updater may not be able to replace them. Update through your package
  manager or install the new package file; the per-user flat install and the
  Windows installer can update themselves.
- A tampered list, wrong key, incomplete release or a failed checksum is
  refused and shown as an error state. The app never installs an unsigned
  update and never closes your game during a download.

## Troubleshooting

### The game is not found or the plugin is not connected

- Close the game before installing or updating the plugin.
- Open **Game & telemetry** and press **Add game folder** if Steam is in a
  custom library, Flatpak (`~/.var/app/com.valvesoftware.Steam/...`) or Snap
  location.
- Start the game and accept **Advanced SDK features**. Restart the game after
  installing the plugin.
- Check from a terminal: `trukari-daemon status` (or
  `trukari-daemon.exe status` next to the app on Windows). It should say
  `plugin_connected: true`; Proton uses a loopback TCP connection, native
  Linux uses the local socket. Both are detected automatically.
- Make sure every other telemetry plugin is removed or disabled; Trukari
  replaces the old Aigakira plugin names on update.

### The companion app does not open on Linux

- Run `trukari-companion-app` in a terminal to see the error; make sure you
  are in a graphical session (`DISPLAY` or `WAYLAND_DISPLAY` is set).
- If a package dependency is missing, install it with your package manager
  (the packages list the required libraries).
- If the window opened before, check the tray icon; closing the window keeps
  the daemon running in the background. Use the tray menu to reopen or quit.

### Jobs are not uploading

- Jobs are stored in a local queue when the server is unreachable. Check
  <https://trukari.com/status>, then run `trukari-daemon queue` to inspect and
  `trukari-daemon retry` to send again.
- New Kariz is validated by the server after upload; a job waiting for
  validation or flagged for review is shown with its state in the app.
- Do not delete `%APPDATA%\trukari` (Windows) or `$XDG_CONFIG_HOME/trukari`
  (Linux, default `~/.config/trukari`) unless you want to reset the local
  queue and settings.

### SmartScreen or antivirus warning on Windows

Releases are signed with Trukari's minisign key for the updater and are not
signed with a commercial Windows Authenticode certificate. SmartScreen's blue
prompt is expected for a new publisher: click **More info → Run anyway** after
verifying the minisign signature. Do not disable your antivirus; if a scanner
blocks the installer, report it with the template and the exact scanner alert.

### Updates fail or are refused

- Download the newest package from the releases page again and verify its
  signature.
- If you installed a system package, update with `pacman`, `apt`, `dnf` or
  `zypper` as shown above.
- Never bypass a signature or checksum error; report it on the issue tracker
  with the release version and error text (never include tokens or passwords).

### Removing Trukari

- Windows: **Settings → Apps → Trukari → Uninstall**, or the Start Menu
  uninstall shortcut. User settings stay in `%APPDATA%\trukari`.
- Linux: remove the package with your package manager (`sudo pacman -R
  trukari`, `sudo apt remove trukari`, `sudo dnf remove trukari`, `sudo zypper
  remove trukari`). Settings stay in `~/.config/trukari`; delete that folder
  only if you want a clean reset.
- Trukari has no macOS build.

---

## Bahasa Indonesia

[English](INSTALL.md) · **Bahasa Indonesia**

Panduan ini memasang aplikasi pendamping Trukari, daemon pelacak, dan plugin
telemetri ETS2/ATS. Overlay dan ponsel dalam game sudah termasuk di setiap
paket dan diaktifkan dari aplikasi.

- **Unduh:** <https://github.com/ariksubagia/aigakira-trukari/releases/latest>
- **Situs web:** <https://trukari.com>
- **Bantuan (tanpa email):** <https://trukari.com/support> · [Pelacak masalah](https://github.com/ariksubagia/aigakira-trukari/issues)

### Kebutuhan

- **Windows 10 atau 11, 64-bit**, atau **Linux x86_64** (native atau Steam
  Proton). macOS tidak didukung.
- **Euro Truck Simulator 2 atau American Truck Simulator** (versi terbaru,
  singleplayer atau TruckersMP).
- Akun Steam (untuk masuk di <https://trukari.com>).
- Koneksi internet. Pekerjaan diantrekan secara offline dan diunggah saat
  server kembali tersedia.
- Sekitar **50 MB RAM saat mengemudi** untuk pelacak dan aplikasi pendamping.

### Pilih paket

| Sistem | Berkas di halaman rilis | Perintah pemasangan |
|---|---|---|
| Windows 10/11 | `Trukari_<versi>_x64-setup.exe` | Jalankan installer `.exe` |
| Arch, Manjaro, CachyOS | `trukari-<versi>-1-x86_64.pkg.tar.zst` | `sudo pacman -U ./trukari-<versi>-1-x86_64.pkg.tar.zst` |
| Debian, Ubuntu, Mint, Pop!_OS | `trukari_<versi>_amd64.deb` | `sudo apt install ./trukari_<versi>_amd64.deb` |
| Fedora, Nobara, keluarga RHEL | `trukari-<versi>-1.x86_64.rpm` | `sudo dnf install ./trukari-<versi>-1.x86_64.rpm` |
| openSUSE | `trukari-<versi>-1.x86_64.rpm` | `sudo zypper install ./trukari-<versi>-1.x86_64.rpm` |

Paket Linux memasang program di `/usr/lib/trukari/`, dengan `plugin/` dan
`overlay/` di sampingnya, tautan `trukari-companion-app` dan `trukari-daemon`
di `/usr/bin/`, serta entri desktop dan ikon di `/usr/share/`. Jalankan
**Trukari** dari menu aplikasi atau `trukari-companion-app`.

> Build pra-peluncuran (`v0.0.x`) mungkin hanya berisi berkas datar untuk
> pembaruan otomatis. Pemasangan
> [berkas datar](#pemasangan-berkas-datar-build-pra-peluncuran) di bawah dapat
> dipakai untuk build tersebut; rilis publik menyertakan paket di atas.

### Verifikasi unduhan (minisign)

Setiap rilis memiliki `SHA256SUMS` dan `SHA256SUMS.minisig`, dan setiap paket
memiliki berkas `.minisig` sendiri. Semuanya ditandatangani dengan kunci
minisign Ed25519 Trukari. Kunci publik resmi diumumkan di halaman rilis dan
akan dicantumkan di panduan ini serta README pada peluncuran 0.1.0
(`<TRUKARI_RELEASE_PUBLIC_KEY>` adalah placeholder terdokumentasi sampai saat
itu).

Verifikasi paketnya langsung:

```bash
minisign -Vm Trukari_0.4.0_x64-setup.exe -P <TRUKARI_RELEASE_PUBLIC_KEY>
minisign -Vm trukari_0.4.0_amd64.deb -P <TRUKARI_RELEASE_PUBLIC_KEY>
```

Atau verifikasi daftar checksum lalu berkas yang kamu unduh:

```bash
minisign -Vm SHA256SUMS -P <TRUKARI_RELEASE_PUBLIC_KEY>
sha256sum --ignore-missing -c SHA256SUMS
```

`OK` berarti berkas cocok dengan daftar bertanda tangan. Tanda tangan hilang
atau gagal berarti **jangan pasang** berkas itu: unduh ulang dari halaman rilis
resmi dan laporkan.

### Pemasangan Windows

1. Unduh `Trukari_<versi>_x64-setup.exe` dari halaman rilis.
2. Jalankan. Rilis memakai kunci minisign Trukari sendiri, bukan sertifikat
   Windows Authenticode komersial, jadi Windows dapat menampilkan layar biru
   SmartScreen **"Windows melindungi PC Anda"**. Klik **Info selengkapnya →
   Jalankan saja**. Verifikasi tanda tangan minisign lebih dulu bila ingin
   yakin berkas itu milik kami.
3. Biarkan folder per-pengguna bawaan (`%LOCALAPPDATA%\Programs\Trukari`) atau
   pilih folder lain. Tidak perlu hak administrator.
4. Installer membuat pintasan Start Menu dan Desktop serta entri uninstall.
   Jalankan **Trukari** dari Start Menu atau halaman Finish.
5. Menghapus pemasangan akan menghapus program dan pintasan dan tetap
   menyimpan pengaturan serta antrean pekerjaan di `%APPDATA%\trukari`. Hapus
   folder itu sendiri hanya jika ingin reset penuh.

### Pemasangan Arch Linux

```bash
sudo pacman -U ./trukari-<versi>-1-x86_64.pkg.tar.zst
trukari-companion-app
```

Dependensi (`glibc`, `gcc-libs`, `fontconfig`, `freetype2`, `libxkbcommon`,
`libx11`, `wayland`) adalah paket desktop biasa dan diselesaikan oleh `pacman`.
Paket yang sama berlaku untuk Manjaro, CachyOS, dan turunan Arch lain.

### Pemasangan Debian / Ubuntu

```bash
sudo apt install ./trukari_<versi>_amd64.deb
```

(Di sistem minimal tanpa `apt` untuk berkas lokal: `sudo dpkg -i
./trukari_<versi>_amd64.deb`, lalu `sudo apt-get -f install` bila ada
dependensi yang belum terpasang.)

Jalankan `trukari-companion-app` dari menu aplikasi atau terminal.

### Pemasangan Fedora / openSUSE

```bash
# Fedora / Nobara / keluarga RHEL
sudo dnf install ./trukari-<versi>-1.x86_64.rpm

# openSUSE
sudo zypper install ./trukari-<versi>-1.x86_64.rpm
```

Paket bergantung pada pustaka sistem `libc`, `libfontconfig`, `libfreetype`,
dan `libgcc_s`.

### Pemasangan berkas datar (build pra-peluncuran)

Sebelum rilis berpaket pertama, halaman rilis mungkin hanya berisi berkas
datar untuk pembaruan otomatis. Pemasangan per-pengguna di Linux juga
memungkinkan pembaruan dalam aplikasi tanpa hak root:

```bash
# Unduh semua berkas rilis ke satu folder dulu, lalu:
install -d "$HOME/.local/share/trukari/plugin" "$HOME/.local/share/trukari/overlay"
install -m 755 trukari-companion-app-linux-x86_64 "$HOME/.local/share/trukari/trukari-companion-app"
install -m 755 trukari-daemon-linux-x86_64 "$HOME/.local/share/trukari/trukari-daemon"
for f in plugin--*; do install -m 644 "$f" "$HOME/.local/share/trukari/plugin/${f#plugin--}"; done
for f in overlay--*; do install -m 644 "$f" "$HOME/.local/share/trukari/overlay/${f#overlay--}"; done
"$HOME/.local/share/trukari/trukari-companion-app"
```

Di Windows dengan berkas datar saja: unduh semua berkas ke
`%LOCALAPPDATA%\Programs\Trukari`, ganti nama kedua program menjadi
`trukari-companion-app.exe` dan `trukari-daemon.exe`, masukkan berkas
`plugin--*` ke folder `plugin` dan `overlay--*` ke folder `overlay` (tanpa
awalan `plugin--` / `overlay--`), lalu jalankan `trukari-companion-app.exe`.

### Peluncuran pertama

1. **Bahasa:** pilih English atau Bahasa Indonesia.
2. **Masuk Steam:** buka tautan masuk; selesaikan di browser lalu kembali ke
   aplikasi. Trukari tidak pernah meminta kata sandi Steam-mu.
3. **Handle:** pilih handle publikmu (`trukari.com/@handle`).
4. **Halaman Game & telemetry:**
   - Tutup ETS2/ATS sebelum memasang plugin ke folder game.
   - Biarkan aplikasi menemukan game atau pakai **Tambahkan folder game** bila
     Steam ada di lokasi tidak biasa (termasuk pustaka Flatpak/Snap).
   - Tekan **Pasang/Perbarui** untuk plugin telemetri. Aplikasi memeriksa
     checksum berkas sebelum menulis.
   - Mulai game. Saat ETS2/ATS menanyakan **Advanced SDK features**, terima.
     Halaman menampilkan **Berjalan, plugin terhubung**.
   - Bila game sudah terbuka saat plugin dipasang, mulai ulang game.
5. **Persetujuan pelacak:** pelacak hanya mulai setelah kamu setujui. Saat
   pekerjaan berjalan kamu bisa menutup jendela aplikasi; daemon kecil tetap
   melacak. Mulai saat login adalah pengaturan terpisah dan bisa dimatikan.
6. **Overlay / ponsel (opsional):** di **Game & telemetry**, aktifkan overlay
   untuk memasangnya ke folder game. Ponsel dalam game bagian dari pengaturan
   opsional yang sama; keduanya mati sampai kamu aktifkan.
7. **VTC:** gabung VTC, buat VTC, atau mengemudi solo. Pekerjaan VTC
   menghasilkan Kariz; profil publik dan VTC diatur di <https://trukari.com>.
8. **Pekerjaan:** selesaikan pekerjaan di game. Pekerjaan muncul di riwayat
   aplikasi dan divalidasi server. Bila offline, pekerjaan tetap di antrean
   lokal.

### Pembaruan

Aplikasi memeriksa rilis baru saat mulai, setiap enam jam, dan lewat tombol
**Periksa pembaruan**. Pembaruan diverifikasi terhadap daftar `SHA256SUMS`
bertanda tangan, dipasang sekaligus (aplikasi, daemon, plugin, overlay), dan
dikembalikan bila program baru tidak mau berjalan.

- Saat pekerjaan aktif, pembaruan bertanya lebih dulu; pilih **Nanti** dan
  perbarui setelah selesai.
- Setelah terpasang, pilih **Mulai ulang Trukari**.
- **Paket Linux di `/usr/lib/trukari` dimiliki root**: pembaruan dalam aplikasi
  mungkin tidak bisa menggantinya. Perbarui lewat package manager atau pasang
  berkas paket baru; pemasangan berkas datar per-pengguna dan installer
  Windows dapat memperbarui diri sendiri.
- Daftar diubah, kunci salah, rilis tidak lengkap, atau checksum gagal akan
  ditolak dan ditampilkan sebagai keadaan galat. Aplikasi tidak pernah
  memasang pembaruan tanpa tanda tangan dan tidak pernah menutup game saat
  mengunduh.

### Pemecahan masalah

#### Game tidak ditemukan atau plugin tidak terhubung

- Tutup game sebelum memasang atau memperbarui plugin.
- Buka **Game & telemetry** dan tekan **Tambahkan folder game** bila Steam ada
  di pustaka khusus, Flatpak (`~/.var/app/com.valvesoftware.Steam/...`), atau
  Snap.
- Mulai game dan terima **Advanced SDK features**. Mulai ulang game setelah
  memasang plugin.
- Periksa dari terminal: `trukari-daemon status` (atau `trukari-daemon.exe
  status` di samping aplikasi pada Windows). Hasilnya harus
  `plugin_connected: true`; Proton memakai koneksi TCP loopback, Linux native
  memakai soket lokal. Keduanya terdeteksi otomatis.
- Pastikan plugin telemetri lain sudah dihapus atau dimatikan; Trukari
  mengganti nama plugin Aigakira lama saat pembaruan.

#### Aplikasi pendamping tidak terbuka di Linux

- Jalankan `trukari-companion-app` di terminal untuk melihat galatnya;
  pastikan kamu berada di sesi grafis (`DISPLAY` atau `WAYLAND_DISPLAY` ada).
- Bila dependensi paket kurang, pasang lewat package manager (paket sudah
  mencantumkan pustaka yang dibutuhkan).
- Bila jendela pernah terbuka, periksa ikon tray; menutup jendela membiarkan
  daemon tetap berjalan di latar belakang. Gunakan menu tray untuk membuka
  lagi atau keluar.

#### Pekerjaan tidak terunggah

- Pekerjaan disimpan di antrean lokal saat server tidak dapat dijangkau. Cek
  <https://trukari.com/status>, lalu jalankan `trukari-daemon queue` untuk
  melihat dan `trukari-daemon retry` untuk mengirim ulang.
- Kariz baru divalidasi server setelah unggahan; pekerjaan yang menunggu
  validasi atau ditandai untuk ditinjau akan menampilkan statusnya di
  aplikasi.
- Jangan hapus `%APPDATA%\trukari` (Windows) atau `$XDG_CONFIG_HOME/trukari`
  (Linux, bawaan `~/.config/trukari`) kecuali kamu ingin reset antrean lokal
  dan pengaturan.

#### Peringatan SmartScreen atau antivirus di Windows

Rilis ditandatangani dengan kunci minisign Trukari untuk pembaruan otomatis
dan bukan dengan sertifikat Windows Authenticode komersial. Layar biru
SmartScreen wajar untuk penerbit baru: klik **Info selengkapnya → Jalankan
saja** setelah memverifikasi tanda tangan minisign. Jangan mematikan
antivirusmu; bila pemindai memblokir installer, laporkan dengan templat dan
teks peringatan pemindai yang persis.

#### Pembaruan gagal atau ditolak

- Unduh ulang paket terbaru dari halaman rilis dan verifikasi tanda tangannya.
- Bila kamu memasang paket sistem, perbarui lewat `pacman`, `apt`, `dnf`, atau
  `zypper` seperti di atas.
- Jangan pernah melewati galat tanda tangan atau checksum; laporkan di pelacak
  masalah dengan versi rilis dan teks galat (jangan sertakan token atau kata
  sandi).

#### Menghapus Trukari

- Windows: **Settings → Apps → Trukari → Uninstall**, atau pintasan uninstall
  di Start Menu. Pengaturan pengguna tetap di `%APPDATA%\trukari`.
- Linux: hapus paket lewat package manager (`sudo pacman -R trukari`,
  `sudo apt remove trukari`, `sudo dnf remove trukari`, `sudo zypper remove
  trukari`). Pengaturan tetap di `~/.config/trukari`; hapus folder itu hanya
  jika ingin reset bersih.
- Trukari tidak memiliki build macOS.
