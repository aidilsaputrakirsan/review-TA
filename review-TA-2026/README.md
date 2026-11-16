# Review Proposal TA — Sistem Informasi ITK (16 Nov 2026)

Acuan review: **Panduan TA dan SITASI Prodi SI ITK 2026**, yaitu ketentuan bentuk TA (1.4.1–1.4.3), prosedur Sempro (2.2), dan rubrik Seminar Proposal (Lampiran 1). Panduan ini tidak memuat aturan format penulisan detail (margin, font, dan sebagainya). Itu ada di template s.itk.ac.id, jadi review format di sini sebatas konsistensi dan sisa template.

## Isi folder
```
review-TA-2026/
├── README.md        ← rekap ini
├── proposal/        ← 6 PDF proposal asli (hasil ekstrak zip)
└── review/          ← 1 file review .md per mahasiswa
```

## Rekap

| NIM | Mahasiswa | Topik | Bentuk | Kesiapan | Isu utama |
|---|---|---|---|---|---|
| 10231075 | Putu Ngurah Semara | Chatbot Agentic RAG lokal (info TA/KP/Magang) | Prototipe | 🟢 Paling siap | Baseline cuma "LLM tanpa RAG" (perlu RAG linier), dataset uji & target metrik belum ada, judge RAGAS, HKI |
| 10231045 | Irfan Zaki Riyanto | Backend modul pengadaan EPS, PT Komatsu RA | Prototipe (lebih cocok **Proyek**?) | 🟡 Substansi rapi | Bentuk TA, pembagian kerja tim, 39 KF terlalu lebar, ERD belum ada, lampiran & halaman awal kosong |
| 10231047 | Jonathan Cristopher Jetro | Rekam medis digital Klinik ITK | Prototipe | 🟡 | **Sensor data pasien di lampiran/screenshot**, TKT 5 & HKI, instrumen UAT, halaman awal |
| 10231032 | Djaky Abbyyu Fauzan Timumum | Asesmen AI di platform GuruPintar, SMPN 5 | Prototipe | 🟠 | Banyak sisa template + Abstract kosong, kontribusi vs fitur existing belum tegas, HKI/TKT, evaluasi akurasi AI |
| 10231051 | Maulana Malik Ibrahim | SIM PKL Platinum Hotel | Prototipe | 🟠 | **Abstrak ditulis seolah sudah ada hasil**, TKT/HKI, ERD & BPMN to-be belum ada, halaman awal |
| 10231059 | *(nama belum diisi)* | Benchmark SvelteKit vs Qwik City vs SolidStart | Skripsi (English) | 🔴 Dokumen belum utuh | Metodologi bagus, tapi semua bagian non-isi masih template, Table 3.1 & 3.2 kosong, uji statistik belum dipilih, 5 run terlalu sedikit |

🟢 tinggal poles · 🟡 perlu revisi sedang · 🟠 revisi cukup banyak · 🔴 belum layak dikumpulkan

## Pola masalah yang berulang (bisa disampaikan ke semua)
1. **Kewajiban bentuk Prototipe dilupakan.** 4 dari 5 proposal prototipe belum menyebut **TKT 5**, dan **5 dari 5 belum membahas HKI**, padahal keduanya wajib (Panduan 1.4.3). Yang mitranya industri (Komatsu, Platinum Hotel) juga perlu membereskan **kepemilikan hak cipta** sejak awal.
2. **Sisa template.** Placeholder `[...]`, keterangan `(14 pt, bold)`, dan kalimat panduan template di awal Bab 1/Bab 3 masih ada di hampir semua proposal.
3. **Halaman awal tidak lengkap.** 045, 047, dan 051 langsung mulai dari Kata Pengantar (tanpa sampul, pernyataan, dan lembar persetujuan).
4. **UAT tanpa angka.** Jumlah responden, instrumen, dan **ambang lulus** belum ditetapkan.
5. **Proses bisnis cuma as-is.** BPMN to-be, ERD, dan wireframe sering belum ada, padahal ini artefak utama SI.
6. **Daftar isi/gambar/tabel tidak sinkron** dengan isi, dan **dapus tidak konsisten** (ada yang disitasi tapi tidak di dapus, dan sebaliknya, serta gaya campur dkk./et al.).

## Catatan khusus untuk Bapak (tidak ada di file review mahasiswa)
- **10231032 (GuruPintar):** platform GuruPintar sudah ada lebih dulu, dan di Tabel 3.1 hampir semua fiturnya berstatus "Tersedia". Batas kontribusi mahasiswa dan status HKI-nya perlu Bapak putuskan, karena ini prototipe yang wajib HKI.
- **10231047 (Klinik ITK):** kalau sistem ini terkait dengan aplikasi klinik-itk yang sudah jalan di production, pastikan mahasiswa memakai data dummy/seeder. Lampiran A-nya berisi "bukti foto" spreadsheet rekam medis, jadi cek dulu apakah ada data pasien asli yang terlihat sebelum dokumen disebar ke penguji.
- **10231045:** layak dipertimbangkan pindah ke bentuk **Proyek** (ada mitra industri, metode yang sudah dikenal, dan kode diserahkan ke perusahaan).
- **10231059:** cek apakah penulisan full bahasa Inggris memang disetujui. Nama mahasiswanya tidak tercantum di dokumen, jadi file review dinamai dengan NIM + topik.
