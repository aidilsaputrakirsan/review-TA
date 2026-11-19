# Review Proposal TA — 10231045

- **Nama:** Irfan Zaki Riyanto
- **Judul:** Rancang Bangun Modul Pengelolaan dan Pemantauan Pengadaan pada Sistem E-Procurement Menggunakan Metode Extreme Programming (Studi Kasus: PT Komatsu Remanufacturing Asia)
- **Bentuk TA:** Ditulis sebagai Prototipe (Bab 3 "Rancangan Prototipe")
- **Status:** Substansinya salah satu yang paling rapi. Tapi ada isu **bentuk TA** dan **pembagian kerja tim** yang harus dibereskan dulu sebelum Sempro.

---

## Yang sudah oke
- Latar belakang kuat. Masalahnya jelas (rekap Excel, PO belum tercatat, lama penanganan), didukung wawancara dengan narasumber yang disebut peran dan namanya.
- Abstrak dan Abstract sudah lengkap dan nyambung dengan isi.
- KF, KNF, dan user story detail dan konsisten satu sama lain. Use case juga dipecah per area.
- Metode pengujian (basis path + cyclomatic complexity + Pest) dijelaskan dengan benar dan masuk akal untuk fokus backend.
- Ada catatan bahwa data uji dipisah dari data operasional perusahaan. Bagus.

---

## WAJIB diperbaiki sebelum daftar Sempro

### 1. Bentuk TA: Prototipe atau Proyek?
Kamu pakai template **Prototipe**, padahal karakter TA-mu lebih pas ke **Proyek** (Panduan 1.4.2):
- Ada **mitra industri** (KRA), dan solusinya dirancang dengan metode yang sudah dikenal. Ini persis ciri Proyek.
- Kalau tetap Prototipe, ada dua kewajiban yang belum kamu bahas:
  - **TKT 5** belum disebut sama sekali.
  - **HKI wajib** (1.4.3 poin 7). Masalahnya, di 1.4 dan 3.3.9 kode sumber **diserahkan ke perusahaan**. Siapa pemegang hak ciptanya? Ini bisa jadi masalah serius.

→ **Diskusikan dengan pembimbing minggu ini.** Kalau pindah ke Proyek, struktur Bab 3 ikut template proyek (s.itk.ac.id/template_proyek), dan kamu perlu bagian evaluasi kelayakan/efektivitas bersama mitra.

### 2. Ini TA tim, jadi batas kerjamu harus jelas
Panduan bilang TA kelompok tetap **dinilai individu**. Sekarang baru ada kalimat "frontend dikerjakan anggota tim lain". Tambahkan:
- Nama/NIM anggota tim dan modul masing-masing (tabel kecil cukup).
- Bagian **mana** dari EPS yang kamu kerjakan dan mana yang bukan. Analisis kebutuhan disebut "dikerjakan bersama", jadi jelaskan bagianmu di analisis itu.
- **Risiko ketergantungan:** UAT-mu baru bisa jalan kalau frontend temanmu siap. Apa rencanamu kalau frontend telat? Misalnya pengujian tetap via Pest/feature test, dan UAT dijadwalkan ulang.

### 3. Lingkup terlalu lebar dibanding judul
Judulnya "**pengelolaan dan pemantauan** pengadaan", dan latar belakang fokus ke pencatatan PO + monitoring. Tapi KF-mu ada **39 butir**, termasuk:
- Pemilihan vendor, permintaan penawaran, perbandingan penawaran (KF-14 s/d KF-22).
- **Rekomendasi metode pengadaan** (KF-14) dan **kinerja/peringkat vendor** (KF-13). Bagaimana rekomendasi dan kinerja ini dihitung? Belum ada penjelasan aturannya sama sekali.

Saran:
- Kasih **prioritas** (misal MoSCoW: Must/Should/Could), supaya jelas mana yang wajib selesai untuk TA.
- Kalau rekomendasi dan kinerja vendor tetap masuk, **tuliskan aturan/rumusnya**. Kalau nggak, keluarkan dari lingkup.
- Pastikan judul memang mencakup proses pemilihan vendor, atau persempit KF-nya.

### 4. Desain data (ERD) belum ada
Kamu fokus di **backend**, tapi Bab 3 belum punya ERD atau class diagram. Teori ERD di 2.1.10 sudah ditulis, tapi nggak dipakai. Untuk TA backend, **ERD itu artefak utama**. Tambahkan minimal ERD awal untuk entitas inti: permintaan, item, vendor, penawaran, PO, riwayat status, dan PIC.

### 5. Lampiran bukti mitra belum ada
Di latar belakang kamu mengutip wawancara dengan Risyal, Anggara, dan Andhika, tapi **lampirannya kosong**. Isinya masih teks template "Lampiran merupakan data ... (12 pt, 1.5 spasi)". Lampirkan:
- Ringkasan/notulensi wawancara (tanggal, narasumber, poin temuan).
- Surat atau bukti kesediaan mitra (kalau ada).
- Contoh struktur rekap Excel yang sekarang dipakai (boleh disamarkan).

### 6. Halaman awal hilang
File dimulai dari Kata Pengantar (hal. 2). **Sampul, pernyataan orisinalitas, dan pernyataan publikasi tidak ada**, padahal tercantum di daftar isi. Lembar persetujuan tidak perlu dibuat, hapus saja dari daftar isi karena sudah ada di SITASI. Nomor halaman di daftar isi juga nggak cocok (Kata Pengantar tertulis hal. 6, aslinya hal. 2).

---

## Sebaiknya diperbaiki

- **Rumusan masalah 2 / tujuan 2:** "pemeriksaan ketepatan informasi pemantauan" itu diukurnya bagaimana? Definisikan, misalnya: lama penanganan dan jumlah permintaan tertunda dari sistem dibandingkan dengan perhitungan manual pada N data sampel, lalu targetnya 100% sama.
- **UAT** ada di kerangka, prosedur, dan jadwal, tapi nggak ada di rumusan masalah/tujuan. Masukkan atau sebut eksplisit sebagai pendukung. Tentukan juga **kriteria penerimaan**: siapa responden dan berapa skenarionya.
- **BPMN** baru as-is (Gambar 3.2). Tambahkan **to-be** supaya kelihatan bagian proses mana yang diubah oleh EPS.
- **Tabel penelitian terdahulu** belum punya kolom "perbedaan/relevansi dengan penelitian ini". Tambahkan, karena di situ kebaruanmu kelihatan.
- Rujukan MySQL ke Nasution & Permana (2025), paper helpdesk PLN, terasa dipaksakan. Cukup pakai dokumentasi resmi (Oracle) yang sudah kamu cantumkan.

---

## Minor / kerapian
- `DAFTAR NOTASI (14 pt, bold)` dan `LAMPIRAN (14 pt, bold)`: hapus keterangan format template. Daftar notasi kosong, isi atau hapus.
- Daftar isi ≠ isi: daftar isi menulis "2.1.4 Arsitektur Tiga Lapisan" tapi isi "Three-Layer Architecture". Daftar isi "3.3.8 System Testing", isi "3.3.8 Testing". 3.3.9 Release belum masuk daftar isi.
- Hal. 33 (setelah tabel penelitian terdahulu) kosong.
- **Dapus:**
  - "Liu dkk. (2024)" disitasi di 2.1.12, tapi **tidak ada di dapus**.
  - Hijriani dkk. (2020) ada di dapus tapi **tidak disitasi**.
  - Teks menulis "Ramdany dkk. (2024)", dapus "Ramdany, S. (2024)" (penulis tunggal). Samakan.
  - Ratmana dkk. (2026) belum ada DOI/URL.
  - Gaya campur: di teks "dkk.", di dapus "et al.", "pp.", "Available at". Ikuti panduan penulisan ITK secara konsisten (bandingkan dengan template).
- Sitasi gambar "(Wonoseto dkk, 2023)" kurang titik → "dkk.,".

---

## Prioritas kerja
1. Putuskan bentuk TA (Proyek vs Prototipe) bareng pembimbing. Kalau Prototipe, bahas TKT 5 + HKI.
2. Pertegas pembagian kerja tim + rencana kalau frontend telat.
3. Persempit/prioritaskan KF, jelaskan aturan rekomendasi & kinerja vendor.
4. Tambah ERD + BPMN to-be + lampiran wawancara.
5. Lengkapi halaman awal, rapikan daftar isi & dapus.
