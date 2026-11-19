# Catatan Penguji Seminar Proposal TA — 10231026

- **Nama:** Cintya Widhi Astuti
- **NIM:** 10231026
- **Bentuk TA:** Proyek
- **Status:** Layak diseminarkan. Topiknya relevan, persiapan lapangannya serius (3 wawancara, observasi, pemetaan 141 aksi dari 4 aktor), dan teknik black box-nya dipilih dengan alasan. Kelemahan utamanya ada di **acuan penilaian**: belum jelas dokumen mana yang jadi patokan "sesuai/tidak sesuai", dari mana hasil yang diharapkan diturunkan, dan bagaimana temuan dibedakan antara bug, keputusan desain, dan kendala lingkungan uji. Ini perlu dikunci sebelum masuk ke perancangan kasus uji.

Dokumen ini dibagi dua:
- **Bagian A** berisi masukan untuk mahasiswa (boleh diteruskan setelah seminar).
- **Bagian B** berisi pegangan saya sebagai penguji (pertanyaan dan catatan penilaian), tidak untuk diteruskan.

---

# BAGIAN A — Masukan untuk mahasiswa

## Yang sudah baik
- Masalahnya nyata dan ada buktinya: daftar ulang setelah ditolak harus diperbaiki lewat database, notifikasi tidak bisa diklik, dan NIM/password 1 karakter bisa dipakai (Lampiran B).
- Ada dua sisi evaluasi: fungsional (black box) dan kesesuaian dengan aturan KP. Sisi kedua inilah yang membuat TA ini lebih dari sekadar "uji black box biasa".
- Setiap teknik (EP, BVA, DTT, STT, EG) diberi contoh konkret di INTERSI, bukan cuma definisi.
- Tabel 3.1 memetakan fungsi per aktor dengan kode aksi. Ini fondasi yang bagus untuk penelusuran (traceability) kasus uji.
- Wawancara dengan pengembang, Koorprodi, dan PIC KP terdokumentasi rapi, lengkap dengan tanggal dan pokok bahasan.

---

## Perlu diperbaiki (substansi)

### 1. Tetapkan acuan kesesuaian secara tertulis dan berjenjang
Saat ini ada setidaknya empat sumber aturan yang berbeda:
- Panduan KP ITK 2025: revisi maksimal 3 minggu setelah seminar, terlambat dipotong maksimal 10%.
- Koorprodi (Wawancara 2): kekurangan dokumen bisa diselesaikan sekitar 2 minggu setelah seminar.
- PIC KP (Wawancara 3): laporan yang dikumpulkan sudah final dan sudah memuat revisi, jadi tidak ada tahap revisi tambahan.
- Panduan KP 2020 dan panduan khusus prodi (2024/2025) yang keberadaan dan status berlakunya masih "perlu dikonfirmasi".

Akibatnya, temuan yang dirujuk ke Lampiran D di Latar Belakang (hal. 4: INTERSI tidak punya batas waktu revisi dan potongan nilai) belum tentu ketidaksesuaian. Bisa jadi itu memang mengikuti kebijakan prodi yang sah. Yang perlu ditambahkan:
- **Daftar ketentuan acuan** dalam bentuk tabel: kode ketentuan, bunyi ketentuan, sumber (dokumen + pasal/halaman, atau notulen wawancara), dan modul INTERSI yang terkait.
- **Urutan prioritas sumber** kalau terjadi konflik, misalnya kebijakan prodi tertulis lebih dulu, baru Panduan ITK 2025, atau sebaliknya. Putuskan bersama pembimbing.
- Kebijakan prodi yang hanya disampaikan lisan sebaiknya dikonfirmasi tertulis (notulen yang disetujui narasumber atau dokumen resmi). Kalau tidak, hasil evaluasi kesesuaian mudah dipersoalkan.
- Kategori hasil yang lebih dari dua, misalnya: *sesuai*, *tidak sesuai*, *sesuai kebijakan prodi tapi berbeda dengan Panduan ITK*, *ketentuan belum diatur*.

### 2. Jelaskan dari mana hasil yang diharapkan diturunkan (test oracle)
Black box hanya sekuat acuan "hasil yang diharapkan"-nya. Bab 3 perlu menyebut sumbernya untuk setiap kasus uji: user story atau dokumentasi pengembang, panduan pengguna INTERSI (Ilham, 2026), Panduan KP, atau kebijakan prodi. Tambahkan kolom **Sumber Acuan** di Tabel 2.4 supaya setiap status *Failed* bisa dipertanggungjawabkan.

### 3. Tambahkan tahap validasi temuan
Beberapa "masalah" di latar belakang dan Lampiran B ternyata dijelaskan berbeda oleh pengembang:
- NIM tidak wajib karena sistem juga dipakai pembimbing lapangan dari mitra (keputusan desain, bukan bug). Namun, password 1 karakter yang bisa dipakai login tetap layak dicatat sebagai temuan.
- Lupa kata sandi gagal saat diuji di localhost. Pengembang menyarankan mencoba di sistem yang sudah di-deploy, tetapi di sana pun "belum memberikan hasil yang memastikan" fitur itu berjalan (Lampiran A, hal. 71). Jadi belum jelas apakah ini defect atau kendala konfigurasi email. Kasus seperti ini justru perlu diputuskan lewat tahap validasi.
- Pratinjau tanda tangan sebelum dikirim itu permintaan fitur baru, bukan kegagalan fungsi.

Karena itu, tambahkan langkah **konfirmasi temuan dengan pengembang** dan klasifikasikan setiap *Failed* menjadi: *defect*, *keputusan desain*, *kendala lingkungan*, atau *usulan peningkatan*. Tambahkan juga **tingkat keparahan** (misalnya kritis/tinggi/sedang/rendah). Dengan begitu rekomendasi di 3.3.5 bisa diurutkan prioritasnya, tidak cuma didaftar.

### 4. Perbaiki rumus dan kategori efektivitas
- **Tabel 2.6 bolong dan tumpang tindih**: tidak ada kategori untuk 56–59,99, dan nilai 40 masuk dua kategori. Cek ulang ke sumber aslinya.
- **Rumus 2.1**: label pembilang di rumus ("∑Pengujian Sistem") berbeda dengan keterangannya ("∑Pengujian Sesuai"). Judul subbab juga "Tiap Role", padahal rumusnya "Tiap Tabel". Pilih satu.
- **Rumus 2.2** merata-ratakan persentase antartabel tanpa bobot. Tabel dengan 3 kasus uji jadi sama beratnya dengan tabel dengan 40 kasus uji. Pertimbangkan *total passed / total kasus uji*, atau jelaskan kenapa rata-rata tak berbobot dipilih.
- **Istilahnya kurang tepat.** Persentase *passed* mengukur tingkat keberhasilan fungsi sistem, bukan efektivitas pengujian. Pengujian yang efektif justru yang menemukan banyak defect. Pertimbangkan istilah "tingkat keberhasilan fungsional", dan sajikan juga jumlah defect per modul dan per tingkat keparahan. Persentase saja mudah naik kalau kasus uji didominasi fungsi sederhana (login, lihat dashboard, lihat profil).

### 5. Cakupan uji belum lengkap dan belum terukur
- **Notifikasi dan lupa password belum jadi fungsi yang diuji di Tabel 3.1.** Notifikasi yang tidak mengarahkan ke halaman terkait disebut sebagai masalah di Abstrak (hal. v) dan Latar Belakang (hal. 3), serta dibuktikan di Lampiran B butir 3 (hal. 83). Tetapi di Tabel 3.1, notifikasi hanya muncul sebagai efek samping ACT-KPS-18 ("Publish dan notifikasi ke Dosen dan Mahasiswa", hal. 53), bukan sebagai fungsi tersendiri (melihat daftar notifikasi, klik notifikasi, tandai dibaca). Lupa kata sandi dibahas di hasil wawancara pengembang (Lampiran A, hal. 71) sebagai fitur yang belum berhasil dipakai, tetapi tidak ada di Tabel 3.1. Tambahkan keduanya sebagai fungsi yang diuji.
- **Pembimbing lapangan** disebut sebagai pengguna oleh pengembang, tetapi tidak ada di use case maupun Tabel 3.1. Jelaskan di batasan apakah aktor ini termasuk atau tidak.
- **Pemetaan teknik ke fitur belum ada.** Buat matriks: kode aksi × teknik (EP/BVA/DTT/STT/EG) yang dipakai. Sertakan juga **perkiraan jumlah kasus uji**. Dari 141 aksi, perlu ditunjukkan bahwa beban kerjanya realistis untuk satu orang sesuai jadwal.
- **Uji hak akses.** Judul dan tujuan menekankan pengujian "berdasarkan hak akses", dan pengembang menyebut Koorpro bersifat super admin yang wewenangnya beririsan dengan Tendik. Tambahkan skenario negatif, misalnya mahasiswa membuka URL halaman Koorpro/Tendik secara langsung, atau dosen membuka data mahasiswa yang bukan bimbingannya. Ini tetap uji fungsional, bukan pentest.
- **STT perlu transisi tidak sah**, bukan hanya alur normal. Contoh: mengubah logbook setelah disetujui, mendaftar seminar sebelum proposal disetujui, atau daftar ulang setelah ditolak (kasus Lampiran B).

### 6. Kunci versi dan lingkungan uji
- Batasan 1 menyebut "INTERSI versi 1 setelah pengembangan selesai Juli 2026", tetapi Koorprodi menyebut sistem masih tahap uji coba. Catat **versi yang diuji** (tag/commit repositori dan tanggal) supaya hasil tidak bergeser kalau pengembang memperbarui sistem di tengah penelitian.
- Jelaskan konfigurasi localhost: versi PHP, MySQL, dan web server, serta apakah sama dengan server produksi. Sebutkan juga cara menyiapkan **data uji** (seeder/data dummy, akun per aktor) dan konfigurasi email untuk menguji notifikasi email dan lupa password.
- Latar belakang mengutip bahwa pengujian "perlu dilakukan minimal dua kali" (Priyaungga dkk., 2020), tetapi prosedur hanya punya satu putaran. Tambahkan putaran uji ulang (misalnya untuk memastikan temuan konsisten), atau hapus klaim itu.

### 7. Kesesuaian dengan bentuk Proyek
Panduan TA 1.4.2 butir 6 mensyaratkan "keterlibatan industri atau masyarakat dan/atau kolaborasi dengan mitra eksternal program studi". Mitra di subbab 1.7 adalah Prodi SI sendiri. Diskusikan dengan pembimbing bagaimana butir ini dipenuhi atau dijustifikasi. Butir lain untuk bentuk Proyek (objek, metodologi, evaluasi, luaran dokumen rekomendasi) sudah terpenuhi.

---

## Sebaiknya diperbaiki
- **Penelitian terdahulu** (Tabel 2.2, hal. 16–19) berisi lima studi kasus. Empat memakai satu teknik dan satu (Ardilla dkk., 2024) memakai EP + BVA. Belum ada yang menggabungkan lima teknik atau mengevaluasi kesesuaian dengan regulasi. Tambahkan minimal satu rujukan standar untuk teknik desain uji dan klasifikasi defect, misalnya ISO/IEC/IEEE 29119-4 atau silabus ISTQB Foundation. Rujukan seperti ini juga memperkuat dasar penggunaan lima teknik sekaligus.
- **Contoh BVA (SKS ≥ 72)**: nilai 70 dan 71 sama-sama di bawah batas, jadi salah satunya tidak menambah informasi. Lebih penting lagi, jelaskan apakah SKS diisi sendiri oleh mahasiswa di form atau diambil dari data. Kalau diisi sendiri, itu sudah jadi catatan tersendiri.
- **Contoh DTT (status panduan Published/Draft)** baru satu kondisi dengan dua nilai, sehingga belum menunjukkan kekuatan tabel keputusan. Pilih contoh dengan kombinasi beberapa kondisi, misalnya syarat daftar seminar (logbook, proposal disetujui, laporan diunggah, periode dibuka).
- **Format kode kasus uji**: jelaskan aturannya (misalnya `TC-MHS-07-BVA-01`) dan hubungannya dengan kode aksi di Tabel 3.1.
- **Sub-bab 2.3 "Teknologi"** hanya berisi use case diagram. Ganti judulnya atau lengkapi dengan teknologi yang benar-benar dipakai.
- **Rujukan format dari TA alumni** (subbab 2.4.2) boleh saja, tetapi cantumkan sebagai rujukan resmi di dapus atau cukup sebut sebagai inspirasi format.

---

## Minor / kerapian
- **Kata pengantar** menyebut "menyelesaikan skripsi". Ini proposal TA bentuk Proyek. Ucapan syukur juga muncul dua kali (paragraf pembuka dan butir 1).
- **Pembuka Bab 1** masih kalimat template ("Pada pengantar bab ini merupakan deskripsi singkat ...").
- **Tujuan 3** terpotong di "versi" (nomor versinya hilang).
- **Judul 3.3.1** dobel: "... Kesesuaian dan Kesesuaian ...".
- **Teks Tabel 3.4** merujuk "tabel 3.x".
- **Nomor halaman**: halaman 16 muncul dua kali, lalu loncat ke 21. Daftar Pustaka dan Rencana Jadwal sama-sama tertulis hal. 68 di daftar isi.
- **Abstrak** "administrasi (KP)", kata "Kerja Praktik"-nya hilang. Abstract ditulis dalam bentuk lampau ("was conducted") padahal ini proposal.
- **Wawancara No. 2** tertulis "Rabu, 18 Oktober 2026", padahal 18 Oktober 2026 hari Minggu. Cek tanggalnya.
- **Ejaan** yang berulang: *mencangkup* (12 kali, seharusnya *mencakup*), *Penilitian* (judul 1.6 dan daftar isi), *Institu*, *terinplementasi*, *maksima*, *pendftaran*, *priode*, *utuma*, *peneusuran*, *Menghampus*, *Mengahapus*, *pertimabangan*, *Chorme*, *digunaan*.
- **Daftar pustaka**:
  - Disitasi tapi tidak ada di dapus: Dicky dkk. (2025) untuk Gambar 2.1, Shiroojuddin dkk. (2023) untuk Tabel 2.6, Septira (2025), dan Permendiktisaintek (2025).
  - "Gheffira (20219)", tahunnya salah ketik.
  - Hasanah & Untari (2020): judulnya "Buku Ajar Buku Ajar Buku Ajar".
  - Effendi dkk. (2023): judul artikel diisi nama jurnal. Swastyastu dkk. (2025): judul artikel tidak ada.
  - Gaya "et al." dan "dkk." campur. Pilih satu sesuai template.
- **Lampiran B**: pastikan screenshot tidak menampilkan data mahasiswa asli (nama, NIM, email). Kalau ada, sensor atau ganti dengan data dummy.

---

## Ringkasan prioritas
1. Tabel ketentuan acuan + urutan prioritas sumber + konfirmasi tertulis kebijakan prodi.
2. Sumber hasil yang diharapkan per kasus uji, serta tahap validasi dan klasifikasi temuan (jenis + tingkat keparahan).
3. Perbaiki rumus dan Tabel 2.6, lalu tambahkan metrik jumlah defect.
4. Lengkapi cakupan: notifikasi, lupa password, uji hak akses, transisi tidak sah, matriks teknik × fitur, dan perkiraan jumlah kasus uji.
5. Catat versi sistem dan konfigurasi lingkungan uji.
6. Diskusikan butir mitra eksternal (bentuk Proyek) dengan pembimbing.
7. Kerapian dan dapus.

---

# BAGIAN B — Pegangan penguji (tidak untuk diteruskan)

## Usulan pertanyaan saat sesi tanya jawab
1. Kalau Panduan KP ITK 2025 dan kebijakan prodi berbeda, misalnya soal batas revisi, mana yang Anda pakai sebagai patokan "sesuai"? Kenapa?
2. Untuk kasus NIM boleh kosong atau 1 digit: bagaimana Anda memutuskan itu bug atau keputusan desain?
3. Dari 141 aksi di Tabel 3.1, berapa kira-kira jumlah kasus uji yang akan dibuat? Teknik apa yang dipakai untuk fitur penentuan pembimbing (drag nama mahasiswa ke dosen)?
4. Kalau hasil akhirnya 95% passed, apa artinya bagi prodi? Apakah sistem otomatis dinilai baik walaupun 5% yang gagal itu ada di alur kritis, misalnya penilaian atau kelulusan?
5. Bagaimana Anda memastikan sistem di localhost (Laragon, Apache) berperilaku sama dengan yang dipakai di produksi? Fitur email dan notifikasi diuji dengan cara apa?
6. Kenapa Error Guessing dipakai, padahal sifatnya subjektif? Bagaimana membuatnya bisa direplikasi, misalnya dengan daftar kesalahan umum (checklist) yang ditetapkan di awal?
7. Bagaimana TA ini memenuhi syarat bentuk Proyek soal mitra eksternal (Panduan 1.4.2 butir 6)?
8. Apa beda kontribusi penelitian ini dengan pengujian black box dan UAT yang sudah dilakukan pengembang?

## Catatan untuk Bapak
- **INTERSI ada di VPS Bapak** (`project6/intersi`, PHP 8.2, Nginx). Subbab 1.7 menyebut sistem dijalankan dengan **Apache**, dan pengujian memakai Laragon (bawaannya Apache). Kalau di produksi memakai Nginx + PHP-FPM 8.2, perbedaan ini layak ditanyakan (pertanyaan 5), terutama untuk perilaku upload, redirect, dan email. Kalau Bapak terlibat dalam pengembangan atau deploy INTERSI, mungkin perlu disampaikan di awal seminar supaya posisi penguji tetap netral.
- **Pembimbing pendamping (Ibu Sri Rahayu Natasia) juga Koorprodi dan narasumber kebijakan prodi** (Wawancara 2). Tidak salah, tetapi ini menguatkan poin A.1: kebijakan prodi yang dijadikan patokan sebaiknya berbentuk dokumen tertulis, bukan hanya keterangan lisan dari pembimbing sendiri.
- **Lampiran B dan C** berisi screenshot sistem. Saya belum bisa memeriksa gambarnya (hanya teks yang terbaca). Tolong cek sekilas apakah ada data mahasiswa asli yang terlihat.
- **Perkiraan posisi di rubrik Sempro bentuk Proyek** (Lampiran 1, bagian 2.A), hanya untuk aspek dokumen. Aspek presentasi, komunikasi, dan pemahaman dinilai saat seminar.
  - *Struktur dan Sistematika Penulisan*: **Baik**. Latar belakang kuat dan tujuan sejalan dengan rumusan. Metodologi ada, tetapi acuan evaluasi dan oracle belum rinci.
  - *Kepatuhan Format dan Tata Tulis*: **Cukup–Baik**. Banyak salah ketik, nomor halaman kacau, dan ada sitasi yang tidak tercantum di dapus.
  - *Rumusan Masalah & Relevansi*: **Baik**. Jelas dan relevan, urgensinya didukung bukti observasi.
  - *Relevansi Metode dengan Masalah*: **Baik**. Black box cocok untuk masalahnya, tetapi metode evaluasi kesesuaian (rumusan masalah 2) belum punya instrumen yang jelas.
- **Rekomendasi hasil:** Diterima dengan revisi. Tidak ada alasan untuk "Tidak diterima" (topik sesuai bidang SI, kegiatan sesuai CPL).
