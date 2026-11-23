# Review Laporan Sidang TA — 10221037

- **Nama:** Priyo Galih Prasetyo
- **NIM:** 10221037
- **Bentuk TA:** Proyek (mitra: UPTD BLK-ABK Kota Balikpapan)
- **Status:** Substansinya kuat dan termasuk yang paling matang. Aturan lima instrumen dimodelkan rapi (decision table, decision tree), ada 42 skenario verifikasi nilai batas, black box dikerjakan bersama mitra, dan SUS-nya transparan sampai jawaban mentah. Revisinya lebih banyak di **klaim yang belum diukur**, **bukti serah terima ke mitra**, **etika data**, dan sisa-sisa proposal.

---

## Yang sudah oke
- Masalah mitra jelas dan nyata: asesmen sekitar 2 jam, lima instrumen dengan aturan skoring berbeda, semua berbasis kertas.
- Perancangan SPK runtut, dari tujuan, objek, kriteria, kategori, mekanisme, representasi aturan, sampai verifikasi.
- Verifikasi aturan pakai boundary value dan decision table, termasuk kasus jebakan seperti polaritas M-CHAT-R dan reverse scoring SDQ. Ini detail yang bagus.
- Alur kuesioner orang tua lewat perangkat perawat tanpa menampilkan skor sudah memikirkan konteks klinis.
- Batasan 9 tegas menyatakan sistem bukan alat diagnosis.

---

## WAJIB diperbaiki sebelum sidang

### 1. Sisa proposal
- Halaman ii masih berjudul **"PROPOSAL TUGAS AKHIR PROYEK"**.
- Kata pengantar masih "menyelesaikan **Proposal** Tugas Akhir", dengan tanggal 21 Juli 2026.
- Bab 3 dan jadwal (Tabel 3.18) masih bentuk rencana. Sesuaikan dengan realisasinya, termasuk penomoran baris jadwal yang loncat (5, 7, 6, 7).

### 2. Judul tidak konsisten
Sampul dan abstrak memakai "**Implementasi Metode Rule-Based Scoring dalam Sistem Pendukung Keputusan ...**", tapi akhir latar belakang menyebut "penelitian ini mengangkat judul **Pengembangan Decision Support System ... Menggunakan Rule-Based Scoring**". Samakan dengan judul yang terdaftar di SITASI.

### 3. Klaim "lebih cepat" belum diukur
RM 3, Tujuan 3, dan Kesimpulan 3 menyebut sistem membuat proses skrining "**lebih cepat**". Kesimpulan bahkan bilang SUS "**membuktikan** ... membantu mempercepat". SUS tidak mengukur kecepatan. Padahal latar belakangmu punya baseline yang kuat, yaitu asesmen sekitar 2 jam.
- **Ideal:** ukur waktu pengolahan hasil (manual vs sistem) untuk beberapa kasus, walaupun cuma 3–5 kasus simulasi bersama perawat.
- **Minimal:** hapus kata "lebih cepat/mempercepat" dari kesimpulan, atau tulis bahwa itu berdasarkan tanggapan kualitatif pengguna.

### 4. SUS dengan 3 responden
Datanya transparan, dan itu bagus. Tapi n = 3 (1 per peran) **terlalu kecil untuk generalisasi**. Kalimat "membuktikan sistem mudah digunakan" dan "diterima dengan sangat baik dan konsisten lintas peran" terlalu kuat.
- Tambahkan responden kalau masih memungkinkan (perawat atau orang tua lain), **atau**
- Tulis eksplisit di pembahasan dan keterbatasan bahwa hasil SUS bersifat **indikatif** karena jumlah responden terbatas.

### 5. Serah terima ke mitra belum dilaporkan
Untuk bentuk **Proyek**, keterlibatan mitra itu inti. Kerangka penelitian dan 3.3.12 menjadikan **serah terima** sebagai tahap akhir, tapi Bab 4 dan Bab 5 tidak melaporkannya sama sekali. Tambahkan subbab hasil serah terima (kapan, ke siapa, dalam bentuk apa: source code, deploy, atau dokumentasi), lalu lampirkan **berita acara serah terima atau surat keterangan dari UPTD BLK-ABK**.

### 6. Etika dan data pasien
- Tabel 4.24 mencantumkan **nama lengkap orang tua pasien** sebagai penguji. Di SUS kamu sudah memakai kode R1–R3 "untuk menjaga identitas", jadi buat konsisten: **samarkan nama orang tua** (misal "Orang Tua Pasien A").
- Pastikan semua **screenshot dan data uji memakai data dummy**, bukan data anak asli (nama, tanggal lahir, hasil skrining). Data skrining tumbuh kembang anak itu data kesehatan yang sensitif. Kalau ada data asli yang terlihat, ganti atau blur, lalu tulis di Bab 4 bahwa pengujian memakai data simulasi.
- **Biodata Penulis** (alamat rumah, email) ada di halaman iii. Di template ITK, riwayat penulis diletakkan di akhir. Alamat lengkap sebaiknya tidak dicantumkan.

### 7. Verifikasi aturan masih "self-check"
Verifikasi 42 skenario membandingkan sistem dengan **Excel buatanmu sendiri**. Itu membuktikan kode sesuai rumusmu, tapi belum membuktikan rumusmu sesuai praktik mitra. Perkuat dengan salah satu cara ini:
- Minta **dokter atau perawat memvalidasi** tabel keputusan atau sebagian skenario (cantumkan namanya di laporan), atau
- Bandingkan hasil sistem dengan **hasil hitungan manual perawat** pada beberapa kasus anonim.

---

## Sebaiknya diperbaiki
- **Hubungan dengan TA SI Layanan ABK (10221088)**: sistem itu di mitra yang sama, terintegrasi dengan SPK-mu (login otomatis dan sinkronisasi data pasien), dan juga menyebut modul "screening perkembangan anak". Di laporanmu integrasi ini belum disebut sama sekali. Tambahkan di batasan atau arsitektur: data pasien berasal dari mana, mekanisme SSO-nya, dan pembagian peran kedua sistem. Penguji yang membaca dua laporan ini akan menanyakan tumpang-tindihnya.
- **Batasan 7** bilang pengguna hanya tenaga kesehatan, padahal orang tua juga mengisi SDQ/SRQ (walau lewat perangkat perawat). Tambahkan keterangan itu.
- **Konsistensi nama instrumen.** Bab 1 memakai M-CHAT, GPPH, SRQ, sedangkan Bab 3–4 memakai M-CHAT-R, GPPH/ACTRS, SRQ-20. Samakan dari awal.
- **Sumber pedoman SDIDTK diambil dari Scribd.** Ganti ke sumber resmi Kemenkes (buku pedoman atau situs Kemenkes).
- **Gelar pembimbing utama:** "S.ST., M.Tr." seharusnya "**S.ST., M.Tr.Kom.**" (sampul dalam, kata pengantar, abstrak).
- **Kesimpulan** sebaiknya menjawab RM 1–3 secara langsung dan berurutan. Sekarang judul poinnya beda dengan RM.
- **Keterbatasan:** tambahkan subbab atau paragraf keterbatasan (SUS n = 3, waktu belum diukur, belum dipakai rutin), supaya nyambung dengan rekomendasi 2.

---

## Minor / kerapian
- "Balikpapann" (biodata), "Penyempurnaa n" (jadwal), dan beberapa sel tabel terpotong ("Wal i", "Keselur uhan").
- Tabel 4.34: "85,0 0" dan "82,5 0", spasi nyasar di angka.
- Halaman kosong di lampiran (hal. 218) dan judul "Testing Sistem" yang berdiri sendiri. Rapikan, dan beri judul Lampiran A/B/C.

---

## Prioritas kerja
1. Bersihkan sisa proposal dan samakan judul.
2. Laporkan serah terima ke mitra dan lampirkan berita acara.
3. Samarkan nama orang tua, cek data dummy di semua screenshot, dan pindahkan biodata ke akhir.
4. Ukur waktu (manual vs sistem) atau lunakkan klaim "lebih cepat". Tandai SUS sebagai indikatif.
5. Tambahkan validasi aturan oleh tenaga kesehatan.
6. Rapikan minor.
