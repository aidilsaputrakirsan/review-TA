# Catatan Penguji Seminar Proposal TA — 10231091

- **Nama:** Yosan Pratiwi
- **NIM:** 10231091
- **Bentuk TA:** Proyek (tertulis di sampul)
- **Status:** Layak diseminarkan. Metodenya sangat taat pedoman: PermenPANRB 19/2018 untuk peta proses bisnis dan Perka OIKN 2/2025 untuk SOP, dijembatani lewat peta lintas fungsi, dan setiap langkah merujuk formulir resmi OIKN. Masalah PED-A yang hanya formalitas juga diangkat dengan jujur. Kelemahan utamanya ada tiga: **lingkup yang sangat besar (30 rencana SOP)** dengan akses ke sumber informasi yang belum pasti, **belum ada kriteria mutu atau evaluasi** untuk menyatakan peta dan SOP "layak", dan **kerahasiaan informasi** jaringan pemerintah.

Nomor halaman di bawah mengikuti nomor yang tercetak di dokumen.

Dokumen ini dibagi dua:
- **Bagian A** berisi masukan untuk mahasiswa (boleh diteruskan setelah seminar).
- **Bagian B** berisi pegangan saya sebagai penguji, tidak untuk diteruskan.

---

# BAGIAN A — Masukan untuk mahasiswa

## Yang sudah baik
- Dasar masalahnya kuat dan berbasis regulasi. Perka OIKN 2/2025 mewajibkan SOP diturunkan dari peta proses bisnis, dan Renstra OIKN 2025–2029 sendiri mengakui proses bisnis dan SOP belum lengkap (hal. 10–11).
- Kritik terhadap PED-A jujur: dibuat "hanya sebagai pemenuhan formalitas organisasi … tanpa melakukan pemetaan langsung terhadap praktik kerja di lapangan" (hal. 11).
- Jembatan metode jelas. Peta lintas fungsi diturunkan langsung menjadi diagram alir SOP: lajur pelaksana menjadi kolom pelaksana, langkah kerja menjadi uraian aktivitas, dan masukan/keluaran menjadi mutu baku (hal. 52).
- Batasan proyek tegas soal kewenangan: pembahasan, pengesahan, penomoran, dan penerapan SOP adalah wewenang internal OIKN (hal. 14).
- Lampiran B mendokumentasikan diskusi dengan mitra sejak Juli 2026, termasuk temuan kesalahan penulisan di SE No. 011 (hal. 70).

---

## Perlu diperbaiki (substansi)

### 1. Lingkup 30 SOP terlalu besar dan belum diprioritaskan
Tabel 3.2 (hal. 56–59) berisi **30 rencana SOP**, dan **26 di antaranya tanpa dasar atau acuan dokumen** (kolom diisi "-"). Banyak yang sangat teknis, misalnya alokasi dan konflik IP address, konfigurasi router/firewall, respons insiden keamanan siber, QoS, dan *predictive maintenance*. Lampiran B juga mencatat:
- mitra memberi daftar SOP "secara bertahap, dengan arahan untuk memilih topik yang relatif lebih mudah dipelajari terlebih dahulu" (hal. 71),
- untuk empat SOP awal, "Belum tersedia dokumen acuan … seluruh aktivitas murni berdasarkan pengalaman kerja di lapangan" (hal. 71),
- metode mempelajari proses lapangan masih perlu diperjelas (hal. 71).

Yang perlu ditambahkan:
- **Target jumlah SOP yang dikembangkan penuh**, beserta alasannya. Pisahkan dua luaran Perka OIKN 2/2025: (1) seluruh kebutuhan, termasuk ke-30 rencana SOP, tetap dicatat dan diprioritaskan dalam dokumen penilaian kebutuhan, dan (2) hanya SOP dengan prioritas tertinggi yang dikembangkan sampai rancangan selesai dan direviu, sesuai waktu dan ketersediaan narasumber. SOP lainnya menjadi rekomendasi pengembangan berikutnya bagi Tim Jaringan.
- **Kriteria prioritas yang eksplisit** (urgensi, dasar regulasi, frekuensi aktivitas, risiko bila tidak ada SOP, ketersediaan narasumber), dihitung atau diberi skor, supaya pemilihan SOP bisa dipertanggungjawabkan.
- **Rencana akses informasi** untuk setiap SOP: siapa narasumbernya, apakah bisa observasi langsung, dan bagaimana kalau aktivitasnya jarang terjadi (misalnya SOP kebencanaan).

### 2. Pastikan yang dipetakan adalah praktik nyata, bukan rencana
Kritik terhadap PED-A adalah "tidak mencerminkan aktivitas nyata Tim Jaringan" (hal. 11). Tetapi beberapa kelompok aktivitas di Tabel 3.1 (hal. 54–55) terdengar seperti rencana strategis, belum praktik berjalan: konektivitas 5G untuk mencegah *blank spot*, integrasi sensor IoT ke Command Center, uji simulasi ketahanan bencana, dan *predictive maintenance*. Kalau aktivitas itu belum pernah dijalankan, SOP-nya akan dirancang dari nol (to-be), dan risikonya sama dengan PED-A, yaitu dokumen yang tidak organik.

Bedakan secara eksplisit di metode:
- **SOP untuk aktivitas yang sudah berjalan**: dipetakan dari praktik (as-is), lalu distandarkan.
- **SOP untuk aktivitas yang belum berjalan**: dirancang dari regulasi atau acuan teknis (to-be). Sebutkan acuannya, dan beri catatan bahwa SOP ini perlu diuji coba setelah ada pelaksanaan nyata.

### 3. Belum ada kriteria "layak" untuk peta dan SOP
Verifikasi dan reviu bersama Tim Jaringan (hal. 49 dan 52) dilakukan "hingga disepakati", tetapi tidak ada instrumen atau kriterianya. Padahal Panduan TA 1.4.2 butir 4 mensyaratkan bentuk Proyek memuat **evaluasi terhadap kelayakan atau efektivitas**. Batasan 6 juga mengecualikan pembahasan dan simulasi SOP (hal. 14), padahal menurut Perka OIKN 2/2025 justru di situlah SOP diuji (hal. 38). Usulan:
- Buat **lembar verifikasi peta proses bisnis** berbasis delapan prinsip PermenPANRB (definitif, urutan, pelanggan, nilai tambah, keterkaitan, fungsi silang, sederhana representatif, konsensus subjektif, hal. 29), diisi oleh process owner.
- Buat **lembar reviu SOP** berbasis delapan prinsip penyusunan SOP Perka OIKN 2/2025 (hal. 37) dan kelengkapan unsur identitas dan diagram alir (hal. 40–41).
- Pertimbangkan **simulasi atau *walkthrough*** sederhana untuk minimal satu atau dua SOP, yaitu menjalankan prosedur di atas kertas bersama pelaksana. Kalau tetap tidak dilakukan, jelaskan bagaimana validitas SOP dipastikan.

### 4. Revisi SOP perlu analisis kesenjangan yang terstruktur
Subbab 2.4.5 menjelaskan *gap analysis* (hal. 35), tetapi prosedur penilaian kebutuhan hanya menyebut SOP lama "dinilai kesesuaiannya dengan kondisi kerja aktual" (hal. 50). Untuk SOP berstatus revisi (no. 7 dan 8 di Tabel 3.2), tambahkan tabel perbandingan langkah per langkah: SOP lama vs praktik aktual vs ketentuan Perka. Ini juga yang membuktikan klaim "SOP yang ada belum sesuai praktik kerja nyata" di latar belakang.

### 5. Kerahasiaan informasi dan izin publikasi
Rencana SOP mencakup informasi yang sensitif bagi infrastruktur pemerintah: alokasi IP address publik, konfigurasi perangkat jaringan aktif, respons insiden keamanan siber, dan akses fisik ruang NOC (hal. 58–59). Laporan TA akan diunggah ke repositori. Tambahkan di batasan:
- izin tertulis dari OIKN untuk mempublikasikan isi peta dan SOP, atau
- ketentuan bahwa SOP yang sensitif hanya dilampirkan dalam bentuk ringkasan, atau diserahkan ke mitra tanpa dimuat lengkap di laporan publik.

Di sisi lain, Lampiran B menulis narasumber sebagai "Pekerja Tim Jaringan (Tanpa Spesifik)" (hal. 68–71), sedangkan Tabel 3.3 mencantumkan nama process owner (hal. 61). Pilih satu pendekatan secara konsisten. Minimal sebutkan jabatan atau peran narasumber supaya kredibilitas datanya jelas.

### 6. Bukti pengumpulan data dan jadwal
- Tiga dari empat diskusi di Lampiran B dilakukan lewat chat WhatsApp, dan yang tatap muka "tidak terdapat dokumentasi foto/video" (hal. 68). Untuk tahap pengembangan, rencanakan wawancara atau sesi curah pendapat yang terdokumentasi (notulen yang disetujui narasumber).
- Fase pertama disebut dilakukan "melalui observasi selama periode magang" (hal. 15). Kalau magangnya sudah selesai, jelaskan bagaimana akses ke Tim Jaringan dijaga sampai proyek selesai.
- Tabel 3.4 Rencana Jadwal (hal. 63) tidak berisi teks yang terbaca. Pastikan jadwalnya realistis terhadap jumlah SOP yang ditargetkan.

---

## Sebaiknya diperbaiki
- **Penelitian terdahulu** (hal. 21–27): tambahkan kolom "relevansi/perbedaan" seperti di sintesis hal. 26–27. Daraba dkk. (2023) tentang pelayanan publik digital dan Rakhman (2023) tentang SOP pengadaan relevansinya lemah. Pertimbangkan diganti dengan studi pemetaan proses atau SOP pada unit teknis TI/jaringan.
- **Acuan teknis untuk SOP jaringan.** Untuk SOP seperti change management, insiden keamanan, dan manajemen konfigurasi, pertimbangkan acuan praktik baik (misalnya ITIL atau pedoman BSSN) sebagai bahan identifikasi alternatif, karena dokumen internal belum ada.
- **Rumusan masalah 2** menyebut "SOP yang telah disusun namun perlu diperbaiki" (hal. 13), tetapi latar belakang tidak menyebut berapa SOP yang sudah ada. Sebutkan jumlah dan judulnya.

---

## Minor / kerapian
- **Daftar isi** (hal. 7): 2.5.2 di hal. 42, tetapi BAB 3 tertulis hal. 41, padahal aslinya hal. 44. Sinkronkan seluruh nomor halaman.
- **Halaman awal** (kata pengantar sampai daftar tabel) memakai angka Arab (2–9). Biasanya angka Romawi. Cek template.
- **Kata pengantar** campur "penulis" dan "saya" ("kedua adik saya", hal. 2).
- **Ejaan**: "PPerka OIKN" (hal. 51), "revisi kesesuai dengan" (hal. 52), "Operasinal" (judul dapus Al dkk.).
- **Rujukan regulasi tidak sinkron dengan dapus** (hal. 64–65):
  - Keputusan Kepala OIKN Nomor 51 dan 52 Tahun 2023 (hal. 11) tidak ada di dapus.
  - Struktur organisasi bersumber "Perka OIKN No. 11 Tahun 2025" (hal. 17), dan Tabel 3.2 juga merujuk Perka 11/2025 sebagai acuan SOP BTS/MUT (hal. 56–57). Padahal di dapus, Perka 11/2025 adalah **Rencana Strategis**. Pastikan nomornya benar.
  - Perka OIKN Nomor 10 Tahun 2024 (Tabel 3.2) tidak ada di dapus.
  - SE Kepala OIKN Nomor 014 Tahun 2023 "Cetak Biru Kota Cerdas Nusantara" (Tabel 3.2): di dapus tanpa nomor SE.
  - Dua entri "Otorita Ibu Kota Nusantara (2025)" dan beberapa "(2023)" perlu dibedakan dengan huruf (2025a, 2025b), karena di teks rujukannya ambigu (contoh hal. 11: Renstra dan Perka 2/2025 sama-sama "(Otorita Ibu Kota Nusantara, 2025)").
  - "Zakiah, Atrinawati and Wiranti, 2021a" (hal. 21) memakai huruf "a", padahal hanya ada satu entri 2021.
- **Lampiran A** (PED-A) tidak berisi teks yang terbaca. Pastikan gambarnya terbaca jelas saat dicetak.

---

## Ringkasan prioritas
1. Target SOP yang dikembangkan penuh (dengan alasan), seluruh kebutuhan tetap tercatat di penilaian kebutuhan, kriteria prioritas yang diskor, dan rencana akses narasumber per SOP.
2. Pisahkan SOP as-is (praktik berjalan) dan SOP to-be (aktivitas belum berjalan), lengkap dengan acuannya.
3. Lembar verifikasi peta (8 prinsip PermenPANRB) dan lembar reviu SOP (8 prinsip Perka OIKN), plus walkthrough minimal untuk sebagian SOP.
4. Tabel kesenjangan untuk SOP revisi.
5. Izin publikasi dan penanganan SOP sensitif, serta identitas narasumber yang konsisten.
6. Notulen terdokumentasi, kepastian akses setelah magang, dan jadwal yang terbaca.
7. Sinkronkan rujukan regulasi dengan dapus, lalu rapikan minor.

---

# BAGIAN B — Pegangan penguji (tidak untuk diteruskan)

## Usulan pertanyaan saat sesi tanya jawab
1. Dari 30 rencana SOP, berapa yang realistis Anda selesaikan sampai Februari/Maret? Bagaimana memilihnya?
2. Aktivitas seperti integrasi IoT ke Command Center atau predictive maintenance: sudah benar-benar dijalankan Tim Jaringan, atau masih rencana? Kalau belum, SOP-nya dipetakan dari mana?
3. Kapan Anda menyatakan sebuah SOP sudah "layak"? Apa ukurannya selain "disepakati"?
4. SOP alokasi IP publik atau respons insiden siber, apakah boleh dimuat lengkap di laporan TA yang dipublikasikan? Sudah ada izin dari OIKN?
5. Magang sudah selesai? Bagaimana Anda tetap bisa mewawancarai Tim Jaringan?
6. Apa bedanya penelitian ini dengan penelitian sejenis di Kelurahan Sepinggan atau Dispora Balikpapan, selain pedomannya Perka OIKN?

## Catatan untuk Bapak
- **Bentuk TA:** Bapak menyebut ini skripsi, tetapi sampulnya "PROPOSAL TUGAS AKHIR PROYEK" (hal. 1), dan isinya memang sesuai Proyek (luaran dokumen teknis untuk mitra eksternal, metode baku dari regulasi). Catatan ini saya susun sebagai **Proyek**. Kalau di SITASI terdaftar sebagai Skripsi, ada ketidaksesuaian yang perlu dikonfirmasi ke mahasiswa atau pembimbing.
- **Kedua pembimbingnya memang berpengalaman di topik ini.** Lima dari sepuluh penelitian terdahulu ditulis oleh Ibu Yuyun Tri Wiranti atau Ibu Dwi Nur Amalia (Zakiah dkk., Govery dkk., Cahyanti dkk., Abdullah dkk., Al dkk.). Metodenya jadi kuat, tetapi sudut kebaruan di luar "pedoman OIKN" perlu dipertajam (pertanyaan 6).
- **Isu kerahasiaan (poin A.5) menurut saya yang paling penting** dari sisi tanggung jawab institusi, terutama karena mitranya OIKN dan objeknya infrastruktur jaringan ibu kota.
- **Tidak ada lembar persetujuan** di dokumen. Ini sudah sesuai aturan, karena lembar tersebut ada di SITASI.
- **Belum saya periksa**: semua gambar (kerangka penelitian, struktur organisasi, contoh peta lintas fungsi, format SOP, diagram alir proyek, rancangan SOP), Tabel 3.4 Jadwal, dan Lampiran A PED-A, karena semuanya berupa gambar.
- **Perkiraan posisi di rubrik Sempro bentuk Proyek** (Lampiran 1, bagian 2.A), hanya untuk aspek dokumen:
  - *Struktur dan Sistematika Penulisan*: **Baik**. Latar belakang kuat dan metodologi sangat rinci. Kelemahannya, tahapan kerja kurang realistis untuk 30 SOP.
  - *Kepatuhan Format dan Tata Tulis*: **Baik**. Salah ketiknya sedikit, tetapi rujukan regulasi tidak sinkron dan nomor halaman di daftar isi salah.
  - *Rumusan Masalah & Relevansi*: **Baik hingga Sangat Baik**. Jelas, spesifik, dan urgensinya didukung regulasi serta Renstra.
  - *Relevansi Metode dengan Masalah*: **Baik**. Metodenya sangat sesuai, tetapi belum ada kriteria evaluasi hasil.
- **Rekomendasi hasil:** Diterima dengan revisi. Poin A.1 (lingkup) dan A.5 (kerahasiaan) sebaiknya dipastikan beres sebelum mulai pengembangan.
