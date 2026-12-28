# docs — catatan keputusan dan perubahan

Ada **dua** log, dengan pembagian yang tegas supaya tidak saling bertentangan:

| Log | Isi | Tempat | Siapa mengisi |
|---|---|---|---|
| **Log utama** | Semua keputusan dan perubahan: isi laporan, ruang lingkup, format, arahan dosen, jawaban perusahaan, dan juga keputusan aplikasi | Google Sheet **"[LOG] Keputusan dan perubahan"** di folder `docs` Drive kelompok | Semua anggota |
| [`KEPUTUSAN-APLIKASI.md`](KEPUTUSAN-APLIKASI.md) | Hanya keputusan yang mengubah kode/desain aplikasi, **tanpa** data perusahaan atau data pribadi | Repo ini (publik) | Yang membuat *pull request* |

Aturan:
1. Keputusan yang mengubah aplikasi dicatat **di keduanya**, dengan nomor log Drive disebut di kolom "Log Drive".
2. Jangan menghapus baris lama. Kalau keputusan berubah, tandai baris lama "Diganti oleh K-xx" lalu tulis baris baru.
3. Sebelum menulis bab atau mengubah kode, baca log dulu supaya tidak melawan keputusan yang berlaku.
