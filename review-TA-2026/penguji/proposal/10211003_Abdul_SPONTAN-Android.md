# Catatan Penguji Seminar Proposal TA — 10211003

- **Nama:** Abdul Sukma Pujiansyah
- **NIM:** 10211003
- **Bentuk TA:** Proyek
- **Status:** Layak diseminarkan dengan revisi yang cukup banyak. Masalahnya nyata dan dari mitra yang jelas (DPMPTSP Kota Balikpapan), ada data volume layanan, dan ada keterbatasan email yang terukur (200 vs 500 email per hari). Tetapi ada **kontradiksi inti** antara batasan dan fitur utama: push notification lewat FCM tidak bisa berjalan tanpa perubahan di backend SPONTAN, padahal backend dinyatakan di luar lingkup. Selain itu, tahapan XP ditulis tiga versi yang berbeda, UAT belum dirancang, dan daftar pustaka banyak yang tidak sinkron.

Nomor halaman di bawah mengikuti nomor yang tercetak di dokumen.

Dokumen ini dibagi dua:
- **Bagian A** berisi masukan untuk mahasiswa (boleh diteruskan setelah seminar).
- **Bagian B** berisi pegangan saya sebagai penguji, tidak untuk diteruskan.

---

# BAGIAN A — Masukan untuk mahasiswa

## Yang sudah baik
- Masalahnya konkret dan bersumber dari mitra: wawancara dengan tim pengembang IT DPMPTSP, 52 jenis izin, dan data dasbor 5.976 permohonan pada tahun berjalan (hal. 2).
- Ada contoh kasus nyata, yaitu jadwal visitasi reklame yang hanya dikirim lewat email (hal. 3), plus angka kapasitas email: sekitar 200 per hari vs kebutuhan sekitar 500 per hari (hal. 3).
- Batasan proyek tegas soal aktor: aplikasi hanya untuk pemohon, tanpa fitur admin/petugas (hal. 8, batasan 5).
- Use case-nya rinci dan sesuai alur perizinan sebenarnya: formulir dinamis, verifikasi STR, perbaikan berkas, ajukan ulang, bukti pajak, survei kepuasan, dan unduh SK (hal. 35–36).
- Spesifikasi alat sudah sampai ke versi (Flutter, Dart, Android SDK) dan endpoint API `/api/mobile/v1` (hal. 38).

---

## Perlu diperbaiki (substansi)

### 1. Push notification bertentangan dengan batasan backend
Ini masalah paling penting. Batasan 2 (hal. 7) menyatakan *"Pengembangan backend, basis data, dan RESTful API tidak termasuk dalam ruang lingkup penelitian karena menggunakan layanan yang telah tersedia pada sistem SPONTAN."* Batasan 3 juga menyatakan fitur aplikasi disesuaikan dengan fitur website dan *"Penambahan fitur baru di luar fitur yang sudah tersedia pada website tidak termasuk dalam ruang lingkup"* (hal. 7–8).

Padahal FCM tidak bisa bekerja dari sisi aplikasi saja. Supaya notifikasi terkirim saat status permohonan berubah, **server** SPONTAN perlu:
- menerima dan menyimpan **token FCM** setiap perangkat pemohon (perlu endpoint baru dan kolom/tabel baru),
- memanggil FCM setiap kali status permohonan berubah, misalnya diverifikasi, ditolak, revisi, atau dijadwalkan visitasi,
- menghapus token saat pengguna logout atau token kedaluwarsa.

Ketiganya adalah perubahan backend, dan push notification sendiri adalah fitur baru yang tidak ada di website. Pilih salah satu dan tulis tegas:
- **(a)** Backend SPONTAN memang sudah menyediakan endpoint token dan pemicu FCM. Kalau begitu, lampirkan buktinya (dokumentasi API atau surat/notulen dari tim IT DPMPTSP).
- **(b)** Perubahan backend untuk notifikasi dikerjakan oleh tim IT DPMPTSP. Kalau begitu, jelaskan pembagian kerjanya dan risikonya kalau tim IT belum sempat mengerjakan.
- **(c)** Perubahan backend minimal untuk notifikasi dikerjakan sendiri. Kalau begitu, ubah batasan 2 dan 3, lalu masukkan ke lingkup dan jadwal.

### 2. Kesiapan API SPONTAN perlu dibuktikan
Seluruh aplikasi bergantung pada RESTful API SPONTAN (hal. 6 dan 33–34), dan Tabel 3.1 menyebut endpoint `/api/mobile/v1` (hal. 38). Tetapi tidak ada penjelasan apakah API itu **sudah ada** atau masih rencana, sudah mencakup semua fitur di use case (formulir dinamis untuk 52 jenis izin, verifikasi STR, unggah bukti pajak, survei kepuasan, unduh SK), apakah ada dokumentasinya, dan apakah tersedia **lingkungan uji (staging)** yang terpisah dari produksi. Tambahkan daftar endpoint yang dibutuhkan per fitur dan status ketersediaannya. Kalau API belum lengkap, inilah risiko terbesar jadwal.

### 3. Tahapan XP ditulis tiga versi yang berbeda
- Abstrak (hal. iii) dan 3.3.2 (hal. 34): *Exploration, Planning, Iteration to Release, Productionizing*.
- 1.7 Kerangka Tugas Akhir (hal. 10): *requirements, planning, design, implementation, system testing, retrospective*. Ini sebenarnya tahapan **Personal Extreme Programming (PXP)**.
- 2.2 (hal. 16): *Planning, Design, Coding, Testing, Small Release, Full Release*.

Selain itu, subbab 2.11 menyebut pembanding yang dipertimbangkan adalah *"Waterfall, Prototype, dan Personal Extreme Programming (PXP)"* (hal. 22), dan Tabel 2.6 membandingkan kolom **PXP** (hal. 24), tetapi kesimpulannya memilih **XP** (hal. 24). Tabel 2.5 sendiri mencatat kekurangan XP *"Membutuhkan komunikasi dan kolaborasi intensif antaranggota tim"* (hal. 23), padahal proyek ini dikerjakan satu orang. Pilih satu metode, kemungkinan besar PXP karena dikerjakan sendiri, lalu samakan tahapannya di semua bagian.

### 4. UAT ada di rumusan masalah, tapi belum dirancang
Rumusan masalah 2 dan tujuan 2 menyebut Black-Box Testing **dan User Acceptance Testing** (hal. 7). Tetapi subbab 2.4 hanya mendefinisikan UAT (hal. 18), garis besar proyek hanya menyebut Black-Box (hal. 31), dan prosedur XP tidak memuat UAT sama sekali (hal. 34–37). Batasan 7 hanya menyebut UAT *"dilakukan oleh user selain pengembang"* (hal. 8). Tentukan:
- siapa respondennya dan berapa jumlahnya (pemohon nyata? pegawai DPMPTSP yang berperan sebagai pemohon?),
- skenario dan instrumennya (kuesioner berskala, butir per fitur),
- ambang lulus, misalnya "≥ 80% skenario diterima" atau skor tertentu,
- kapan dilakukan, dan masukkan ke jadwal.

UAT juga yang memenuhi syarat Panduan TA 1.4.2 butir 4 untuk bentuk Proyek: evaluasi kinerja, kelayakan, atau efektivitas.

### 5. Lingkup terlalu besar untuk jadwal 4 bulan
Use case berisi lebih dari 20 fungsi, termasuk formulir dinamis untuk 52 jenis izin, kompres foto, verifikasi STR, bukti pajak SPP, survei kepuasan, dan unduh SK (hal. 35–36). Jadwalnya November–Februari, dan November masih diisi identifikasi masalah, studi literatur, dan pengumpulan data (hal. 39). Tentukan:
- **user story beserta story point dan prioritas**. Teori story point dan Fibonacci sudah dijelaskan panjang (hal. 20), tetapi daftar user story-nya belum ada,
- fitur mana yang **wajib** dan mana yang **opsional**,
- apakah 52 jenis izin semuanya ditangani, atau dibatasi ke beberapa jenis izin sebagai sampel (misalnya SIP dan reklame).

### 6. Data pribadi pemohon dan lingkungan uji
Aplikasi akan mengunggah dokumen pribadi pemohon (KTP, STR tenaga medis, dan dokumen persyaratan lain). Tambahkan di batasan atau prosedur:
- pengembangan dan pengujian memakai **akun dan data dummy di lingkungan staging**, bukan data pemohon asli di produksi,
- isi notifikasi FCM tidak memuat data sensitif. Cukup "Status permohonan Anda berubah", detailnya dibaca di dalam aplikasi setelah login,
- cara token login disimpan di perangkat.

Latar belakang juga menyebut kamera dan autentikasi biometrik sebagai keunggulan Android (hal. 4). Kalau biometrik tidak akan dibuat, hapus dari argumen supaya tidak ditanya.

### 7. Penelitian terdahulu belum menunjukkan posisi penelitian
Tabel di 2.11 (hal. 25–30) hanya berisi judul, metode, permasalahan, dan hasil. Belum ada kolom **relevansi** atau **perbedaan dengan penelitian ini**. Tambahkan juga sintesis singkat: apa yang belum dilakukan penelitian-penelitian itu dan diisi oleh proyek ini. Contohnya integrasi ke sistem pemerintah yang sudah berjalan, tanpa membangun backend baru.

---

## Sebaiknya diperbaiki
- **Masalah email tidak sepenuhnya selesai dengan aplikasi.** Kapasitas 200 vs 500 email per hari (hal. 3) tetap jadi masalah bagi pemohon yang memakai website. Sebutkan di batasan bahwa aplikasi mengurangi beban email hanya untuk pengguna aplikasi.
- **Black-Box hanya dengan EP** (hal. 17). Untuk alur permohonan yang punya banyak status (diajukan → diverifikasi → revisi → diajukan ulang → visitasi → terbit SK / dibatalkan), pertimbangkan *State Transition Testing*. Untuk batas ukuran dan kompres foto, gunakan *Boundary Value Analysis*.
- **Subbab 3.4 Desain**: *"Dari rancangan business blueprint dapat dilihat pada gambar."* (hal. 38), tetapi gambarnya tidak ada.
- **Kebutuhan nonfungsional** disebut (kemudahan penggunaan, responsivitas, keandalan; hal. 31) tetapi tidak terukur. Beri target, misalnya versi Android minimum dan perilaku saat koneksi putus.
- **"Android adalah sistem operasi berbasis Java"** (hal. 17) kurang tepat dan tanpa rujukan. Perbaiki dan beri sumber.

---

## Minor / kerapian
- **Lembar Persetujuan** (hal. ii): hapus saja, sudah ada di SITASI.
- **Kata pengantar** memakai "kami" (hal. ii). Proposal TA ditulis perorangan, jadi pakai "penulis".
- **Abstrak**: titik ganda ". ." di akhir (hal. iv).
- **Sisa catatan pribadi di teks**: *"mekanisme pengelolaan state atau Intinya, apa yang kita lihat di layar (antarmuka) akan selalu berubah mengikuti isi data (state) terbaru"* (hal. 33–34), dan "ayer" (seharusnya "layer"). Batasan 7 dan 9 memakai singkatan "yg" dan kalimatnya belum baku (hal. 8).
- **Kalimat terpotong**: *"Gambar 3.1 merupakan diagram alir penelitian dari pengembangan aplikasi"* (hal. 32).
- **Penomoran dan rujukan silang**:
  - Daftar isi memuat "2.11" dua kali, 2.6 tidak ada, dan "3.4" dua kali (hal. v–vi).
  - Judul tabel di teks "Tabel 2.4/2.5/2.6", sedangkan di daftar tabel "2.1/2.2/2.3".
  - Teks merujuk "gambar 2.8" untuk Gambar 2.1 (hal. 16), "Gambar 3.4" untuk use case yang bernomor 3.3 (hal. 35), "tabel 3.2" untuk Tabel 3.1 (hal. 38), dan "Tabel 3.6" untuk Tabel 3.2 (hal. 39).
- **Ejaan**: "Penilitian" (2.11), "Mesaging" (2.7), "Fungsionaliras", "dnegan" (Tabel komponen use case, hal. 21), "Andoid" (hal. 38), "Rancan Bangun" (dapus Sahputra).
- **Daftar pustaka tidak sinkron dengan isi** (hal. 40–42):
  - **14 rujukan disitasi tapi tidak ada di dapus**: Juniawan dkk. (2020), Wibagso & Celesta (2022), Qureshi & Ikram (2015), Matharu dkk. (2015), Pressman (2014), Singarimbun dkk. (2025), Rahmatullah & Afriyudi (2021), Dewanta dkk. (2015), Yogiswara & Astriyanto (2018), Andarsyah & Sari (2019), Azahra & Ikhwan (2025), Rokhim & Alimin (2023), Ariani dkk. (2022), dan Rahman (2024).
  - **8 entri dapus tidak pernah disitasi**: Anggara (2025), Kurniawan & Yansyah (2025), Maulidah dkk. (2024), Prasetya dkk. (2023), Putri dkk. (2025), Siswanto dkk. (2024), Sutha dkk. (2025), dan Yusuf dkk. (2023). Sebagian besar tentang aplikasi kafe/POS. Hapus, atau sitasi kalau memang relevan.
  - **Rahman (2024)** di tabel penelitian terdahulu no. 9 (hal. 29) berjudul *"Pengembangan Aplikasi Mobile Tanggap Bencana di Kabupaten Bengkalis Menggunakan Framework Flutter"*. Judul ini sama dengan **Fauzi dkk. (2021)** yang dikutip di hal. 5 dan ada di dapus. Pastikan penulis dan tahunnya yang benar.
  - Entri Fauzi dkk. (2021) memuat kata kunci dan alamat kampus sebagai nama penulis, plus URL `designsprintkit.withgoogle.com` yang tidak terkait.
- **Lampiran A dan B** (hal. 44–46) tidak berisi teks yang terbaca, kemungkinan berupa gambar. Sebaiknya notulensi ditulis sebagai teks supaya bisa dirujuk.

---

## Ringkasan prioritas
1. Selesaikan kontradiksi FCM vs batasan backend: pilih opsi (a), (b), atau (c), lalu sesuaikan batasan.
2. Buktikan kesiapan API, daftar endpoint per fitur, dan lingkungan staging.
3. Pilih XP atau PXP, lalu samakan tahapannya di abstrak, 1.7, 2.2, 2.11, dan 3.3.2.
4. Rancang UAT: responden, instrumen, ambang, dan jadwal.
5. Daftar user story dengan story point dan prioritas, serta batasi jenis izin yang ditangani.
6. Data dummy di staging, isi notifikasi tanpa data sensitif.
7. Sinkronkan dapus (14 kurang, 8 lebih), lalu rapikan penomoran dan sisa catatan pribadi.

---

# BAGIAN B — Pegangan penguji (tidak untuk diteruskan)

## Usulan pertanyaan saat sesi tanya jawab
1. Backend tidak termasuk lingkup. Lalu siapa yang menyimpan token FCM dan mengirim notifikasi saat status permohonan berubah?
2. Endpoint `/api/mobile/v1` itu sudah ada dan bisa dipakai sekarang, atau masih akan dibuat tim IT DPMPTSP? Ada dokumentasinya?
3. Anda pakai XP atau PXP? Kalau XP, bagaimana dengan *pair programming* kalau dikerjakan sendiri?
4. Formulir dinamis untuk 52 jenis izin: semuanya ditangani, atau beberapa saja? Kalau formulirnya diatur dari server, bagaimana aplikasi tahu bentuk isiannya?
5. UAT dilakukan oleh siapa, berapa orang, dan kapan diputuskan aplikasi diterima?
6. Pengujian memakai data siapa? Ada server staging, atau langsung ke produksi?
7. Kapasitas email 200 per hari: setelah ada aplikasi, apa yang terjadi pada pemohon yang tetap memakai website?

## Catatan untuk Bapak
- **Mirip dengan TA bimbingan Bapak, 10231008 (Daffa, SITASI Mobile)**: sama-sama aplikasi mobile pendamping sistem web, XP, dan push notification. Di kasus Daffa, notifikasinya dipindah ke job queue di backend, artinya backend ikut diubah. Pengalaman itu bisa jadi bahan pertanyaan nomor 1. Bentuknya berbeda (Daffa Prototipe, Abdul Proyek), jadi kewajiban TKT/HKI tidak berlaku di sini.
- **Bentuk Proyek masuk akal**: ada mitra eksternal (DPMPTSP), metodenya sudah dikenal, dan source code diserahkan ke mitra (batasan 6 dan 8). Logikanya sama dengan saran Bapak untuk 10231045 (Irfan). Syarat butir 4 (evaluasi) harus dipenuhi lewat UAT (poin A.4).
- **Pembimbing utama (Ibu Sri Rahayu Natasia) juga Koorprodi.** Ini tidak memengaruhi substansi, hanya informasi. Di TA Cintya beliau juga terlibat, sebagai pembimbing pendamping sekaligus narasumber.
- **Lampiran A dan B serta semua gambar** (diagram alir, arsitektur, use case, UI sementara, jadwal) tidak terbaca sebagai teks. Isi notulensi wawancara belum saya periksa, jadi klaim "200 vs 500 email per hari" belum bisa saya cocokkan ke notulensinya.
- **Perkiraan posisi di rubrik Sempro bentuk Proyek** (Lampiran 1, bagian 2.A), hanya untuk aspek dokumen:
  - *Struktur dan Sistematika Penulisan*: **Cukup–Baik**. Latar belakang dan masalah bagus, tetapi metodologi tidak konsisten (tiga versi tahapan, UAT tidak dirancang).
  - *Kepatuhan Format dan Tata Tulis*: **Cukup**. Dapus tidak sinkron (14 kurang, 8 lebih), rujukan silang banyak yang salah, dan ada sisa catatan pribadi di teks.
  - *Rumusan Masalah & Relevansi*: **Baik**. Masalahnya nyata dan terukur dari mitra.
  - *Relevansi Metode dengan Masalah*: **Cukup–Baik**. Flutter dan FCM tepat untuk masalahnya, tetapi ketergantungan pada backend yang "di luar lingkup" membuat rencana belum bisa dipastikan berjalan.
- **Rekomendasi hasil:** Diterima dengan revisi. Topiknya sesuai bidang SI dan mitranya kuat. Poin A.1 dan A.2 sebaiknya dipastikan beres sebelum mulai iterasi, karena keduanya menentukan apakah proyek ini bisa selesai.
