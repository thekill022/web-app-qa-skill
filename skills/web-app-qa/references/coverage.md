# Pemilihan skenario

Pilih berdasarkan perubahan dan risiko yang nyata. Setiap kasus memiliki expected result sebelum dijalankan. Kasus multiuser memerlukan pengguna berbeda, bukan mengganti label pada satu session cookie.

| Area | Kasus bernilai | Bukti hasil |
| --- | --- | --- |
| Form dan validasi | Kosong; hanya spasi; batas panjang/angka/tanggal; format salah; nilai nol/null; request yang melewati validasi browser | Pesan jelas; data invalid tidak tersimpan; input sah tidak hilang |
| Penyimpanan | Buat, buka ulang, ubah, refresh; submit dua kali; kegagalan di tengah batch | Nilai persisten benar; tidak duplikat; transaksi tidak menyimpan sebagian |
| Auth dan role | Login benar/salah; logout; session kedaluwarsa; URL/API role lain | Penolakan di server, bukan hanya menu disembunyikan |
| Kepemilikan | ID objek milik guru/kelas/keluarga lain; ubah hidden input | Tidak ada akses/perubahan lintas pemilik; data asal tetap utuh |
| Daftar dan UI | Kosong/berisi; pencarian/pagination; error; keyboard; dialog; lebar layar yang relevan | Fokus dan label bisa dipakai; aksi tepat; tidak ada konten penting terpotong |
| Impor spreadsheet | Template asli; kolom hilang; header salah; role invalid; baris kosong; duplikat dalam file/database; batas ukuran; format file palsu | Error menunjuk baris; aturan atomic/partial sesuai requirement; ekspor kredensial tidak masuk log |
| Waktu dan sesi | Sebelum/saat/sesudah tenggat; refresh; terlambat bergabung; tab kembali aktif | Tenggat server konsisten; refresh tidak memberi waktu baru; UI menjelaskan state |
| Multiuser dan real time | Dua browser terpisah; request bersamaan; peserta offline; host lanjut; jawaban mendekati deadline | Transisi idempoten; hasil tidak ganda; state akhir sama; latensi diukur bila diklaim |
| Migrasi | Schema kosong dan data versi lama sintetis pada engine target; constraint; rollback bila tersedia | ID/status/catatan terjaga; duplikasi terkontrol; rollback tidak membuang data diam-diam |

## Domain LMS

- **Tryout:** guru membuat/mengimpor soal dan kunci; publikasi; jadwal; siswa menjawab/autosave; refresh; kumpulkan; penilaian. Uji aturan edit ketika sudah ada peserta sesuai requirement.
- **Game:** snapshot opsi dan kunci; pilihan ditandai sebelum kirim; jawaban terkunci setelah kirim; timer; skor; host memulai ronde/hasil; relaunch dan delete jika dalam cakupan. Jangan berasumsi semua game mengikuti Kahoot.
- **Absensi:** wadah → sesi kelas → pencatatan; dua sesi hari sama tidak menimpa; siswa luar kelas ditolak; riwayat mengikuti sesi; perubahan kelas tidak menghapus riwayat.
- **Administrasi:** akun/role/penugasan; duplikat identitas; relasi siswa-orang tua; penghapusan data yang masih dipakai; impor akun tanpa mengekspos kredensial.

## Bentuk kasus dan bug

Kasus: `ATT-02 | guru | dua sesi kelas pada hari sama | simpan status berbeda | tiap sesi tetap memiliki catatannya sendiri | feature + database | not-run`.

Bug: `ID; severity/dampak; commit; prasyarat sintetis; langkah; expected; actual; artefak; penyebab bila terbukti; perbaikan; status retest`.

Jangan menetapkan threshold performa atau latensi tanpa requirement/baseline. Emulasi viewport bukan pengujian HP fisik; dua proses di localhost bukan pengujian jaringan sekolah.
