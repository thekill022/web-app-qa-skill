---
name: web-app-qa
description: Rencanakan dan jalankan QA fungsional aplikasi web, reproduksi bug, perbaiki penyebabnya, dan uji regresi dengan bukti. Gunakan untuk pengujian form, role, alur multiuser, impor file, atau sesi real time; tersedia panduan khusus Laravel LMS SDN Ngebel. Bukan audit keamanan lengkap atau sertifikasi production ready.
---

# QA aplikasi web

Gunakan bahasa pengguna. Ikuti instruksi proyek dan batas pekerjaan yang diminta. Jika pengguna menghentikan testing, jangan menjalankan suite atau interaksi browser aplikasi sampai diizinkan kembali; menulis skenario atau memperbaiki kode tidak membatalkan penghentian tersebut.

## Tentukan pemeriksaan

1. Temukan root proyek, instruksi lokal, status Git, runner, konfigurasi database test, fixture, dan panduan reproduksi. Jangan menganggap path atau stack dari percakapan lama masih benar.
2. Tentukan modul dan hasil yang diharapkan dari requirement, kode terkait, atau referensi yang benar-benar diperiksa. Bedakan fakta dari asumsi. Pertanyaan yang tidak menghalangi pekerjaan dicatat sebagai asumsi terbuka.
3. Pilih mode sesuai permintaan: **rencana saja**, **uji dan laporkan**, atau **uji, perbaiki, dan regresi**. Izin menguji tidak otomatis mengizinkan publikasi, commit, push, deploy, atau perubahan data produksi.
4. Buat matriks ringkas: ID, role, prasyarat, tindakan/input, hasil yang diharapkan, lapisan pemeriksaan, dan status awal `not-run`. Gunakan [cakupan QA](references/coverage.md) untuk memilih kasus yang relevan, bukan menyalin semua kasus ke setiap tugas.

Untuk repo LMS SDN Ngebel, baca [profil LMS](references/lms-sdn-ngebel.md) sebelum memilih perintah. Untuk proyek lain, temukan runner milik proyek; jangan menyalin runner LMS ke stack lain.

## Lindungi data saat menjalankan

- Pastikan database dan fixture benar-benar terisolasi sebelum perintah yang membuat/menghapus tabel atau akun. `APP_ENV=testing` saja tidak membuktikan isolasi; periksa konfigurasi efektif, override environment, cache konfigurasi, serta kode bootstrap runner.
- Gunakan akun/data sintetis, profil browser terpisah, mail/payment sandbox bila relevan. Jangan menjalankan `migrate:fresh`, reset database, atau seed destruktif pada data pengguna.
- Bila target terisolasi tidak dapat dipastikan, hentikan hanya eksekusi yang bergantung padanya dan laporkan penghalangnya; lanjutkan peninjauan kode atau penyusunan skenario.
- Jangan mencetak `.env`, password, cookie, token, atau profil browser. Bagikan laporan yang sudah dibersihkan; screenshot dan database fixture juga perlu ditinjau sebelum dibagikan.
- Gunakan runner/dependency yang sudah ada. Selenium, Playwright, CDP, atau browser connector dipilih berdasarkan kemampuan yang tersedia, bukan ditambahkan otomatis. Jangan mengubah aplikasi hanya untuk melewati keterbatasan driver.

## Eksekusi dan perbaikan

- Jalankan kasus terarah terlebih dahulu; pilih feature/API test untuk validasi server dan transaksi, browser untuk alur serta tampilan, dan engine database sebenarnya untuk constraint/migrasi/konkurensi yang bergantung engine.
- Untuk browser terlihat, gunakan mode headed yang memang didukung runner. Hindari mengambil alih profil browser pribadi. Catat assertion yang diuji; halaman terbuka atau screenshot saja bukan bukti alur lulus.
- Saat gagal, simpan input sintetis, langkah reproduksi, actual/expected, error, serta artefak. Bedakan bug aplikasi, masalah fixture/runner, dan keterbatasan lingkungan. Timeout screenshot tidak otomatis berarti penyimpanan gagal.
- Pada mode perbaikan, telusuri semua pemanggil fungsi terkait dan benahi penyebabnya dengan perubahan minimum. Jangan menimpa pekerjaan pengguna. Tinggalkan satu pemeriksaan regresi yang menguji perilaku untuk logika nontrivial.
- Jalankan ulang kasus gagal setelah perbaikan, lalu regresi terkait. Perluas ke suite penuh bila dampak perubahan menuntutnya. Jika testing dihentikan, tandai perubahan **belum diuji ulang**.
- Jangan mengulang aksi yang berpotensi menggandakan data, membayar, mengirim pesan, atau menghapus sebelum memastikan hasil sebelumnya. Hentikan retry ketika lingkungan tetap menghalangi atau efek sampingnya tidak pasti.
- Hentikan hanya proses dan fixture yang dibuat untuk run ini; jangan mematikan semua proses PHP/Chrome atau menghapus folder laporan lain.

## Laporan dan serah terima

Tulis laporan Markdown dengan:

- Commit yang diuji, status perubahan lokal, OS/runtime, modul, tanggal, dan perintah persis yang dijalankan.
- Total `passed`, `failed`, `blocked`, `skipped`, `not-run`, serta arti cakupannya. `blocked`, `skipped`, dan proses terputus tidak dihitung lulus. Jangan menjumlahkan kasus yang sama dari beberapa rerun sebagai kasus unik.
- Temuan menurut dampak: kehilangan/kebocoran data atau alur inti terhenti; hasil bisnis salah; gangguan kecil. Untuk setiap temuan: ID, reproduksi, expected, actual, dampak, bukti, perbaikan, hasil retest.
- File yang berubah, lokasi artefak, cara reproduksi di perangkat lain, dan pemeriksaan yang belum dilakukan. Laporan dari commit lama tidak membuktikan perubahan terbaru sudah lulus.

Jangan menyatakan "tidak ada bug" atau "production ready" hanya karena tes lulus. Sebutkan bukti dan batasnya. Audit keamanan menyeluruh, load test, dan uji perangkat fisik adalah cakupan terpisah kecuali diminta. Selesaikan dengan hasil utama serta satu atau dua baris tentang yang belum diperiksa dan risiko yang relevan.
