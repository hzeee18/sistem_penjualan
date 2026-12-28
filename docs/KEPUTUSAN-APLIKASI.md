# Log Keputusan Aplikasi

Hanya keputusan yang memengaruhi kode atau desain aplikasi. Log lengkap ada di Google Sheet "[LOG] Keputusan dan perubahan" (Drive kelompok, folder `docs`).

Cara menambah: tulis baris baru di bagian bawah tabel lewat *pull request* yang sama dengan perubahan kodenya. Jangan menghapus baris lama; ubah statusnya menjadi "Diganti oleh K-xx".

| ID | Tanggal | Diputuskan oleh | Keputusan | Alasan | Dampak ke kode / bab | Status | Log Drive |
|---|---|---|---|---|---|---|---|
| K-01 | 2026-12-21 | Nurhalizah | Prototipe di cabang `development` menjadi base aplikasi; `master` (aplikasi penjualan) di luar lingkup | Prototipe sudah memuat batch, FEFO, notifikasi | Semua pengembangan dari `development` | Berlaku | 13 |
| K-02 | 2026-12-14 | Nurhalizah | Aplikasi menjadi catatan kerja gudang (barang masuk, keluar, kedaluwarsa); tidak terhubung ke sistem akuntansi perusahaan | Sistem akuntansi tidak mencatat kedaluwarsa | Tidak ada integrasi/API | Usulan, belum dikonfirmasi perusahaan | 10 |
| K-03 | 2026-12-15 | Nurhalizah | Fitur notifikasi stok menipis; kedaluwarsa dicatat per kedatangan/batch dengan saran FEFO | Kebutuhan gudang | `Notifikasi`, `Persediaan`, tabel `batch` | Usulan, belum dikonfirmasi perusahaan | 12 |
| K-04 | 2026-12-24 | Dosen pembimbing | Notifikasi hanya di dalam aplikasi; tidak memakai API, WhatsApp, atau email | Arahan dosen | `Notifikasi`, `NotifikasiPopup` | Berlaku | 17 |
| K-05 | 2026-12-24 | Dosen pembimbing | FEFO tidak boleh menyarankan batch karantina, reject, atau kedaluwarsa | Arahan dosen | `Persediaan` (FEFO), tabel `batch` perlu status QC (tugas A3) | Berlaku, belum diimplementasikan | 17 |
| K-06 | 2026-12-28 | Usulan Claude di BAB III Revisi 1 | FEFO hanya rekomendasi; Head Warehouse tetap menyetujui | Menjawab pertanyaan dosen | Barang keluar: pengguna bisa memilih batch lain | Usulan, menunggu dicek kelompok | 20 |
| K-07 | 2026-12-28 | Usulan Claude di BAB III Revisi 1 | Notifikasi dicek saat *login* dan berkala oleh *timer* selama aplikasi terbuka | Aplikasi desktop tidak bisa memberi notifikasi saat tertutup | `Notifikasi` (`javax.swing.Timer`) | Usulan, menunggu dicek kelompok | 20 |
| K-08 | 2026-12-28 | Usulan Claude di BAB III Revisi 1 | MySQL 9.7 LTS di salah satu laptop gudang (client-server lewat Wi-Fi); Connector/J 26.10 menggantikan `mysql-connector-java-5.1.49` | Basis data bersama untuk 2 laptop; cocok dengan Java 8 | `lib/`, `Koneksi.java` (host bisa diatur) — tugas A1, A2 | Usulan, menunggu dicek kelompok | 21 |
| K-09 | 2026-12-28 | Nurhalizah | Aplikasi dijalankan dan diuji di laptop praktikan yang tercantum di BAB III; tangkapan layar BAB IV F diambil dari sana | BAB III harus sesuai perangkat yang benar-benar dipakai | Pengujian, BAB IV F | Berlaku | 22 |
