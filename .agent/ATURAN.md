# Aturan Memakai AI (Boleh dan Jangan)

Berlaku untuk semua anggota dan semua AI. Kalau aturan ini bertentangan dengan permintaan dosen pembimbing atau pedoman resmi KKP Unindra, **dosen dan pedoman yang menang**.

## A. Aturan umum

### Boleh
- Meminta AI **menjelaskan** konsep (misalnya FEFO, UML, JDBC) supaya kamu paham.
- Meminta AI memeriksa ejaan, tata bahasa, atau kalimat yang terlalu panjang **pada tulisanmu sendiri**.
- Meminta AI membuat **kerangka** atau daftar poin, lalu kamu tulis isinya sendiri.
- Meminta AI mencari **kandidat** buku atau jurnal, lalu kamu verifikasi sendiri ke sumber aslinya.
- Meminta AI mencari letak bug, menjelaskan error, atau memberi contoh kode, lalu kamu pahami sebelum dipakai.

### Jangan
- **Jangan menyalin hasil AI langsung ke naskah.** Parafrasa dengan bahasamu sendiri. Kamu harus bisa menjelaskan setiap kalimat di bagianmu kepada dosen.
- **Jangan mempercayai AI soal fakta.** AI sering mengarang judul buku, ISBN, nomor halaman, nama penulis, dan tahun terbit.
- **Jangan menempelkan dokumen internal perusahaan** (BAP, daftar karyawan, nilai uang, tangkapan layar Accurate, jobdesk) ke AI publik. Kalau perlu bantuan, samarkan dulu (ganti nama, angka, dan nomor).
- **Jangan menempelkan data pribadi** anggota (NPM, nomor HP, alamat, email) ke AI.

## B. Aturan isi laporan

### Wajib
- Pakai istilah **"praktikan"**, bukan "saya", "kami", atau "penulis".
- Ejaan baku: **kedaluwarsa** (bukan kadaluarsa/kadaluwarsa).
- Sitasi: `(Nama belakang, tahun: halaman)`. Tiga penulis atau lebih memakai **"dkk."**. Daftar pustaka: `Nama belakang, nama depan. Tahun. **Judul**. Kota: Penerbit.` Web ditambah URL dan tanggal akses; jurnal ditambah nama jurnal, volume(nomor), halaman.
- Istilah asing yang belum diserap ditulis *miring* (misalnya *stock opname*, *batch*, *login*).
- Nomor halaman rujukan diambil **dari buku/artikel yang benar-benar dibuka**. Kalau belum dicek, beri stabilo kuning.
- Data yang belum pasti diberi **stabilo kuning**. Stabilo dihapus hanya setelah ada buktinya.
- Fakta perusahaan (sejarah, struktur, prosedur, masalah, jumlah barang) hanya dari **wawancara, dokumen perusahaan, atau situs resmi perusahaan**. Sebut sumbernya.
- Bedakan dengan jelas: **fakta** (ada bukti), **keterangan sementara** (perlu konfirmasi), **rencana** (belum dikerjakan), dan **asumsi**.
- Format: A4, Times New Roman 12, spasi 1,5, margin atas/kiri 4 cm, kanan/bawah 3 cm, rata kanan-kiri.

### Dilarang
- Menulis frasa **"laporan KKP"** di dalam naskah (pakai "laporan ini" atau "penulisan ini").
- Menyebut **"pedoman"** di dalam naskah.
- Mengarang tanggal KKP, nama narasumber, hasil wawancara, hasil pengujian, atau tangkapan layar.
- Menulis tahapan yang belum dilakukan sebagai sudah selesai (misalnya "aplikasi telah diuji").
- Menyimpulkan barang di BAP 9 Maret 2026 dimusnahkan **karena kedaluwarsa** sebelum ada konfirmasi Warehouse.
- Menulis bahwa seluruh kode dibuat di laptop praktikan yang tercantum di BAB III. Tulis laptop itu sebagai perangkat untuk **menjalankan dan menguji** aplikasi, dan pastikan pengujian serta tangkapan layar memang diambil di sana.
- Menulis bahwa aplikasi **menggantikan Accurate**. Keputusan kelompok: Accurate tetap catatan resmi (FAT), aplikasi menjadi catatan kerja gudang per kedatangan barang.
- Menulis FEFO sebagai aturan wajib. FEFO adalah **rekomendasi**; Head Warehouse tetap menyetujui.
- Mengubah Google Doc versi **asli yang sudah dikirim ke dosen**. Kerjakan revisi di salinan **"(Revisi 1)"**.

## C. Aturan kode (repo ini)

### Wajib
- Cabang `development` adalah **base aplikasi**. Buat cabang baru dari `development` (misalnya `fitur/status-qc-batch`), lalu buka *pull request* ke `development`.
- Tetap kompatibel dengan **Java 8** (`javac.source=1.8`). Jangan pakai fitur Java 9+ (`var`, `List.of`, *text block*, dan sejenisnya).
- Ubah tampilan lewat **GUI Builder NetBeans** supaya file `.form` dan `.java` tetap sinkron.
- Pastikan proyek bisa di-*build* dan dijalankan di NetBeans **sebelum** membuka *pull request*.
- Tulis pesan *commit* yang jelas dalam bahasa Indonesia (apa yang diubah dan kenapa).
- Setiap perubahan fitur yang memengaruhi BAB IV dicatat di deskripsi *pull request* supaya penulis BAB IV tahu.

### Dilarang
- *Commit* langsung ke `master`. Cabang `master` adalah aplikasi penjualan lama, **di luar lingkup** proyek ini.
- Menyimpan *password*, data asli perusahaan, atau data pribadi di repo (repo ini publik). Data contoh harus fiktif.
- Menambah notifikasi lewat API, WhatsApp, atau email. Dosen meminta notifikasi cukup **di dalam aplikasi**.
- FEFO yang menyarankan batch **karantina, reject, atau sudah kedaluwarsa**.
- Menambah fitur atau mengubah ruang lingkup tanpa kesepakatan kelompok.
- Menempelkan kode yang tidak kamu pahami. Kalau dosen bertanya, kamu harus bisa menjelaskan.

## D. Log keputusan dan perubahan

- **Sebelum** menulis bab atau mengubah kode, baca log keputusan supaya tidak melawan keputusan yang berlaku.
- **Sesudah** membuat keputusan atau perubahan yang berarti (isi, ruang lingkup, fitur, format, jawaban perusahaan yang mengubah isi), tambah satu baris di log.
- Log utama: Google Sheet "[LOG] Keputusan dan perubahan" (Drive kelompok, folder `docs`). Keputusan yang mengubah kode juga dicatat di [`docs/KEPUTUSAN-APLIKASI.md`](../docs/KEPUTUSAN-APLIKASI.md) lewat *pull request*.
- Jangan menghapus baris lama. Kalau berubah, tandai "Diganti oleh No. X" lalu tulis baris baru.
- Kalau AI membantu menyusun baris log, tulis "(dibantu AI)" di kolom "Dicatat oleh". AI tidak boleh membuat keputusan sendiri; ia hanya mencatat keputusan anggota.

## E. Sebelum menyerahkan pekerjaan

- [ ] Tulisan sudah diparafrasa dengan bahasa sendiri.
- [ ] Setiap definisi/teori punya sitasi, dan sumbernya sudah dibuka.
- [ ] Data yang belum pasti sudah diberi stabilo kuning.
- [ ] Tidak ada frasa "laporan KKP", "pedoman", "saya", atau "kami".
- [ ] Keputusan atau perubahan sudah dicatat di log.
- [ ] Aku bisa menjelaskan bagian ini tanpa melihat AI.
