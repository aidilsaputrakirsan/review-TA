# Review TA — Sistem Informasi ITK 2026

Acuan review: **Panduan TA dan SITASI Prodi SI ITK 2026**, yaitu ketentuan bentuk TA (1.4.1–1.4.3), prosedur Sempro dan Sidang (2.2–2.3), tugas penguji (3.2.2), dan rubrik (Lampiran 1). Panduan ini tidak memuat aturan format penulisan detail (margin, font, dan sebagainya). Itu ada di template s.itk.ac.id, jadi review format di sini sebatas konsistensi dan sisa template.

Aturan tetap: lembar yang ada tanda tangan pembimbing/penguji (persetujuan, pengesahan, revisi) tidak perlu dibuat mahasiswa karena sudah ada di SITASI.

## Isi folder
```
review-TA-2026/
├── README.md              ← indeks + rekap ini
├── bimbingan/             ← saya sebagai pembimbing
│   ├── proposal/          ← PDF proposal + file review .md (pasangan per NIM)
│   └── sidang/            ← PDF laporan TA + file review .md
└── penguji/               ← saya sebagai penguji
    ├── proposal/          ← PDF proposal + catatan penguji .md
    └── sidang/            ← (belum ada)
```

Penamaan file: `<NIM>_<Nama>_<Topik>.md` untuk review, `<NIM>_<nama dokumen asli>.pdf` untuk dokumen. Karena diawali NIM, PDF dan review-nya selalu berdampingan.

Perbedaan isi file review:
- **Bimbingan**: ditujukan langsung ke mahasiswa (yang sudah oke, wajib diperbaiki, sebaiknya, minor, prioritas).
- **Penguji**: dibagi dua. **Bagian A** masukan untuk mahasiswa (boleh diteruskan setelah seminar). **Bagian B** pegangan penguji: usulan pertanyaan, catatan khusus, dan perkiraan posisi di rubrik (tidak untuk diteruskan).

---

## Bimbingan

### Seminar Proposal (review 16 Nov 2026)

| NIM | Mahasiswa | Topik | Bentuk | Kesiapan | Isu utama |
|---|---|---|---|---|---|
| 10231075 | Putu Ngurah Semara | Chatbot Agentic RAG lokal (info TA/KP/Magang) | Prototipe | Paling siap | Baseline cuma "LLM tanpa RAG" (perlu RAG linier), dataset uji & target metrik belum ada, judge RAGAS, HKI |
| 10231045 | Irfan Zaki Riyanto | Backend modul pengadaan EPS, PT Komatsu RA | Prototipe (lebih cocok **Proyek**?) | Revisi sedang | Bentuk TA, pembagian kerja tim, 39 KF terlalu lebar, ERD belum ada, lampiran & halaman awal kosong |
| 10231047 | Jonathan Cristopher Jetro | Rekam medis digital Klinik ITK | Prototipe | Revisi sedang | **Sensor data pasien di lampiran/screenshot**, TKT 5 & HKI, instrumen UAT, halaman awal |
| 10231032 | Djaky Abbyyu Fauzan Timumum | Asesmen AI di platform GuruPintar, SMPN 5 | Prototipe | Revisi cukup banyak | Banyak sisa template + Abstract kosong, kontribusi vs fitur existing belum tegas, HKI/TKT, evaluasi akurasi AI |
| 10231051 | Maulana Malik Ibrahim | SIM PKL Platinum Hotel | Prototipe | Revisi cukup banyak | **Abstrak ditulis seolah sudah ada hasil**, TKT/HKI, ERD & BPMN to-be belum ada, halaman awal |
| 10231059 | *(nama belum diisi)* | Benchmark SvelteKit vs Qwik City vs SolidStart | Skripsi (English) | Belum layak dikumpulkan | Metodologi bagus, tapi semua bagian non-isi masih template, Table 3.1 & 3.2 kosong, uji statistik belum dipilih, 5 run terlalu sedikit |

Skala kesiapan: paling siap (tinggal poles) → revisi sedang → revisi cukup banyak → belum layak dikumpulkan.

#### Pola masalah yang berulang (bisa disampaikan ke semua)
1. **Kewajiban bentuk Prototipe dilupakan.** 4 dari 5 proposal prototipe belum menyebut **TKT 5**, dan **5 dari 5 belum membahas HKI**, padahal keduanya wajib (Panduan 1.4.3). Yang mitranya industri (Komatsu, Platinum Hotel) juga perlu membereskan **kepemilikan hak cipta** sejak awal.
2. **Sisa template.** Placeholder `[...]`, keterangan `(14 pt, bold)`, dan kalimat panduan template di awal Bab 1/Bab 3 masih ada di hampir semua proposal.
3. **Halaman awal tidak lengkap.** 045, 047, dan 051 langsung mulai dari Kata Pengantar (tanpa sampul dan pernyataan). Lembar persetujuan tidak perlu dibuat (sudah ada di SITASI).
4. **UAT tanpa angka.** Jumlah responden, instrumen, dan **ambang lulus** belum ditetapkan.
5. **Proses bisnis cuma as-is.** BPMN to-be, ERD, dan wireframe sering belum ada, padahal ini artefak utama SI.
6. **Daftar isi/gambar/tabel tidak sinkron** dengan isi, dan **dapus tidak konsisten** (ada yang disitasi tapi tidak di dapus, dan sebaliknya, serta gaya campur dkk./et al.).

#### Catatan khusus untuk Bapak (tidak ada di file review mahasiswa)
- **10231032 (GuruPintar):** platform GuruPintar sudah ada lebih dulu, dan di Tabel 3.1 hampir semua fiturnya berstatus "Tersedia". Batas kontribusi mahasiswa dan status HKI-nya perlu Bapak putuskan, karena ini prototipe yang wajib HKI.
- **10231047 (Klinik ITK):** kalau sistem ini terkait dengan aplikasi klinik-itk yang sudah jalan di production, pastikan mahasiswa memakai data dummy/seeder. Lampiran A-nya berisi "bukti foto" spreadsheet rekam medis, jadi cek dulu apakah ada data pasien asli yang terlihat sebelum dokumen disebar ke penguji.
- **10231045:** layak dipertimbangkan pindah ke bentuk **Proyek** (ada mitra industri, metode yang sudah dikenal, dan kode diserahkan ke perusahaan).
- **10231059:** cek apakah penulisan full bahasa Inggris memang disetujui. Nama mahasiswanya tidak tercantum di dokumen, jadi file review dinamai dengan NIM + topik.

### Sidang TA

| NIM | Mahasiswa | Topik | Bentuk | Isu utama |
|---|---|---|---|---|
| 10231008 | Ahmad Daffa Alfattah | SITASI Mobile | Prototipe (XP) | Dokumen masih campuran proposal dan laporan akhir, TKT 5 & HKI belum ada, banyak penomoran dan rujukan silang salah |

---

## Penguji

### Seminar Proposal

| NIM | Mahasiswa | Topik | Bentuk | Pembimbing | Rekomendasi | Isu utama |
|---|---|---|---|---|---|---|
| 10231069 | Nicholas Christian Samuel Manurung | Justifikasi teknis pengembangan pusat data RSUD (disamarkan "Kabupaten XYZ", Bali) berdasarkan SNI 8799, target Strata 3 | Proyek | I Putu Deny Arthawan Sugih Prabowo, I Nengah Suweden | Diterima dengan revisi | Target Strata 3 (rencana mitra, ada gambar MEP area pengembangan) belum ditulis eksplisit & dibuktikan, masa transisi ruang server eksisting belum direncanakan, alternatif/kebijakan pusat data pemerintah belum dibahas, kriteria evaluasi & FGD belum operasional, kriteria risiko & proyeksi kapasitas belum ada, RM prosedural, identitas mitra terbuka di anggaran (Badung), dokumen sangat berulang, lampiran kosong (review 3 Des 2026) |
| 10231003 | Adam Ibnu Ramadhan | Game edukasi naratif pengenalan Beruang Madu untuk anak TK B, Android + Godot, GDLC, mitra KB-TK Permata Bunda | Proyek | M. Ihsan Alfani Putera, Anggis Rizky Wiyaringtyas | Diterima dengan revisi | Narasi berupa teks padahal anak belum lancar membaca (belum ada voice-over), evaluasi hanya SUS guru (jumlah responden, ambang, validasi materi KWPLH belum ada), aturan bintang & skenario Black Box belum dirinci, perangkat target (TV kelas vs tablet) belum jelas, wawancara KWPLH tidak dilampirkan, sitasi lembaga rusak (review 2 Des 2026) |
| 10211003 | Abdul Sukma Pujiansyah | Aplikasi Android SPONTAN (perizinan non-berusaha) DPMPTSP Balikpapan, Flutter + FCM | Proyek | Sri Rahayu Natasia, Vika Fitratunnany Insanittaqwa | Diterima dengan revisi | FCM butuh perubahan backend padahal backend di luar lingkup, kesiapan API belum dibuktikan, tahapan XP/PXP tiga versi, UAT tidak dirancang, lingkup 52 izin vs 4 bulan, dapus tidak sinkron (14 kurang, 8 lebih) (review 25 Nov 2026) |
| 10231073 | Pangeran Borneo Silaen | Adapter NVR multi-vendor (ONVIF/RTSP/khusus vendor) pada sistem AksaLoka OIKN | Prototipe | M. Ihsan Alfani Putera, Rosa Eliviani | Diterima dengan revisi | Teknis sangat matang. TKT 5 & HKI belum dibahas, evaluasi pengguna masih "jika bersedia", parameter uji belum dikunci, batas kontribusi vs eksplorasi pra-proposal, izin akses CCTV & penanganan kredensial, sampul masih template (review 27 Nov 2026) |
| 10231091 | Yosan Pratiwi | Peta proses bisnis & SOP Tim Jaringan OIKN (PermenPANRB 19/2018 + Perka OIKN 2/2025) | Proyek (di sampul) | Yuyun Tri Wiranti, Dwi Nur Amalia | Diterima dengan revisi | 30 rencana SOP (26 tanpa acuan), risiko memetakan rencana bukan praktik, tidak ada kriteria/instrumen kelayakan, kerahasiaan SOP jaringan & izin publikasi, rujukan regulasi tidak sinkron dengan dapus (review 26 Nov 2026) |
| 10231078 | Ranaya Chintya Mahitsa | BI dashboard data pelanggan (Pentaho + Power BI, BI Roadmap), PT BKV Net Telemedia | Skripsi (lebih cocok Proyek?) | Dwi Arief Prambudi, Vika Fitratunnany Insanittaqwa | Diterima dengan revisi | Proposal paling rapi. KPI/churn belum didefinisikan, data sampel tidak konsisten (814→874 vs 120 baru vs 32 berhenti), aturan transformasi & rekonsiliasi belum ada, SUS dengan responden sangat sedikit, DBMS & lisensi Power BI belum jelas (review 26 Nov 2026) |
| 10231039 | Gabriel Karmen Sanggalangi | SI Festival Erau berbasis web + chatbot RAG (React, FastAPI, LangChain, ChromaDB, Gemini), PXP | Proyek | Nursanti Novi Arisa, Olivia Febrianty Ngabito | Diterima dengan revisi | Rumusan/tujuan 2 (evaluasi jawaban chatbot) tidak punya metode, klaim "bebas halusinasi", masalah dinas tanpa data mitra, parameter RAG belum ada, evaluasi oleh mitra/pengguna, hosting & biaya API, 11 vs 13 prosesi (review 25 Nov 2026) |
| 10231026 | Cintya Widhi Astuti | Pengujian fungsional INTERSI-ITK (black box: EP, BVA, DTT, STT, EG) | Proyek | Yuyun Tri Wiranti, Sri Rahayu Natasia | Diterima dengan revisi | Acuan kesesuaian belum dikunci (Panduan ITK vs kebijakan prodi saling beda), sumber hasil yang diharapkan belum jelas, rumus & Tabel 2.6 efektivitas bermasalah, notifikasi/lupa password/uji hak akses belum masuk cakupan, mitra eksternal (syarat Proyek) (review 19 Nov 2026) |

### Sidang TA
Belum ada.
