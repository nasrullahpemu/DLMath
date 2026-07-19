# Handoff: Inkubator Deep Learning

## Overview
Prototipe tutor Socratic berbasis AI untuk pembelajaran matematika ("Inkubator Deep Learning"), lengkap dengan login, sesi tanya-jawab bertahap-fase, dan laporan kemajuan otomatis siap PDF/email. Juga disertakan deck pelatihan guru (26+ slide) dan instrumen respons peserta (dokumen cetak).

## About the Design Files
File dalam paket ini adalah **referensi desain berbasis HTML** — prototipe fungsional yang menunjukkan tampilan dan perilaku yang dituju, bukan kode produksi untuk disalin langsung. Tugas developer adalah **merekonstruksi desain ini di lingkungan/codebase target** (React, Vue, backend nyata, dsb.) menggunakan pola dan pustaka yang sudah ada di sana — atau, bila belum ada lingkungan, memilih framework yang paling sesuai.

## Fidelity
**High-fidelity.** Warna, tipografi, spacing, dan interaksi pada file HTML final dan dimaksudkan pixel-accurate.

## Screens / Views

### 1. Inkubator Deep Learning.dc.html — Aplikasi Tutor
- **Login** (`view: 'login'`): Card putih di tengah, max-width 380px, radius 14px, border `#E4DACB`. Input Nama + select Peran (Siswa/Guru). Tombol "Masuk" biru `#22304A`.
- **Sesi Aplikasi** (`view: 'app'`): Header sticky dengan nav (Model, Landasan Teori, Coba Sendiri, Implikasi Riset) + nama pengguna + tombol "Keluar". Berisi: perbandingan Model Dasar vs Model Inkubator (chip list), grid Landasan Teoritis (6+ kartu), panel chat interaktif (sidebar daftar fase kiri 220px, chat kanan), grid Kriteria Keberhasilan, grid Implikasi Riset.
- **Laporan** (`view: 'report'`): Muncul otomatis setelah klik Keluar. Tombol Cetak/PDF, Kirim Email (mailto), Kembali. Dokumen dirender via `<doc-page>` (ukuran Letter): identitas, fase dilalui, transkrip dialog, kriteria keberhasilan.

**Warna kunci**: background `#FAF6F0`, biru tua `#22304A`, aksen oranye `#B4622A`/`#D9A566`, teks abu `#5C5648`/`#3A362E`, border `#E4DACB`, panel krem `#F2EBDF`.
**Tipografi**: judul `Newsreader` (serif, 500–600), body `IBM Plex Sans`.

### 2. Deck Pelatihan Guru.dc.html — Slide Deck
27 slide dibangun di atas starter `deck-stage.js` (1920×1080), mencakup: sampul (logo UNM + Kemendiktisaintek Berdampak pojok kiri atas, foto narasumber Dr. Nasrullah M.Pd., bar oranye penutup dengan kredit UNM di setiap slide), agenda, kajian teori (3 rumpun: kognitif, kualitas pengalaman belajar, transfer/validasi), model dasar vs inkubator (siklus 9 langkah vs 8 fase inkubasi), landasan teoritis dengan rujukan per kartu, 4 aktivitas praktik berwaktu, diskusi kelompok, penutup, dan Daftar Pustaka (15 rujukan APA, 2 kolom).

### 3. Instrumen Respons Peserta.dc.html — Dokumen Cetak
Dibangun di atas `doc-page.js` (ukuran Letter). Bagian: Identitas Responden, Skala Respons (10 item Likert 1–5 dalam tabel), Refleksi Terbuka (5 pertanyaan esai), Catatan Tambahan.

## Interactions & Behavior
- **Chat**: setiap kiriman pengguna memicu `window.claude.complete({system, messages, max_tokens: 500})`. System prompt memaksa AI membalas dengan baris pertama `FASE: <nama fase>` lalu isi jawaban — di-parse dan ditampilkan sebagai label fase di atas bubble balasan, juga menyorot fase aktif di sidebar.
- **Logout → Laporan**: klik "Keluar" mengubah `view` ke `'report'`; laporan disusun dari `state.messages` (fase unik terlewati + transkrip lengkap).
- **Cetak**: tombol "Cetak / Simpan sebagai PDF" memanggil `window.print()` — `<doc-page>` menangani pagination.
- **Kirim Email**: link `mailto:` dengan subjek & body prefilled (ringkasan sesi); lampiran PDF harus disimpan manual oleh pengguna lalu dilampirkan sendiri (mailto tidak bisa attach file).
- Fase tersedia dua mode (prop `modelSiklus`): "Dasar" (9 langkah) dan "Inkubator" (8 fase, 4 baru: Inkubasi, Integrasi, Elaborasi, Regenerasi).

## State Management
Komponen `Inkubator Deep Learning` menyimpan: `view` ('login'|'app'|'report'), `loginName`, `loginPeran`, `userName`, `userPeran`, `input`, `loading`, `messages[]` (`{role, text, phase}`). Transisi: login submit → app; klik Keluar → report; klik Kembali → app.

## Design Tokens
- Warna: `#FAF6F0` (bg), `#22304A` (navy primer), `#B4622A` / `#D9A566` (aksen oranye), `#5C5648` / `#3A362E` (teks), `#E4DACB` (border), `#F2EBDF` (panel sekunder).
- Radius: 8px (input/button), 10–14px (card).
- Font: Newsreader (serif, judul), IBM Plex Sans (body/UI).
- Spacing dasar: gap 8–24px antar elemen UI; padding section 40–100px.

## Assets
- Logo UNM, logo Kemendiktisaintek "Kampus Berdampak", foto Dr. Nasrullah M.Pd. — diunggah pengguna, tersimpan di `uploads/` pada proyek asal (tidak disertakan di paket ini; minta ulang dari pemilik materi bila diperlukan).
- Google Fonts: Newsreader, IBM Plex Sans (via `<link>` CDN).

## Files
- `Inkubator Deep Learning.dc.html` — aplikasi tutor + login + laporan
- `Deck Pelatihan Guru.dc.html` — slide deck pelatihan
- `Instrumen Respons Peserta.dc.html` — dokumen survei cetak
- `deck-stage.js`, `doc-page.js`, `image-slot.js`, `support.js` — runtime pendukung (referensi struktur; developer akan mengganti dengan implementasi native di codebase target)
