# Review Proposal TA — 10231032

- **Nama:** Djaky Abbyyu Fauzan Timumum
- **Judul:** Pengembangan Sistem Informasi Asesmen Berbasis AI Menggunakan Platform GuruPintar di SMPN 5 Balikpapan
- **Bentuk TA:** Prototipe (Bab 3 "Rancangan Prototipe")
- **File:** `proposal/10231032_Proposal Tugas Akhir_V2.pdf`
- **Status:** Belum siap Sempro. Isinya sudah lumayan matang, tapi masih banyak sisa template dan kontribusimu belum kelihatan jelas.

---

## Yang sudah oke 👍
- Latar belakang runtut dan rujukannya relevan (Kurikulum Merdeka → beban administrasi → AI/OCR → HITL).
- Tabel penelitian terdahulu (11 paper) bagus. Ada kolom "relevansi" yang benar-benar dibahas, bukan cuma ditempel.
- Konsep human-in-the-loop konsisten dari Bab 1 sampai Bab 3.
- Batasan "tidak terhubung langsung ke e-Rapor, cukup ekspor template" itu realistis. Pertahankan.

---

## WAJIB diperbaiki sebelum daftar Sempro 🔴

### 1. Sisa template masih banyak banget
Penguji bakal langsung kena kesan pertama yang jelek. Bersihkan semua ini:
- **Hal. 1** – Sampul masih tulisan `Halaman Sampul [Disesuaikan dengan fakultas]`. Pakai template cover dari s.itk.ac.id/cover_ta.
- **Hal. 2** – Pernyataan orisinalitas: judul masih `[Judul Tugas Akhir dengan format Bold]`, tanggal masih `[tanggal] [bulan] [tahun]`, nama masih dalam kurung siku, dan ada teks `(12 pt, 1,5 spasi)`.
- **Hal. 3** – Pernyataan publikasi: judul masih titik-titik + instruksi template.
- **Hal. 5–6** – Lembar pengesahan itu untuk **sidang**, bukan proposal. Hapus aja, atau minimal jangan dibiarkan penuh placeholder.
- **Hal. 7–8** – Kata pengantar masih memuat paragraf instruksi template `(Berisi ucapan syukur ...)`. Tempat, tanggal, dan nama penulis di akhir juga belum ada.
- **Hal. 9** – Judul abstrak masih dalam `[ ]`. Instruksi `[kata kunci maksimal 5 ...] (12 pt)` masih ada.
- **Hal. 11** – **Abstract (bahasa Inggris) masih 100% template.** Wajib ditulis.
- **Hal. 12** – Daftar isi masih ada `(14 pt, bold)`.
- **Hal. 16** – Daftar notasi kosong. Isi atau hapus.
- **Hal. 17 (Bab 1)** dan **Hal. 48 (Bab 3)** – paragraf pembuka masih kalimat panduan template ("Bab 1 Pendahuluan meliputi: ...", "Bab 3 berisi ... teknik manufaktur/produksi ..."). Ganti dengan pengantar versimu sendiri.

### 2. Kontribusimu terhadap GuruPintar harus tegas
Ini pertanyaan pertama yang hampir pasti keluar di Sempro: **"Yang kamu kerjakan apa, kalau fiturnya sudah ada semua?"**
- Di Tabel 3.1, hampir semua fitur statusnya "Tersedia". Kolom "Kebutuhan Penyesuaian" isinya masih umum, misalnya "Penyesuaian ... sesuai kebutuhan asesmen". Yang benar-benar konkret baru **ekspor Excel ke template e-Rapor**.
- Perbaiki jadi daftar *gap* yang spesifik dan bisa diuji. Contoh: "Ekspor belum mengikuti kolom X, Y, Z template impor e-Rapor 2025.2 → dibuat pemetaan kolom + validasi NISN". Lakukan hal yang sama untuk fitur lain.
- Kasih pemisah yang jelas: **fitur existing** vs **fitur yang kamu kembangkan/ubah**. Bisa lewat tabel, atau use case yang diberi warna/tanda.
- Karena bentuknya **Prototipe**, panduan mewajibkan luaran **didaftarkan HKI** (Panduan 1.4.3 poin 7). Status kepemilikan GuruPintar dan bagian mana yang jadi HKI-mu wajib dibahas dulu dengan pembimbing, lalu ditulis eksplisit. Sekarang di 1.6 masih berbunyi "perlu dibicarakan lebih lanjut".

### 3. TKT 5 belum disebut sama sekali
Panduan mensyaratkan prototipe berada di **TKT 5** dan diuji oleh **mitra/calon pengguna**. Tambahkan di batasan dan tujuan bahwa prototipe ditargetkan TKT 5, lalu jelaskan apa artinya buat sistemmu (diuji di lingkungan yang relevan, oleh guru SMPN 5, dengan data asli/representatif).

### 4. Metode evaluasi tidak konsisten
- **Tujuan 3** cuma menyebut Black-Box + SUS.
- Tapi **Bab 2.1.18, Bab 3.3, dan jadwal** menambahkan **UAT**.
→ Pilih salah satu. Kalau UAT dipakai, masukkan ke rumusan masalah/tujuan, dan jelaskan instrumen, jumlah responden, dan cara hitungnya.

### 5. Akurasi AI/OCR belum diukur
Rujukanmu sendiri (Henkel 2024, Suryadi 2025, Tan 2024) semuanya mengukur kesesuaian nilai AI dengan penilaian guru, tapi di proposalmu evaluasinya cuma fungsional + usability. Saran: tambahkan evaluasi sederhana tapi terukur, misalnya:
- Selisih/korelasi nilai rekomendasi AI vs nilai guru (MAE atau persentase sesuai) pada N jawaban.
- Tingkat kesalahan OCR (misal CER/WER, atau % kata yang harus dikoreksi guru) pada N lembar jawaban tulisan tangan.

Ini yang bikin klaim "membantu guru" punya bukti, bukan cuma "sistem berjalan".

### 6. Proses bisnis to-be belum ada
Di 3.4 kamu tulis "proses yang diusulkan (to-be) disusun berdasarkan hasil analisis", tapi yang ada baru **as-is** (Gambar 3.3 & 3.4). Tambahkan BPMN **to-be** supaya kelihatan bedanya sebelum dan sesudah pakai GuruPintar.

---

## Sebaiknya diperbaiki 🟡

- **Data awal di latar belakang masih kabur.** Abstrak bilang "guru menghabiskan waktu lebih lama". Lebih lama dari apa? Berapa jam? Masukkan angka dari wawancara, misalnya jumlah rombel, jumlah siswa, dan perkiraan waktu nulis deskripsi rapor per kelas.
- **Siapa yang nulis deskripsi rapor?** Wawancara operator (Lampiran 3) bilang *wali kelas* mengisi deskripsi rapor, padahal sistemmu menempatkan *guru mapel* sebagai penyusun deskripsi. Klarifikasi dan samakan.
- **Lampiran wawancara:** tiga wawancara tanggal 12 Okt dan dua wawancara tanggal 2 Nov semuanya "Pukul 09.30 WITA". Kelihatan copy-paste, jadi perbaiki jamnya. Catatan wawancaranya juga masih tipis, tambahkan poin-poin temuan yang konkret. Typo "erdasarkan" (Wawancara 5).
- **Spesifikasi teknis (3.5)** di paragraf pembuka menjanjikan "kebutuhan perangkat keras, parameter teknis AI, konfigurasi keamanan", tapi subbabnya cuma arsitektur dan software. Tambahkan model AI yang dipakai (nama model di OpenRouter), format prompt/JSON, spesifikasi server, dan batas ukuran foto.
- **Privasi data siswa:** jawaban siswa (di bawah umur) dikirim ke layanan pihak ketiga (OpenRouter). Tambahkan satu KNF atau batasan soal ini, misalnya anonimisasi nama/NISN sebelum dikirim ke API.
- **XP & pair programming:** kamu kerja sendiri, jadi pair programming nggak mungkin jalan. Jelaskan adaptasinya, misalnya pakai *Personal XP*. Kebetulan Iyawa (2020) sudah ada di daftar pustaka, tapi belum disitasi di mana pun.
- Jumlah tahapan XP nggak konsisten. Di 2.1.4 disebut "empat aktivitas" tapi yang diuraikan 5 (ada Rilis). Di 1.7 dan 3.2 istilahnya "Implementation", di Gambar 2.1 "Coding". Samakan.
- **Use case diagram (Gambar 3.2)** dirujuk di teks, tapi gambar dan penjelasannya belum kelihatan. Subbab teori Use Case (2.1.7 di daftar isi) juga hilang dari isi.

---

## Minor / kerapian 🟢
- Daftar isi ≠ isi: daftar isi 2.1.5 → 2.1.7 (2.1.6 hilang), dan nomor/judul subbab Bab 2 nggak cocok dengan isi. *Update field* daftar isi.
- Daftar tabel menyebut "Tabel 2.1 Perbandingan Metode", tapi di isi nggak ada. Yang ada Tabel 2.2 dan 2.3, jadi penomorannya loncat.
- Daftar gambar belum memuat Gambar 2.2 dan Gambar 3.5.
- Dapus: "**T**https://..." (Andipradana), Rospricilia (2024) dan Iyawa (2020) ada di dapus tapi tidak disitasi, dan sitasi "Tahyudin dan Sholihati (2022)" urutannya beda dengan dapus "Sholihati dan Tahyudin".
- Typo: "Tujuan akhir ini bertujuan" (abstrak), "implimentasi", "Artifical", "nila", "di tetapkan" → "ditetapkan", "Capaian Pembelajaran CP)" (kurung kurang).
- Spasi heading: "3. 2Tahapan", "3. 3Prosedur", "3. 4Konsep", "3. 5Spesifikasi".

---

## Prioritas kerja (urutkan begini)
1. Bersihkan semua placeholder template + tulis Abstract.
2. Pertegas kontribusi (Tabel 3.1 versi konkret) + status HKI + TKT 5.
3. Samakan metode evaluasi (UAT ya/tidak) + tambah evaluasi akurasi AI/OCR.
4. Tambah BPMN to-be + use case.
5. Rapikan daftar isi/gambar/tabel, dapus, dan typo.
