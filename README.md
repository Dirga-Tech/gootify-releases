<div align="center">

<img src="assets/banner.png" alt="Gootify Banner v3.5.4 by DIRGA TECH" width="100%" />

<br />
<br />

# Gootify

**Streaming Musik Hi-Res, AI Vocal Remover, Video Lirik IDE Studio 3D &amp; Mode Baca Komik dalam Satu Aplikasi**

<p>
  <a href="https://github.com/Dirga-Tech/gootify-releases/releases/latest">
    <img src="https://img.shields.io/badge/Versi-v3.5.4-00C9A7?style=for-the-badge&logo=android&logoColor=white" alt="Versi v3.5.4" />
  </a>
  <a href="https://github.com/Dirga-Tech/gootify-releases/releases/download/v3.5.4/Gootify-3.5.4.apk">
    <img src="https://img.shields.io/badge/Download-APK%20(41.2%20MB)-0091EA?style=for-the-badge&logo=google-play&logoColor=white" alt="Download APK v3.5.4" />
  </a>
  <img src="https://img.shields.io/badge/Android-7.0%2B%20(API%2024--36)-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android 7.0+" />
  <img src="https://img.shields.io/badge/Arsitektur-Universal%20ARM64%20%2F%20ARMv7-3D5AFE?style=for-the-badge" alt="Universal ARM64 ARMv7" />
  <a href="https://dirgatech.id">
    <img src="https://img.shields.io/badge/Developer-DirgaTech-12192A?style=for-the-badge" alt="DirgaTech" />
  </a>
</p>

<p>
  <a href="https://github.com/Dirga-Tech/gootify-releases/releases/download/v3.5.4/Gootify-3.5.4.apk">
    <strong>⬇️ Download Gootify v3.5.4 APK</strong>
  </a>
  &nbsp;•&nbsp;
  <a href="#apa-yang-baru-di-v354">✨ Yang Baru</a>
  &nbsp;•&nbsp;
  <a href="#tampilan-aplikasi">📱 Tampilan</a>
  &nbsp;•&nbsp;
  <a href="#spesifikasi-teknis--verifikasi">🔐 Spesifikasi &amp; Verifikasi</a>
</p>

</div>

---

## Ringkasan Eksekutif

**Gootify v3.5.4** (dikembangkan oleh **DIRGA TECH**) menambahkan gaya pembuatan Video Lirik koding sinematik generasi baru: **IDE Studio 3D** — melengkapi **LyricsCode Style** dan **Cyber Orbit HUD** yang sudah ada. Rasakan pengalaman streaming musik berkualitas tinggi tanpa iklan, pemisahan vokal AI (**Vocal Remover 2-Track**), pembuat **Video Lirik Portrait 9:16 &amp; Landscape 16:9**, **Poster Studio Live Motion**, **Mode Baca Komik/Webtoon 8 Server**, **Belajar Chord Gitar &amp; Piano berbasis DSP**, **14 Tema Bergaya WCAG 2.1**, **15 Ikon Aplikasi HD bertema Gootify**, serta **Font Store Global**.

Seluruh pembaruan terbaru diterapkan secara aditif tanpa menghapus satu pun fitur eksklusif Gootify yang sudah ada (Vocal Remover Dual-Stem, Portrait 9:16 5 Template, LyricsCode Style, Listen Together Dual-Mode Server + LAN Wi-Fi, Login Spotify Dual-Provider, dan Voice Wake Word `"Hei Gootify"`).

---

## Apa yang Baru di v3.5.4

### Gaya Video Lirik Koding Baru: `IDE Studio 3D`
- **Tampilan IDE TypeScript 3D Sinematik (`IdeStudioStyleRenderer`):** Monitor IDE gelap bernuansa ruang studio dirender secara vektor tajam dengan perspektif 3D (`android.graphics.Camera` + `Matrix`) sehingga teks tetap super tajam saat kamera melakukan *close-up zoom*.
- **Antarmuka IDE Lengkap &amp; Hidup:** Dilengkapi **Title Bar**, **Activity Bar**, **Explorer Tree** (dengan file lagu `<judul>.ts` aktif), **Editor Tabs &amp; Breadcrumbs**, **Line-Number Gutter &amp; Indent Guide**, **Terminal Next.js live** (`○ Compiling /studio/<slug> ...` → `✓ Compiled in <ms>`), serta **Status Bar** dengan indikator **`Ln X, Col Y`** dinamis.
- **Formatter Lirik → TypeScript Cerdas (`IdeStudioCodeFormatter`):** Mengubah setiap baris lirik menjadi kode TypeScript idiomatis dengan palet sintaks VS Code Dark+ (`"use client"`, import header, bait 2 baris, penutup `}`), tanpa memotong kata (baris panjang otomatis terbungkus rapi ke 2 baris berindentasi).
- **Efek Khas Video Koding Viral:**
  - **Kursor vertikal putih bercahaya** dengan pelacakan ketik sub-piksel monotonik (mendukung *word-sync* maupun *line-sync*).
  - **Kotak seleksi biru (`#1E4976` / `#388BFD`)** pada argumen kata penting.
  - **Popup IntelliSense Autocomplete** (`value`, `ref`, `type`) muncul organik saat pengetikan berlangsung.
  - **Koreografi Kamera Dinamis:** *Zoom-out establishing shot* saat intro/jeda bait/outro dan *zoom-in close-up tracking* yang mulus mengikuti kursor.
- **Kompatibel Penuh dengan Fitur Gootify:** Berjalan sempurna pada **Landscape 16:9 (`1280×720`)** maupun **Portrait 9:16 (`720×1280`)**, mendukung slider **Skala &amp; Offset Vertikal Lirik**, **Efek Salju**, **Getar Bass (Jedag-Jedug)**, **Area Aman TikTok/Shorts**, dan **Pratinjau Layar Penuh**.

### Pembaruan Sebelumnya (`v3.5.3` &amp; `v3.5.2`)
- **Halaman Tentang Gootify (`Powered by DIRGA TECH`) &amp; Perbaikan Crash:** Menggunakan `R.drawable.app_logo` bebas crash Android 8+, lengkap dengan kontak resmi **dirgatech.id**, **developer@dirgatech.id**, dan WhatsApp **+62 813-4851-3017**.
- **Mode Baca Komik &amp; Webtoon (`Servers 1–8` + Offline Reader)** dan **Belajar Chord Gitar &amp; Piano DSP**.
- **14 Tema Bergaya WCAG 2.1**, **15 Ikon Aplikasi HD Gootify**, **Font Store Global**, **Misi Harian EXP Level 1–10**, **Pengalih Bahasa ID/EN**, dan **Poster Studio HD/FHD &amp; Live Motion Photo**.
- **Video Lirik Bebas Batas 180 Detik** + **Pemilih Baris Reff/Chorus**.

---

## Fitur Unggulan Lengkap Gootify

| Kategori | Kemampuan Utama |
| --- | --- |
| **Pemutar &amp; Audio AI** | Streaming &amp; unduhan offline HQ, **AI Vocal Remover 2-Track** (`DualStemAudioEngine`), equalizer &amp; pengatur balans **Vokal / Instrumen** real-time, normalisasi audio, pengubah pitch/tempo. |
| **Lirik &amp; Kreasi Konten** | Lirik sinkron multi-provider (LRCLIB, KuGou, Musixmatch, BetterLyrics, SimpMusic, PaxSenix), **Video Lirik Portrait 9:16 (5 template) &amp; Landscape 16:9**, **IDE Studio 3D (TypeScript 3D + Terminal + IntelliSense)**, **LyricsCode Style**, **Cyber Orbit HUD**, bebas batas 180 detik, **Poster Studio HD/FHD &amp; Live Motion**. |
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

| Parameter | Nilai Terverifikasi (`v3.5.4`) |
| --- | --- |
| **Application ID** | `com.dirgatech.gootify` |
| **Versi Aplikasi** | `3.5.4` (`versionCode: 354`) |
| **Minimum / Target SDK** | Android 7.0 (API 24) — Android 16 (API 36) |
| **ABI / Arsitektur Native** | Universal (`arm64-v8a`, `armeabi-v7a`) |
| **Unit Test Debug** | `54 / 54 lulus` (9 suite, 0 gagal, 0 dilewati) |
| **Ukuran APK** | `43.151.583` byte (~41,15 MiB) |
| **SHA-256 APK (`Gootify-3.5.4.apk`)** | `68faa31901c948fa22f317b48550f57d5308f0fb1108c5a9d0fab435ca72faed` |
| **SHA-256 Sertifikat Rilis (v2)** | `8ffb0ea999f87bcd122703ad7f77840adb948a705e8df657b6919c29da402f87` |
| **Pemilik Sertifikat (`DN`)** | `CN=Gootify, OU=Dev, O=DirgaTech, L=Indonesia, ST=Indonesia, C=ID` |
| **OTA Update Endpoint** | [`version.json`](https://raw.githubusercontent.com/Dirga-Tech/gootify-releases/main/version.json) |

---

## Riwayat Rilis

<details open>
<summary><strong>v3.5.4 — Gaya Video Lirik Baru: IDE Studio 3D (Terbaru)</strong></summary>

- Menambahkan pilihan gaya video lirik koding baru **IDE Studio 3D** (`IDE_STUDIO`) melengkapi **LyricsCode Style**.
- Renderer vektor TypeScript 3D lengkap dengan Explorer, Tabs, Breadcrumbs, Indent Guide, Terminal Next.js live (`Compiling`/`Compiled`), dan Status Bar `Ln/Col`.
- Efek kursor vertikal bercahaya, kotak seleksi biru, popup IntelliSense (`value`/`ref`/`type`), dan kamera zoom-out/zoom-in dinamis.
- Mendukung penuh mode **Landscape 16:9** &amp; **Portrait 9:16**, efek salju, pulsa bass, skala &amp; offset vertikal.
- Menambahkan 6 unit test JVM baru (`IdeStudioCodeFormatterTest`) — total **54/54 lulus**.

</details>

<details>
<summary><strong>v3.5.3 — Perbaikan Crash &amp; Rombak Halaman Tentang Developer</strong></summary>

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
│   ├── banner.png            # Banner resmi Gootify v3.5.4 DIRGA TECH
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
