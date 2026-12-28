# Pembagian Tugas Kelompok

Status: **usulan, 28 Des 2026**. Boleh ditukar kalau ada yang lebih cocok; kabari koordinator supaya file ini diperbarui.

Semua pertanyaan yang harus dijawab (ke perusahaan, anggota, dan dosen) dikumpulkan di satu Google Sheet **"[PERTANYAAN] Daftar yang harus dijawab"** di folder utama Drive kelompok. Jawaban sengaja **tidak** ditaruh di repo ini karena repo publik dan jawabannya memuat data perusahaan.

Keputusan dan perubahan dicatat di Google Sheet **"[LOG] Keputusan dan perubahan"** (folder `docs` Drive) dan, untuk kode, di [`docs/KEPUTUSAN-APLIKASI.md`](../docs/KEPUTUSAN-APLIKASI.md).

Bahan utama:
- Google Doc revisi di Drive "Dokumen Laporan": `[BAB I] Pendahuluan (Revisi 1)`, `[BAB II] Organisasi (Revisi 1)`, `[BAB III] Infrastruktur (Revisi 1)`. **Versi asli yang dikirim ke dosen jangan diubah.**
- Catatan revisi dosen (24 Des 2026) dan alasannya: dokumen "Catatan revisi BAB I–III" (tautan ada di grup).
- Stabilo kuning di naskah = data yang masih harus dikonfirmasi.

## Peta tugas

| Anggota | Peran | Tugas utama | Kode pertanyaan di Sheet |
|---|---|---|---|
| **Nurhalizah** | Koordinator, integrasi, aplikasi | Bagi dan pantau tugas; kelola repo dan review *pull request*; tanya dosen (konflik format); gabungkan naskah dan cek konsistensi BAB I–V; susun BAB IV bersama Hidayatunnaimah | D1–D6, K1, K2, K9 |
| **Septiana P.** | Penghubung perusahaan, BAB II | Tanyakan P1–P22 ke Warehouse/FAT dan catat jawabannya beserta sumbernya; minta bagan organisasi resolusi tinggi dan contoh rekap Excel; revisi BAB II (parafrasa, pengguna langsung vs koordinasi, QC, Tabel 2.3/2.4) | P1–P22, K3 |
| **Hidayatunnaimah** | Programmer utama | Sesuaikan prototipe dengan catatan dosen (lihat "Pekerjaan aplikasi" di bawah); tulis skenario dan hasil pengujian *black box*; bantu BAB IV D–F | K10 |
| **Annisa Dwi** | Lingkungan pengembangan, BAB III | Laptop pengembangan ada di Annisa: pasang MySQL dan Connector/J, jalankan aplikasi, ambil tangkapan layar untuk BAB IV F (setelah fitur jadi); revisi BAB III (sisipkan Gambar 3.3/3.4, cek data laptop praktikan di Tabel 3.2, teori relasional/Silberschatz) | K3, K7 |
| **Lulu Alifah** | BAB I dan BAB V | Revisi BAB I (parafrasa, metodologi: wawancara sudah/rencana, narasumber, periode; tahapan *waterfall* yang belum dilakukan ditulis sebagai rencana); sesuaikan BAB V dengan hasil yang benar-benar ada | — (pakai jawaban P1–P3, P11, K1) |
| **Khofifah** | Referensi dan bagian awal | Mendeley (impor `.ris` + gaya `kkp-unindra.csl`); kumpulkan nomor halaman buku dari tiap pemegang bab; daftar pustaka gabungan; bagian awal (cover, kata pengantar, daftar isi/gambar/tabel) dan lampiran | K4, K5, K6, K8 |

Catatan: kemampuan Annisa, Lulu, dan Khofifah di luar tugas di atas belum diketahui; tukar jika perlu.

## Pekerjaan aplikasi (cabang `development`)

Penanggung jawab: Hidayatunnaimah, dibantu Nurhalizah.

**Penting:** laptop yang dicantumkan di BAB III sebagai perangkat praktikan adalah laptop Annisa. Karena itu aplikasi **harus benar-benar dijalankan dan diuji di laptop Annisa**, dan semua tangkapan layar BAB IV F serta hasil pengujian diambil dari sana. Naskah menyebut laptop itu sebagai perangkat untuk menjalankan dan menguji aplikasi, **bukan** tempat seluruh kode ditulis.

| No | Pekerjaan | Dasar | Menunggu jawaban |
|---|---|---|---|
| A1 | Ganti `mysql-connector-java-5.1.49` ke Connector/J 26.10 dan uji dengan MySQL 9.7 LTS | BAB III Revisi 1 | — |
| A2 | Host basis data bisa diatur (bukan `localhost` tetap di `Koneksi.java`), supaya laptop kedua terhubung lewat Wi-Fi | Catatan dosen: basis data bersama | P17 |
| A3 | Status QC per *batch* (release/karantina/reject); FEFO dan barang keluar tidak menyarankan batch karantina, reject, atau kedaluwarsa | Catatan dosen BAB IV | P14 |
| A4 | Ambang notifikasi dan stok minimum diambil dari data perusahaan (sekarang 30/7 hari contoh) | BAB III, BAB IV | P5, P6 |
| A5 | Hak akses sesuai pengguna sebenarnya (sekarang hanya admin dan staff gudang) | Catatan dosen BAB IV | P12, P13 |
| A6 | Putuskan nasib menu Kemas Ulang, Supplier, Customer | Belum berdasar data perusahaan | P15, P16 |
| A7 | Data contoh fiktif dan bersih; tidak ada data asli perusahaan di repo | Repo publik | — |
| A8 | Skenario dan hasil pengujian *black box* (setelah A1–A6) | BAB IV, BAB V | — |

## Wajib untuk semua

- [ ] Baca [`ATURAN.md`](ATURAN.md) sebelum memakai AI.
- [ ] Baca catatan revisi dosen.
- [ ] Parafrasa bagianmu sendiri; dosen meminta **setiap anggota bisa menjelaskan isi laporan**.
- [ ] Sebelum bimbingan berikutnya, masing-masing menjelaskan bagiannya ke kelompok selama 5 menit tanpa melihat AI.

## Status

| Tugas | Pemegang | Status |
|---|---|---|
| Revisi BAB I | Lulu | Belum mulai |
| Revisi BAB II | Septiana | Belum mulai |
| Revisi BAB III | Annisa | Belum mulai |
| Pertanyaan perusahaan P1–P22 | Septiana | Belum mulai |
| Mendeley + daftar pustaka | Khofifah | Belum mulai |
| Aplikasi A1–A7 | Hidayatunnaimah | Belum mulai |
| BAB IV | Nurhalizah + Hidayatunnaimah | Draf, belum disetujui |
| BAB V | Lulu | Draf, menunggu hasil aplikasi |
