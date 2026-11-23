# Review Laporan Sidang TA — 10231061

- **Nama:** Muhammad Bagas Setiawan
- **NIM:** 10231061
- **Bentuk TA:** Skripsi (eksperimen kuantitatif)
- **Status:** Secara metodologi ini **salah satu yang paling kuat**. Ada structural parity, 5 skenario, otomasi Maestro, warm-up dibuang, interleaved run, n = 20, Welch t-test, Cohen's d, dan data mentah dilampirkan. Revisinya fokus ke **validitas lingkungan uji (emulator/simulator)**, **beberapa hasil yang janggal dan perlu dijelaskan**, **ketelitian statistik**, dan **klaim yang melebihi data**.

---

## Yang sudah oke
- Desain eksperimennya bersih: hanya mekanisme styling yang berbeda, data sintetis deterministik, dan pilot test sebelum pengambilan data final.
- Pelaporannya lengkap: mean ± SD, median ± IQR, uji hipotesis, effect size, overhead %, dan boxplot.
- Kamu sudah memperhatikan beda **signifikan secara statistik** vs **berdampak secara praktis** (kasus FPS iOS 59,58 vs 59,72). Itu kedewasaan analisis yang bagus.
- Rekomendasinya praktis (pola hibrida) dan nyambung dengan data.

---

## WAJIB diperbaiki sebelum sidang

### 1. Lembar pengesahan dihapus saja
Halaman **Lembar Pengesahan** dihapus, karena lembar persetujuan, pengesahan, dan revisi yang ada tanda tangan pembimbing atau penguji sudah dibuat otomatis oleh SITASI.

### 2. Validitas lingkungan uji: emulator dan simulator
Semua data berasal dari **Android Emulator dan iOS Simulator di MacBook Air (Apple Silicon)**. Ini batasan yang serius, dan penguji hampir pasti menyorotnya:
- **iOS Simulator tidak mengemulasi hardware iPhone.** Simulator menjalankan kode secara native di CPU Mac, jadi angka iOS-mu adalah performa **di Mac**, bukan di iPhone.
- **Android Emulator** di-host GPU dengan JS FPS sekitar 26–28. Itu jauh di bawah 60 FPS, sehingga kondisi dasarnya sudah tidak representatif.
- Tambahkan subbab **Ancaman Validitas (Threats to Validity)** di Bab 4 atau 5 yang membahas ini secara jujur: internal, external, dan construct validity.
- **Lunakkan klaim di kesimpulan.** Ganti "terbukti" dengan "pada lingkungan emulator/simulator". Rekomendasi untuk "perangkat low-end" **tidak didukung data**, karena tidak ada perangkat fisik yang diuji. Pindahkan ke saran.
- Kalau masih sempat, **uji satu perangkat Android fisik** untuk Skenario 4 saja. Itu sudah sangat memperkuat temuan utamamu.

### 3. Spesifikasi lingkungan tidak konsisten
- Batasan 5 menyebut **Pixel 7**, sedangkan 4.2.1.2 menyebut **Pixel 7 Pro**.
- 4.2.1.3 menyebut **"iPhone 17 Pro (iOS 18.0) via Xcode 16"**. Simulator iPhone 17 Pro tidak tersedia di iOS 18/Xcode 16. Cek ulang versi runtime yang benar-benar dipakai (lihat di Xcode → Settings → Platforms) dan tulis apa adanya. Untuk riset benchmark, salah versi itu fatal.

### 4. Hasil janggal yang belum dijelaskan
- **Cold Launch iOS:** NativeWind **lebih cepat signifikan** (−16,48%, p = 0,0177). Secara teori, lapisan tambahan tidak mungkin membuatnya lebih cepat. Kemungkinan besar ada **confound** (urutan eksekusi, cache, atau ukuran bundel). Bahas ini di pembahasan, jangan cuma dilabeli "Tidak Ada Penalti (Pre-compiled)".
- **CPU < 1,5% untuk semua skenario.** Untuk render 1.000 item atau transisi layar, angka ini terlalu rendah. Kemungkinan sampling `ps`/adb menangkap rata-rata periode idle, bukan puncak saat render. Jelaskan metode sampling CPU (interval dan jendela waktu). Kalau tidak bisa dipertanggungjawabkan, akui sebagai keterbatasan metrik.
- **RSS iOS** pada skenario scroll: 117,76 MB (StyleSheet) vs 202,13 MB (NativeWind). Selisih sekitar 85 MB itu besar sekali dibanding skenario lain. Jelaskan penyebabnya, atau cek apakah pengukurannya konsisten (proses yang diukur sama?).
- **SD Android sangat besar** (misal render 395,78 ± 115,48 ms; transisi ± 157 ms). Ini wajar untuk emulator, tapi artinya hasil Android yang "tidak signifikan" bisa saja karena noise, bukan karena tidak ada beda. Sebutkan ini.

### 5. Statistik: normalitas dan koreksi multiple comparison
- Kamu menjalankan **10 uji t** (5 skenario × 2 platform). Tanpa koreksi, peluang false positive naik. Terapkan **koreksi Holm atau Bonferroni** dan laporkan p yang sudah dikoreksi. Kemungkinan besar Skenario 4 tetap signifikan, jadi temuan utamamu aman.
- **Uji normalitas** (Shapiro–Wilk) belum dilaporkan, padahal t-test berasumsi data mendekati normal. Laporkan hasilnya. Untuk kelompok yang tidak normal, tambahkan **Mann–Whitney U** sebagai pembanding.
- Poin 1 di "Analisis Hasil Uji Hipotesis" berjudul "Penolakan H0 secara **konsisten** pada Skenario **Transisi** dan Gaya Dinamis", padahal transisi di Android **tidak signifikan** (p = 0,8234). Perbaiki judul poinnya.

### 6. Paritas Skenario 4 (Dynamic Styling) perlu ditunjukkan
Temuan utamamu ada di Skenario 4. Penguji akan bertanya: **apakah cara toggle tema di dua varian benar-benar setara?** (StyleSheet memakai dua objek gaya yang sudah dibuat, sedangkan NativeWind memakai `dark:` dan context.) Tampilkan potongan kode toggle tema kedua varian berdampingan, lalu jelaskan kenapa perbandingannya adil.

---

## Sebaiknya diperbaiki
- **Lampiran C (Source Code dan Video Pengujian)** isinya kosong, cuma judul. Untuk riset benchmark, **reprodusibilitas itu kunci**. Cantumkan link repo (dengan tag atau commit), dataset `final_telemetry.jsonl`, dan skrip analisis statistiknya.
- **Hipotesis** masih generik (satu pasang H0/H1 untuk semua). Lebih rapi kalau dirumuskan per metrik, atau minimal sebutkan bahwa hipotesis berlaku per skenario dan platform.
- **Bab 3.4 "Rencana Jadwal Penelitian"** masih bentuk rencana. Sesuaikan dengan laporan akhir, atau hapus kalau template tidak mewajibkan.
- **Versi NativeWind** v4.0.36 dengan tailwindcss v3.3.2. Sebutkan alasan memilih versi ini, dan bahwa hasil bisa berbeda di versi lain (misal NativeWind v5).
- **Riwayat Penulis**: "program studi **S1-Teknik**", harusnya Sistem Informasi. Halaman **Biodata Penulis** dobel dengan Riwayat Penulis. Pilih salah satu, dan jangan cantumkan alamat rumah lengkap.

---

## Minor / kerapian
- Kata pengantar: poin 4 terpotong ("Kedua orangtua saya yang selalu memberikan"). Tanggal "Maret 2026" perlu disesuaikan.
- Pakai "saya" atau "kami" secara konsisten (kata pengantar campur keduanya).
- Notasi rusak hasil copy dari equation editor: "Penolakan H0H_0H0​", "10 −7 ;". Cek semua rumus dan simbol.
- Header tabel terpotong per suku kata ("Sken ario", "DYNAMI C_STYLI NG", "APP_LAUN CH"). Lebarkan kolom atau kecilkan font tabel.

---

## Prioritas kerja
1. Tambahkan subbab ancaman validitas dan lunakkan klaim (emulator/simulator). Idealnya tambah 1 perangkat fisik untuk Skenario 4.
2. Betulkan spesifikasi lingkungan (Pixel 7 vs 7 Pro, versi iOS/Xcode).
3. Jelaskan hasil janggal: cold launch iOS, CPU < 1,5%, dan RSS scroll iOS.
4. Tambahkan normalitas, koreksi Holm, dan Mann–Whitney. Tampilkan paritas kode Skenario 4.
5. Hapus lembar pengesahan, isi Lampiran C (repo dan dataset), lalu rapikan minor.
