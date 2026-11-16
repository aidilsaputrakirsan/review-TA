# Review Proposal TA — 10231047

- **Nama:** Jonathan Cristopher Jetro
- **Judul:** Rancang Bangun Sistem Informasi Perekaman Medis Digital dan Manajemen Pasien Berbasis Web Menggunakan Metode Prototyping
- **Bentuk TA:** Prototipe
- **File:** `proposal/10231047_Proposal Tugas Akhir_V2.pdf`
- **Status:** Isinya lengkap dan argumennya kuat. Yang perlu dibereskan: kewajiban bentuk Prototipe, instrumen UAT, **perlindungan data pasien di dokumenmu sendiri**, dan lingkup yang gemuk.

---

## Yang sudah oke 👍
- Latar belakang kuat. Ada dasar regulasi (Permenkes 24/2022, UU PDP 27/2022, UU Kesehatan 17/2023) plus kondisi nyata klinik (double lookup, satu pasien satu spreadsheet).
- Fishbone di 1.7 bagus. Setiap akar masalah dipetakan ke modul solusi.
- Tabel penelitian terdahulu (11 paper) sudah ada kolom relevansi/kontribusi, dan sintesis gap-nya ditulis.
- Pembagian System Version 1.0 / 2.0 / 3.0 + target versi di tiap FR itu rapi dan bikin rencana terlihat realistis.
- Sudah ada prototipe awal (Gambar 3.6–3.10), jadi penguji bisa langsung lihat wujudnya.

---

## WAJIB diperbaiki sebelum daftar Sempro 🔴

### 1. Data pasien di lampiran dan screenshot
Kamu sendiri mengutip UU PDP bahwa data kesehatan itu **data pribadi spesifik**. Jadi pastikan:
- **Lampiran A ("Bukti Foto" Google Spreadsheets)**: semua nama, NIK/NIM, nomor RM, diagnosis, dan data lain yang bisa mengidentifikasi pasien **wajib diblur/disensor**. Proposal ini akan dibaca penguji dan diunggah ke sistem.
- **Screenshot prototipe (Gambar 3.6–3.10)**: pakai **data dummy**, bukan data pasien asli.
- Tambahkan satu kalimat di prosedur: pengembangan dan pengujian pakai data dummy/seeder, dan migrasi data asli (fitur impor massal di SV 3.0) hanya dilakukan dengan izin klinik di lingkungan operasional.

### 2. Kewajiban bentuk Prototipe belum dibahas
Panduan 1.4.3 mensyaratkan:
- **TKT 5**: belum disebut sama sekali. Tambahkan di batasan/tujuan.
- **HKI wajib**: belum disebut. Di 1.6.2 cuma ada "memerlukan kajian lanjutan terkait HKI". Tulis rencana konkretnya, misalnya pencatatan Hak Cipta program komputer, dan bahas dengan klinik/ITK soal kepemilikannya.

### 3. UAT belum punya instrumen dan kriteria
Tujuan 4 janji "kriteria keberhasilan yang ditetapkan sebelum pengujian", tapi di Bab 3 belum ada:
- Bentuk kuesioner (skala apa? Likert 1–5? berapa butir? aspek apa saja?).
- Jumlah dan siapa respondennya. "Empat perwakilan peran" itu cuma 4 orang. Sebut eksplisit, dan jelaskan kalau memang hanya segitu SDM kliniknya.
- **Ambang lulus**, misalnya "versi diterima jika skor rata-rata ≥ 80% dan tidak ada temuan kritis".
- Rumus perhitungan skor UAT.

### 4. Keamanan jadi masalah utama, tapi tidak diuji
Latar belakang dan fishbone menjadikan **pemisahan hak akses + audit log** sebagai masalah utama. Tapi Batasan 6 justru mengeluarkan pengujian keamanan. Nggak perlu pentest. Cukup pastikan **skenario Blackbox mencakup uji hak akses**, misalnya: perawat tidak bisa membuka form diagnosis dokter, admin tidak bisa melihat detail anamnesis, dan setiap perubahan tercatat di audit log. Tulis eksplisit di prosedur pengujian.

### 5. Halaman awal belum ada
File dimulai dari Kata Pengantar. **Sampul, pernyataan orisinalitas, pernyataan publikasi, dan lembar persetujuan belum ada.** Lengkapi sesuai template.

---

## Sebaiknya diperbaiki 🟡

- **Lingkup gemuk untuk satu orang.** SV 3.0 masih memuat dasbor analitik, laporan 6 kategori (PDF & Excel), impor massal, activity log, dan kirim PDF screening ke email. Tentukan mana yang **wajib** dan mana yang **opsional/kalau waktu cukup**, supaya kalau mepet kamu nggak "gagal" di depan penguji.
- **Klaim kebaruan** "belum ada Prototyping yang dibagi ke system version kumulatif" itu lemah. Pembagian versi itu praktik standar dari buku teks (Dennis dkk.). Lebih aman tonjolkan kebaruan di **konteks Klinik ITK**: 4 kategori pasien, alur admin → perawat → dokter, migrasi dari spreadsheet, dan kepatuhan RME. Itu juga yang dicari rubrik prototipe ("keunggulan dibanding implementasi yang ada").
- **Klaim "scope creep di bawah 5%" (Dennis, Wixom dan Roth, 2021)**: cek lagi sumber dan halamannya. Kalau nggak ketemu persis di buku, hapus. Angka spesifik tanpa halaman gampang ditanya penguji.
- **Rumusan & tujuan 1–2** pakai kata "merancang/menghasilkan rancangan", padahal judulnya *rancang bangun* dan luarannya sistem jadi. Samakan ke "merancang dan membangun".
- **Jadwal:** teks bilang "sebelas bulan, Agustus 2026–Mei 2027", padahal itu **10 bulan**.
- **Kata pengantar** masih menyebut "laporan Tugas Akhir" dan "laporan ini". Ini **proposal**.

---

## Minor / kerapian 🟢
- Paragraf pembuka Bab 1 masih kalimat template ("Bab 1 Pendahuluan meliputi ..."). Tulis versimu sendiri.
- Tabel 3.2: kolom "Target Versi" terpotong jadi "Versio n 1.0". Lebarkan kolomnya.
- Dapus: DOI Aji & Sutarman (2025) terpotong (`https://doi.org/10.46576/djtechno.`). Cek ulang semua DOI dengan klik satu per satu.
- Rujukan web (Vue.js 2026, PrimeTek 2026) pastikan ada tanggal akses.

---

## Prioritas kerja
1. **Sensor semua data pasien** di lampiran & screenshot (ini paling urgent).
2. Tambah TKT 5 + rencana HKI.
3. Lengkapi instrumen UAT + kriteria lulus + skenario uji hak akses.
4. Lengkapi halaman awal.
5. Prioritaskan fitur SV 3.0, rapikan klaim kebaruan, dan perbaiki minor.
