# Tenggat-Apps

Aplikasi pengingat tugas dan jadwal kuliah untuk mahasiswa. Monorepo ini memuat aplikasi mobile **Flutter (Android)** dan backend **REST API Laravel + MySQL**.

## Identitas

| | |
|---|---|
| **Penyusun** | Ardiaz Agust Sujatmiko |
| **NIM** | 2305101145 |
| **Mata kuliah** | Praktikum Pemrograman Bergerak (TIF-2024), kelas BK19 |
| **Periode penilaian** | Dibuka Senin, 14 Desember 2026, 00:00 - Jatuh tempo Kamis, 24 Desember 2026, 12:54 |

## Ringkasan proyek

Mahasiswa sering melewatkan tenggat karena tugas tersebar di banyak tempat. **Tenggat** memusatkan tugas dalam satu aplikasi: catat tugas beserta foto dan catatan, lihat sisa waktu, dapatkan pengingat otomatis (H-3, H-1, dan 1 jam sebelum tenggat), lalu pantau ketepatan waktu lewat Riwayat dan Statistik.

## Capaian pembelajaran

**CPL 10:** Mampu merancang dan mengembangkan solusi komputasional untuk berbagai tantangan di bidang teknologi informasi dan komunikasi.

### Sub-CPMK 1 (bobot 80%): mengembangkan aplikasi bergerak

> Mengembangkan aplikasi bergerak menggunakan bahasa pemrograman dan framework yang sesuai (seperti Kotlin, Java, Flutter, atau React Native) sesuai perancangan pada tugas/UTS sebelumnya.

| Yang dituntut | Bukti di proyek |
|---|---|
| Bahasa dan framework yang sesuai | Flutter (Dart) untuk aplikasi Android, Laravel (PHP) untuk backend, MySQL untuk database |
| Sesuai perancangan UTS | Sembilan layar rancangan Figma diwujudkan sebagai kode (lihat tabel pemetaan di bawah) |
| Pengelolaan data | REST API + MySQL: tambah, ubah, hapus, daftar, statistik, dan unggah foto |
| Interaksi dengan hardware | Kamera dan galeri (foto lampiran), speaker (bunyi klunting), notifikasi dan alarm terjadwal (pengingat) |

### Sub-CPMK 2 (bobot 20%): mempersiapkan publikasi aplikasi

> Persiapkan dokumen publikasi aplikasi bergerak yang telah dibangun sesuai aturan dan ketentuan komunitas yang berlaku.

Status: **sedang disiapkan**. Daftar persiapan ada di bagian "Persiapan publikasi" di bawah.

## Pemetaan rancangan UTS ke implementasi

Desain Figma: https://www.figma.com/design/CSEw2SoHXp01sr6MMckyty/tenggat
Ekspor layar (PNG): `tenggat/uts/desain/tenggat/`

| Layar rancangan | Implementasi |
|---|---|
| 01 Beranda | `tenggat/lib/main.dart` (daftar tugas, ringkasan, tombol Tambah, cari dan filter) |
| 02 Beranda Gelap | Mode gelap otomatis mengikuti tema sistem (`ThemeMode.system` di `main.dart`) |
| 03 Form Tugas | `tenggat/lib/form_tugas.dart` |
| 04 Detail Tugas | `tenggat/lib/detail_tugas.dart` |
| 05 Riwayat | `tenggat/lib/main.dart` (tab Riwayat) dan `ubin_tugas.dart` |
| 06 Statistik | `tenggat/lib/halaman_statistik.dart` |
| 07 Notifikasi | `tenggat/lib/layanan_notifikasi.dart` |
| 08 Kosong | `tenggat/lib/main.dart` (tampilan saat belum ada tugas) |
| 09 Error | `tenggat/lib/main.dart` (tampilan saat server tidak terjangkau, dengan tombol Coba lagi) |

## Fitur

| Fitur | Status |
|---|---|
| Tambah, ubah, hapus tugas (judul, mata kuliah, tenggat, prioritas) | Terimplementasi |
| Lampiran foto (kamera/galeri) dan catatan | Terimplementasi |
| Centang selesai dengan bunyi "klunting" | Terimplementasi |
| Riwayat tugas selesai | Terimplementasi |
| Statistik ketepatan waktu dan filter tugas terlambat | Terimplementasi |
| Mode gelap mengikuti tema sistem | Terimplementasi |
| Notifikasi pengingat H-3, H-1, dan 1 jam sebelum tenggat (notifikasi lokal, tetap bunyi walau aplikasi ditutup) | Terimplementasi dan diuji di HP |
| Cari tugas (judul, mata kuliah, catatan) serta filter prioritas dan mata kuliah | Terimplementasi |
| Mode offline (SQLite) | Rencana |
| Kalender | Rencana |

Aplikasi diuji pada HP Android 13 (model V2038) lewat debugging nirkabel.

## Teknologi

| Bagian | Teknologi |
|---|---|
| Aplikasi | Flutter, Dart, Material 3 |
| Paket Flutter | `http`, `audioplayers`, `image_picker`, `flutter_local_notifications`, `timezone` |
| Backend | Laravel 11 (REST API) |
| Database | MySQL |
| Desain | Figma |

## Arsitektur dan data

Aplikasi Flutter mengirim permintaan HTTP (JSON) ke API Laravel. Laravel menyimpan data ke MySQL dan foto ke penyimpanan server. Pengingat dijadwalkan di HP sebagai notifikasi lokal, sehingga tetap bunyi walau aplikasi ditutup.

Tabel `tugas`: `id`, `judul`, `mata_kuliah`, `tenggat`, `prioritas` (rendah, sedang, tinggi), `selesai`, `selesai_pada`, `catatan`, `foto`, `created_at`, `updated_at`.

| Endpoint | Fungsi |
|---|---|
| `GET /api/tugas` | Daftar tugas |
| `POST /api/tugas` | Tambah tugas |
| `PUT /api/tugas/{id}` | Ubah tugas |
| `DELETE /api/tugas/{id}` | Hapus tugas |
| `GET /api/tugas/statistik` | Statistik ketepatan waktu |
| `POST`, `GET`, `DELETE /api/tugas/{id}/foto` | Unggah, lihat, dan hapus foto lampiran |

## Izin Android

| Izin | Dipakai untuk |
|---|---|
| `INTERNET` | Terhubung ke API Laravel |
| `POST_NOTIFICATIONS` | Menampilkan pengingat (Android 13+, diminta saat pertama dibuka) |
| `SCHEDULE_EXACT_ALARM` | Pengingat tepat waktu; jika tidak diberikan, aplikasi memakai jadwal hemat daya |
| `RECEIVE_BOOT_COMPLETED` | Pengingat tetap aktif setelah HP dinyalakan ulang |
| Kamera / galeri | Lampiran foto lewat `image_picker` (izin kamera diminta saat dipakai) |

## Struktur repositori

```
Tenggat-Apps/
|-- README.md
|-- tenggat/                          Aplikasi mobile Flutter (Android)
|   |-- android/
|   |-- docs/
|   |   |-- Ardiaz_2305101145_Tenggat.docx
|   |   `-- Ardiaz_2305101145_Tenggat.pdf
|   |-- lib/
|   |   |-- main.dart
|   |   |-- api_service.dart
|   |   |-- tugas.dart
|   |   |-- form_tugas.dart
|   |   |-- detail_tugas.dart
|   |   |-- ubin_tugas.dart
|   |   |-- halaman_statistik.dart
|   |   |-- layanan_notifikasi.dart
|   |   `-- bantu.dart
|   |-- test/
|   |-- uts/
|   |   `-- desain/
|   |       `-- tenggat/              Ekspor layar PNG dari Figma
|   |-- pubspec.yaml
|   |-- pubspec.lock
|   `-- README.md
`-- tenggat-api/                      Backend REST API Laravel + MySQL
    |-- app/
    |   |-- Http/Controllers/         TugasController.php, Controller.php
    |   |-- Models/                   Tugas.php, User.php
    |   `-- Providers/                AppServiceProvider.php
    |-- bootstrap/
    |-- config/
    |-- database/
    |   |-- migrations/               Tabel tugas dan personal_access_tokens
    |   |-- factories/
    |   `-- seeders/
    |-- public/
    |-- resources/
    |-- routes/                       api.php, web.php, console.php
    |-- storage/
    |-- tests/
    |-- composer.json
    |-- composer.lock
    |-- artisan
    `-- README.md
```

Dokumen di `tenggat/docs/` adalah analisis kebutuhan pengguna dan karakteristik perangkat bergerak, serta laporan dan dokumentasi proyek.

## Menjalankan proyek

1. **Backend.** Di folder `tenggat-api/`: jalankan `composer install`, siapkan `.env` dengan koneksi MySQL, lalu `php artisan key:generate`, `php artisan migrate`, dan `php artisan serve`.
2. **Aplikasi.** Masuk ke folder `tenggat/`, lalu jalankan `flutter pub get`.
3. **Alamat server.** Ubah `baseUrl` di `tenggat/lib/api_service.dart`:
   - Emulator: `http://10.0.2.2:8000/api`
   - HP asli dengan `adb reverse tcp:8000 tcp:8000`: `http://127.0.0.1:8000/api`
4. Jalankan `flutter run`.

## Persiapan publikasi

Daftar ini disusun dari kondisi proyek saat ini. Yang belum dicentang berarti belum dikerjakan.

- [ ] Ganti `applicationId` dari `com.example.tenggat` ke ID unik
- [ ] Tentukan nama, ikon, dan deskripsi aplikasi final
- [ ] Buat tanda tangan rilis (keystore) sebagai pengganti kunci debug
- [ ] Bangun versi rilis (`flutter build appbundle`)
- [ ] Pindahkan server ke alamat produksi dengan HTTPS (saat ini lalu lintas tanpa enkripsi masih diizinkan untuk pengembangan)
- [ ] Tulis kebijakan privasi
- [ ] Siapkan tangkapan layar dan kategori untuk halaman toko (bisa dari ekspor Figma)
- [ ] Jelaskan penggunaan izin (notifikasi, alarm tepat waktu, kamera) sesuai aturan toko
- [ ] Susun dokumen publikasi sebagai laporan

## Riwayat repositori

Sebelumnya proyek ini terdiri dari dua repositori terpisah: aplikasi Flutter `tenggat` dan backend `ardiaztechie/tenggat-api`. Keduanya kini digabung dalam satu monorepo di subfolder `tenggat/` dan `tenggat-api/`, dan riwayat commit lama repositori `tenggat` ikut digabung ke branch `main`.