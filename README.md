# Tenggat-Apps

Aplikasi pengingat tugas dan jadwal kuliah untuk mahasiswa.
Monorepo ini menyatukan aplikasi mobile **Tenggat** (Flutter) dan layanan backend REST API **Tenggat API** (Laravel + MySQL) dalam satu repositori terintegrasi.

- **Penyusun:** Ardiaz Agust Sujatmiko · NIM `2305101145`
- **Mata Kuliah / Praktikum:** Praktikum Pemrograman Bergerak (`TIF-2024` · `BK19`)
- **Repositori Monorepo:** `https://github.com/ardiaztechie/Tenggat-Apps`
- **Repositori Backend Terkait:** `https://github.com/ardiaztechie/tenggat-api` (telah digabungkan ke dalam subfolder `tenggat-api/`)

---

## Capaian Pembelajaran & Komponen Penilaian

- **CPL 10:** Mampu merancang dan mengembangkan solusi komputasional untuk berbagai tantangan di bidang teknologi informasi dan komunikasi.
- **Periode Penilaian:** Dibuka `Monday, 14 December 2026, 00:00` · Jatuh tempo `Thursday, 24 December 2026, 12:54`

| No | Sub-CPMK | Komponen / Soal | Bobot (%) |
| :-: | --- | --- | :-: |
| 1 | Mengembangkan aplikasi bergerak menggunakan bahasa pemrograman dan framework yang sesuai (seperti Kotlin, Java, Flutter, atau React Native). | Mengembangkan aplikasi bergerak menggunakan bahasa pemrograman dan framework yang sesuai dengan perancangan pada tugas/UTS sebelumnya (seperti Kotlin, Java, Flutter, atau React Native). | **80%** |
| 2 | Mempersiapkan publikasi aplikasi bergerak yang telah dibangun sesuai aturan dan ketentuan komunitas yang berlaku. | Persiapkan dokumen publikasi aplikasi bergerak yang telah dibangun sesuai aturan dan ketentuan komunitas yang berlaku. | **20%** |

---

## Struktur Direktori & File Utama

- `tenggat/` — Aplikasi mobile Flutter (Android), dokumentasi (`docs/`), kode (`lib/`), konfigurasi (`android/`, `test/`, `pubspec.yaml`, `pubspec.lock`), aset desain UI/UX (`uts/desain/tenggat/`), dan `tenggat/README.md`.
- `tenggat-api/` — Backend REST API Laravel + MySQL (`app/`, `bootstrap/`, `config/`, `database/`, `routes/`, `public/`, `resources/`, `storage/`, `tests/`, `composer.json`, `composer.lock`, `artisan`, dan `tenggat-api/README.md`).

---

## Fitur pada Prototipe

- Tambah, ubah, dan hapus tugas (judul, mata kuliah, tenggat, prioritas)
- Lampiran foto (kamera/galeri) dan catatan
- Centang selesai dengan bunyi *"klunting"*
- Riwayat tugas selesai
- Statistik ketepatan waktu dan filter tugas terlambat
- Mode gelap mengikuti tema sistem
- Notifikasi pengingat H-3, H-1, dan 1 jam sebelum tenggat (notifikasi lokal, tetap bunyi walau aplikasi ditutup)
- Cari tugas (judul, mata kuliah, catatan) serta filter prioritas dan mata kuliah di Beranda

Dalam pengembangan/rencana: mode offline (SQLite), kalender.

---

## Izin Android

| Izin | Dipakai Untuk |
| --- | --- |
| `INTERNET` | Terhubung ke API Laravel |
| `POST_NOTIFICATIONS` | Menampilkan pengingat (Android 13+, diminta saat pertama dibuka) |
| `SCHEDULE_EXACT_ALARM` | Pengingat tepat waktu; jika tidak diberikan, aplikasi memakai jadwal hemat daya |
| `RECEIVE_BOOT_COMPLETED` | Pengingat tetap aktif setelah HP dinyalakan ulang |
| Kamera / galeri | Lampiran foto lewat `image_picker` (izin kamera diminta saat dipakai) |

---

## Menjalankan Proyek

### 1. Backend API (`tenggat-api`)
1. Masuk ke folder `tenggat-api`, jalankan `composer install`, lalu salin `.env.example` menjadi `.env` dan atur koneksi MySQL.
2. Jalankan `php artisan key:generate`, `php artisan migrate`, dan `php artisan serve`.

### 2. Aplikasi Mobile (`tenggat`)
1. Masuk ke folder `tenggat` lalu jalankan `flutter pub get`.
2. Ubah `baseUrl` di `tenggat/lib/api_service.dart` (emulator: `http://10.0.2.2:8000/api`; HP asli dengan `adb reverse tcp:8000 tcp:8000`: `http://127.0.0.1:8000/api`).
3. Jalankan `flutter run`.

---

## Rancangan UI/UX & Referensi

- **Desain Figma (UTS — Rancangan UI/UX, Navigasi, Data, dan Hardware):** https://www.figma.com/design/CSEw2SoHXp01sr6MMckyty/tenggat
- **Isi folder desain & dokumen:** `tenggat/uts/desain/tenggat/` (hasil ekspor layar PNG `01-Beranda 1.png` s.d. `09-Error 1.png`), `tenggat/docs/Ardiaz_2305101145_Tenggat.docx`, dan `tenggat/docs/Ardiaz_2305101145_Tenggat.pdf`.
