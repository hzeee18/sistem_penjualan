# Folder `.agent` — aturan bersama untuk AI

Folder ini berisi aturan yang sama untuk **semua anggota kelompok yang memakai AI** (Claude, ChatGPT, Gemini, Copilot, atau lainnya), baik untuk menulis laporan maupun menulis kode.

Dosen pembimbing membolehkan AI sebagai **alat bantu**, tetapi hasilnya tidak boleh disalin langsung. Setiap anggota harus memparafrasa dengan bahasa sendiri dan bisa menjelaskan bagian laporan yang dikerjakannya.

## Isi folder

| File | Untuk apa |
|---|---|
| [`ATURAN.md`](ATURAN.md) | Daftar boleh dan jangan saat memakai AI (laporan dan kode) |
| [`KONTEKS.md`](KONTEKS.md) | Ringkasan proyek yang aman dibagikan ke AI (tanpa data pribadi/rahasia) |
| [`PROMPT-AWAL.md`](PROMPT-AWAL.md) | Teks siap salin ke awal percakapan dengan AI apa pun |
| [`TUGAS.md`](TUGAS.md) | Pembagian tugas enam anggota dan status pekerjaannya |

## Cara pakai (3 langkah)

1. Baca `ATURAN.md` sekali sampai habis.
2. Setiap membuka chat AI baru, salin isi `PROMPT-AWAL.md` ke pesan pertama.
3. Cek tugasmu di `TUGAS.md`. Kalau selesai, beri tahu koordinator supaya statusnya diperbarui.

Repositori ini **publik**. Jangan menambahkan NPM, nomor HP, data karyawan, nilai uang, atau dokumen internal perusahaan ke folder ini maupun ke file lain di repo.

AI yang membaca repo ini secara otomatis (Claude Code lewat `CLAUDE.md`, Codex/Copilot lewat `AGENTS.md`) diarahkan ke folder ini.
