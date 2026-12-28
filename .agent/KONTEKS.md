# Konteks Proyek (aman dibagikan ke AI)

> Ringkasan ini sengaja **tidak** memuat data pribadi, NPM, nama karyawan, atau angka internal perusahaan.

## Identitas
- Kegiatan: Kuliah Kerja Praktik (KKP), Teknik Informatika, Fakultas Teknik dan Ilmu Komputer, Universitas Indraprasta PGRI.
- Laporan: satu laporan kelompok (6 mahasiswa), memakai istilah "praktikan".
- Tempat: PT Mitra Tiga Sepakat (distributor dan importir bahan baku industri makanan; gudang di Tangerang Selatan).
- Judul: **Rancang Bangun Sistem Monitoring Persediaan dan Kedaluwarsa Barang dengan Notifikasi Otomatis Menggunakan Java pada PT Mitra Tiga Sepakat**.

## Sistematika
- BAB I Pendahuluan (A Latar Belakang, B Masalah, C Tujuan, D Batasan, E Metodologi, F Sistematika)
- BAB II Organisasi (A Sejarah, B Struktur Organisasi, C Unit Kegiatan)
- BAB III Infrastruktur (A Hardware, B Software)
- BAB IV Pembahasan (A Proses Bisnis, B Aturan Bisnis, C Dekomposisi Fungsi, D UML minimal 4 diagram, E Rancangan Layar, F Tampilan Layar)
- BAB V Penutup (A Kesimpulan, B Saran)

## Kondisi yang sudah diketahui
- Stok dicatat di Accurate; Admin Warehouse juga mencatat barang masuk/keluar di Excel.
- Tanggal kedaluwarsa tidak dicatat di Accurate (fitur ada, tetapi menurut perusahaan perlu biaya dan pengaturan).
- Pemeriksaan kedaluwarsa menurut keterangan perusahaan dilakukan saat *stock opname* bulanan.
- Pernah ada barang yang telanjur kedaluwarsa dan dimusnahkan (jumlah dan penyebab pasti masih dikonfirmasi).
- Metode pengumpulan data: wawancara, studi dokumen, studi pustaka. **Observasi tidak dilakukan.**

## Keputusan kelompok (usulan praktikan, sebagian belum dikonfirmasi perusahaan)
- Aplikasi **desktop Java (Swing, NetBeans)**, basis data **MySQL**, dipakai di 2 laptop gudang; MySQL dipasang di salah satu laptop dan laptop lain terhubung lewat Wi-Fi.
- Accurate tetap catatan resmi; aplikasi menjadi catatan kerja gudang per kedatangan (barang masuk, keluar, kedaluwarsa). Tidak terhubung ke Accurate.
- Stok dicatat per kedatangan/*batch*; FEFO sebagai **rekomendasi**, tidak menyarankan barang karantina, *reject*, atau kedaluwarsa.
- Notifikasi **di dalam aplikasi**: dicek saat *login* dan berkala oleh *timer* selama aplikasi terbuka. Jenis: stok menipis dan mendekati kedaluwarsa. Tanpa email/WhatsApp/API.
- Ambang notifikasi (berapa hari, stok minimum) **belum ditentukan perusahaan**.

## Status
- BAB I–III: sudah direview dosen (24 Des 2026), sedang direvisi.
- BAB IV, BAB V, bagian awal, daftar pustaka, lampiran: draf, belum disetujui.
- Aplikasi: prototipe di cabang `development`, **belum diuji** dan belum disesuaikan dengan catatan dosen.
