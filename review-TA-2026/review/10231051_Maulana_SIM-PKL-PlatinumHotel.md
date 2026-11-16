# Review Proposal TA — 10231051

- **Nama:** Maulana Malik Ibrahim
- **Judul:** Rancang Bangun Sistem Informasi Manajemen Praktik Kerja Lapangan Berbasis Web pada Platinum Hotel & Convention Hall Balikpapan
- **Bentuk TA:** Prototipe (metode PXP)
- **File:** `proposal/10231051_Proposal Tugas Akhir_V2.pdf`
- **Status:** Data lapangannya paling kaya di antara proposal-proposal ini. Tapi abstraknya salah kaprah (sudah ditulis seperti TA selesai), dan beberapa rancangan inti belum ada.

---

## Yang sudah oke 👍
- Masalah mitra jelas dan konkret: 37 peserta aktif, 8 departemen, shift morning–night, kuota, rolling 3 departemen, izin via WA, sertifikat tanpa arsip digital. Lampiran wawancara 5 narasumber juga lengkap.
- Pemilihan **PXP untuk single developer** dijustifikasi dengan baik, ada tabel perbandingan metodologi.
- UAT sudah punya skala Likert, rumus, dan tabel interpretasi. Ini lebih lengkap daripada kebanyakan proposal.
- KF (36), KNF (12), dan user story (28) runtut, dan use case dipecah per modul.

---

## WAJIB diperbaiki sebelum daftar Sempro 🔴

### 1. Abstrak ditulis seolah TA sudah selesai
Abstrak dan Abstract berbunyi *"Black Box Testing **menunjukkan** seluruh fitur berjalan valid ... UAT ... **memastikan** sistem layak diterima. Penelitian ini **menyimpulkan** bahwa sistem **berhasil dibangun**."*
Ini **proposal**, jadi belum ada hasil. Penguji pasti menyorot ini. Ganti ke bentuk rencana: "akan dibangun", "pengujian direncanakan menggunakan ...", "diharapkan ...".

### 2. Kewajiban bentuk Prototipe belum ada
- **TKT 5**: belum disebut. Tambahkan di batasan/tujuan.
- **HKI wajib** (Panduan 1.4.3): belum dibahas. Karena sistem akan di-deploy di **server hotel**, perjelas kepemilikan hak cipta dengan pihak hotel dari sekarang.

### 3. Rancangan data & proses belum lengkap
- **ERD** belum ada. Teorinya ditulis di 2.1.16, tapi di Bab 3 cuma ada Tabel 3.9 "Spesifikasi Data" berupa daftar kelompok data. Tambahkan ERD (minimal konseptual).
- **BPMN** baru satu: as-is pendaftaran. Proses presensi, izin, rolling, dan laporan mingguan justru masalah terbesar menurut wawancara. Tambahkan BPMN **as-is dan to-be** untuk proses inti.
- **Wireframe** ada di teori (2.1.17), tapi rancangannya belum kelihatan di Bab 3. Tambahkan, minimal untuk halaman presensi dan pendaftaran.

### 4. UAT: responden & ambang lulus
Rumusnya sudah ada. Tinggal:
- **Siapa dan berapa responden** (HR berapa orang, HOD berapa, peserta berapa)?
- **Ambang diterima**, misalnya "sistem dinyatakan layak jika persentase ≥ 61% (Baik)".
- Skala Likert-mu (SS–S–CS–KS–TS) nggak punya "Sangat Tidak Setuju". Cek lagi sumber Putri et al. (2026), atau pakai skala 5 poin yang standar.

### 5. Halaman awal hilang
File dimulai dari Kata Pengantar. **Sampul, pernyataan orisinalitas, pernyataan publikasi, dan lembar persetujuan** belum ada, padahal "Lembar Persetujuan" tercantum di daftar isi.

---

## Sebaiknya diperbaiki 🟡

- **Presensi berbasis foto**: jelaskan mekanismenya. Apakah cuma foto, atau ada validasi lokasi (geofence radius hotel) atau waktu shift? Tanpa itu, presensi gampang dicurangi (foto dari rumah), dan penguji hampir pasti nanya. Selain itu, foto wajah termasuk **data pribadi**, dan sebagian peserta (SMK) masih di bawah umur. Tambahkan KNF soal penyimpanan dan akses foto.
- **KNF-02 dan KNF-03 nggak terukur** ("beberapa detik", "banyak pengguna"). Kasih angka (misal respons < 3 detik untuk 40 pengguna bersamaan), atau hapus kalau memang nggak diuji. Batasanmu sendiri hanya menguji fungsional + UAT.
- **Inkonsistensi data:** latar belakang menulis peserta "tidak hadir **beberapa hari**", tapi Lampiran A (wawancara HR) menulis "**dua minggu**". Samakan.
- **Regulasi:** Permendikbud 50/2020 itu untuk **peserta didik SMK**. Pesertamu ada juga mahasiswa. Sebut regulasi magang mahasiswa juga, atau beri catatan bahwa regulasi ini relevan untuk peserta SMK.
- **Paragraf pembuka latar belakang terlalu umum** (TI → SDM → definisi SDM). Pangkas jadi 1 paragraf dan langsung masuk ke kondisi hotel.
- **Bab 2 kegemukan** (22 subbab). Subbab seperti "Rancang Bangun" dan "Aplikasi Berbasis Web" bisa dipangkas atau digabung. Fokuskan ke teori yang benar-benar dipakai di Bab 3.
- **Deployment ke server hotel**: tambahkan risiko & rencana cadangan kalau akses server dari IT hotel (cuma 1 orang) terlambat diberikan.

---

## Minor / kerapian 🟢
- Paragraf pembuka Bab 1 masih kalimat template ("Bab 1 Pendahuluan meliputi: ... Penjelasannya singkat, lengkap dan dapat dimengerti oleh pembaca").
- 3.1 judulnya "Garis Besar **Penelitian**". Template prototipe: "Garis Besar **Prototipe**".
- Tabel 3.10 (jadwal): kata di kolom kegiatan terpotong ("Requirem ents", "Deployme nt"). Lebarkan kolom pertama. Jumlah minggu per bulan juga nggak konsisten (ada 5, ada 4).
- Jumlah aktor nggak konsisten: abstrak/arsitektur menyebut 3 aktor (HR, HOD, Peserta), batasan & tabel aktor menyebut 4 (+ Super Admin).
- Hapus titik ganda/tanda baca aneh di Gambar 3.7 ("terstruktur dan sederhana. . Pada").

---

## Prioritas kerja
1. Tulis ulang abstrak dalam bentuk rencana.
2. Tambah TKT 5 + rencana HKI (koordinasi dengan hotel).
3. Tambah ERD, BPMN to-be (presensi/izin/rolling), dan wireframe.
4. Lengkapi responden & ambang UAT, jelaskan mekanisme presensi foto.
5. Lengkapi halaman awal, rapikan minor.
