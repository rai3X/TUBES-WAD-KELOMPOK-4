# TelURace

Aplikasi web untuk mengelola lomba mahasiswa: pendaftaran, pengajuan jadwal coaching, dan pemeriksaan dokumen. Tugas besar mata kuliah Pengembangan Aplikasi Website, Telkom University, 2025.

## Fitur

**Mahasiswa**
- Melihat dan mendaftar lomba
- Mengajukan jadwal coaching atau wawancara; jam yang sudah terisi ditolak otomatis
- Mengunggah proposal, surat tugas, atau sertifikat (PDF, DOC, DOCX, maksimal 5 MB)

**Admin**
- Menambah, mengubah, dan menghapus data lomba; lomba yang sudah punya pendaftar tidak bisa dihapus
- Menyetujui atau menolak jadwal, dengan alasan penolakan
- Memverifikasi dokumen, meminta revisi, atau menolaknya, dengan catatan

Halaman mahasiswa dan admin dipisahkan berdasarkan peran akun.

## Peran saya

Proyek ini dikerjakan tim lima orang. Bagian saya:
- Menyiapkan proyek Laravel di awal
- Membuat modul jadwal coaching dan wawancara: tabel, model, controller mahasiswa dan admin, serta halaman jadwal mahasiswa
- Membuat tampilan dasbor mahasiswa

## Teknologi

PHP 8.2, Laravel 12, Blade, Bootstrap 5, dan SQLite.

## Cara menjalankan

Perlu PHP 8.2 atau lebih baru dan Composer.

```bash
git clone https://github.com/rai3X/TUBES-WAD-KELOMPOK-4.git
cd TUBES-WAD-KELOMPOK-4
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan serve
```

Jawab `yes` kalau ditanya apakah berkas SQLite perlu dibuat. Setelah itu buka http://localhost:8000.

Akun mahasiswa bisa dibuat dari halaman daftar. Akun admin contoh ada di `database/seeders/AdminSeeder.php` dan hanya untuk dicoba di komputer sendiri.

## Yang belum selesai

- Tombol batal dan mundur dari lomba masih galat, karena statusnya belum dikenali database
- Halaman profil mahasiswa belum punya tampilan, jadi masih galat saat dibuka
- Admin belum bisa menyetujui pendaftaran lomba dari aplikasi
- Jumlah jadwal mendatang di dasbor mahasiswa belum sesuai dengan status jadwalnya
