# Catatan Penguji Seminar Proposal TA — 10231039

- **Nama:** Gabriel Karmen Sanggalangi
- **NIM:** 10231039
- **Bentuk TA:** Proyek
- **Status:** Layak diseminarkan. Topiknya jelas manfaatnya, mitranya nyata (Tim Peneliti Erau dalam Cahaya dan Dinas Pariwisata Kukar), stack teknologinya masuk akal, dan langkah PXP-nya ditulis rinci. Kelemahan utamanya ada di **rumusan masalah 2 / tujuan 2**: proposal berjanji "mengevaluasi keakuratan dan relevansi jawaban chatbot", tetapi Bab 3 tidak punya metode evaluasinya. Yang ada hanya Black Box dengan Equivalence Partitioning. Selain itu, beberapa klaim masalah di latar belakang belum didukung data dari mitra.

Nomor halaman di bawah mengikuti nomor yang tercetak di dokumen.

Dokumen ini dibagi dua:
- **Bagian A** berisi masukan untuk mahasiswa (boleh diteruskan setelah seminar).
- **Bagian B** berisi pegangan saya sebagai penguji, tidak untuk diteruskan.

---

# BAGIAN A — Masukan untuk mahasiswa

## Yang sudah baik
- Latar belakang runtut, dari amanat UU 5/2017 (pasal-pasalnya disebut), Erau sebagai *hallmark event*, data kunjungan 498.944 (2015) dan 507.614 (2023), sampai alasan perlunya RAG (hal. 1–6).
- Pemilihan PXP diberi alasan yang tepat: dikerjakan satu orang, dan desain UI sudah tersedia (hal. 41).
- Tujuh tahap PXP diturunkan langsung ke prosedur 3.3.3–3.3.9, termasuk sub-tahap unit test, code, dan refactor (hal. 48–51).
- US-10 punya aturan bisnis yang konkret: "batasan minimal menyisakan satu dokumen aktif" (hal. 54). Detail seperti ini yang membuat kasus uji bisa disusun.
- Purwarupa antarmuka dari mitra sudah ada (Lampiran 3), jadi lingkup implementasinya terlihat jelas.

---

## Perlu diperbaiki (substansi)

### 1. Evaluasi chatbot RAG belum punya metode
Rumusan masalah 2 (hal. 7) dan tujuan 2 (hal. 8) menjanjikan evaluasi "keakuratan dan relevansi jawaban". Kerangka penelitian juga menyebut "Evaluasi Respons Chatbot … untuk menguji akurasi konteks jawaban … serta memastikan respons yang dihasilkan faktual dan bebas halusinasi" (hal. 14). Tetapi subbab 2.4.3 (hal. 43–44) dan 3.3.8 (hal. 51) hanya berisi Black Box dengan Equivalence Partitioning. EP cocok untuk menguji form dan CRUD. EP tidak bisa menilai benar-tidaknya jawaban LLM, apalagi karena jawabannya bisa berubah-ubah untuk pertanyaan yang sama.

Yang perlu ditambahkan di Bab 3:
- **Set pertanyaan uji**: berapa jumlahnya, siapa yang menyusun (sebaiknya bersama Tim Peneliti Erau dalam Cahaya), dan apa kategorinya. Contohnya pertanyaan faktual (urutan prosesi), pertanyaan makna/filosofi, pertanyaan yang jawabannya tidak ada di dokumen, dan pertanyaan di luar topik.
- **Kunci jawaban (ground truth)** untuk setiap pertanyaan, diambil dari buku panduan PDF dan divalidasi mitra.
- **Metrik dan cara menilainya.** Bisa memakai rubrik manual oleh validator (benar / sebagian / salah / halusinasi), atau metrik seperti *faithfulness*, *answer relevancy*, dan *context precision*. Sebutkan siapa penilainya.
- **Ambang keberhasilan**, misalnya "≥ 80% jawaban dinilai benar dan tidak ada jawaban yang mengarang di luar dokumen".
- **Perilaku saat informasi tidak ada di dokumen.** Chatbot seharusnya menjawab "tidak tahu" atau "tidak ditemukan", bukan mengarang. Ini kasus uji yang paling penting untuk klaim "bebas halusinasi".

### 2. Klaim yang belum dibuktikan oleh desain penelitian
- "Bebas halusinasi" muncul di hal. 14 dan 25. Ini klaim mutlak yang tidak bisa dijamin oleh RAG mana pun. Ganti dengan "meminimalkan halusinasi", lalu ukur seberapa minim (poin 1).
- Relevansi akademik (hal. 9) menyebut manfaat penelitian ada pada "pembuktian efektivitas pencarian kesamaan semantik … serta kemampuannya dalam menekan risiko kesalahan informasi (hallucination)". Untuk membuktikan "menekan", perlu pembanding. Contohnya menjawab set pertanyaan yang sama dengan Gemini tanpa RAG lalu dengan RAG. Kalau pembanding ini tidak akan dibuat, ubah klaimnya menjadi manfaat praktis saja.

### 3. Masalah di latar belakang perlu bukti dari mitra
Beberapa klaim masalah di latar belakang bersumber dari penelitian lain, bukan dari kondisi Festival Erau:
- "Di sisi internal instansi, ketiadaan wadah pengelolaan data wisata yang terpusat menyulitkan pihak dinas terkait …" (hal. 4) dirujuk ke Nur dkk. (2023), padahal penelitian itu tentang wisata alam di Polewali Mandar.
- "Lambatnya proses pencarian informasi bagi masyarakat maupun wisatawan" (hal. 3) dirujuk ke Imaduddin dkk. (2026), yang membahas chatbot WhatsApp untuk aturan organisasi.

Dokumentasi wawancara (Lampiran 2, hal. 68) hanya dengan Tim Peneliti Erau dalam Cahaya (Ibu Olivia dan Arif Fathurrahman). Belum terlihat wawancara dengan Dinas Pariwisata, padahal kendala "di sisi internal instansi" adalah kendala dinas. Perkuat dengan salah satu dari:
- Wawancara atau surat keterangan dari Dinas Pariwisata.
- Bukti observasi, misalnya tangkapan layar sebaran informasi Erau di beberapa akun media sosial dan portal berita, beserta tanggalnya.
- Pernyataan eksplisit bahwa memang belum ada situs resmi Festival Erau (cek dulu ke situs Dispar/Pemkab), lengkap dengan sumbernya.

Notulensi wawancara (Lampiran 1, hal. 66–67) sebaiknya berupa teks, bukan gambar, supaya isinya bisa dirujuk dari Bab 1.

### 4. Rancangan RAG belum cukup rinci untuk diuji dan direplikasi
Pipeline sudah disebut (hal. 50), tetapi parameter kuncinya belum ada:
- **Model embedding** tidak disebut sama sekali. Ini menentukan kualitas pencarian untuk teks berbahasa Indonesia dan istilah adat Kutai.
- **Ukuran chunk dan overlap**, **jumlah potongan yang diambil (top-k)**, dan versi model Gemini yang dipakai.
- **Prompt sistem**: instruksi agar hanya menjawab dari konteks, menolak pertanyaan di luar topik, dan menjawab dalam bahasa Indonesia.
- **Sumber dokumen**: yang dihimpun adalah "dokumen buku panduan visual" (hal. 39 dan 48). Kalau PDF-nya didominasi gambar atau teks di dalam gambar, ekstraksi teks biasa bisa menghasilkan teks kosong atau berantakan. Cek dulu apakah perlu OCR atau penyiapan dokumen teks terpisah.

Parameter ini tidak harus final sekarang (PXP memang iteratif), tetapi sebutkan nilai awalnya dan rencana penyesuaiannya.

### 5. Evaluasi oleh mitra dan pengguna
Panduan TA 1.4.2 butir 4 mensyaratkan bentuk Proyek memuat "evaluasi terhadap kinerja, kelayakan, atau efektivitas sistem". Black Box hanya membuktikan fungsi berjalan sesuai spesifikasi, belum membuktikan sistem layak dipakai oleh mitra dan pengunjung. Subbab 3.5.1 menyebut Tim Peneliti Erau dalam Cahaya akan "memvalidasi kesesuaian muatan konten budaya pada sistem" (hal. 60), tetapi kegiatan ini tidak muncul di prosedur maupun diagram alir. Tambahkan:
- Validasi konten oleh mitra sebagai langkah prosedur, dengan bentuk hasil yang jelas (lembar validasi atau checklist).
- Uji penerimaan oleh pengguna, misalnya UAT oleh admin dari mitra dan SUS oleh calon pengunjung. Sebutkan jumlah responden dan ambang lulusnya.

### 6. Lingkungan operasional dan serah terima
Prosedur 3.3.10 (hal. 52) menyebut sistem "dipersiapkan pada lingkungan operasional" dan diserahterimakan ke mitra. Belum dijelaskan:
- Di mana sistem akan di-hosting (server dinas, server kampus, atau cloud) dan siapa yang membiayai.
- **Kunci dan kuota Gemini API** setelah serah terima: akun siapa, siapa yang menanggung biayanya kalau kuota gratis habis, dan bagaimana kunci API disimpan supaya tidak bocor di frontend.
- Perlindungan endpoint chatbot yang terbuka tanpa login: batasan jumlah permintaan (rate limiting) supaya tidak disalahgunakan dan menghabiskan kuota.

### 7. Inkonsistensi jumlah prosesi
Hampir di seluruh dokumen tertulis **11 prosesi ritual adat**, tetapi kerangka penelitian menyebut "Pengumpulan Data terkait **13** prosesi ritual adat" (hal. 13). Samakan, dan pastikan angkanya sesuai dengan buku panduan dari mitra.

---

## Sebaiknya diperbaiki
- **User story belum punya kriteria penerimaan.** Tabel 3.1 (hal. 53–54) baru berisi "saya ingin" dan "saya dapat". Tambahkan kolom kriteria penerimaan (*acceptance criteria*) per story, karena dari situlah kasus uji Black Box dan "hasil yang diharapkan" diturunkan. Kebutuhan nonfungsional juga disebut di 3.3.3 (hal. 48) tetapi tidak ada daftarnya. Contohnya waktu respons chatbot, tampilan responsif, dan keamanan login admin.
- **Teknik uji selain EP.** Pertimbangkan BVA untuk validasi unggah PDF (batas ukuran file, jenis file) dan untuk aturan "minimal satu dokumen aktif" di US-10 (hapus dokumen saat tinggal 1 vs saat ada 2).
- **Kontribusi dibanding Elfasya dkk. (2026).** Penelitian itu sudah memakai LangChain, ChromaDB, dan Gemini API, dan proposal menyatakan stack ini "dikembangkan lebih lanjut" (hal. 23). Tegaskan apa yang baru selain domainnya. Contohnya penanganan istilah adat Kutai, integrasi chatbot dengan CMS konten budaya, atau evaluasi bersama pakar budaya.
- **Batas desain.** Desain UI/UX berasal dari mitra (hal. 12 dan 39), jadi tegaskan bagian mana yang menjadi kontribusi Anda: implementasi frontend, backend, pipeline RAG, dan dasbor admin. Kalau ada penyesuaian desain, catat juga.
- **Risiko jadwal.** Iterasi 2 (pertengahan Januari–minggu ketiga Februari, hal. 62) memuat dua pekerjaan paling berisiko sekaligus, yaitu dasbor admin dan pipeline RAG, ditambah penyusunan laporan. Pertimbangkan membuat prototipe kecil RAG (*spike*) di Iterasi 1 supaya masalah ekstraksi PDF atau kualitas jawaban ketahuan lebih awal.
- **XAMPP** (hal. 61) hanya dipakai untuk MySQL, sementara backend-nya FastAPI. Itu boleh saja, tetapi sebutkan juga lingkungan Python (versi, virtual environment) dan Node untuk React.

---

## Minor / kerapian
- **Abstrak**: ada tanda kutip nyasar di awal kalimat `"Sistem dirancang …` (hal. iii). Kata kunci tertulis "Personal Extreme **Programmig**".
- **Ejaan**: "merspons" (subbab 2.3.8, hal. 38).
- **Gambar 1.1** berjudul "Kerangka Pemikiran Penelitian", sedangkan subbabnya "Kerangka Penelitian". Samakan.
- **Daftar pustaka** (hal. 63–65): beberapa entri belum lengkap. Dzhurov dkk. (2009), Elfasya dkk. (2026), Iyawa (2020), dan Nur dkk. (2023) tanpa nama jurnal/prosiding. Aliesa dkk. (2024) hanya "04(03)" tanpa nama jurnal. Hasan dkk. (2021) dan Hidayat dkk. (2025) tanpa halaman. Lengkapi, dan tambahkan DOI kalau ada.
- **Gantt chart** (Tabel 3.2, hal. 62) berupa gambar. Pastikan masih terbaca saat dicetak.

---

## Ringkasan prioritas
1. Metode evaluasi chatbot: set pertanyaan, kunci jawaban, metrik, penilai, ambang, dan kasus "tidak ada di dokumen".
2. Ganti klaim "bebas halusinasi", dan tambahkan pembanding atau sesuaikan klaim relevansi akademik.
3. Bukti masalah dari mitra (terutama Dinas Pariwisata) dan notulensi dalam bentuk teks.
4. Parameter RAG awal: model embedding, chunk, top-k, prompt, dan cek isi PDF panduan.
5. Validasi konten oleh mitra dan UAT/SUS sebagai langkah prosedur.
6. Rencana hosting, kunci dan biaya API, serta rate limiting.
7. Samakan 11/13 prosesi, lalu rapikan user story, jadwal, dan dapus.

---

# BAGIAN B — Pegangan penguji (tidak untuk diteruskan)

## Usulan pertanyaan saat sesi tanya jawab
1. Bagaimana Anda akan membuktikan jawaban chatbot itu "akurat dan relevan"? Berapa pertanyaan uji, siapa yang menilai, dan berapa skor minimal yang dianggap berhasil?
2. Kalau pengunjung bertanya sesuatu yang tidak ada di buku panduan, misalnya harga tiket tahun ini, apa yang akan dijawab chatbot?
3. Model embedding apa yang dipakai, dan kenapa cocok untuk bahasa Indonesia serta istilah adat Kutai?
4. Buku panduannya berbentuk visual. Sudah dicoba diekstrak? Teksnya keluar?
5. Klaim bahwa dinas kesulitan mengelola data: dari mana sumbernya? Sudah wawancara dengan Dinas Pariwisata?
6. Setelah serah terima, siapa yang menanggung biaya Gemini API dan hosting? Bagaimana mencegah endpoint chatbot dipakai berlebihan oleh orang luar?
7. Desain UI dari mitra. Apa saja yang benar-benar Anda kerjakan sendiri, dan apa bedanya sistem ini dengan Elfasya dkk. (2026) selain domainnya?
8. Kenapa Iterasi 2 memuat dasbor admin dan RAG sekaligus? Apa rencana cadangan kalau RAG bermasalah di akhir Januari?

## Catatan untuk Bapak
- **Pembimbing pendamping (Ibu Olivia Febrianty Ngabito) juga Ketua Tim Peneliti Erau dalam Cahaya**, mitra utama yang menyediakan desain, konten, dan validasi konten (Lampiran 2, hal. 68; hal. 60). Tidak salah, tetapi berarti "validasi oleh mitra" pada dasarnya dilakukan oleh tim pembimbing sendiri. Ini memperkuat poin A.3 dan A.5: perlu bukti dan evaluasi dari pihak di luar tim, yaitu Dinas Pariwisata atau pengunjung. Kalau desain Figma dan buku panduan adalah luaran riset tim Ibu Olivia, kepemilikan sistem saat serah terima juga perlu jelas.
- **Bentuk Proyek menurut saya bisa dipertahankan.** Ada mitra eksternal (Dinas Pariwisata), metodenya sudah dikenal, dan sistemnya diserahkan ke mitra. Logikanya sama dengan saran Bapak untuk 10231045 (Irfan) di bimbingan. Konsekuensinya, butir 4 Panduan 1.4.2 (evaluasi kinerja/kelayakan/efektivitas) harus dipenuhi lebih dari sekadar Black Box (poin A.5).
- **Konsisten dengan standar bimbingan.** Untuk 10231075 (Putu, chatbot Agentic RAG), Bapak sudah meminta dataset uji, target metrik, dan baseline. Poin A.1–A.2 di sini memakai standar yang sama, jadi penilaian ke mahasiswa bimbingan dan mahasiswa yang diuji tetap setara.
- **Belum saya periksa**: Lampiran 1 (notulensi) dan Tabel 3.2 (Gantt) berupa gambar, jadi isinya belum terbaca. Gambar 1.1, 3.1–3.4, dan purwarupa di Lampiran 3 juga belum saya lihat.
- **Perkiraan posisi di rubrik Sempro bentuk Proyek** (Lampiran 1, bagian 2.A), hanya untuk aspek dokumen:
  - *Struktur dan Sistematika Penulisan*: **Baik**. Latar belakang kuat dan prosedur rinci, tetapi metode evaluasi untuk tujuan 2 tidak ada.
  - *Kepatuhan Format dan Tata Tulis*: **Baik**. Salah ketiknya sedikit. Kekurangannya di kelengkapan dapus.
  - *Rumusan Masalah & Relevansi*: **Baik**. Jelas dan relevan, tetapi urgensi dari sisi dinas belum didukung data mitra.
  - *Relevansi Metode dengan Masalah*: **Cukup–Baik**. PXP dan Black Box tepat untuk rumusan 1, tetapi tidak ada metode yang menjawab rumusan 2 (evaluasi kualitas jawaban chatbot).
- **Rekomendasi hasil:** Diterima dengan revisi. Topiknya sesuai bidang SI, dan kekurangannya bisa diperbaiki tanpa mengganti topik.
