# Profil LMS SDN Ngebel

Profil ini mendeskripsikan runner yang diperiksa saat paket dibuat. Baca file versi checkout sebelum eksekusi; docs atau riwayat percakapan bisa tertinggal. Path instalasi bebas, tidak harus `C:\sdn-ngebel-lms`.

## Berkas acuan

- `AGENTS.md`, `docs/testing.md`, `docs/testing-watch.md`, `docs/reproduksi-kolaborator.md`.
- `package.json`, `phpunit.xml`, `tests/Browser/run.mjs`, `tests/Browser/fixture.php`, `tests/QA/mysql.php`.
- `tests/Feature/`, `tests/Unit/`, dan test JavaScript yang dipanggil runner.
- Untuk UI, ikuti `docs/ai-ui-guide.md` dan `docs/design-system.md`.

Stack yang diperiksa: Laravel/PHP 8.2+, Vite/Tailwind, Node.js 22+, SQLite untuk fixture browser dan sebagian tes, MariaDB/MySQL untuk QA engine sebenarnya. Versi minimum tetap diverifikasi dari dependency checkout.

## Perintah yang tersedia

Jalankan dari root LMS, setelah dependency tersedia dan isolasi dikonfirmasi.

```powershell
# Bangun aset, bukan pengujian fungsional.
npm run build

# Contoh tes terarah: ganti filter sesuai kelas test yang benar-benar ada.
php artisan test --filter=AttendanceContainerTest

# Semua unit/feature; phpunit.xml saat diperiksa memaksa SQLite :memory:.
php artisan test

# QA engine database, membuat dan membuang database lokal acak lms_qa_*.
php tests/QA/mysql.php Attendance
php tests/QA/mysql.php

# Browser Chrome/Edge terlihat.
npm run test:watch

# Backend, JavaScript, dan browser Moli headless.
npm run test:e2e
```

`Attendance` adalah filter PHPUnit, bukan argumen filter browser. Runner browser yang diperiksa hanya mengenali `--watch`; jangan mengarang `--filter` untuknya. Mode watch melewati grup PHPUnit/JavaScript dan grup browser di luar daftar yang diizinkan `record()`. Periksa daftar terkini di kode sebelum menjelaskan cakupan.

## Isolasi runner

- `tests/QA/mysql.php` hanya menerima host database lokal. Ia membuat database acak dengan pola `lms_qa_` + 16 digit hex, mengatur konfigurasi PHPUnit terpisah, lalu membuang **database run tersebut** pada akhir proses. Kredensial lokal perlu hak create/drop untuk database QA; jangan mencetak nilainya. Jangan menggantinya dengan nama database sekolah.
- Browser membuat `storage/test-reports/browser-*`, SQLite baru, cache konfigurasi/routes/views terpisah, serta profil browser sendiri. Fixture menolak target yang tidak sesuai. Tidak memakai akun Wi-Fi sekolah.
- Server browser memakai loopback port 8010. Mode headless memakai port CDP 9334; mode watch memilih port kontrol dinamis. Jika terpakai, identifikasi prosesnya, jangan membunuh proses sembarang.
- `public/hot` menyebabkan runner menolak berjalan: hentikan Vite milik tugas ini terlebih dahulu. Hapus hanya marker yang terbukti tertinggal; jangan menghapus file proses pengembang lain.
- Override yang diperiksa: `PHP_EXE`, `CHROME_EXE` untuk mode terlihat, `MOLI_EXE` untuk mode headless. Browser terlihat tidak memerlukan Selenium/extension; Moli headless harus tersedia untuk `test:e2e`.

## Bukti dan batas

Browser menyimpan `report.html`, `report.md`, `report.json`, screenshot dan log di folder run; artefak yang benar-benar ada bergantung mode dan keberhasilan proses. QA MySQL menyimpan `phpunit.log`, `phpunit-error.log`, dan `junit.xml` di `storage/test-reports/lms_qa_*`. Sebutkan path run yang benar, bukan report dari percobaan sebelumnya.

Jangan membagikan `.env`, cookie, `chrome-profile`, database fixture, atau password. Pilih laporan/screenshot yang sudah ditinjau. Jangan menyertakan seluruh folder runtime ke paket skill atau commit.

Peringatan berbasis implementasi: test migrasi yang memakai rollback seluruh stack dapat gagal karena migration lama di modul lain. Pisahkan kegagalan fixture dari regresi aplikasi; pada test schema yang perlu `migrate:fresh`, wajib verifikasi target database QA yang dibuat runner atau SQLite in-memory. Jangan memperbaiki masalah fixture dengan reset database sekolah.

Hasil lama bukan baseline kelulusan otomatis. Catat commit dan perubahan lokal, termasuk modifikasi UI yang belum diuji ulang. Uji localhost/viewport tidak membuktikan koneksi Wi-Fi empat peserta, HP fisik, atau keamanan lengkap.
