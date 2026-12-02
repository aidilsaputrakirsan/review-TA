# Catatan Penguji Seminar Proposal TA — 10231003

- **Nama:** Adam Ibnu Ramadhan
- **NIM:** 10231003
- **Bentuk TA:** Proyek (tertulis di sampul, Bab 3 berjudul "Rancangan Proyek")
- **Status:** Layak diseminarkan dengan revisi sedang. Mitranya jelas (KB-TK Permata Bunda, dengan KWPLH sebagai sumber materi), lingkupnya realistis untuk satu semester (3 level, 3 jenis minigame), dan batasan bahwa evaluasi tidak mengukur hasil belajar anak sudah ditulis tegas. Kelemahan utamanya ada tiga: **rancangan belum memperhitungkan bahwa pengguna utamanya anak 5–6 tahun yang sebagian besar belum lancar membaca** (narasi lewat dialog teks, tanpa rencana suara), **evaluasi hanya SUS oleh guru** tanpa jumlah responden, ambang, dan validasi materi, serta **aturan penilaian bintang dan skenario uji belum dirinci**.

Nomor halaman di bawah mengikuti nomor yang tercetak di dokumen.

Dokumen ini dibagi dua:
- **Bagian A** berisi masukan untuk mahasiswa (boleh diteruskan setelah seminar).
- **Bagian B** berisi pegangan saya sebagai penguji, tidak untuk diteruskan.

---

# BAGIAN A — Masukan untuk mahasiswa

## Yang sudah baik
- Masalah bersumber dari mitra: diskusi dengan sekolah menunjukkan Beruang Madu belum menjadi materi khusus, dan pengenalan hewan masih memakai buku dan alat peraga (hal. 2–3, 10). Lampiran wawancara kepala sekolah mendukung ini (hal. 57).
- Posisi game jelas dan jujur: media **pendamping** guru, bukan pengganti, dan evaluasi **tidak** mengklaim peningkatan hasil belajar (batasan 7, hal. 6; juga hal. 4 dan 44). Ini mencegah klaim berlebihan yang sering muncul di TA game edukasi.
- Lingkupnya terukur: 3 level, masing-masing satu materi dan satu jenis minigame (Tabel 3.1, hal. 42). Realistis untuk dikerjakan satu orang dalam jadwal Okt 2026–Mar 2027.
- Materi Beruang Madu di Bab 2 (karakteristik fisik, habitat, makanan, konservasi) sudah ditulis rapi dan dihubungkan ke rencana penyajiannya di game (hal. 14–17).
- Penelitian terdahulu dipilih relevan (satwa terancam punah, GDLC untuk anak usia dini, Godot untuk Android) dan ada tabel perbandingan (Tabel 2.1, hal. 27).
- Fishbone dipakai untuk memetakan penyebab, termasuk fasilitas TV layar sentuh di sekolah (hal. 9).

---

## Perlu diperbaiki (substansi)

### 1. Rancangan belum memperhitungkan kemampuan baca anak TK
Narasi disampaikan "melalui dialog yang ditampilkan pada layar" dengan "kalimat singkat" (hal. 41 dan 43). Anak TK B usia 5–6 tahun umumnya belum lancar membaca. Kepala sekolah juga secara khusus menyarankan **efek animasi dan efek suara** (Lampiran, hal. 57). Di Bab 3 belum ada:
- **suara narasi (voice-over)** untuk setiap dialog, serta suara untuk instruksi minigame dan umpan balik benar/salah,
- prinsip antarmuka untuk anak: tombol besar, ikon tanpa teks, instruksi yang bisa diulang dengan menekan ikon suara,
- perangkat lunak dan sumber daya untuk audio (Tabel 3.3 hanya berisi Godot, GDScript, Figma, Google Docs, hal. 45).

Tambahkan ini ke konsep game (3.4.1), rancangan interaksi (3.4.3), dan sumber daya (3.5). Sebutkan juga siapa pengisi suaranya.

### 2. Evaluasi perlu diperkuat: responden, ambang, dan validasi materi
Panduan TA 1.4.2 butir 4 mensyaratkan bentuk Proyek memuat evaluasi kinerja, kelayakan, atau efektivitas. Rencana saat ini hanya SUS oleh guru (hal. 39 dan 44). Lengkapi:
- **Jumlah guru responden.** TK biasanya hanya punya sedikit guru. Sebutkan berapa orang, dan jelaskan bagaimana skor SUS dari responden sesedikit itu ditafsirkan (misalnya disajikan per responden, ditambah wawancara singkat), bukan hanya rata-rata.
- **Ambang keberhasilan.** Hal. 24 sudah menyebut 68 sebagai acuan rata-rata. Tetapkan apakah 68 dipakai sebagai target, dan apa yang dilakukan kalau skornya di bawah itu.
- **Validasi materi.** Materi Beruang Madu bersumber dari KWPLH (batasan 2, hal. 5), tetapi tidak ada langkah agar KWPLH memeriksa kebenaran isi game. Tambahkan validasi isi oleh KWPLH dan validasi kesesuaian bahasa dan materi untuk usia 5–6 tahun oleh guru, dengan lembar validasi sederhana.
- **Uji coba dengan anak.** Penggunanya anak, tetapi yang menilai hanya guru. Pertimbangkan sesi uji coba singkat dengan beberapa anak didampingi guru. Cukup observasi: apakah anak bisa menyelesaikan level tanpa dibantu, di bagian mana anak bingung, dan berapa lama satu level dimainkan. Kalau dilakukan, perlu izin sekolah dan orang tua, serta dokumentasi tanpa wajah anak.

### 3. Aturan penilaian bintang dan skenario uji belum dirinci
Penilaian "satu hingga tiga bintang berdasarkan jumlah jawaban benar" muncul berulang (hal. 3, 5, 29, 41, 43), tetapi aturannya tidak pernah ditetapkan:
- Berapa soal atau objek per level, dan berapa jawaban benar untuk 1, 2, dan 3 bintang?
- Bagaimana dengan **memory card** dan **drag-and-drop** yang pada akhirnya selalu bisa diselesaikan? Apakah yang dihitung jumlah percobaan, jumlah salah, atau waktu?
- Apakah bisa mendapat 0 bintang? Kalau tidak, sebutkan.

Untuk Black Box Testing, Bab 3 baru menyebut fungsi yang akan diuji (hal. 38 dan 44). Tambahkan **daftar skenario uji awal** (ID, fungsi, langkah, hasil yang diharapkan), terutama untuk kasus batas: perhitungan bintang pada nilai ambang, objek drag-and-drop dilepas di luar target, kartu ditekan dua kali, dan keluar di tengah level.

### 4. Skenario pemakaian dan perangkat target belum jelas
Fishbone menyebut sekolah punya **TV layar sentuh** (hal. 9), tetapi game dibuat untuk Android, dan Tabel 3.2 hanya menulis "Perangkat Android" (hal. 45). Jelaskan:
- game dipakai **bersama di kelas** lewat TV layar sentuh yang dipandu guru, atau **per anak** di tablet/HP,
- apakah TV tersebut menjalankan Android dan bisa memasang APK,
- orientasi layar, resolusi target, dan versi Android minimum,
- durasi satu level. Kepala sekolah menyebut rentang fokus anak 15–30 menit (hal. 57). Rancang agar satu level selesai jauh di bawah itu.

Skenario ini memengaruhi desain (ukuran tombol, jumlah pemain) dan cara uji coba di tahap Beta.

### 5. Data pendukung dan konsistensi waktu
- Wawancara KWPLH disebut dilakukan **Mei 2026** (hal. 2), tetapi tidak ada notulensinya di lampiran. Lampirkan, karena materi game bersandar pada sumber ini.
- Diskusi dengan sekolah disebut **Oktober 2026** (hal. 2–3), sedangkan notulensi di lampiran bertanggal **2 November 2026** (hal. 56). Jelaskan apakah ini dua kegiatan berbeda. Kalau berbeda, lampirkan keduanya.
- Latar belakang menyebut pengenalan fauna di **TK A dan TK B** (hal. 2), sedangkan batasan memilih **TK B** saja (hal. 5), dan abstrak hanya menulis "anak TK". Samakan, dan beri alasan memilih TK B.

---

## Sebaiknya diperbaiki
- **Artefak Pre-production belum ditampilkan.** GDD, storyboard, wireframe, dan desain karakter Benji disebut sebagai keluaran (hal. 36–37), dan menurut jadwal dikerjakan Nov–Des 2026 (hal. 47). Tampilkan setidaknya sketsa awal karakter, alur narasi per level, dan wireframe menu utama, pemilihan level, dan halaman hasil.
- **Materi konservasi untuk anak 5–6 tahun.** Topik perburuan dan perdagangan ilegal (hal. 2 dan 16) perlu dikemas dengan bahasa yang ramah anak. Sebutkan pesan apa yang disampaikan di Level 3, misalnya "menjaga hutan" dan "tidak memelihara satwa liar", dan minta guru memeriksanya.
- **Level 3 memuat dua materi** (habitat dan perlindungan) sekaligus dalam satu memory card (Tabel 3.1, hal. 42), sementara Level 1 dan 2 hanya satu materi. Jelaskan alasannya atau pertimbangkan dipisah.
- **Pembagian kerja dengan mahasiswa DKV** (Tabel 3.4, hal. 45). Jelaskan aset apa yang dibuat mahasiswa DKV dan apa yang Anda kerjakan sendiri, serta izin pemakaian asetnya. Kalau ada aset dari internet (gambar, musik, suara), catat sumber dan lisensinya.
- **Serah terima ke mitra.** Release berupa APK (hal. 40). Sebutkan bagaimana APK diserahkan dan dipasang di sekolah, dan apakah ada panduan singkat untuk guru.

---

## Minor / kerapian
- **Sisa kalimat template** masih ada di awal Bab 1 ("Pada pengantar bab ini merupakan deskripsi singkat ... Jika ada mitra, sertakan perannya", hal. 1) dan Bab 2 ("Jika ada mitra, sertakan standar yang digunakan. Penjelasannya harus singkat...", hal. 11). Ganti dengan pengantar bab Anda sendiri.
- **Judul diakhiri titik** ("... GODOT ENGINE.") di sampul dan halaman abstrak. Hapus titiknya.
- **Penomoran halaman awal.** Halaman abstrak dan daftar isi tercetak 9–14 (angka Arab), sedangkan di daftar isi ABSTRAK tertulis hal. 8. Gunakan angka Romawi untuk halaman awal dan sinkronkan. Cek juga halaman awal lain yang diminta template (kata pengantar, pernyataan) karena di dokumen langsung dari sampul ke abstrak. Lembar persetujuan tidak perlu dibuat, sudah ada di SITASI.
- **Daftar isi** melompat dari 3.4.1 ke 3.4.3. Subbab 3.4.2 Rancangan Materi dan Minigame tidak tercantum. Daftar Pustaka juga tidak ada di daftar isi.
- **Penomoran halaman melompat** dari 48 (jadwal) ke 52 (daftar pustaka).
- **Penomoran subbab** ditulis "2. 1.", "3. 1" dengan spasi. Rapikan menjadi "2.1", "3.1".
- **Typo**: "pengembanga" (hal. 32), "belajar.." dengan dua titik (hal. 14).
- **Lampiran** tidak berjudul dan tidak bernomor, dan kepala tabelnya berbahasa Inggris (Date, Time, Location, Name of Interviewee). Beri judul seperti "Lampiran 1. Notulensi Wawancara dengan Kepala Sekolah KB-TK Permata Bunda" dan gunakan bahasa Indonesia.
- **Daftar pustaka dan sitasi:**
  - Penulis organisasi terbaca salah oleh reference manager, sehingga muncul sitasi seperti "(Centre, n.d.)", "(Group, n.d.)", "(Engine, n.d.)", "(Developers, n.d.)", "(Standards & Technology, n.d.)", "Hidup (KWPLH), n.d." dan "Research & Management, n.d.". Perbaiki menjadi nama lembaga utuh, misalnya BSBCC, IUCN SSC Bear Specialist Group, Godot Engine, Android Developers, NIST, KWPLH, dan International Association for Bear Research and Management.
  - **Kusheryanto** ditulis 2024 di hal. 26–27 dan Tabel 2.1, tetapi 2025 di hal. 28 dan daftar pustaka. Samakan (2025 sesuai daftar pustaka).
  - **Brooke** ditulis 1998. Rujukan SUS yang umum dipakai adalah Brooke (1996) dalam buku *Usability Evaluation in Industry*. Cek dan lengkapi entrinya.
  - Entri **Rupnidah & Suryana (2022)** rusak ("Media pembelajaran anak usia dini', Jurnal PAUD Agapedia"). Lengkapi volume, nomor, halaman, dan DOI.
  - "(Naul & Liu, 2020) menjelaskan" (hal. 17) seharusnya "Naul & Liu (2020) menjelaskan". Gaya "dkk." dan "et al." juga masih campur.

---

## Ringkasan prioritas
1. Rancangan untuk anak yang belum lancar membaca: voice-over, instruksi suara, prinsip UI anak, dan sumber daya audio.
2. Evaluasi: jumlah guru responden, ambang SUS, validasi materi oleh KWPLH dan guru, dan pertimbangkan observasi uji coba dengan anak.
3. Aturan bintang per minigame dan daftar skenario Black Box awal.
4. Skenario pemakaian (TV kelas atau tablet), perangkat target, dan durasi per level.
5. Lampirkan wawancara KWPLH dan selaraskan tanggal serta kelompok sasaran.
6. Tampilkan artefak Pre-production, lalu rapikan template, penomoran, dan daftar pustaka.

---

# BAGIAN B — Pegangan penguji (tidak untuk diteruskan)

## Usulan pertanyaan saat sesi tanya jawab
1. Anak TK B kebanyakan belum lancar membaca. Bagaimana mereka mengikuti narasi yang ditampilkan sebagai teks dialog?
2. Berapa guru di KB-TK Permata Bunda yang akan mengisi SUS? Kalau hanya 3–4 orang, apa yang bisa disimpulkan dari skornya?
3. Di memory card, kapan pemain dapat 1 bintang dan kapan 3 bintang?
4. Game ini nantinya dimainkan di TV layar sentuh kelas atau per anak di tablet? Apakah TV-nya bisa memasang APK?
5. Siapa yang memastikan materi Beruang Madu di game benar? Apakah KWPLH akan memeriksanya?
6. Apa yang dikerjakan mahasiswa DKV, dan apa yang Anda kerjakan sendiri?
7. Apa yang membuat TA ini masuk ranah Sistem Informasi, bukan hanya pembuatan game? (lihat catatan di bawah)

## Catatan untuk Bapak
- **Kecocokan dengan bidang SI.** Ini game edukasi murni, tanpa komponen data, pengelolaan informasi, atau proses bisnis. Sebagai bentuk Proyek dengan mitra dan metode yang dikenal (GDLC) masih bisa diterima, tetapi kemungkinan ditanyakan penguji lain. Jawaban terbaik mahasiswa adalah pada sisi rekayasa perangkat lunak dan evaluasi pengguna. Ini juga alasan poin A.2 dan A.3 penting.
- **Bentuk Proyek bisa dipertahankan.** Ada mitra eksternal (sekolah), metodenya sudah dikenal, dan hasilnya diserahkan ke mitra dalam bentuk APK. Konsekuensinya, butir 4 Panduan 1.4.2 (evaluasi) perlu lebih dari SUS oleh beberapa guru (poin A.2). Di hal. 40 hasil Release malah disebut "prototipe". Ini hanya soal istilah, tidak perlu memindahkan ke bentuk Prototipe.
- **Pembimbing pendamping berlatar desain (M.Ds.)** dan ada mahasiswa DKV pembuat aset. Wajar untuk game, tetapi batas kontribusi mahasiswa SI perlu jelas saat sidang (pertanyaan 6).
- **Data anak.** Kalau mahasiswa mengambil saran uji coba dengan anak (A.2), ingatkan soal izin orang tua dan dokumentasi tanpa wajah. Notulensi kepala sekolah di lampiran mencantumkan nama lengkap narasumber. Itu wajar, tetapi sebaiknya dengan persetujuan yang bersangkutan.
- **Hubungan dengan TA lain:** pembimbing utama (M. Ihsan Alfani Putera) sama dengan Pangeran (10231073). Topiknya tidak berkaitan.
- **Belum saya periksa**: isi gambar (fishbone, GDLC, kedua flowchart) karena teksnya tidak bisa diekstrak, dan tanggal-tanggal di Tabel 3.5 per bulan (kolom centang). Sitasi saya cek manual. Ketidaksinkronan yang terlihat hanya tahun Kusheryanto. Tidak ada sitasi yang hilang dari dapus, tetapi format setiap entri belum saya periksa satu per satu.
- **Perkiraan posisi di rubrik Sempro bentuk Proyek** (Lampiran 1, bagian 2.A), hanya untuk aspek dokumen:
  - *Sistematika dan penulisan*: **Cukup hingga Baik**. Struktur runtut dan bahasanya rapi, tetapi ada sisa template, penomoran halaman awal salah, dan sitasi lembaga rusak.
  - *Rumusan Masalah & Relevansi*: **Baik**. Masalah dari mitra jelas dan ada lampiran wawancara, tetapi bukti dari KWPLH belum dilampirkan.
  - *Relevansi metode*: **Cukup hingga Baik**. GDLC tepat dan dijelaskan per tahap, tetapi evaluasi masih tipis, aturan skor belum ada, dan kebutuhan anak yang belum lancar membaca belum masuk rancangan.
- **Rekomendasi hasil:** Diterima dengan revisi. Poin A.1 (suara dan UI untuk anak) dan A.2 (evaluasi) sebaiknya dipastikan sebelum tahap Production dimulai pada Desember 2026, karena keduanya mengubah kebutuhan aset dan jadwal.
