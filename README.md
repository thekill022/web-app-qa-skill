# Web App QA Skill

Skill berbahasa Indonesia untuk QA fungsional aplikasi web: menyusun kasus, menjalankan pemeriksaan terisolasi, mereproduksi bug, memperbaiki penyebab, dan melaporkan bukti regresi. Termasuk profil runner Laravel LMS SDN Ngebel.

Paket ini **instruksi untuk agen**, bukan aplikasi test mandiri. Runner aplikasi, dependency, browser, dan database tidak disertakan. Tidak membutuhkan API key tersendiri dari paket ini.

## Isi paket

```text
skills/web-app-qa/
  SKILL.md
  references/
    coverage.md
    lms-sdn-ngebel.md
```

## Instalasi lewat npx (disarankan)

Tidak perlu menerbitkan paket npm sendiri. [Skills CLI](https://github.com/vercel-labs/skills) dapat menemukan folder `skills/web-app-qa` langsung dari repository GitHub. Butuh Git dan Node.js 22.20 atau lebih baru sesuai dokumentasi CLI saat diperiksa.

Pasang dari repository GitHub publik:

```bash
# Pasang untuk Claude Code dan Codex, tersedia lintas proyek.
npx skills add thekill022/web-app-qa-skill --skill web-app-qa --agent claude-code codex --global
```

Untuk satu agen, gunakan `--agent claude-code` atau `--agent codex`. Hilangkan `--global` untuk memasang pada proyek aktif. CLI dapat menampilkan pilihan/konfirmasi instalasi.

Lihat daftar skill tanpa memasang:

```bash
npx skills add thekill022/web-app-qa-skill --list
```

Sebelum dipublikasikan, paket lokal juga bisa menjadi sumber. Jalankan dari folder README ini:

```bash
npx skills add . --skill web-app-qa --agent claude-code codex --global
```

Sintaks diverifikasi terhadap dokumentasi CLI; instalasi belum dijalankan untuk menghindari perubahan skill agen tanpa diminta.

## Pasang manual dari download GitHub

Download ZIP repository melalui **Code → Download ZIP**, lalu ekstrak. Jalankan PowerShell dari folder yang berisi README ini. Pilih salah satu tujuan di bawah; jangan menimpa skill bernama sama tanpa memeriksa isinya.

**Codex — instalasi pengguna:**

```powershell
$skillSource = Join-Path (Get-Location) 'skills\web-app-qa'
New-Item -ItemType Directory -Force -Path "$HOME\.agents\skills" | Out-Null
Copy-Item -LiteralPath $skillSource -Destination "$HOME\.agents\skills\web-app-qa" -Recurse
```

**Claude Code — instalasi pengguna:**

```powershell
$skillSource = Join-Path (Get-Location) 'skills\web-app-qa'
New-Item -ItemType Directory -Force -Path "$HOME\.claude\skills" | Out-Null
Copy-Item -LiteralPath $skillSource -Destination "$HOME\.claude\skills\web-app-qa" -Recurse
```

Untuk pemasangan per proyek, salin folder `web-app-qa` ke `.agents/skills/` untuk Codex atau `.claude/skills/` untuk Claude Code dalam root proyek. Jangan menyalin seluruh repository ke dalam satu folder skill. Muat ulang sesi jika skill belum terdeteksi.

Untuk macOS/Linux, salin folder yang sama ke `~/.agents/skills/web-app-qa` atau `~/.claude/skills/web-app-qa`. Struktur skill menggunakan frontmatter `name`/`description` tanpa tool khusus satu vendor.

Paket ini ditujukan untuk **Claude Code**, bukan instalasi plugin Claude Desktop atau integrasi akun claude.ai. Tidak disediakan marketplace plugin atau MCP server.

## Pakai

Di Codex:

```text
$web-app-qa Buat matriks QA absensi pada repo ini. Rencana saja, jangan jalankan testing.
```

Di Claude Code:

```text
/web-app-qa Uji auth dan impor akun pada repo ini dengan database terisolasi. Laporkan temuan, jangan ubah kode.
```

Contoh izin perbaikan:

```text
Gunakan web-app-qa untuk menguji fitur tryout, memperbaiki bug yang terbukti, lalu menjalankan regresi terkait. Gunakan akun sintetis. Jangan push atau deploy.
```

Skill menghormati penghentian testing, tidak memakai hasil lama sebagai bukti hasil terbaru, dan tidak menyatakan aplikasi bebas bug. Pengujian keamanan mendalam, beban, dan perangkat fisik ditambahkan hanya jika termasuk cakupan.

## Bagikan ke GitHub

Upload isi folder ini ke repository yang kamu pilih, atau dari terminal:

```powershell
git init
git add README.md skills
git commit -m "Add portable web app QA skill"
git branch -M main
git remote add origin https://github.com/thekill022/web-app-qa-skill.git
git push -u origin main
```

Alamat repository publik: https://github.com/thekill022/web-app-qa-skill. Paket tidak otomatis membuat repository atau melakukan push. Bila ingin memberi izin penggunaan ulang secara publik, pilih lisensi sebelum merilis; paket belum menetapkan lisensi atas namamu.

## Status validasi

Struktur/frontmatter skill diperiksa dengan validator skill-creator. Instalasi dan perilaku langsung di Claude Code/Codex belum diuji lintas aplikasi. Suite LMS tidak dijalankan untuk pembuatan paket ini.
