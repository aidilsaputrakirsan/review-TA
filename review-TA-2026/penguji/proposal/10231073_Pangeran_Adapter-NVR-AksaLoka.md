# Catatan Penguji Seminar Proposal TA — 10231073

- **Nama:** Pangeran Borneo Silaen
- **NIM:** 10231073
- **Bentuk TA:** Prototipe (Bab 3 berjudul "Rancangan Prototipe")
- **Status:** Layak diseminarkan. Secara teknis ini proposal yang matang: masalahnya berasal dari eksplorasi nyata pada tiga unit NVR, konsep channel/profil media/URI stream dijelaskan tepat, dan rancangan pengujiannya sangat hati-hati (membedakan hasil fisik vs simulasi, pengambilan baru vs cache, respons perintah vs gerak motor yang benar-benar terjadi). Kelemahan utamanya ada tiga: **kewajiban bentuk Prototipe (TKT 5, HKI, evaluasi oleh mitra/pengguna) belum dibahas**, **banyak parameter pengujian yang sengaja belum dikunci**, dan **isu keamanan dan etika akses ke CCTV pemerintah**.

Nomor halaman di bawah mengikuti nomor yang tercetak di dokumen.

Dokumen ini dibagi dua:
- **Bagian A** berisi masukan untuk mahasiswa (boleh diteruskan setelah seminar).
- **Bagian B** berisi pegangan saya sebagai penguji, tidak untuk diteruskan.

---

# BAGIAN A — Masukan untuk mahasiswa

## Yang sudah baik
- Masalah berasal dari bukti, bukan asumsi. Vendor B tidak bisa diakses lewat ONVIF walaupun ONVIF sudah aktif, sehingga video diambil lewat RTSP dan PTZ lewat XML. Vendor C terbaca lewat ONVIF tetapi profilnya tidak menunjukkan sumber atau jenis stream (hal. 1, Lampiran 9).
- Pemahaman konsepnya tepat. Channel dibedakan dari profil media, dan profil media dibedakan dari profil ONVIF (Profile S/G/T). Klaim "mendukung ONVIF" juga tidak dianggap bukti kemampuan yang sama (hal. 2, 12–13).
- Fungsi dibagi menjadi inti, bersyarat, dan tambahan (Tabel 3.1, hal. 32). Keberhasilan integrasi dasar didefinisikan jelas: seluruh kasus inti lulus (hal. 50).
- Rancangan pengujian jujur. Hasil gagal tetap dicatat walaupun pengujian ulang berhasil, dan hasil tidak dipilih hanya dari pelaksanaan yang berhasil (hal. 49–50). Ada juga uji regresi dan uji "batas perubahan kode" untuk menguji klaim kemudahan menambah NVR baru (hal. 47).
- Nama vendor disamarkan, dan alamat internal tidak dicantumkan (hal. 31 dan 64).

---

## Perlu diperbaiki (substansi)

### 1. Kewajiban bentuk Prototipe belum dibahas
Kata **TKT** dan **HKI/hak cipta** tidak ditemukan di dokumen. Padahal Panduan TA 1.4.3 mensyaratkan prototipe:
- berada pada **TKT 5**. Tegaskan bahwa adapter diuji pada perangkat NVR nyata di lingkungan OIKN, dan jelaskan bagaimana itu memenuhi TKT 5,
- **wajib didaftarkan sebagai HKI**. Ini rumit di kasus ini, karena adapter adalah bagian dari AksaLoka milik OIKN. Bahas bersama pembimbing dan DKB: hak cipta atas apa (adapter saja? dokumentasi variasi integrasi?), atas nama siapa, dan apakah OIKN mengizinkan,
- memuat **pengujian atau evaluasi oleh mitra eksternal atau calon pengguna** (butir 4). Saat ini tinjauan pengguna hanya "apabila mereka bersedia berpartisipasi", dengan "Penilai dan jadwal belum ditetapkan" (hal. 50 dan 68). Untuk bentuk Prototipe, ini bukan opsional. Pastikan dari sekarang siapa penilainya (misalnya pengembang AksaLoka di DKB dan operator dari tim jaringan), bentuk evaluasinya, dan kriteria penerimaannya.

### 2. Parameter pengujian perlu dikunci sebelum Sempro berikutnya atau sebelum pengujian
Rancangan sengaja menunda beberapa keputusan, misalnya:
- "aturan untuk menyimpulkan hasil seluruh pelaksanaan … belum dikunci dalam rancangan ini" (hal. 49–50),
- "parameter pengujian yang belum ditetapkan harus dilengkapi sebelum pengujian dimulai" (hal. 36),
- periode pengamatan live video, jumlah pengulangan, dan unit final (hal. 31 dan 44).

Hati-hati ini bagus, tetapi penguji perlu melihat **nilai awalnya**. Tetapkan minimal:
- durasi pengamatan live video per profil,
- jumlah pengulangan per kasus dan aturan kesimpulannya (misalnya lulus jika semua pengulangan lulus),
- unit uji final beserta alasan pemilihannya terhadap matriks variasi.

### 3. Batas kontribusi penelitian vs pekerjaan yang sudah ada
Hal. 3 menyebut "VendorPolicy baru ditambahkan setelah kondisi awal tersebut, ketika penulis mencoba menambahkan dukungan untuk NVR dari vendor lain". Lampiran 9 juga mencatat PTZ Vendor B sudah berjalan lewat halaman AksaLoka (23 November 2026). Artinya sebagian implementasi sudah dikerjakan sebelum proposal. Jelaskan secara tegas, misalnya dengan tabel "kondisi awal → hasil eksplorasi pra-proposal → yang akan dikerjakan dalam TA", supaya penguji tahu kontribusi mana yang akan dinilai.

### 4. Keamanan dan etika akses ke CCTV pemerintah
Objeknya adalah NVR dan kamera di lingkungan OIKN. Tambahkan di batasan atau prosedur:
- **izin tertulis** dari pihak berwenang untuk akses dan pengujian, termasuk menggerakkan PTZ kamera operasional. Rencana di hal. 45 dan 64 sudah menyebut pendamping berwenang. Pastikan ini berlaku juga untuk percobaan yang sudah dilakukan,
- **penanganan kredensial**. Lampiran 3 dan 5 menunjukkan alamat IP dan kredensial ONVIF dikirim lewat WhatsApp (hal. 76 dan 81). Jelaskan bagaimana kredensial disimpan selama penelitian dan dihapus sesudahnya,
- **gambar dari kamera** di laporan. Dokumentasi 9.2 menampilkan cuplikan video kamera OIKN (hal. 86). Pastikan setiap gambar yang dimuat sudah diizinkan dan tidak memperlihatkan area sensitif.

### 5. Simulasi penambahan NVR baru perlu dirinci
Klaim manfaat utamanya adalah perubahan kode yang terbatas saat menambah NVR baru (hal. 7). Ini diuji lewat kasus simulasi S02 dengan "identitas perangkat simulasi dengan pola profil dan alamat RTSP" (hal. 46–47). Sebutkan:
- bagaimana pola simulasi itu dipilih supaya **realistis**, misalnya diturunkan dari perilaku nyata Vendor B atau C, bukan dirancang supaya cocok dengan adapter,
- daftar "bagian kode yang boleh diubah" (Gambar 3.5) dalam bentuk konkret (nama modul atau berkas), dan cara mengukurnya (misalnya diff berkas yang berubah).

---

## Sebaiknya diperbaiki
- **Keterbacaan.** Penulisannya sangat berhati-hati, sampai kalimat pembatas diulang di banyak tempat. Contohnya "hasil tersebut tidak otomatis berlaku pada perangkat lain, termasuk model lain dari produsen yang sama" muncul di abstrak, hal. 4, 6, 32, dan 50. Kumpulkan pembatasan generalisasi di subbab Batasan dan di prosedur analisis. Di bagian lain cukup merujuk ke sana. Abstraknya juga jadi sulit dipahami pembaca awam.
- **Jumlah unit uji kecil** (tiga unit, satu per vendor). Ini sudah diakui, tetapi jelaskan juga apa yang bisa disimpulkan dari tiga unit, misalnya "adapter dapat menangani tiga pola variasi X, Y, Z", dan jangan menyebut keberhasilan per vendor.
- **Penelitian terdahulu** (Tabel 2.1) sebagian besar dari IoT dan industri (OPC UA, FIWARE, SIoT). Ini sudah diakui berbeda objek. Kalau ada, tambahkan rujukan tentang integrasi VMS multi-vendor atau ONVIF conformance di dunia industri, misalnya dokumentasi VMS open source, sebagai pembanding yang lebih dekat.

---

## Minor / kerapian
- **Halaman sampul masih template**: "Halaman Sampul [Disesuaikan dengan fakultas" (hal. 1 dokumen). Halaman berikutnya kosong.
- **Nama file** tidak memuat NIM (`Proposal_TA_Pangeran_Borneo_Silaen.pdf`). Sesuaikan dengan ketentuan unggah.
- **Kata pengantar** hanya berterima kasih kepada Dosen Pembimbing Utama. Dosen Pembimbing Pendamping (Ibu Rosa Eliviani, tercantum di abstrak) tidak disebut (hal. i).
- **Daftar isi** memakai nomor 1, 3, 5, 6 untuk halaman awal, sedangkan halaman tercetaknya i–vii. Selaraskan.
- **Lampiran 6** tidak mencantumkan tanggal (hal. 82).

---

## Ringkasan prioritas
1. TKT 5, rencana HKI (bersama OIKN), dan evaluasi oleh mitra/pengguna yang pasti (penilai, bentuk, kriteria).
2. Kunci nilai awal parameter pengujian: durasi, pengulangan, aturan kesimpulan, dan unit final.
3. Tabel batas kontribusi: kondisi awal, eksplorasi pra-proposal, dan pekerjaan TA.
4. Izin tertulis, penanganan kredensial, dan kebijakan gambar kamera.
5. Rincian simulasi NVR baru dan cara mengukur batas perubahan kode.
6. Rapikan keterbacaan, sampul, dan minor.

---

# BAGIAN B — Pegangan penguji (tidak untuk diteruskan)

## Usulan pertanyaan saat sesi tanya jawab
1. TA ini bentuk Prototipe. Di mana posisi TKT-nya, dan HKI apa yang akan didaftarkan, mengingat AksaLoka milik OIKN?
2. Kalau DKB tidak bersedia menilai, bagaimana syarat evaluasi oleh calon pengguna dipenuhi?
3. Bagian mana yang sudah Anda kerjakan sebelum proposal (VendorPolicy, PTZ Vendor B), dan apa yang baru akan dikerjakan?
4. Kasus simulasi S02: bagaimana menjamin pola simulasinya tidak "disesuaikan" agar adapter Anda lulus?
5. Bagaimana Anda tahu batas perubahan kode terpenuhi? Apa ukurannya?
6. Uji PTZ di kamera operasional: siapa yang memberi izin, dan apa yang terjadi kalau kamera tidak berhenti bergerak?
7. Kenapa tidak memakai SDK resmi vendor B untuk PTZ, dan malah memakai endpoint halaman web bawaan NVR?

## Catatan untuk Bapak
- **Kemungkinan temuan keamanan yang perlu disampaikan ke OIKN, bukan ke mahasiswa.** Lampiran 5 mencatat "unit Vendor A dan B dapat diakses dari luar kantor OIKN" (hal. 81). Kalau artinya NVR CCTV pemerintah bisa dijangkau dari internet tanpa VPN, itu risiko keamanan bagi mitra. Mungkin baik disampaikan secara informal ke tim jaringan OIKN (Bapak sudah menguji TA Yosan yang juga bermitra dengan Tim Jaringan OIKN). Kredensial yang dikirim lewat WhatsApp juga patut dicatat.
- **PTZ lewat endpoint web bawaan NVR** (hal. 1) adalah antarmuka yang tidak terdokumentasi resmi. Secara teknis sah untuk eksplorasi, tetapi rentan berubah saat firmware diperbarui. Ini juga penting untuk klaim "dapat dipelihara" (pertanyaan 7).
- **Kualitas berpikirnya tinggi.** Ketelitian dalam membedakan jenis bukti (fisik/simulasi, cache/baru, respons/gerak nyata) jarang ada di proposal S1. Kelemahannya lebih ke administrasi bentuk Prototipe dan keterbacaan, bukan substansi teknis.
- **Hubungan dengan TA lain:** Yosan (10231091) juga bermitra dengan Tim Jaringan OIKN. Pangeran mengucapkan terima kasih ke Tim Jaringan PED dan Tim Aplikasi DKB. Topiknya berbeda dan tidak tumpang tindih.
- **Belum saya periksa**: semua gambar (arsitektur, alur, rancangan tampilan), isi tangkapan layar WhatsApp di lampiran, dan Tabel 2.1 secara rinci. Daftar pustaka saya cek secara otomatis dan tidak ditemukan sitasi yang hilang dari dapus, tetapi format entrinya belum saya periksa satu per satu.
- **Perkiraan posisi di rubrik Sempro bentuk Prototipe** (Lampiran 1, bagian 3.A). Kriteria rinci rubrik Prototipe belum saya baca ulang, jadi ini perkiraan umum untuk aspek dokumen:
  - *Sistematika dan penulisan*: **Baik**. Strukturnya sangat runtut, tetapi pengulangannya berlebihan dan sampulnya masih template.
  - *Rumusan masalah & relevansi*: **Baik hingga Sangat Baik**. Didukung bukti eksplorasi yang nyata.
  - *Relevansi metode*: **Baik hingga Sangat Baik**. Rancangan validasinya sangat kuat, tetapi beberapa parameter belum dikunci.
  - *Kewajiban bentuk Prototipe*: **Kurang**. TKT, HKI, dan evaluasi pengguna yang pasti belum ada. Bagian ini yang paling menurunkan nilai.
- **Rekomendasi hasil:** Diterima dengan revisi. Poin A.1 (kewajiban Prototipe) dan A.4 (izin dan keamanan) perlu dipastikan sebelum pengujian fisik dimulai.
