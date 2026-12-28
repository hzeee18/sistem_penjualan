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

## Cara pakai (4 langkah)

1. Baca `ATURAN.md` sekali sampai habis.
2. Setiap membuka chat AI baru, salin isi `PROMPT-AWAL.md` ke pesan pertama (bisa juga lampirkan `KONTEKS.md`).
3. Cek tugasmu di `TUGAS.md`. Kalau selesai, beri tahu koordinator supaya statusnya diperbarui.
4. Catat keputusan dan perubahan di log (lihat `ATURAN.md` bagian D).

## Salinan di Drive

Folder ini juga disalin ke folder `.agent` di Google Drive kelompok (sebagai Google Docs) supaya anggota yang tidak membuka GitHub tetap bisa memakainya dengan AI apa pun.

- **Versi utama ada di repo ini.** Salinan Drive diperbarui oleh koordinator setiap kali file di sini berubah; tanggal pembaruan tertulis di judul dokumen Drive.
- Kalau ingin mengubah aturan, usulkan ke koordinator atau lewat *pull request*. Jangan mengedit salinan Drive langsung.

## Tempat penting lain

| Apa | Tempat |
|---|---|
| Daftar pertanyaan (perusahaan, anggota, dosen) | Google Sheet "[PERTANYAAN] Daftar yang harus dijawab" di folder utama Drive |
| Log keputusan dan perubahan (utama) | Google Sheet "[LOG] Keputusan dan perubahan" di folder `docs` Drive |
| Log keputusan aplikasi (publik) | [`docs/KEPUTUSAN-APLIKASI.md`](../docs/KEPUTUSAN-APLIKASI.md) |

Repositori ini **publik**. Jangan menambahkan NPM, nomor HP, data karyawan, nilai uang, atau dokumen internal perusahaan ke folder ini maupun ke file lain di repo.

AI yang membaca repo ini secara otomatis (Claude Code lewat `CLAUDE.md`, Codex/Copilot lewat `AGENTS.md`) diarahkan ke folder ini.
