# Review Laporan Sidang TA — 10231029

- **Nama:** Debora Intania Subekti
- **NIM:** 10231029
- **Bentuk TA:** Prototipe (Personal Extreme Programming), mitra PT XYZ
- **Status:** Pengerjaannya serius dan dokumentasinya tebal: 3 iterasi PXP lengkap dengan ERD per iterasi, unit test Vitest, black box, UAT, dan deployment. Masalah terbesarnya di **Bab 4.3 dan Bab 5: hasil pengujian cuma dihitung jumlah skenarionya, bukan hasilnya**. Rumusan masalah 3 belum terjawab. Selain itu, kewajiban Prototipe (TKT/HKI) dan batas kontribusi terhadap sistem awal perlu ditegaskan.

---

## Yang sudah oke
- Baseline-nya kuat: UAT sistem awal dengan **154 test case dan 21 failed**, lalu diterjemahkan jadi 17 rencana pengembangan. Ini cara yang sangat baik untuk TA pengembangan dari sistem yang sudah ada.
- PXP dijalankan konsisten (iteration initialization, design, implementation, system testing, retrospective). Ada juga user story tambahan hasil retrospective, jadi metodenya benar-benar dipakai, bukan sekadar disebut.
- Parameter pengujian (Tabel 4.35) punya indikator keberhasilan dan alasan pemilihan.
- Nama mitra disamarkan sesuai permintaan industri. Bagus.

---

## WAJIB diperbaiki sebelum sidang

### 1. Hasil pengujian belum dilaporkan sebagai hasil
Tabel 4.52, Gambar 4.37, dan Kesimpulan 3 **cuma berisi jumlah skenario** (61 unit, 66 black box, 209 UAT), bahkan dibandingkan dalam grafik. Jumlah skenario bukan hasil. RM 3 menanyakan "**bagaimana hasil pengujian** ... dalam memenuhi kebutuhan", jadi yang perlu dilaporkan:
- **Berapa yang lulus dan berapa yang gagal** per metode dan per parameter (misal 66/66 passed), lengkap dengan persentasenya.
- Kalau ada yang **gagal lalu diperbaiki**, ceritakan. Itu bukti iterasinya jalan.
- **Perbandingan sebelum dan sesudah**: dari 21 failed di UAT sistem awal, berapa yang sekarang lulus? Ini argumen terkuatmu, tapi malah belum ditulis. Buat tabel: 21 item failed awal → status setelah pengembangan.
- Grafik Gambar 4.37 (jumlah skenario) sebaiknya diganti grafik pass rate atau before-after.

### 2. UAT: siapa dan berapa penggunanya?
Bab 4 tidak menyebut **jumlah dan peran responden UAT** (berapa admin, berapa pekerja, lapangan atau kantor). Angka "209 skenario akumulasi" jadi sulit dimaknai: 209 itu skenario × responden? Jelaskan perhitungannya. Hasil UAT juga baru ada di **link Google Drive** (Lampiran I). Penguji butuh rekap di laporan, minimal tabel ringkas per responden.

### 3. Batas kontribusi terhadap sistem awal
Sistem awal dibangun oleh mahasiswa lain (8–30 Januari 2026). Penguji pasti bertanya "**yang kamu kerjakan yang mana?**" Tegaskan di Bab 1 dan Bab 4, misalnya dengan tabel: fitur yang sudah ada / fitur yang diperbaiki / fitur baru (31 US). Sebut juga persentase perubahan kode atau modul kalau bisa. Izin penggunaan source code dari pembangun awal dan PT XYZ sebaiknya dilampirkan (surat atau email).

### 4. Kewajiban bentuk Prototipe: TKT 5 dan HKI
Kata **TKT** dan **HKI/hak cipta** tidak ada sama sekali, padahal keduanya wajib untuk Prototipe (Panduan 1.4.3).
- TKT 5: sistem sudah di-deploy dan diuji pengguna asli di lingkungan mitra. Tulis itu sebagai pencapaian TKT.
- HKI: karena ada **pembangun awal** dan **PT XYZ** sebagai pemilik, perjelas rencana pencatatan hak cipta dan siapa saja pemegangnya.

### 5. Sisa proposal
- Kata pengantar masih "menyelesaikan penyusunan **proposal** Tugas Akhir", bertanggal 2 Mei 2026. Kata "proposal" muncul berkali-kali di sana.
- Bab 3 masih bentuk rencana ("akan diterapkan", "akan diuji"). Sesuaikan dengan bentuk laporan.

### 6. Serah terima dan kepemilikan akun cloud
Batasan 5 bilang biaya penyimpanan ke depan ditanggung PT XYZ, dan sistem sudah live di `safind.vercel.app`. Laporkan **akun Vercel/Supabase-nya milik siapa** (akun pribadimu atau akun PT XYZ), apakah sudah diserahkan, dan dokumentasi apa yang ikut diserahkan. Kalau masih akun pribadi, sistemnya berhenti begitu kamu lepas tangan. Lampirkan bukti serah terima.

---

## Sebaiknya diperbaiki
- **Alasan tidak mengukur kecepatan respon** ("berjalan di peramban dan memakai daya perangkat pengguna ... tidak relevan") **keliru**. Waktu respon web justru bergantung pada server, yaitu Supabase free tier dan Vercel. Ubah jadi "di luar batasan penelitian", jangan "tidak relevan". Lebih baik lagi kalau diukur sederhana, misal waktu muat halaman ujian di HP lewat jaringan seluler.
- **Batasan "tidak mencakup keamanan"**: wajar sebagai batasan, tapi sistem ini menyimpan data pekerja di cloud. Minimal sebut bahwa Row Level Security (RLS) Supabase aktif dan kunci `service_role` tidak ada di frontend. Penguji SI biasanya menyentil ini.
- **RM 1 dan latar belakang** mencampur dua hal: "uji coba awal terhadap 43 pekerja" (pemakaian April–Mei) dan "UAT pada perwakilan pekerja 17 April" (154 test case). Perjelas mana yang dipakai sebagai dasar evaluasi. Kronologinya juga dicek: UAT 17 April, padahal pemakaian baru April–Mei.
- **Rekomendasi 1** menyarankan penyempurnaan tampilan responsif, padahal parameter 5 (kemudahan penggunaan, responsif di HP) dinyatakan terpenuhi. Jelaskan apa yang masih kurang, atau ganti rekomendasinya.
- **Manfaat akademisi poin 3** menyebut "di bidang **pendidikan**". Konteksnya K3 industri.
- **Gambar ERD**: caption ganda "Gambar 4.6 ... Gambar 4.6 Entity Relationship Diagram 2", dan ERD iterasi 3 dijelaskan "Pada **Gambar 4.6** diatas" (harusnya 4.11). Nomor Tabel 4.14 juga dipakai dua kali.
- **Lampiran G** (gambar lebih jelas) cuma berisi link diagrams.net/Drive. Penguji membaca dokumen cetak atau PDF, jadi sisipkan gambarnya dalam resolusi tinggi (bisa halaman landscape).

---

## Minor / kerapian
- "pad`a", "pengeembangan", "reeal-time", "hhal", "pengimplementasiannnya", "infrastuktur".
- Kata pengantar: "Fakultas Sains dan Teknologi" kurang kata "Informasi".
- Bab 2 cukup gemuk (20+ subbab teori, termasuk HTTPS dan Git). Pangkas yang tidak dibahas lagi di Bab 4.

---

## Prioritas kerja
1. Laporkan hasil pengujian sebagai pass/fail dan before-after dari 21 failed awal. Revisi Tabel 4.52, Gambar 4.37, dan Kesimpulan 3.
2. Sebutkan responden UAT (jumlah dan peran) dan rekapnya di laporan.
3. Tegaskan batas kontribusi terhadap sistem awal, plus izinnya.
4. Tambahkan TKT 5 dan HKI. Laporkan serah terima dan kepemilikan akun cloud.
5. Bersihkan sisa proposal, betulkan alasan parameter kecepatan, dan rapikan minor.
