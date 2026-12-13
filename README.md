<div align="center">

<img src="assets/banner.png" alt="Gootify Banner v3.5.3 by DIRGA TECH" width="100%" />

<br />
<br />

# Gootify

**Streaming Musik Hi-Res, AI Vocal Remover, Mode Baca Komik &amp; Belajar Chord dalam Satu Aplikasi**

<p>
  <a href="https://github.com/Dirga-Tech/gootify-releases/releases/latest">
    <img src="https://img.shields.io/badge/Versi-v3.5.3-00C9A7?style=for-the-badge&logo=android&logoColor=white" alt="Versi v3.5.3" />
  </a>
  <a href="https://github.com/Dirga-Tech/gootify-releases/releases/download/v3.5.3/Gootify-3.5.3.apk">
    <img src="https://img.shields.io/badge/Download-APK%20(41.1%20MB)-0091EA?style=for-the-badge&logo=google-play&logoColor=white" alt="Download APK v3.5.3" />
  </a>
  <img src="https://img.shields.io/badge/Android-7.0%2B%20(API%2024--36)-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android 7.0+" />
  <img src="https://img.shields.io/badge/Arsitektur-Universal%20ARM64%20%2F%20ARMv7-3D5AFE?style=for-the-badge" alt="Universal ARM64 ARMv7" />
  <a href="https://dirgatech.id">
    <img src="https://img.shields.io/badge/Developer-DirgaTech-12192A?style=for-the-badge" alt="DirgaTech" />
  </a>
</p>

<p>
  <a href="https://github.com/Dirga-Tech/gootify-releases/releases/download/v3.5.3/Gootify-3.5.3.apk">
    <strong>⬇️ Download Gootify v3.5.3 APK</strong>
  </a>
  &nbsp;•&nbsp;
  <a href="#apa-yang-baru-di-v353--v352">✨ Yang Baru</a>
  &nbsp;•&nbsp;
  <a href="#tampilan-aplikasi">📱 Tampilan</a>
  &nbsp;•&nbsp;
  <a href="#spesifikasi-teknis--verifikasi">🔐 Spesifikasi &amp; Verifikasi</a>
</p>

</div>

---

## Ringkasan Eksekutif

**Gootify v3.5.3** (dikembangkan oleh **DIRGA TECH**) menghadirkan pengalaman hiburan all-in-one generasi terbaru di Android: pemutaran musik berkualitas tinggi tanpa iklan, pemisahan vokal AI (**Vocal Remover 2-Track**), pembuat **Video Lirik Portrait 9:16** &amp; **Poster Studio Live Motion**, **Mode Baca Komik/Webtoon 8 Server**, fitur **Belajar Chord Gitar &amp; Piano berbasis DSP**, **14 Tema Bergaya WCAG 2.1**, **15 Ikon Aplikasi HD bertema Gootify**, serta **Font Store Global**.

Seluruh pembaruan terbaru diterapkan secara aditif tanpa menghapus satu pun fitur eksklusif Gootify yang sudah ada (Vocal Remover Dual-Stem, Portrait 9:16 5 Template, Listen Together Dual-Mode Server + LAN Wi-Fi, Login Spotify Dual-Provider, dan Voice Wake Word `"Hei Gootify"`). Halaman **Tentang Developer** kini juga dirancang ulang sepenuhnya untuk Gootify (**Powered by DIRGA TECH**) dan bebas crash.

---

## Apa yang Baru di v3.5.3 &amp; v3.5.2

### Pembaruan Terbaru (`v3.5.3`)
- **Perbaikan Crash Menu Tentang Developer:** Menghilangkan pemanggilan ikon adaptif di Compose (`R.mipmap.ic_launcher`) yang sebelumnya menyebabkan crash saat membuka menu Tentang Developer di Android 8+, sekaligus melindunginya dengan handler tautan aman.
- **Rombak Desain Halaman Tentang Gootify (`Powered by DIRGA TECH`):** Tampilan modern Material 3 dengan identitas resmi Gootify, **Website:** `dirgatech.id`, **Email:** `developer@dirgatech.id`, dan **WhatsApp:** `+62 813-4851-3017` lengkap dengan tombol salin cepat.

### Fitur &amp; Engine Baru
- **Mode Baca Komik &amp; Webtoon Multi-Server (`Servers 1–8` + Offline Reader)**
  Jelajahi katalog komik, manga, manhwa, dan manhua lintas 8 server aktif (termasuk dukungan unduhan chapter offline, riwayat baca, pengaturan pembaca penuh, serta proteksi Referer otomatis).
- **Belajar Chord Gitar &amp; Piano (Audio DSP Engine)**
  Analisis progresi chord langsung dari audio lagu, diselaraskan dengan baris lirik, serta menampilkan diagram jari Gitar dan tuts Piano secara interaktif.
- **14 Tema Bergaya WCAG 2.1 + Mesin Partikel Latar**
  Tema premium berkalibrasi kontras otomatis (AA/Large Icon 3:1 &amp; Normal Text 4.5:1) lengkap dengan lapisan partikel dinamis di latar pemutar dan antarmuka.
- **15 Ikon Aplikasi HD Gootify + Auto-Recovery Launcher**
  Pilih 15 variasi ikon logo **G** khas DirgaTech (`MainActivityAliasStyle01–15`) langsung dari pengaturan Tema, dilengkapi pemulihan ikon otomatis setelah update aplikasi.
- **Font Store Global (`FontRepository` &amp; `FontDownloadWorker`)**
  Unduh font TTF/OTF secara latar belakang untuk mengganti tipografi aplikasi, poster lagu, hingga ekspor Video Lirik.
- **Misi Harian EXP Level 1–10 &amp; Api Streak 3-Lidah Baru**
  Dapatkan bonus EXP melalui Misi Harian otomatis dan ikon animasi Api Streak 3-lidah bergradasi baru.
- **Pengalih Bahasa Aplikasi (Indonesia / Inggris)**
  Ganti bahasa aplikasi kapan saja lewat dialog pengaturan bahasa tanpa bergantung pada setelan sistem perangkat.
- **Poster Studio Mode 2 HD/FHD &amp; Live Video Motion Photo**
  Render poster lagu resolusi tinggi maupun ekspor Motion Photo / Video pendek FHD dengan watermark logo adaptif.
- **Pembaruan Video Lirik Tanpa Batas 180 Detik + Lompat ke Reff**
  Durasi video lirik kini mengikuti penuh panjang lagu (`probeAudioDurationSec`) ditambah pemilih baris lirik agar Anda bisa langsung melompat ke bagian Reff/Chorus.

### Optimasi &amp; Stabilitas
- Akselerasi startup aplikasi, penyederhanaan transisi navigasi, serta efisiensi baterai saat idle menggunakan `collectLatest` di loop latar `MusicService`.
- Penjaga keamanan bitmap salinan (`Coil` memory cache protection) pada Video Lirik, Widget layar utama, dan Share Card.
- Perbaikan parsing parser anime/komik untuk tag bersarang serta fallback varian TTF terdekat pada Fontsource.

---

## Fitur Unggulan Lengkap Gootify

| Kategori | Kemampuan Utama |
| --- | --- |
| **Pemutar &amp; Audio AI** | Streaming &amp; unduhan offline HQ, **AI Vocal Remover 2-Track** (`DualStemAudioEngine`), equalizer &amp; pengatur balans **Vokal / Instrumen** real-time, normalisasi audio, pengubah pitch/tempo. |
| **Lirik &amp; Kreasi Konten** | Lirik sinkron multi-provider (LRCLIB, KuGou, Musixmatch, BetterLyrics, SimpMusic, PaxSenix), **Video Lirik Portrait 9:16 (5 template) &amp; Landscape 16:9**, bebas batas 180 detik, **Poster Studio HD/FHD &amp; Live Motion**. |
| **Komunitas &amp; Interaksi** | **Listen Together Dual-Mode** (Online **Gootify Server** + **LAN Wi-Fi P2P** lokal), **Voice Command (`"Hei Gootify"`)** dengan TTS lokal, **Dynamic Island** overlay sistem, Widget Home Screen. |
| **Integrasi Akun** | Login **Spotify Dual-Provider**, import playlist Spotify ke antrean/koleksi lokal, sinkronisasi Last.fm, Discord Rich Presence, backup/restore penuh data &amp; perjalanan musik. |
| **Eksplorasi &amp; Gamifikasi** | **Mode Baca Komik 8 Server**, **Belajar Chord Gitar &amp; Piano**, pengenal lagu ala Shazam (`libvibra_fp.so`), **Music Journey Level 1–10 + Misi Harian + Streak**, kartu rangkuman tahunan **Wrapped**. |
| **Personalisasi Ekstrem** | **14 Tema Bergaya + Mesin Partikel**, **15 Ikon Aplikasi HD**, **Font Store Global**, Lock Screen Player kustom, serta pemilihan bahasa **Indonesia / Inggris**. |

---

## Tampilan Aplikasi

<table>
  <tr>
    <td align="center" width="25%">
      <img src="assets/screenshots/01-beranda.jpg" alt="Beranda Gootify" width="100%" /><br />
      <sub><strong>Beranda &amp; Rekomendasi</strong></sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/screenshots/02-pemutar-musik.jpg" alt="Pemutar Musik &amp; Vocal Remover" width="100%" /><br />
      <sub><strong>Pemutar &amp; Mixer Audio</strong></sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/screenshots/03-lirik-sinkron.jpg" alt="Lirik Sinkron" width="100%" /><br />
      <sub><strong>Lirik Sinkron Real-Time</strong></sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/screenshots/04-dynamic-island.jpg" alt="Dynamic Island" width="100%" /><br />
      <sub><strong>Dynamic Island Overlay</strong></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="25%">
      <img src="assets/screenshots/05-streak-api.jpg" alt="Streak &amp; Level" width="100%" /><br />
      <sub><strong>Streak &amp; Misi Level</strong></sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/screenshots/06-profil-statistik.jpg" alt="Profil &amp; Statistik" width="100%" /><br />
      <sub><strong>Profil &amp; Music Journey</strong></sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/screenshots/07-perpustakaan-import.jpg" alt="Perpustakaan &amp; Import" width="100%" /><br />
      <sub><strong>Perpustakaan &amp; Import</strong></sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/screenshots/08-pengaturan-integrasi.jpg" alt="Pengaturan &amp; Integrasi" width="100%" /><br />
      <sub><strong>Pengaturan &amp; Tema</strong></sub>
    </td>
  </tr>
</table>

---

## Spesifikasi Teknis &amp; Verifikasi

| Parameter | Nilai Terverifikasi (`v3.5.3`) |
| --- | --- |
| **Application ID** | `com.dirgatech.gootify` |
| **Versi Aplikasi** | `3.5.3` (`versionCode: 353`) |
| **Minimum / Target SDK** | Android 7.0 (API 24) — Android 16 (API 36) |
| **ABI / Arsitektur Native** | Universal (`arm64-v8a`, `armeabi-v7a`) |
| **Ukuran APK** | `43.128.919` byte (~41,13 MiB) |
| **SHA-256 APK (`Gootify-3.5.3.apk`)** | `16e7402936505cd73aa33a4eb0fde8363a77706778056259e24f7434d82f372b` |
| **SHA-256 Sertifikat Rilis (v2)** | `8ffb0ea999f87bcd122703ad7f77840adb948a705e8df657b6919c29da402f87` |
| **Pemilik Sertifikat (`DN`)** | `CN=Gootify, OU=Dev, O=DirgaTech, L=Indonesia, ST=Indonesia, C=ID` |
| **OTA Update Endpoint** | [`version.json`](https://raw.githubusercontent.com/Dirga-Tech/gootify-releases/main/version.json) |

---

## Riwayat Rilis

<details open>
<summary><strong>v3.5.3 — Perbaikan Crash &amp; Rombak Halaman Tentang Developer (Terbaru)</strong></summary>

- Memperbaiki crash saat membuka **Tentang Developer** dengan mengganti resource ikon ke `app_logo` VectorDrawable serta menambahkan pelindung URI aman.
- Merombak tampilan **Tentang Gootify** menjadi **Powered by DIRGA TECH**, lengkap dengan kontak resmi **Website (`dirgatech.id`)**, **Email (`developer@dirgatech.id`)**, dan **WhatsApp (`+62 813-4851-3017`)**.

</details>

<details>
<summary><strong>v3.5.2 — Update Besar Fitur &amp; Optimasi</strong></summary>

- Menambahkan **Mode Baca Komik/Webtoon Multi-Server (8 server + offline)**.
- Menambahkan **Belajar Chord Gitar &amp; Piano DSP** lengkap dengan penyelarasan lirik.
- Menambahkan **14 Tema Bergaya (WCAG 2.1 + partikel latar)** &amp; **15 Ikon HD Gootify**.
- Menambahkan **Font Store Global** + worker latar belakang &amp; **Pengalih Bahasa ID/EN**.
- Menambahkan **Misi Harian EXP Level 1–10** dan desain baru ikon **Api Streak 3-Lidah**.
- Menghapus batas durasi 180 detik pada Video Lirik &amp; menambahkan **Pemilih Baris Reff**.
- Pembaruan **Poster Studio Mode 2 HD/FHD** serta optimasi baterai &amp; Coil bitmap safety.

</details>

<details>
<summary><strong>v3.5.1 — Hotfix Recycled Bitmap &amp; Stabilitas Video Lirik</strong></summary>

- Memastikan salinan bitmap independen di `LyricVideoShareUtils.loadCoverBitmap` agar cache gambar Coil tidak ter-recycle saat ekspor Video Lirik.

</details>

<details>
<summary><strong>v3.5.0 — Ekosistem Fitur Lanjutan Gootify</strong></summary>

- Video Lirik Portrait 9:16 (5 template), Listen Together Dual-Mode, Vocal Remover 2-Track, Login Spotify Dual-Provider, Dynamic Island, dan Voice Wake Word `"Hei Gootify"`.

</details>

---

## Struktur Repositori

```text
Dirga-Tech/gootify-releases/
├── assets/
│   ├── banner.png            # Banner resmi Gootify v3.5.3 DIRGA TECH
│   └── screenshots/          # 8 tangkapan layar fitur antarmuka
├── gif_transparan/           # Aset animasi transparan Level 1-10 (loop & up)
├── README.md                 # Dokumentasi & etalase rilis resmi
└── version.json              # Manifest pembaruan OTA dalam aplikasi
```

---

## Kontak Resmi Developer

- **Developer:** **DIRGA TECH** (`Powered by DIRGA TECH`)
- **Website:** https://dirgatech.id
- **Email:** developer@dirgatech.id
- **WhatsApp:** +62 813-4851-3017

---

<div align="center">
  <sub>Dikembangkan dan dikelola oleh <strong>DIRGA TECH</strong> • Distribusi Rilis Resmi <a href="https://github.com/Dirga-Tech/gootify-releases">Dirga-Tech/gootify-releases</a></sub>
</div>
