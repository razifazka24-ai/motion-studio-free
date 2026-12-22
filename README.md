# Motion Studio by Razka v4

![Status](https://img.shields.io/badge/Version-v4.0-blue)
![Platform](https://img.shields.io/badge/Platform-Browser%20%7C%20Mobile%20%26%20Desktop-0f172a)
![Tech](https://img.shields.io/badge/Stack-HTML5%20Canvas%20%7C%20WebCodecs-22c55e)

Generator **motion graphics berbasis HTML5 Canvas & WebCodecs** yang berjalan langsung di browser—tanpa instalasi, tanpa After Effects, dan dirancang ringan untuk laptop **RAM 8 GB** maupun perangkat mobile.

**[Coba Versi Gratis (Live Demo)](https://razifazka24-ai.github.io/motion-studio-free/)** • **[Upgrade ke Versi Pro (Lynk.id)](https://lynk.id/muvista)**

---

## Kenapa Motion Studio?

Sebagian besar software motion graphics memakan banyak RAM dan membuat alur kerja kontributor microstock melambat—mulai dari uji sambungan *seamless loop*, pengecekan bitrate, hingga pembuatan metadata SEO. Motion Studio menyatukan proses desain, audit kualitas (QC), ekspor, dan manajemen metadata dalam satu halaman web.

- **Berjalan 100% di browser:** Tidak memerlukan instalasi software berat atau spesifikasi PC tinggi.
- **Ramah perangkat terbatas:** Dilengkapi banner diagnostik sistem (core CPU, RAM, WebCodecs, `ctx.filter`, muxer), profil otomatis untuk HP/Tablet, Laptop, dan PC Desktop, serta skala pratinjau ringan (mis. `0.35x`).
- **Siap pakai untuk alur kerja microstock:** Dirancang dengan standar teknis Adobe Stock & Shutterstock (Rec.709, CBR, pemeriksaan frame awal/akhir, dan ekspor metadata `.CSV`).

---

## Perbandingan Versi Free vs Pro

| Fitur | Free Edition (Demo) | Pro Edition (v4 Lengkap) |
| --- | :---: | :---: |
| Editor skrip `draw()` & Smart Visual Controls | Dasar | Lengkap |
| Template komersial bawaan | Terbatas (demo) | **14 template** siap pakai |
| Ekspor tanpa tanda air demo | Tanda air demo | Bebas tanda air |
| Resolusi & rasio ekspor | Standar | 720p / 1080p / 2K / **4K** (16:9, 9:16, 1:1) |
| Format ekspor `.MOV` ProRes 4444 (alpha) | — | Tersedia (Web Worker, maks. 4 GB/file) |
| Audit QC Microstock & Perbaiki Otomatis | Terbatas | Lengkap + Strict CBR Padding (≥ 60 Mbps) |
| Batch Render Multi-Skrip (`.ZIP` + `.CSV`) | — | Tersedia (jeda GC 800 ms + ZIP parsial) |
| Batch Render 6 Preset Warna Look FX | — | Tersedia (nama file & SEO unik) |
| Master Prompt AI & Auto SEO (45 kata kunci + `.CSV`) | — | Tersedia (Manual & Referensi-ke-Kode) |

> **Dapatkan akses penuh Motion Studio by Razka v4 Pro di [lynk.id/muvista](https://lynk.id/muvista).**

---

## Fitur Utama (Motion Studio v4)

Antarmuka dibagi menjadi **6 panel (drawer)**—rail ikon kiri di desktop dan navigasi bawah di ponsel:

### 1. Pustaka Template & Proyek
- **14 template komersial bawaan** dengan filter kategori (*Semua, Tech, Abstract, Motion, Business, Texture, Music*):
  `Cyber HUD Radar Scanner` • `Minimalist Corporate Waves` • `Luxury Gold Silk Ribbons` • `GPS Navigation Map Route` • `AI Neural Network Constellation` • `Biometric Scanner Copy Space` • `Quantum Energy Vortex` • `Minimalist Bauhaus Grid` • `Neon Audio Equalizer Bars` • `Golden Particle Bokeh Dust` • `Hyperspace Neon Tunnel` • `Northern Lights Aurora Waves` • `Golden Clockwork Gears` • `HUD Target Green Screen`
- Penyimpanan proyek lokal (`localStorage`) dengan **autosave** (termasuk pengaturan Look FX) serta **Ekspor/Impor cadangan `.JSON`**.

### 2. Studio (Kontrol Visual & Editor Kode)
- Dua mode: **Kontrol visual (slider)** atau **Editor kode** untuk fungsi `draw(ctx, width, height, time, duration)`.
- **Smart Visual Controls:** Otomatis membaca anotasi `@color`, `@range`, `@select`, dan `@checkbox` di dalam kode menjadi antarmuka slider.
- **Tempel AI ("Ekstrak & Jalankan"):** Tempel kode hasil AI langsung dari clipboard, rapikan format, lalu uji kompilasi & QC statis.
- Dilengkapi Undo/Redo, Muat/Unduh skrip, tombol Bagikan, **Perbaiki Otomatis**, dan konfirmasi keamanan sebelum menjalankan skrip dari file impor.

### 3. Antrean Batch Multi-Skrip
- Tambah item dari banyak file, editor aktif, atau **Tempel Massal** dengan pemisah:
  ```js
  // === SCRIPT_SPLIT ===
  ```
- Edit nama file dasar, judul SEO (EN), dan **45 kata kunci** per item.
- Ekspor satu per satu atau gabung ke satu arsip **`.ZIP`** (mode `STORE` bawaan tanpa dependensi luar) beserta master **`.CSV`**.
- **Tahan gagal:** Error di satu item tidak menghentikan antrean lain; jeda **800 ms** antar item membantu pelepasan memori, dan ZIP parsial tetap bisa diunduh bila proses dibatalkan.

### 4. Look FX (Color Grading & Post-FX)
- **6 preset 1-klik:** *Original, Cyber Blue, Emerald, Neon Violet, Crimson, Mono Noir*.
- **5 slider penyesuaian:** Hue (`0–360°`), Saturasi (`0–200%`), Brightness (`60–150%`), Kontras (`70–150%`), Vignette (`0–80%`). Klik dua kali label untuk reset satuan.
- **Kecepatan loop harmonik:** `1x / 2x / 3x / 4x` (bilangan bulat agar sambungan loop tetap presisi).
- **Jalur ganda (hybrid):** Pratinjau memakai CSS/GPU ringan; ekspor memanggang efek langsung ke frame dalam satu pass.
- **Auto-Bypass Green Screen** & fitur **Batch Render Semua Warna** (1 skrip menjadi 6 varian dengan SEO unik).

### 5. Master Prompt AI & SEO
- Mode **Prompt Manual** dan **Dari Referensi** (referensi-ke-kode) lengkap dengan gaya cepat (*Jaringan Siber, Korporat Terang, Emas Mewah, Layar Hijau, 9:16 Ruang Teks*).
- Pengaturan kategori, tata letak komposisi (*Centered Hero, Rule of Thirds, Negative Space*, dll.), dan tingkat kompleksitas visual.
- Menghasilkan **Judul SEO (EN)**, **45 kata kunci**, tombol salin masing-masing, serta ekspor metadata **`.CSV`**.

### 6. Output, Format, QC & Mesin Render
- **Preset platform tujuan:** 4K 30FPS Adobe/Shutter, HP Ringan 1080p 30FPS, 4K 60FPS Pro Ultra, 4K Vertikal 9:16, Persegi 1:1 1080p, dan Full HD 1080p 60FPS.
- **Format `.MP4` (WebCodecs + `mp4-muxer`):** H.264 (`Rec.709`) atau HEVC/H.265, render CFR, bitrate target 60 / 65 / 80 / 100 Mbps dengan **Strict CBR Padding (≥ 60 Mbps)** dan fallback encoder software.
- **Format `.MOV` (ProRes 4444 / `ap4h`):** Dijalankan di Web Worker dengan dukungan transparansi alpha (opsi *"Hapus latar penuh"*), dibatasi **4 GB per file**.
- **Pengganti latar 1-klik:** Latar asli canvas, Chroma Green (`#00FF00`), atau Luma Black (`#000000`).
- **Uji Loop & Audit QC:** Bandingkan frame awal dan akhir (mode *Tumpuk 50%* atau *Belah 50/50*, ekspor PNG), garis area aman (*Rule of Thirds*), micro-dither anti-banding 8-bit, Wake Lock saat render, log aplikasi & deteksi crash, serta generator perintah `FFmpeg` / `ffprobe`.

---

## Cara Menggunakan

1. Buka **[Motion Studio Free](https://razifazka24-ai.github.io/motion-studio-free/)** di browser modern.
2. Pilih profil perangkat (**HP/Tablet, Laptop, atau PC Desktop**) dan target platform (**Adobe Stock, Shutterstock, atau keduanya**).
3. Pilih template bawaan, atau buka tab **Studio** untuk menulis/menempel skrip animasi dan mengatur parameter visual.
4. Gunakan **Cek Sambungan Loop** dan **Audit QC**, lalu masuk ke **Output** untuk merender video ke perangkatmu.

---

## Pintasan Keyboard (Desktop)

| Pintasan | Fungsi |
| --- | --- |
| `Ctrl + S` / `⌘ + S` | Simpan proyek |
| `←` / `→` | Mundur / maju per bingkai (`-1B` / `+1B`) |
| `R` | Reset tampilan |
| `G` | Tampilkan / sembunyikan garis panduan |

---

## Catatan Teknis & Kompatibilitas

- **Rekomendasi browser:** Gunakan browser modern berbasis Chromium (seperti Google Chrome atau Microsoft Edge) untuk dukungan optimal WebCodecs API dan akselerasi encoding. Browser tanpa dukungan `ctx.filter` akan menampilkan peringatan kontekstual.
- **Batasan memori & perangkat mobile:** Ekspor 4K atau `.MOV` ProRes 4444 membutuhkan RAM besar. Pada perangkat HP atau laptop RAM ≤ 8 GB, sistem akan menampilkan peringatan memori—disarankan memakai **MP4 Chroma Green** sebagai alternatif ringan. Di versi mobile, opsi MOV tetap dapat diakses dengan peringatan non-pemblokir.
- **Privasi data:** Pengaturan proyek, autosave, dan nomor urut ekspor disimpan secara lokal di browser (`localStorage`), bukan di server eksternal.

---

## Lisensi & Tautan

- **Live Demo (Free):** [https://razifazka24-ai.github.io/motion-studio-free/](https://razifazka24-ai.github.io/motion-studio-free/)
- **Versi Pro (Lynk.id):** [https://lynk.id/muvista](https://lynk.id/muvista)

© Motion Studio by Razka. Seluruh kode sumber komersial dan aset template pada versi Pro dilindungi; tidak untuk didistribusikan ulang atau diperjualbelikan kembali tanpa izin.
