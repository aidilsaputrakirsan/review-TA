# Review Laporan Sidang TA — 10211054

- **Nama:** Muhammad Akbar
- **NIM:** 10211054
- **Bentuk TA:** Proyek (BI Roadmap + IoT), mitra PT XYZ (AMDK)
- **Status:** Isinya runtut mengikuti BI Roadmap. Ada evaluasi infrastruktur teknis dan nonteknis, templat data baku, star schema, ETL Python, kalibrasi sensor, pengujian, dan SUS. Tulisannya ringkas dan jelas. **Tapi file yang dikumpulkan belum utuh**, dan ada klaim di rumusan masalah yang belum dibuktikan.

---

## Yang sudah oke
- Evaluasi **infrastruktur nonteknis** (standar penamaan, metadata, prosedur) yang ditindaklanjuti dengan templat data baku dan Panduan Pemeliharaan Data. Ini kontribusi nyata untuk mitra, bukan cuma dashboard.
- Data quality dicek (completeness dan lain-lain) sebelum ETL.
- Kalibrasi pH dua titik dan pembandingan TDS dan suhu dengan alat acuan, dengan selisih yang dilaporkan jujur.
- KPI S2 (43,9% terjual) sudah diberi catatan bahwa selisihnya bukan persediaan. Hati-hati yang bagus.
- Identitas responden SUS disamarkan.

---

## WAJIB diperbaiki sebelum sidang

### 1. File belum lengkap
- PDF **dimulai dari halaman ix (Abstrak)**. Halaman i–viii (sampul, pernyataan orisinalitas, pernyataan publikasi, kata pengantar) tidak ada di file.
- PDF **berakhir di halaman 107 (Bab 5)**. **Daftar Pustaka (hal. 108) dan Lampiran (hal. 112: wawancara, dokumentasi, dan lain-lain)** yang tercantum di daftar isi **tidak ada**, padahal Bab 4 merujuk Lampiran A. Kumpulkan file yang utuh.
- **Lembar Persetujuan dan Lembar Pengesahan** tidak perlu dimasukkan, karena semua lembar yang ada tanda tangan pembimbing atau penguji sudah dibuat otomatis oleh SITASI. Hapus juga entrinya dari daftar isi.
- Halaman **Daftar Notasi** kosong. Isi atau hapus.

### 2. Rumusan masalah menjanjikan "meningkatkan" yang tidak diukur
- RM/Tujuan 1: BI untuk "**membantu meningkatkan kinerja produksi dan penjualan**". Dashboard **memantau** kinerja, tidak meningkatkannya, dan peningkatan kinerja tidak diukur di Bab 4.
- RM/Tujuan 2: IoT "**meningkatkan efisiensi monitoring kualitas air**". Efisiensinya juga tidak diukur.
- Pilih salah satu:
  - (a) **Ukur**: misal waktu menyiapkan laporan bulanan (Excel manual vs refresh dashboard), atau waktu dari sampling sampai data bisa dilihat (catat manual vs tombol KIRIM). Cukup beberapa kali percobaan bersama admin dan QC.
  - (b) **Revisi rumusannya** menjadi "untuk memantau/menyajikan ..." supaya sesuai dengan yang benar-benar kamu buktikan.

### 3. Batas keandalan data IoT
- Sensornya kelas modul (DFRobot). Selisih TDS pada air keran sampai **13–15 ppm (sekitar 25%)**, dan **kekeruhan hanya dalam volt, bukan NTU**.
- Artinya data IoT **belum bisa dipakai untuk menilai kepatuhan terhadap standar mutu AMDK** (yang memakai satuan NTU, ppm terkalibrasi, dan seterusnya). Panel "kepatuhan TDS" di dashboard perlu diberi catatan, atau batasnya dijelaskan.
- Tambahkan batasan proyek yang tegas: IoT adalah **alat bantu indikatif**, bukan alat ukur resmi QC. Batasan 2 sudah menyebut "tidak menggantikan prosedur QC", tapi soal akurasi dan satuan belum.

### 4. Deployment: dashboard diakses bagaimana?
Dashboard dibangun di **Power BI Desktop** pada laptop mitra (AMD A4-9120e, RAM 8 GB). Jelaskan di 4.6:
- Siapa yang membuka dashboard dan di perangkat mana. Apakah pimpinan harus datang ke laptop admin?
- Apakah ada **publish ke Power BI Service** atau berbagi berkas `.pbix`/PDF? Kalau tidak, tulis sebagai batasan dan rekomendasi.
- Bagaimana **serah terima** ke mitra: aplikasi ETL, database `dw_ptxyz`, `.pbix`, perangkat IoT, dan panduan. Untuk bentuk Proyek, lampirkan **berita acara serah terima atau surat keterangan mitra**.

---

## Sebaiknya diperbaiki
- **SUS dengan 5 responden** wajar untuk skala UMKM atau divisi. Tapi tulis **peran** responden (misal 1 manajer, 2 admin, 2 QC) tanpa nama, supaya terlihat dashboard dinilai oleh pengguna yang tepat. Tandai juga hasilnya sebagai indikatif.
- **Bab 2 berjudul "METODOLOGI"**, padahal isinya tinjauan pustaka (penelitian terdahulu dan teori). Cek template Proyek, biasanya "Tinjauan Pustaka". Metode BI Roadmap bisa tetap jadi subbab.
- **Latar belakang** dibuka dengan kebutuhan air minum 2 liter per hari dan efek dehidrasi ke otak. Itu terlalu jauh. Pangkas dan langsung masuk ke masalah data di PT XYZ.
- **Persentase Terjual 43,9%** (penjualan kurang dari setengah produksi) cukup ekstrem. Pastikan bukan karena data penjualan yang belum lengkap (kamu sendiri mencatat harga per dos dan wilayah pelanggan belum lengkap). Kalau memang begitu, sebutkan di batasan data.
- **Batasan proyek** cuma 3 poin. Tambahkan: periode data (2025), Power BI Desktop (bukan Service), dan IoT sebagai prototipe di satu titik sampling.
- **Kesimpulan 3** sebaiknya menjawab RM 3 tentang "membantu pengambilan keputusan" dengan contoh konkret keputusan atau insight yang muncul dari dashboard (misal pelanggan atau wilayah terbesar, bulan reject tertinggi).

---

## Minor / kerapian
- Header tabel terpotong ("Ulang an", "Pemban ding", "iot_kualitas_ air").
- Pastikan semua sumber gambar sensor dari dfrobot.com juga masuk daftar pustaka (setelah dapusnya dimasukkan).

---

## Prioritas kerja
1. Kumpulkan file utuh (halaman awal, daftar pustaka, lampiran). Hapus lembar persetujuan dan pengesahan.
2. Selesaikan klaim "meningkatkan": ukur atau revisi RM dan tujuan.
3. Tegaskan batas akurasi IoT (volt vs NTU, selisih TDS).
4. Jelaskan cara akses dashboard dan serah terima ke mitra, plus berita acaranya.
5. Rapikan sisanya.
