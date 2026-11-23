# Review Laporan Sidang TA — 10221088

- **Nama:** Sheva Aryo Susanto
- **NIM:** 10221088
- **Bentuk TA:** Prototipe (Personal Extreme Programming), mitra UPTD BLK-ABK Kota Balikpapan
- **Status:** Sistemnya lengkap dan nyata: 6 peran, 18 user story dengan prioritas MoSCoW, 3 iterasi, 69 test otomatis (PHPUnit) ditambah 54 skenario black box, ada kontrol akses kepemilikan data, sudah di-deploy dengan Docker, dan terintegrasi dengan SPK Skrining. Tapi **kerapian dokumennya paling bermasalah**: sisa template, penomoran gambar dan halaman rusak, dan 23 rujukan "Error!". Selain itu **ada janji di tujuan yang tidak diukur**.

---

## Yang sudah oke
- Lingkupnya jelas dan diprioritaskan (MoSCoW 13/3/2), dengan batasan integrasi eksternal (BPJS, SatuSehat, dan lain-lain) yang tegas.
- Pengujian otomatis yang **berhasil menemukan bug aturan kepemilikan data** sebelum dipakai. Ceritakan lebih banyak di pembahasan, karena ini nilai plus.
- Kontrol akses berbasis peran ikut diuji, termasuk orang tua yang mencoba membuka data anak orang lain.
- Integrasi dengan SPK Skrining lewat login otomatis.

---

## WAJIB diperbaiki sebelum sidang

### 1. Lembar persetujuan dihapus saja
Halaman **Lembar Persetujuan** (yang masih bertuliskan "Proposal Tugas Akhir") dihapus, karena lembar persetujuan, pengesahan, dan revisi yang ada tanda tangan pembimbing atau penguji sudah dibuat otomatis oleh SITASI.

### 2. Dokumen rusak secara format
- **23 rujukan "Error! Bookmark/Reference not defined"** di daftar isi dan isi. Update field (Ctrl+A → F9 di Word), atau buat ulang daftar isi.
- **Caption gambar tanpa nomor**: "Gambar 3. Halaman Kelola Pengguna", "Gambar 4. Activity Diagram US-07", dan seterusnya. Gambar di Bab 4 malah memakai "Gambar 3.". Pakai caption otomatis (Insert Caption) dengan nomor bab.
- **Nomor halaman reset** di Bab 3 (setelah hal. 55 kembali ke 2, 3, 4, ...). Satukan section numbering-nya.
- **Sisa instruksi template di 3.2**: "Tahapan dimulai dari persiapan alat dan bahan ... perakitan ... **Buat flowchart untuk alur proses teknis ... Flowchart bisa berbentuk sederhana ...**". Itu teks panduan template, bukan isi laporan. Hapus dan ganti dengan penjelasan alur PXP-mu.
- Ada halaman kosong (hal. 116, 123–125).

### 3. Tujuan 3 menjanjikan pengukuran response time yang tidak dilakukan
Tujuan 3 berbunyi "mengukur aspek fungsionalitas sistem, **kinerja (response time)**, serta kesesuaian ...". Di Bab 4 **tidak ada pengukuran response time**, padahal Kesimpulan bilang "**kinerja sistem telah memenuhi kebutuhan pengguna**". Pilih salah satu:
- **Ukur**, misal waktu respons halaman utama (daftar pasien, simpan jadwal, rekam medis) dengan Laravel Telescope, Debugbar, atau DevTools, rata-rata dari beberapa percobaan; atau
- **Hapus** "kinerja (response time)" dari tujuan, lalu ubah kesimpulannya.

### 4. Kewajiban bentuk Prototipe: TKT 5 dan HKI
Kata **TKT** dan **HKI/hak cipta** tidak ada sama sekali, padahal keduanya wajib (Panduan 1.4.3). Sistemmu sudah di-deploy dan diuji pengguna asli di mitra, jadi tulis pencapaian **TKT 5** dan rencana **pencatatan Hak Cipta**.

### 5. Etika data kesehatan anak
- Tabel 4.1 mencantumkan **nama lengkap orang tua pasien** sebagai tester. Samarkan (misal "Orang Tua A").
- Data yang terlihat di screenshot (nama anak, diagnosis, ICD-10, rekam medis) harus **data dummy**. Tulis secara eksplisit di Bab 4 bahwa pengujian memakai data simulasi.
- Abstrak dan latar belakang menyebut sistem lama "belum memenuhi standar RME ... sesuai regulasi Kementerian Kesehatan", sehingga terkesan sistemmu **sudah memenuhi** regulasi RME (Permenkes 24/2022). Tanpa audit trail, tanda tangan elektronik, dan integrasi SatuSehat (yang kamu keluarkan dari batasan), klaim itu terlalu kuat. Lunakkan menjadi "mendukung digitalisasi rekam medis".

### 6. Rumusan masalah dan tujuan
- RM 1 dan 2 serta Tujuan 1 dan 2 **hampir identik** (merancang vs mengembangkan, dengan kalimat yang sama). Tujuan juga berbunyi "sehingga dapat menghasilkan **sistem yang iteratif dan adaptif**", padahal yang iteratif itu metodenya, bukan sistemnya. Rumuskan ulang supaya tiap RM punya jawaban berbeda.

### 7. Batas dengan TA SPK Skrining (10221037)
Kedua TA berada di mitra yang sama dan terintegrasi. Batasan 2 menyebut modul "**screening perkembangan anak**" (KPSP), sedangkan TA SPK Skrining juga mengerjakan KPSP. Tegaskan di Bab 1 (batasan) dan Bab 4: **modul skrining di sistemmu mengerjakan apa, dan mana yang ditangani SPK Skrining**. Jelaskan juga mekanisme integrasinya (SSO dan sinkronisasi data pasien). Penguji akan bertanya soal tumpang-tindih ini.

---

## Sebaiknya diperbaiki
- **Batasan 1**: "5 (lima) role" tapi yang disebut ada 6.
- **Latar belakang** menyebut lingkungan "XAMPP dengan server Apache" (dari studi rujukan), padahal stack-mu Docker dan PostgreSQL. Bisa membingungkan, jadi perjelas bahwa itu milik penelitian lain.
- **"Black box" yang dijalankan otomatis via PHPUnit** sebenarnya feature test (ada akses ke basis data uji). Sebutkan apa adanya: feature test otomatis + UAT manual oleh pengguna. Pisahkan juga hasil UAT per peran.
- **Deployment dan serah terima**: server Docker-nya milik siapa (mitra, ITK, atau pribadi)? Apa saja yang diserahkan? Lampirkan bukti serah terima atau surat keterangan mitra.
- Typo: "konfik", "Manajamen", "sercer", "sisitem", "Kementrian" (yang baku: Kementerian).

---

## Prioritas kerja
1. Perbaiki format: "Error!", caption, nomor halaman, sisa template 3.2. Hapus lembar persetujuan.
2. Selesaikan janji response time: ukur atau hapus dari tujuan.
3. Tambahkan TKT 5 dan HKI. Samarkan nama orang tua, pastikan data dummy, dan lunakkan klaim RME.
4. Rumuskan ulang RM dan tujuan 1–2. Tegaskan batas dengan SPK Skrining.
5. Rapikan sisanya.
