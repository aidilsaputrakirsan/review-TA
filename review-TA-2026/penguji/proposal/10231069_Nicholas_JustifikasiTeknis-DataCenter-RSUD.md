# Catatan Penguji Seminar Proposal TA — 10231069

- **Nama:** Nicholas Christian Samuel Manurung
- **NIM:** 10231069
- **Bentuk TA:** Proyek (tertulis di sampul, Bab 3 berjudul "Rancangan Proyek")
- **Status:** Layak diseminarkan dengan revisi sedang. Topiknya jelas dan bermanfaat bagi mitra, rujukan standarnya tepat (SNI 8799-1/2/3, ISO 31000) dan disitasi sampai tingkat subpasal dan tabel, dan sikapnya terhadap bukti sangat baik (ada status "belum dapat dinilai", bukan sertifikasi resmi). Kelemahan utamanya ada empat: **target Strata 3 (rencana mitra) belum ditulis eksplisit asal-usul dan buktinya, dan masa transisi ruang server eksisting belum direncanakan**, **kriteria evaluasi dan FGD belum operasional** (siapa menilai dan kapan dianggap lulus), **identitas mitra yang disamarkan justru dibuka** di bagian anggaran, dan **dokumen sangat berulang** (tujuh tahapan dijelaskan hampir sama di 2.4, 3.1, 3.2, dan 3.3).

Nomor halaman di bawah mengikuti nomor yang tercetak di dokumen.

Dokumen ini dibagi dua:
- **Bagian A** berisi masukan untuk mahasiswa (boleh diteruskan setelah seminar).
- **Bagian B** berisi pegangan saya sebagai penguji, tidak untuk diteruskan.

---

# BAGIAN A — Masukan untuk mahasiswa

## Yang sudah baik
- Rujukan standar sangat rinci dan tepat: SNI 8799-1:2023 subpasal 4.1–4.8 beserta nomor tabelnya (Tabel 9–11, 17–19), SNI 8799-2:2023 untuk konteks organisasi, risiko, dan PUE, dan SNI 8799-3:2019 untuk prinsip pemeriksaan berbasis bukti (hal. 23–26, 30).
- Sikap terhadap bukti sangat baik. Ada tiga status gap (sesuai, tidak sesuai, belum dapat dinilai), persyaratan "tidak berlaku" wajib diberi alasan, dan nilai risiko "tidak ditentukan tanpa bukti" (hal. 32–33). Batasan juga tegas bahwa ini kajian akademik, bukan sertifikasi (batasan 4 dan 9, hal. 9–10).
- Latar belakang sudah memakai data awal dari mitra: daya PLN 3.465 kVA, trafo 4.000 kVA, dua genset 1.500 kVA, ATS, UPS, AC konvensional, akses sidik jari, backup harian, server cadangan yang belum setara, dan prosedur pemulihan yang belum ada (hal. 4–6, 17–18).
- Artefak antara dirancang dengan jelas (Tabel 3.3, hal. 54–55): katalog layanan, matriks ketergantungan, matriks gap, daftar risiko, matriks alternatif, dan rencana bertahap. Setiap rekomendasi bisa ditelusuri ke bukti.
- Aspek keselamatan diperhatikan: pemeriksaan kelistrikan dan pendinginan hanya oleh atau didampingi tenaga kompeten (hal. 59).
- Ada anggaran rinci dan realistis untuk kunjungan lapangan (hal. 61–62).

---

## Perlu diperbaiki (substansi)

### 1. Target Strata 3 dari rencana mitra perlu ditulis eksplisit dan dibuktikan
Strata 3 disebut sebagai "persyaratan minimum yang dituju" sejak abstrak, tujuan 3, dan batasan 4, tetapi di naskah tidak dijelaskan dari mana target ini berasal. Menurut SNI 8799-1:2023 subpasal 4.1 yang Anda kutip sendiri, Strata 3 berarti **gedung khusus pusat data** dan **cadangan N+1** (hal. 5 dan 17), sedangkan kondisi sekarang adalah ruang server di lantai 4 gedung rumah sakit (hal. 6). Pembaca akan bertanya kenapa langsung Strata 3.

Target ini berasal dari rencana pengembangan RSUD, dan data kelistrikan "area pengembangan" beserta gambar MEP sudah Anda miliki (hal. 6). Maka:
- **tuliskan secara eksplisit** di latar belakang, batasan, dan 1.7 Mitra bahwa Strata 3 adalah target yang ditetapkan mitra, dan lampirkan buktinya (dokumen rencana pengembangan atau surat/pernyataan pihak berwenang, sejauh diizinkan). Dengan begitu, tugas dokumen justifikasi adalah **menjabarkan apa yang dibutuhkan untuk mencapai Strata 3**, bukan membuktikan bahwa Strata 3 perlu,
- **jelaskan lokasi fasilitasnya**: apakah pusat data baru direncanakan di area pengembangan tersebut (gedung khusus), dan bagaimana gambar MEP itu dipakai dalam analisis gap kelistrikan,
- **tetap kaitkan dengan kekritisan layanan** (hasil katalog layanan di tahap 2). Tujuannya bukan menggugurkan Strata 3, melainkan menunjukkan bahwa target mitra sejalan dengan kebutuhan layanan, misalnya layanan IGD dan RME yang berjalan 24 jam,
- **rencanakan masa transisi**: sampai fasilitas Strata 3 siap, ruang server lantai 4 tetap dipakai. Rekomendasi bertahap perlu memuat perbaikan jangka pendek untuk ruang server eksisting (misalnya pendinginan, UPS, prosedur pemulihan, dan cadangan di luar lokasi) sebelum migrasi.

Acuan definisi Strata wajib **SNI 8799-1:2023 subpasal 4.1**. Jangan dicampur dengan Tier TIA-942 atau Uptime Institute, karena itu skema klasifikasi yang berbeda.

### 2. Alternatif dan konteks kebijakan perlu dibahas singkat
RSUD adalah instansi pemerintah daerah, sehingga perencanaan pusat datanya terkait kebijakan SPBE dan pusat data pemerintah (daerah atau nasional). Di Bab 1 juga disebut kemungkinan layanan diselenggarakan "melalui penyedia eksternal atau komputasi awan" (hal. 3), tetapi ini tidak muncul di Bab 3. Walaupun target Strata 3 berasal dari mitra, dokumen *justifikasi* teknis tetap perlu menunjukkan bahwa opsi lain sudah dipertimbangkan. Tambahkan kajian singkat regulasi terkait penyelenggaraan pusat data instansi pemerintah dan penyimpanan data rekam medis elektronik. Masukkan juga opsi seperti pemanfaatan pusat data pemerintah atau cloud untuk sebagian layanan (misalnya pencadangan di luar lokasi atau pemulihan bencana) ke matriks alternatif (artefak 6), sebagai pelengkap, bukan pengganti, target Strata 3.

### 3. Kriteria evaluasi dan FGD belum operasional
Bentuk Proyek mensyaratkan evaluasi kelayakan (Panduan TA 1.4.2 butir 4). Tabel 3.2 (hal. 49–50) sudah berisi delapan aspek evaluasi, tetapi belum jelas:
- **siapa penilainya.** "Tenaga teknis yang kompeten" dan "peserta FGD" belum disebut, baik jabatan maupun jumlahnya (hal. 34, 57, 60). Sebutkan, misalnya kepala instalasi SIMRS, pengelola fasilitas/IPSRS, dan satu ahli pusat data eksternal,
- **bentuk penilaiannya.** Apakah lembar peninjauan berisi skala (misalnya 1–4 per aspek) atau checklist ya/tidak,
- **kapan dokumen dianggap layak**. Hal. 50 menyebut "memadai" dan "temuan penting telah ditindaklanjuti" tanpa ukuran. Tetapkan ambang, misalnya semua aspek minimal "sesuai" dan tidak ada temuan kritis terbuka,
- **instrumen FGD**: daftar pertanyaan, notulensi, dan bentuk persetujuan mitra.

### 4. Kriteria risiko dan metode proyeksi kapasitas perlu ditetapkan sekarang
- **Risiko.** Hal. 33 dan 47 menyebut skala kemungkinan dan dampak "ditetapkan berdasarkan kebutuhan organisasi". Untuk proposal, tampilkan rancangan awalnya: matriks (misalnya 5×5), definisi tiap tingkat kemungkinan dan dampak (dalam konteks rumah sakit, misalnya lamanya layanan IGD atau pendaftaran terganggu), dan aturan prioritas.
- **Kapasitas dan "berkelanjutan".** Pengembangan berkelanjutan dimaknai sebagai mempertimbangkan pertumbuhan kebutuhan (hal. 5, 17), tetapi tidak ada metode memperkirakan pertumbuhan. Tentukan horizon perencanaan (misalnya 5 atau 10 tahun), data yang dipakai (tren jumlah pasien, ukuran basis data, pertumbuhan penyimpanan PACS dan CCTV), dan asumsi pertumbuhannya. Tanpa ini, rekomendasi "jangka panjang" sulit diuji.

### 5. Rumusan masalah masih deskriptif dan prosedural
- RM 1 "Layanan TI apa saja yang beroperasi" hanya inventarisasi.
- RM 2 "Bagaimana justifikasi teknis ... disusun?" menanyakan prosedur pekerjaan, bukan masalah mitra.

Masalah sebenarnya sudah ada di latar belakang: belum ada evaluasi kesesuaian terhadap SNI 8799, prosedur pemulihan belum ada, server cadangan belum setara, dan pendinginan belum khusus pusat data (hal. 5–6, 17–18). Rumuskan RM dari situ, misalnya "Sejauh mana kondisi infrastruktur pusat data eksisting memenuhi persyaratan SNI 8799-1 untuk mendukung layanan kritis rumah sakit, dan pengembangan apa yang diprioritaskan?"

### 6. Lingkup terlalu lebar untuk dua minggu kunjungan
Lingkupnya mencakup semua layanan TI (termasuk Wi-Fi publik dan CCTV), semua subpasal 4.1–4.8, analisis risiko, alternatif, biaya, dan energi, sementara pengambilan data lapangan hanya sekitar dua minggu (hal. 61). Jadwal Tabel 3.6 juga hanya "Bulan 1–5" tanpa tanggal. Saran:
- tentukan kapan kunjungan dilakukan dan apa yang harus sudah selesai sebelum berangkat (daftar dokumen yang diminta, instrumen, jadwal wawancara),
- jelaskan cara pembahasan dan revisi bersama mitra setelah kembali ke Balikpapan (daring?), termasuk FGD,
- tetapkan prioritas: kelompok sistem mana yang wajib dinilai penuh dan mana yang cukup sejauh data tersedia.

### 7. Kerahasiaan mitra dan informasi keamanan
- Identitas mitra disamarkan sebagai "Kabupaten XYZ" (hal. 13), tetapi subbab Anggaran menulis **"RSUD Kabupaten XYZ yang berlokasi di Kabupaten Badung, Provinsi Bali"** (hal. 61). Dengan itu, rumah sakitnya mudah dikenali. Hapus nama kabupatennya, atau minta persetujuan mitra kalau memang boleh disebut.
- Dokumen memuat rincian yang sensitif secara keamanan: lokasi ruang server, jenis kontrol akses, jam backup, dan belum adanya prosedur pemulihan (hal. 6, 17–18). Kalau dikombinasikan dengan lokasi yang terbuka, ini bisa disalahgunakan. Sepakati dengan mitra apa yang boleh dimuat di dokumen publik (laporan TA di repositori) dan apa yang hanya ada di dokumen untuk mitra.
- Lampirkan surat izin atau persetujuan penelitian dari RSUD.

### 8. Kekuatan bukti dan batas verifikasi
Pengumpulan data hanya berupa dokumen, wawancara, dan observasi. Pengukuran disebut "apabila diperlukan" (hal. 31 dan 45). Untuk TA Proyek di prodi SI, ini masih wajar karena luarannya dokumen perencanaan, bukan audit. Tetapi ada dua risiko: banyak persyaratan akan berstatus "belum dapat dinilai" (misalnya runtime UPS dan kecukupan kapasitas pendingin), dan temuan yang hanya bersumber dari wawancara lemah sebagai dasar rekomendasi. Saran:
- **Sebut metodenya apa adanya**: "kajian kesenjangan berbasis dokumen, wawancara, dan observasi", bukan "audit" atau "evaluasi teknis". Di kesimpulan, gunakan bahasa "indikasi" atau "berdasarkan bukti yang tersedia", bukan "memenuhi".
- **Beri label tingkat bukti** pada setiap baris matriks gap, misalnya D = dokumen teknis (gambar MEP, spesifikasi, catatan perawatan), O = observasi langsung dengan foto, W = wawancara saja. Temuan yang hanya berlabel W diberi catatan "perlu verifikasi".
- **Lakukan pengecekan ringan yang aman** tanpa membuka panel atau menyentuh instalasi:
  - membaca nameplate (label spesifikasi) UPS, AC, dan genset untuk mengetahui kapasitas,
  - membaca layar UPS: beban (%) dan perkiraan runtime,
  - mencatat suhu ruang server dari alat pemantau yang ada selama beberapa hari,
  - mencocokkan jumlah rak, server, dan perangkat jaringan dengan inventaris,
  - checklist visual: jenis pemadam, pelabelan kabel, akses pintu, dan sensor air.
- **Tetapkan dari awal persyaratan yang akan dinilai.** Pilih persyaratan Strata yang realistis dapat diverifikasi dengan cara di atas. Sisanya dinyatakan di luar kemampuan verifikasi dan direkomendasikan untuk kajian ahli. Lebih baik sedikit persyaratan dinilai dengan jelas daripada banyak persyaratan yang separuhnya "belum dapat dinilai".
- **Pisahkan dua objek penilaian**: (a) ruang server eksisting di lantai 4, yang menurut definisi SNI berada di gedung berbagi fungsi sehingga gap-nya relevan dibandingkan dengan Strata 2 sebagai perbaikan masa transisi, dan (b) rencana fasilitas di area pengembangan, yang dinilai terhadap persyaratan Strata 3 berdasarkan gambar MEP dan dokumen rencana. Hasilnya langsung menjadi tahapan: kondisi sekarang → perbaikan transisi → fasilitas Strata 3 (poin 1).
- **Kompensasi ketiadaan pengukuran lewat validasi ahli** (lihat poin 3). Libatkan teknisi listrik rumah sakit (IPSRS) dan orang yang memahami pusat data pada tahap pembahasan dan FGD, untuk mengonfirmasi temuan yang tidak bisa diukur sendiri.

---

## Sebaiknya diperbaiki
- **Dokumen sangat berulang.** Tujuh tahapan diuraikan dengan isi hampir sama di 2.4.1–2.4.7, 3.1, 3.2, dan 3.3.1–3.3.7, lalu diringkas lagi di 3.4. Batasan "bukan implementasi fisik dan bukan sertifikasi" juga muncul di lebih dari lima tempat. Saran pembagian: Bab 2.4 menjelaskan **dasar metode** (justifikasi teknis, gap analysis, ISO 31000), sedangkan Bab 3.3 berisi **langkah operasional**: input, instrumen, pelaksana, output, dan kriteria selesai per tahap. Dokumen akan jauh lebih ringkas dan tajam.
- **Bukti wawancara awal tidak dilampirkan.** Banyak data latar belakang bersumber dari "wawancara awal" dan "dokumen teknis mitra" (hal. 2–6, 17), tetapi Lampiran kosong (hal. 71–72). Lampirkan notulensi wawancara (narasumber cukup jabatan), daftar dokumen yang sudah diterima, dan rancangan instrumen (matriks persyaratan, kerangka katalog layanan).
- **Penelitian terdahulu** hanya lima, dua di antaranya dari tim yang sama dan menjadi acuan utama. Tambahkan studi evaluasi pusat data rumah sakit atau instansi pemerintah yang memakai SNI 8799, supaya posisi kebaruan proyek ini lebih kuat.
- **Redesain sebagai luaran tambahan "apabila diperlukan"** (batasan 7, hal. 9). Tetapkan dari awal apakah akan ada, misalnya minimal satu diagram konsep arsitektur atau tata letak untuk alternatif terpilih, supaya penguji tahu luaran apa yang dinilai.
- **Kerangka Penelitian (1.6, hal. 12)** hanya berisi satu kalimat pengantar. Pastikan gambar atau Tabel 1.1-nya tampil dan diberi penjelasan.

---

## Minor / kerapian
- **Halaman awal tidak sinkron dengan daftar isi.** Daftar isi mencantumkan Pernyataan Orisinalitas, Persetujuan Publikasi, Lembar Persetujuan, Lembar Pengesahan, dan Daftar Notasi, tetapi halaman-halaman itu tidak ada di dokumen. Lembar persetujuan dan pengesahan tidak perlu dibuat (sudah ada di SITASI), jadi hapus dari daftar isi. Daftar Notasi juga dihapus kalau memang tidak ada.
- **Kata pengantar**: judul tertulis "SNI **87999**". Kalimat terakhir menyebut "laporan tugas akhir", padahal ini proposal. Gelar pembimbing utama berbeda dengan halaman lain ("S.Kom, M.Eng" vs "M.Eng."). Tanggalnya 1 Oktober 2026, sedangkan semua rujukan diakses 9 November 2026.
- **Penomoran tabel kacau**:
  - "Table 1.1" (bahasa Inggris), lalu langsung "Tabel 2.2" tanpa Tabel 2.1.
  - Tabel anggaran diberi judul "Tabel 3.5 Rencana Kebutuhan Alat Dan Perangkat", sama dengan judul Tabel 3.4.
  - Jadwal adalah Tabel 3.6, tetapi daftar tabel menyebutnya 3.5, dan teks di hal. 63 merujuk "Berdasarkan Tabel 3.5".
  - Tabel anggaran juga tidak ada di daftar tabel.
- **Nomor halaman** melompat dari 64 (jadwal) ke 68 (daftar pustaka).
- **Penomoran subbab** ditulis "2. 1.", "3. 1" dengan spasi. Rapikan.
- **Daftar pustaka:**
  - Sitasi "RSUD Kabupaten XYZ, t.t.-a/b/c" (hal. 1–2) tidak ada di daftar pustaka. Tambahkan dengan penyamaran yang konsisten.
  - Tully dkk. (2025) ada di daftar pustaka tetapi tidak disitasi di naskah. Sitasi atau hapus.
  - PT RST (2024) adalah dokumen internal yang tidak diterbitkan. Pastikan ada izin untuk merujuknya.
  - Cek ulang nomor dan tahun Permenkes tentang Rumah Sakit yang dirujuk (hal. 1 dan 15) terhadap JDIH Kemenkes.
  - Tautan pesta.bsn.go.id untuk SNI 8799 di daftar pustaka sudah tidak aktif (404, dicek 3 Desember 2026). Untuk standar, cukup tulis nomor, judul, penerbit, dan tahun. Kalau ingin mencantumkan tautan, gunakan catatan resmi di SISPK BSN (misalnya sispk.bsn.go.id/SNI/DetailSNI/14326 untuk SNI 8799-1:2023) setelah dipastikan dapat diakses.
- **Typo**: "infrastruktur yang tersedia.Berdasarkan" dan "...operasional rumah sakit.Keterangan" tanpa spasi (hal. 6), serta "rumah sakit.." dengan dua titik (hal. 18).

---

## Ringkasan prioritas
1. Tulis eksplisit bahwa Strata 3 adalah target mitra (dengan bukti), jelaskan lokasi fasilitasnya, kaitkan dengan kekritisan layanan, dan rencanakan masa transisi ruang server eksisting. Bahas singkat alternatif dan kebijakan pusat data pemerintah.
2. Kriteria evaluasi yang operasional: penilai, skala, ambang layak, dan instrumen FGD.
3. Kriteria risiko dan metode proyeksi kapasitas (horizon dan data).
4. Rumusan masalah yang berangkat dari masalah mitra.
5. Hapus identitas lokasi mitra, sepakati batas publikasi informasi keamanan, dan lampirkan izin.
6. Label tingkat bukti, pengecekan ringan di lapangan, daftar persyaratan yang akan dinilai, dan matriks gap terhadap Strata 2 dan 3.
7. Ringkas pengulangan Bab 2–3, lampirkan bukti wawancara dan instrumen, lalu rapikan minor.

---

# BAGIAN B — Pegangan penguji (tidak untuk diteruskan)

## Usulan pertanyaan saat sesi tanya jawab
1. Strata 3 adalah target RSUD. Dokumen apa yang menjadi bukti target itu, dan bisakah dilampirkan?
2. Strata 3 mensyaratkan gedung khusus. Apakah pusat data baru direncanakan di area pengembangan yang gambar MEP-nya Anda miliki? Sampai fasilitas itu siap, apa rekomendasi Anda untuk ruang server lantai 4?
3. RSUD instansi pemerintah daerah. Bagaimana posisi rekomendasi Anda terhadap kebijakan pusat data pemerintah (daerah/nasional)?
4. Siapa saja peserta FGD, dan kapan dokumen dinyatakan "layak final"?
5. Dengan dua minggu di lokasi, data apa yang wajib didapat? Kalau sebagian besar persyaratan berstatus "belum dapat dinilai", apa yang tersisa sebagai luaran?
6. Bagaimana Anda memproyeksikan kebutuhan kapasitas 5–10 tahun ke depan?
7. Apa yang membedakan proyek ini dari Prabowo dkk. (2025) selain objeknya rumah sakit?
8. Tanpa pengukuran, bagaimana Anda tahu UPS dan pendingin yang ada cukup? Temuan mana yang hanya bersumber dari wawancara?

## Catatan untuk Bapak
- **Kedekatan dengan riset pembimbing.** Acuan metode utama adalah Prabowo dkk. (2025) dan (2026), dengan pembimbing utama sebagai penulis pertama dan pembimbing pendamping sebagai rekan penulis. Rujukan contoh dokumen juga dokumen internal PT RST (2024) dari proyek Bank XYZ yang tampaknya berasal dari kegiatan yang sama. Tidak salah, tetapi wajar ditanyakan apa kontribusi mahasiswa di luar menerapkan template tim (pertanyaan 7). Penggunaan dokumen internal konsultan sebagai rujukan juga perlu izin.
- **Kecocokan dengan bidang SI.** Sebagian besar isinya infrastruktur fasilitas (kelistrikan, pendinginan, bangunan), yang dekat dengan Teknik Elektro. Penghubung ke SI adalah katalog layanan, pemetaan proses bisnis ke infrastruktur, dan analisis risiko layanan. Bagian ini perlu tetap menjadi tulang punggung, bukan hanya pengantar.
- **Kerahasiaan.** "Kabupaten Badung" di hal. 61 membuat penyamaran tidak berguna, dan dokumen memuat celah keamanan nyata (belum ada DRP, server cadangan belum setara). Sebaiknya diingatkan sebelum dokumen tersebar lebih luas.
- **Bentuk Proyek bisa dipertahankan.** Ada mitra eksternal, metode yang sudah dikenal, dan luaran diserahkan ke mitra. Syarat evaluasi (butir 4) dipenuhi lewat review dan FGD, asal poin A.3 dibereskan.
- **Pendanaan kunjungan** sekitar Rp11,3 juta ke Bali. Mungkin perlu dipastikan sumbernya dan bahwa pengumpulan data tetap bisa jalan kalau kunjungan tertunda.
- **Belum saya periksa**: isi Gambar 3.1 dan kerangka penelitian (1.6) karena berupa gambar, serta kebenaran isi nomor subpasal dan tabel SNI yang dikutip (saya tidak punya teks SNI-nya). Saya juga belum bisa memastikan Permenkes tentang Rumah Sakit tahun 2026 yang dirujuk. Kesesuaian sitasi dan daftar pustaka saya cek otomatis: ada tiga sitasi web RSUD yang hilang dari dapus dan satu entri (Tully) yang tidak disitasi.
- **Perkiraan posisi di rubrik Sempro bentuk Proyek** (Lampiran 1, bagian 2.A), hanya untuk aspek dokumen:
  - *Sistematika dan penulisan*: **Cukup hingga Baik**. Bahasanya rapi dan rujukannya presisi, tetapi pengulangannya berlebihan, daftar isi dan penomoran tabel kacau, dan lampiran kosong.
  - *Rumusan Masalah & Relevansi*: **Cukup hingga Baik**. Relevansinya kuat dan sudah ada data awal mitra, tetapi RM masih deskriptif dan prosedural.
  - *Relevansi metode*: **Baik**. Gap analysis berbasis bukti dan ISO 31000 tepat, tetapi kriteria risiko, kapasitas, dan evaluasi belum operasional, dan asal-usul target Strata 3 belum ditulis eksplisit. Karena target ini dari rencana mitra dan gambar MEP area pengembangan sudah ada, dasar Strata 3 sebenarnya kuat. Tinggal dituliskan dan dibuktikan.
- **Rekomendasi hasil:** Diterima dengan revisi. Poin A.1 (bukti target Strata 3 dari mitra dan rencana masa transisi) dan A.7 (kerahasiaan) sebaiknya dibereskan sebelum kunjungan lapangan, karena keduanya menentukan data apa yang perlu dikumpulkan dan apa yang boleh dipublikasikan.
