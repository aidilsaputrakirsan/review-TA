# Review Laporan Sidang TA — 10231008

- **Nama:** Ahmad Daffa Alfattah
- **NIM:** 10231008
- **Bentuk TA:** Prototipe (Extreme Programming)
- **Status:** Isinya sudah lengkap sampai Bab 5: ada 4 iterasi XP, white box, black box, dan SUS (skor 80,42). Tapi dokumennya **masih campuran proposal dan laporan akhir**. Bagian awal masih template, Bab 3 masih ditulis sebagai rencana, dan banyak penomoran serta rujukan silang yang salah. Kalau dibawa ke sidang dalam kondisi begini, penguji bakal sibuk di kerapian dan nggak sempat membahas substansinya.

---

## Yang sudah oke
- Masalahnya jelas dan relevan: website SITASI kurang nyaman dipakai di HP, dan notifikasinya pasif. Kamu juga jujur bahwa website-nya sebenarnya responsif, cuma pengalaman pakainya di HP yang kurang optimal. Itu bagus.
- Ada rujukan pendukung pendekatan "app melengkapi web, bukan menggantikan" (Das dkk., 2023).
- Iterasi XP-nya terstruktur: perencanaan dengan indikator keberhasilan, design, kode, unit test, refactoring, lalu black box.
- Refactoring-nya konkret, misalnya notifikasi dipindah ke job queue dan date-fns menggantikan `new Date()`.
- Black box iterasi 4 menguji kondisi foreground, background, dan terminated. Ini detail yang penting untuk push notification.

---

## WAJIB diperbaiki sebelum sidang

### 1. Dokumen masih "proposal"
- **Sampul** masih "Halaman Sampul [Disesuaikan dengan fakultas]".
- **Lembar Persetujuan dan Lembar Pengesahan: hapus saja.** Semua lembar yang ada tanda tangan pembimbing atau penguji (persetujuan, pengesahan, lembar revisi) sudah dibuat otomatis oleh SITASI, jadi nggak perlu ada di dokumen ini.
- **Kata pengantar** masih "menyelesaikan proposal tugas akhir", dengan tanggal 12 Mei 2026.
- **Bab 3** masih ditulis sebagai rencana ("akan diuji", "akan diminta"). Jadwal di Tabel 3.5 juga masih kosong. Ubah ke bentuk lampau atau isi sesuai realisasinya.
- **Gambar 3.3–3.9** (desain) dobel dengan wireframe di Bab 4. Pilih salah satu tempatnya.

### 2. Kewajiban bentuk Prototipe: TKT 5 dan HKI
Kata **TKT** dan **HKI/hak cipta** tidak ditemukan sama sekali di dokumen, padahal keduanya wajib untuk bentuk Prototipe (Panduan 1.4.3). Tambahkan:
- Penegasan bahwa prototipe mencapai **TKT 5** (sudah diuji di lingkungan relevan oleh pengguna asli, yaitu civitas SI). Taruh di batasan atau kesimpulan.
- Status atau rencana **pencatatan Hak Cipta** aplikasinya.

### 3. Data SUS belum bisa diverifikasi
- **Jumlah responden tidak disebut di Bab 4.** Berapa mahasiswa, berapa dosen, berapa tendik? Ini pertanyaan pertama yang akan diajukan penguji.
- **Angka di tabel rata-rata per butir SUS berbeda dengan angka di paragraf**: Q3 4,66 vs 4,63, Q7 4,14 vs 4,27, Q9 4,48 vs 4,43, Q4 2,00 vs 2,03, Q6 2,21 vs 2,13, Q8 1,79 vs 1,80, Q10 2,24 vs 2,33. Hitung ulang, lalu samakan.
- Kolom interpretasi Tabel 4.15 terpotong ("telah mem"). "Peringkat persentil" juga belum ada angkanya.
- Teks merujuk "Lampiran D" untuk data SUS, padahal datanya ada di **Lampiran G**. Lampiran G pun cuma berisi link Google Sheets. Tampilkan tabel skor per responden di lampiran.
- Kalau responden SUS mencakup dosen dan tendik, laporkan juga skor per peran, karena fitur tiap peran berbeda.

### 4. Rumusan masalah 1 menjanjikan perbandingan yang tidak diukur
RM 1 dan Tujuan 1 berbunyi "antarmuka yang **lebih responsif dan konsisten dibandingkan sistem berbasis website** yang memiliki beban muat data yang berat". Di Bab 4 **tidak ada pengukuran perbandingan** dengan website, baik waktu muat maupun SUS website versus aplikasi. Kesimpulan 1 juga cuma menyatakan aplikasinya "berhasil dikembangkan". Pilih salah satu:
- (a) Tambahkan pengukuran pembanding sederhana, misalnya waktu penyelesaian tugas yang sama di web mobile vs aplikasi, atau SUS website vs aplikasi; atau
- (b) Revisi bunyi RM 1 dan Tujuan 1 supaya tidak menjanjikan perbandingan.

### 5. Konsistensi lingkup: aktor, user story, iterasi
- **Jumlah aktor:** teks menyebut 3 (dengan istilah "Tenaga Didik"), sedangkan Tabel 4.1 berisi 4 (ada Koordinator Prodi). Koorprodi tidak punya satu pun user story. Hapus dari tabel, atau tambahkan fiturnya.
- **Iterasi 3 (Tendik)** mencakup verifikasi katalog dan pemantauan periode/jadwal, tapi user story Tendik hanya US-27 sampai US-29 (pengumuman). **Iterasi 4** menyebut sinkronisasi kalender, yang juga tidak punya user story.
- **Kesimpulan 1** menyebut "pendaftaran seminar dan sidang" dan "katalog skripsi" berhasil diimplementasikan, padahal fiturnya tidak ada di user story maupun pengujian. Kesimpulan cuma boleh memuat yang benar-benar dibangun dan diuji.
- **Batasan 4** bilang backend tidak dikembangkan, tapi di refactoring iterasi 4 kamu membuat `SendPushNotificationJob` di Laravel, dan registrasi token juga butuh endpoint baru. Jelaskan apa saja yang kamu tambahkan di backend.
- US-13 dipakai dua kali (Melihat Nilai Sidang dan Download Lembar Pengesahan). Nomori ulang.

### 6. White box testing tidak cocok dengan kodenya
- **Iterasi 1:** fungsi yang diuji adalah `handlePengajuanJudul`, tapi data uji UT-04 sampai UT-06 berbentuk `status: 'rejected', catatan` (data persetujuan dosen). Sebaliknya, **Iterasi 2** (persetujuan dosen) memakai data pengajuan judul (`judul, bidang, dosen1, dosen2`). Kelihatannya tertukar.
- Iterasi 2: `V(G) = 7 − 7 + 2 = 2`, bukan 3. Cek ulang jumlah edge dan node, dan **tampilkan flow graph-nya** di bab (sekarang cuma rumus).
- Kondisi `||` di `handlePengajuanJudul` (4 kondisi) sebenarnya menambah predicate node. Kalau dihitung per kondisi, V(G)-nya lebih dari 3. Minimal jelaskan asumsi hitungannya.
- "Skrip Jest dialihkan ke Lampiran B", padahal Lampiran B berisi wawancara dan white box ada di Lampiran E.

### 7. Black box
- **TC-11** (validasi log bimbingan) hasil yang diharapkannya disalin dari TC-10 ("alasan penolakan wajib diisi"). Perbaiki.
- Tabel black box di bab cuma 21 TC untuk 34 user story. Pastikan setiap US punya minimal 1 TC (boleh di lampiran), lalu buat tabel ringkasan cakupan (US → TC).
- Semua status PASS tanpa catatan bug yang ditemukan. Kalau memang ada bug yang diperbaiki selama iterasi, ceritakan. Itu justru bukti bahwa XP-nya berjalan.

---

## Sebaiknya diperbaiki

- **4.1.4 ERD**: paragrafnya disalin dari use case ("digambarkan melalui use case diagram"), dan gambarnya tidak ada ("Gambar 4."). Tampilkan ERD di bab, sedangkan kamus data tetap di Lampiran C.
- **Gambar 1.1** diberi judul "Diagram Fishbone", padahal isinya kerangka tugas akhir. Ganti judulnya.
- **Salah find-replace "Black Box"**: "beroperasi langsung pada sistem **Black Box** smartphone" (Bab 1) dan "struktur **Black Box** kode" (3.3.3.6). Cari semua kemunculan "Black Box" yang bukan konteks pengujian.
- **Latar belakang**: "World Health Organization (WHO) melalui We Are Social & Hootsuite". WHO tidak menerbitkan laporan itu. Sitasi langsung ke DataReportal/We Are Social, lengkap dengan tahun.
- **Visi ITK** masih "pada tahun 2025". Cek visi terbaru. Subbab 2.1 (profil ITK) sebenarnya juga bisa dipangkas.
- **Daftar pustaka belum lengkap dan belum urut abjad.** Yang disitasi tapi tidak ada di dapus: Pranawa (2023), Nawawi & Komalasari (2025), Sauro (2018), Usman & Gustalika (2022), Marwian (2023), Iyawa (2020), Antonius dkk. (2024), Fatwanto (2025), Zandonotto dkk. (2026), dan lain-lain. "Yusril dkk., 2021" di teks, tapi di dapus penulis pertamanya Larasati. Sumber SUS asli (Brooke, 1996) juga perlu masuk. Pakai Zotero/Mendeley supaya otomatis.
- **Urutan bagian akhir**: halaman "LAMPIRAN (14 pt, bold)" berisi template, muncul **sebelum** Daftar Pustaka. Urutannya: Daftar Pustaka → Lampiran. Hapus halaman templatenya.
- **Daftar isi, gambar, dan tabel tidak sinkron.** Penomoran Bab 2 di daftar isi berakhir di 2.13, padahal di isi sampai 2.19. Halamannya juga tidak cocok. Nomor tabel Bab 4 dobel (dua Tabel 4.3, dua Tabel 4.4, dua Tabel 4.15, "Tabel 4.14 ... Iterasi 3" padahal itu iterasi 4). Pakai caption dan daftar otomatis di Word/Docs.
- **Sisa copy-paste di Iterasi 4**: "Pada tahap perancangan Iterasi **5**", subjudul "**4.3.3.1** Pengkodean", "implementasi modul **dosen**", "Seluruh skenario ... Iterasi **2** dinyatakan lolos".
- **Rekomendasi** sudah oke. Tambahkan satu poin soal yang belum diuji, misalnya iOS dan performa dengan banyak pengguna, supaya nyambung dengan batasan.

---

## Minor / kerapian
- Kata pengantar: "bberkembang" → "berkembang". Item "Anak kicik" dan "Shoryu" boleh saja, asal formal secukupnya.
- Kesimpulan 1: "Pengujian fungsionalitas menggunakan menunjukkan ...", ada kata yang hilang ("menggunakan Black Box Testing").
- Spasi sebelum tanda baca: "Kalimantan .", "aktif .", "instan ,". Juga "didapatlan" → "didapatkan".
- Judul Lampiran G: "Pengujian Ssytem Usbality Testing" → "Pengujian System Usability Scale".
- Data Layer di Tabel 3.4: "repositori informasi utama menggunakan untuk ...", nama DBMS-nya hilang (MySQL?).

---

## Prioritas kerja
1. Ubah semua bagian "proposal" jadi laporan TA: sampul, kata pengantar, dan Bab 3 dalam bentuk lampau. Hapus lembar persetujuan dan pengesahan (sudah ada di SITASI).
2. Tambahkan TKT 5 dan HKI.
3. Lengkapi SUS (jumlah dan profil responden, angka yang konsisten, tabel di lampiran).
4. Selesaikan RM 1 (ukur perbandingan atau revisi rumusannya), lalu selaraskan aktor, user story, iterasi, dan kesimpulan.
5. Betulkan white box (data tertukar, V(G), flow graph) dan TC-11.
6. Rapikan ERD, dapus, daftar isi/tabel, sisa copy-paste, dan minor.
