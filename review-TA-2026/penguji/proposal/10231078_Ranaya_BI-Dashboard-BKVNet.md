# Catatan Penguji Seminar Proposal TA — 10231078

- **Nama:** Ranaya Chintya Mahitsa
- **NIM:** 10231078
- **Bentuk TA:** Skripsi
- **Status:** Layak diseminarkan. Ini proposal yang paling rapi argumennya di antara yang saya uji: masalah data dibuktikan dengan pemeriksaan berkas sampel, angka konkret disajikan, celah penelitian terdahulu dipetakan satu per satu, dan pemilihan SUS dibandingkan dengan DATUS. Isu utamanya ada tiga. Pertama, **kesesuaian dengan bentuk Skripsi**, karena isinya lebih dekat ke Proyek. Kedua, **definisi indikator dan aturan transformasi** yang belum ada. Ketiga, **evaluasi dengan responden yang sangat sedikit**.

Nomor halaman di bawah mengikuti nomor yang tercetak di dokumen.

Dokumen ini dibagi dua:
- **Bagian A** berisi masukan untuk mahasiswa (boleh diteruskan setelah seminar).
- **Bagian B** berisi pegangan saya sebagai penguji, tidak untuk diteruskan.

---

# BAGIAN A — Masukan untuk mahasiswa

## Yang sudah baik
- Masalah data dibuktikan langsung dari berkas: satu lembar kerja berisi beberapa tabel, nama kolom berbeda antarberkas, tanggal tersimpan sebagai teks, dan alasan berhenti ditulis bebas (hal. 2).
- Ada angka konkret dari data sampel: 120 registrasi Februari–Mei, 96 memilih paket 15 Mbps, 30 dari 67 pelanggan belum bayar tidak bisa dihubungi, dan rincian alasan pengembalian perangkat (hal. 3).
- Celah penelitian dipetakan dengan jujur dan spesifik, mencakup siapa yang tidak menjalankan *deployment*, siapa yang tidak merinci ETL, dan siapa yang pengujinya terbatas (hal. 6–7, 31–32).
- Pemilihan SUS diberi alasan lewat perbandingan dengan DATUS, dan keterbatasan sampel kecil sudah diakui dengan rujukan Clark dkk. (2021) (hal. 24–25).
- Batasan melindungi data pribadi pelanggan: dashboard tidak menampilkan nomor telepon dan alamat lengkap (hal. 10).

---

## Perlu diperbaiki (substansi)

### 1. Definisikan indikator (KPI) secara operasional
Indikator yang akan ditampilkan baru disebut namanya: pemasangan baru, paket, metode pembayaran, pelanggan belum bayar, dan alasan berhenti (hal. 9 dan 36–38). Untuk ISP berlangganan, yang paling dibutuhkan manajemen adalah **churn**, tetapi tidak ada rumusnya. Tambahkan tabel definisi indikator yang memuat nama, rumus, sumber kolom, periode, dan pengguna (admin atau asisten direktur). Contoh:
- jumlah pelanggan aktif per akhir bulan,
- pemasangan baru per bulan,
- pelanggan berhenti per bulan dan **churn rate** (berhenti ÷ aktif awal bulan),
- *net growth* (baru − berhenti).

Tabel ini juga menjadi acuan untuk validasi data (poin 3) dan uji fungsional (poin 4).

### 2. Cek konsistensi data sampel di latar belakang
Di hal. 2–3 tertulis pelanggan naik dari **814 (Februari) menjadi 874 (Mei)**, atau bertambah 60. Pada periode yang sama ada **120 registrasi baru** (12 + 33 + 43 + 32). Artinya sekitar 60 pelanggan berhenti dalam Februari–Mei, padahal yang tercatat mengembalikan perangkat hanya **32 orang** (dan itu pun periodenya tidak disebut). Kemungkinannya:
- sebagian pelanggan berhenti tanpa tercatat di berkas pengembalian alat,
- definisi "jumlah pelanggan" berbeda (misalnya termasuk yang belum bayar), atau
- periodenya tidak sama.

Selisih ini justru temuan kualitas data yang bagus untuk tahap *business analysis*. Jelaskan, jangan dibiarkan, karena penguji lain juga bisa menghitungnya.

Selain itu, perjelas **pemetaan tabel ke berkas**. Hal. 2 menyebut satu lembar kerja memuat tiga tabel (belum bayar, pengembalian alat, pemasangan baru), sedangkan bagian lain menyebut dua berkas (registrasi dan berhenti berlangganan). Tabel mana ada di berkas mana?

### 3. Aturan transformasi dan validasi data belum dirancang
Prosedur *construction* (hal. 38) baru menyebut aktivitas umum: memilih atribut, menangani data kosong dan duplikat, serta menyeragamkan format. Yang perlu ditambahkan:
- **Skema kategori alasan berhenti.** Teksnya bebas dan ejaannya beragam, jadi tentukan daftar kategori (misalnya gangguan/lambat, tidak terpakai, pindah, beralih provider, ekonomi, lainnya), aturan pemetaannya, dan siapa yang memvalidasi pemetaan itu bersama admin. Kategorisasi ini yang menentukan grafik "alasan berhenti" bisa dipercaya atau tidak.
- **Kunci penghubung (key)** antara data registrasi dan data berhenti. Apa yang dipakai sebagai identitas pelanggan kalau nama kolomnya berbeda? Bagaimana menangani pelanggan yang namanya sama?
- **Cara validasi data** (hal. 39): sebutkan metodenya, misalnya rekonsiliasi jumlah per bulan per indikator antara berkas sumber, tabel fakta, dan dashboard, dengan target selisih 0.
- **Rancangan awal model dimensional**: tabel fakta (registrasi? berhenti? tagihan?), dimensi (waktu, paket, metode bayar, wilayah, alasan), dan *grain* setiap fakta. Tidak perlu final, tetapi arahnya perlu terlihat sejak proposal.

### 4. Uji fungsional dan evaluasi pengguna
- **Uji fungsional** disebut (hal. 39) tetapi belum ada metodenya. Susun daftar skenario per indikator dan filter, misalnya "filter Maret → pemasangan baru = 33". Angka acuannya diambil dari hasil rekonsiliasi di poin 3.
- **SUS dengan responden sangat sedikit.** Penggunanya adalah bagian administrasi dan asisten direktur (hal. 25), yang kemungkinan hanya dua sampai tiga orang. Sebutkan jumlah pastinya. Dengan n sekecil itu, skor SUS hampir tidak bermakna sebagai ukuran, walaupun keterbatasannya sudah diakui. Pertimbangkan menambah **evaluasi berbasis tugas**, yaitu pengguna diminta menjawab pertanyaan bisnis memakai dashboard (contoh: "alasan berhenti terbanyak bulan April?") dan dicatat ketepatan serta waktunya. Bandingkan dengan cara lama memakai Excel. Hasil ini lebih kuat untuk klaim "keputusan lebih cepat" (hal. 8).
- Wawancara singkat disebut di hal. 25 tetapi tidak muncul di prosedur *deployment* (hal. 39). Samakan.

### 5. Infrastruktur dan serah terima
- **DBMS untuk data warehouse belum disebut.** MySQL? PostgreSQL? Di laptop siapa atau di server mana?
- **Lisensi Power BI.** Power BI Desktop gratis, tetapi berbagi dashboard lewat Power BI Service umumnya butuh lisensi Pro. Jelaskan bentuk serah terimanya: file .pbix, publish ke web, atau lewat akun perusahaan.
- **ETL yang "dapat dijalankan ulang"** (hal. 7 dan 9) hanya bisa terwujud kalau format Excel bulan berikutnya stabil. Padahal masalah utamanya justru format yang tidak seragam, dan batasan 2 menyatakan cara pencatatan tidak diubah (hal. 10). Jelaskan bagaimana ETL menangani perubahan format, misalnya dengan pemeriksaan struktur sebelum dimuat, atau usulan template input sederhana untuk admin.

### 6. Pemilihan alat perlu diputuskan di tahap Planning, dengan alasan
Pentaho dan Power BI sudah ditetapkan sejak latar belakang (hal. 5), terutama karena dipakai penelitian terdahulu. Padahal tahap *Planning* di BI Roadmap justru berisi penilaian infrastruktur yang tersedia di organisasi (hal. 19–20). Di proposal, penilaian itu belum ada. Hal ini penting karena:
- Power BI Desktop gratis tetapi hanya jalan di Windows. Berbagi dashboard secara privat lewat Power BI Service membutuhkan lisensi Pro per pengguna. Satu-satunya cara berbagi yang gratis (*Publish to Web*) membuat dashboard bisa diakses publik, jadi tidak cocok untuk data pelanggan.
- Ada alternatif yang mungkin lebih sesuai dengan kondisi mitra, misalnya:
  - **Google Sheets + Apps Script + Looker Studio**: gratis, berbasis browser, bisa dibagikan privat ke akun tertentu, dan ETL bisa dijalankan terjadwal,
  - **Metabase/Superset** di server sendiri, karena perusahaan punya bagian IT dan NOC,
  - **Excel dengan Power Query/Power Pivot**, alat yang sudah dipakai admin.

Seperti perbandingan SUS vs DATUS di subbab 2.11, susun **tabel perbandingan alat** dengan kriteria:
- biaya lisensi dan cara berbagi ke asisten direktur,
- ekosistem yang sudah dipakai mitra (Microsoft 365 atau Google Workspace),
- kemampuan ETL dijalankan ulang oleh admin tanpa bantuan peneliti setelah serah terima,
- keamanan data pelanggan (akses privat),
- kemudahan dirawat oleh pengguna non-IT.

Kalau hasilnya tetap Pentaho dan Power BI, keputusan itu jadi kuat dan bisa dipertanggungjawabkan. Judul tidak perlu diubah, karena judul tidak menyebut nama alat.

---

## Sebaiknya diperbaiki
- **Alasan memakai data warehouse dan Pentaho untuk data sekecil ini.** Datanya sekitar 874 pelanggan dan ratusan baris per tahun, dan Power BI sendiri punya Power Query untuk pembersihan (hal. 23). Penguji kemungkinan bertanya "kenapa tidak langsung Power Query?". Siapkan argumennya, misalnya pemisahan proses ETL dari tampilan, histori yang tersimpan, atau kesiapan menambah sumber data lain.
- **Garis besar penelitian (hal. 33) melewatkan tahap *design*.** Urutannya ditulis justification → planning → business analysis → construction → deployment. Padahal di 3.3.2.4 tahap design ada.
- **Filter "bulan dan hari"** (abstrak, hal. 5 dan 7) vs **"bulan dan tanggal"** (hal. 38–39). Samakan istilahnya.
- **Definisi "data" dirujuk ke Hatigoran dkk. (2024)** (hal. 15), yang membahas aplikasi uji kadar air berbasis Android. Ganti dengan rujukan buku sistem informasi atau data warehouse.
- **Struktur organisasi** (hal. 14) menyebut bagian keuangan "terhubung dengan NOC". Kalimatnya kurang jelas. Cek ulang ke gambar.

---

## Minor / kerapian
- **Lembar Persetujuan** (hal. i): hapus saja, sudah ada di SITASI.
- **Kata pengantar** campur "penulis" dan "kami", dan menyebut "Laporan proposal" (hal. ii). Cukup "proposal tugas akhir" dengan "penulis".
- **Judul abstrak berbahasa Inggris** tertulis "PT BKV NET BALIKPAPAN", bukan "PT BKV Net Telemedia" (hal. iv).
- **Kalimat berulang**: angka 229,43 juta jiwa / 80,66% ditulis dua kali berturut-turut (hal. 1).
- **Tabel penelitian terdahulu** (hal. 27–31): kolom permasalahan Apriliandi & Fatoni dan Hasan & Sudaryana terpotong ("dengan data …"). Kolom permasalahan Maulana dkk. (no. 8) berisi "Dengan data penelitian dan luarannya", hasil salin dari baris Hasan. Ada juga "gateaway" dan "tahp".
- **Ejaan**: "Data penerapannya" (seharusnya "Dalam penerapannya", hal. 16), "penyisukan" (hal. 21), "berik ut" (hal. 35).
- **Gaya sitasi** campur "et al." dan "dkk." (contoh: "Hanifah dkk., 2022" di hal. 16). Pilih satu.
- **Daftar isi**: nomor halaman Lampiran A tertulis "2" (hal. vi). Nomor halaman lampiran A-2 muncul dua kali.
- **Gambar logo** Pentaho dan Power BI (Gambar 2.4 dan 2.5) tidak menambah isi. Pertimbangkan dihapus.
- **Daftar pustaka** (hal. 42–45):
  - Hitachi Vantara (n.d.) disitasi di hal. 22 tetapi tidak ada di dapus.
  - Sinambela dkk. (2024) ada di dapus tetapi tidak pernah disitasi.
  - Entri Apriliandi (2022) tidak mencantumkan Fatoni sebagai penulis kedua.
  - Halaman Microsoft tertulis dengan penulis "JulCsc". Ganti dengan "Microsoft".
  - Entri Al Hakim & Trisnawarman dan Nur Fauziah dkk. ditulis dengan nama lengkap tanpa format APA. Di teks, rujukannya "Fauziah et al." sementara di dapus "Nur Fauziah, M.". Samakan.
- **Lampiran A** (notulensi wawancara) tidak berisi teks yang terbaca, kemungkinan berupa gambar. Sebaiknya ditulis sebagai teks.

---

## Ringkasan prioritas
1. Tabel definisi indikator, termasuk churn rate dan net growth.
2. Jelaskan selisih 814→874 vs 120 baru vs 32 pengembalian, dan pemetaan tabel ke berkas.
3. Skema kategori alasan berhenti, kunci penghubung, metode rekonsiliasi, dan rancangan awal model dimensional.
4. Skenario uji fungsional, jumlah responden, dan evaluasi berbasis tugas sebagai pelengkap SUS.
5. DBMS, bentuk serah terima Power BI, dan penanganan perubahan format Excel.
6. Tabel perbandingan alat di tahap Planning, sesuai ekosistem dan anggaran mitra.
7. Rapikan minor dan dapus.

---

# BAGIAN B — Pegangan penguji (tidak untuk diteruskan)

## Usulan pertanyaan saat sesi tanya jawab
1. Pelanggan bertambah 60 dalam Februari–Mei, tapi ada 120 registrasi baru. Ke mana 60 lainnya, padahal yang mengembalikan perangkat cuma 32?
2. Bagaimana Anda mengelompokkan alasan berhenti yang ditulis bebas? Siapa yang memastikan pengelompokannya benar?
3. Data ini kecil. Kenapa perlu data warehouse dan Pentaho, tidak langsung Power Query di Power BI?
4. Kalau bulan depan admin mengubah susunan kolom Excel-nya, apa yang terjadi dengan ETL Anda?
5. SUS akan diisi oleh berapa orang? Apa arti skor SUS dari dua orang?
6. Dashboard akan diakses manajemen dengan cara apa: file, web, atau akun Power BI perusahaan?
7. Apa kontribusi ilmiah penelitian ini sebagai Skripsi, di luar menjalankan enam tahap BI Roadmap secara lengkap?
8. PT BKV memakai Microsoft 365 atau Google Workspace? Apakah perusahaan bersedia membeli lisensi Power BI Pro? Kalau tidak, kenapa Power BI tetap dipilih dibanding Looker Studio atau Excel?

## Catatan untuk Bapak
- **Kesesuaian bentuk Skripsi perlu dicermati.** Panduan 1.4.4 membedakan Skripsi ("eksplorasi teori, atau pengembangan metode baru", pendekatan "eksperimen, simulasi, atau studi literatur mendalam") dari Proyek ("penyelesaian masalah praktis melalui perancangan solusi berbasis metode yang sudah dikenal", "desain, implementasi, dan evaluasi di dunia nyata"). Proposal ini membangun dashboard dengan metode yang sudah dikenal untuk mitra industri, jadi karakternya Proyek. Klaim kebaruannya (hal. 32) adalah: jenis datanya pelanggan ISP, enam tahap dijalankan lengkap, dan evaluasi oleh dua tingkat pengguna. Ini lebih ke kelengkapan pelaksanaan daripada kontribusi keilmuan. Ada dua jalan:
  - (a) pindah ke **Proyek**, dan isinya hampir tidak perlu diubah, atau
  - (b) tetap Skripsi tetapi ditambah sudut penelitian yang bisa diuji, misalnya eksperimen evaluasi berbasis tugas yang membandingkan dashboard vs Excel (waktu dan ketepatan menjawab pertanyaan bisnis), atau kajian kualitas data yang terukur sebelum dan sesudah ETL.

  Keputusan ini sebaiknya dibicarakan dengan pembimbing (Pak Dwi Arief dan Ibu Vika). Sebagai penguji, cukup disampaikan sebagai rekomendasi.
- **Soal pemilihan alat (poin A.6):** sumber info lisensi saat review adalah [halaman harga Power BI](https://www.microsoft.com/en-us/power-platform/products/power-bi/pricing). Pro sekitar US$14 per pengguna per bulan, naik dari US$10 sejak April 2025, dan bisa berbeda per wilayah. Perbandingan dua stack, misalnya Power BI vs Looker Studio dengan uji berbasis tugas, bisa juga dijadikan sudut penelitian kalau tetap ingin bentuk Skripsi. Tapi bebannya jadi dua kali lipat, jadi pindah ke Proyek ditambah tabel pemilihan alat lebih realistis.
- **Standar kualitas penulisannya tinggi** dibanding proposal lain yang saya review. Argumen celah penelitiannya bahkan lebih rapi dari beberapa proposal bimbingan. Masukan di Bagian A sebagian besar soal ketajaman metode, bukan perbaikan mendasar.
- **Data pelanggan nyata** dipakai sebagai sampel (hal. 2–3, dalam bentuk agregat). Di laporan akhir, pastikan screenshot dashboard dan lampiran tidak menampilkan nama atau nomor pelanggan. Batasan 2 sudah mengarah ke sana.
- **Belum saya periksa**: Lampiran A (notulensi), diagram fishbone, diagram alir, gambar struktur organisasi, dan Gantt chart, karena semuanya berupa gambar.
- **Perkiraan posisi di rubrik Sempro bentuk Skripsi** (Lampiran 1, bagian 1.A), hanya untuk aspek dokumen. Kriteria rinci rubrik Skripsi belum saya baca ulang, jadi ini perkiraan umum:
  - *Struktur dan sistematika*: **Baik hingga Sangat Baik**. Latar belakang kuat dan logis, dan rumusan masalah sejalan dengan tujuan.
  - *Format dan tata tulis*: **Baik**. Salah ketiknya sedikit, dan dapus perlu dirapikan di beberapa entri.
  - *Rumusan masalah & relevansi*: **Baik**. Relevan dan didukung data. Urgensinya bisa lebih tajam kalau churn diangkat.
  - *Relevansi metode*: **Baik**. BI Roadmap tepat, tetapi aturan transformasi, KPI, dan evaluasi masih umum. Kalau dinilai sebagai Skripsi, sisi kontribusi ilmiahnya yang paling lemah.
- **Rekomendasi hasil:** Diterima dengan revisi, dengan catatan soal bentuk TA.
