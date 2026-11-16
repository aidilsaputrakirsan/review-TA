# Review Proposal TA — 10231059

- **Nama:** *(belum tercantum di dokumen, semua masih placeholder)*
- **Judul (dari Abstract):** Comparative Analysis of Load and Interaction Performance in Svelte, Qwik, and SolidJS Using Google Lighthouse
- **Bentuk TA:** Skripsi (eksperimen kuantitatif, ditulis dalam bahasa Inggris)
- **File:** `proposal/10231059_Undergraduate Thesis_V1.pdf`
- **Status:** **Substansi Bab 1–3 kuat secara metodologi**, salah satu yang paling "riset" di antara proposal-proposal ini. Tapi dokumennya **belum layak dikumpulkan**: hampir semua bagian non-isi masih template, dan ada tabel kunci yang masih kosong.

---

## Yang sudah oke 👍
- Gap penelitian jelas dan spesifik: belum ada perbandingan SvelteKit vs Qwik City vs SolidStart yang mengukur **load-phase + post-load interaction** di setup yang sama.
- Pemahaman teknisnya bagus. Hydration vs resumability dijelaskan dengan benar, termasuk catatan bahwa resumability bisa memindahkan beban ke fase interaksi.
- Kamu jujur soal batasan: lab interaction latency **bukan** field INP p75. Ini detail yang jarang diperhatikan mahasiswa.
- Variabel penelitian (independen, dependen, kontrol) didefinisikan di Tabel 3.3, dan kriteria "functional equivalence" ditulis eksplisit.

---

## WAJIB diperbaiki sebelum daftar Sempro 🔴

### 1. Hampir semua bagian non-isi masih template
- **Sampul**: cuma tulisan "Halaman Sampul".
- **Lembar persetujuan**: `"JUDUL PROPOSAL TUGAS AKHIR"`, `[Nama Mahasiswa]`, `NIM. [NIM]`, nama pembimbing kosong.
- **Kata pengantar**: 100% template (`[JUDUL TUGAS AKHIR ...]`, `[Nama Prodi]`, "4. dst.").
- **Abstrak (Indonesia)**: 100% template, judulnya pun belum diisi.
- **Abstract**: judul sudah ada, tapi **isinya masih teks template** ("Abstract must be in English ..."), dan nama/NIM/supervisor masih placeholder.
- **Lampiran A/B/C kosong**, dan **Riwayat Penulis** masih template ("lahir di Balikpapan pada 31 Xxxx 2003 ..."). Riwayat penulis itu untuk laporan akhir, bukan proposal. Hapus.

### 2. Tabel kunci di Bab 3 masih kosong
- **Table 3.1 Experimental Environment Configuration**: kolom konfigurasinya **kosong semua** (CPU, RAM, OS, versi Chrome, Lighthouse, Node, versi framework, throttling). Untuk riset benchmark, ini **inti reprodusibilitas**. Isi dengan spesifikasi yang akan kamu pakai.
- **Table 3.2 Predefined Interaction Workflows**: I1, I2, I3 **belum ada isinya**. Tentukan sekarang, misalnya I1 = klik tombol toggle filter, I2 = ketik di input search, I3 = sort tabel dashboard. Sebutkan target element dan expected visible update.

### 3. Rencana analisis statistik masih menggantung
Di 2.9.3 kamu bahas hypothesis testing, tapi di 3.3.9 tertulis "statistical procedure is finalized based on the actual experimental design". Di proposal ini **harus sudah diputuskan**:
- Uji yang dipakai. Dengan 3 grup dan data latency yang biasanya nggak normal: **Kruskal–Wallis + post-hoc Dunn (koreksi Bonferroni/Holm)**, atau ANOVA kalau asumsi terpenuhi (cek dengan Shapiro–Wilk).
- **α** (misal 0,05).
- **Rumusan H0/H1** untuk tiap metrik.

### 4. Jumlah run terlalu sedikit untuk uji inferensial
**5 run Lighthouse** per kombinasi itu cukup untuk dapat median (sesuai Heričko), tapi **terlalu kecil untuk uji signifikansi** yang kuat. Saran: naikkan ke ≥ 20–30 run per kombinasi (pakai script otomatis, jadi murah). Jumlah repetisi interaksi juga masih "determined separately ... documented before final data collection". **Tetapkan angkanya sekarang.**

### 5. Konsistensi istilah INP
- RQ (b) dan Objective (b) bilang diukur dengan "**Interaction to Next Paint (INP) timespan audits**".
- Tapi background, scope (poin 4), dan prosedur bilang yang diukur adalah **lab interaction latency via Event Timing API**, *bukan* INP.
- Scope poin 3 juga masih menyebut "Interaction to Next Paint (INP) and its subparts".
→ Samakan. Saran: di RQ/objective pakai "post-load interaction latency (input delay, processing duration, presentation delay) measured via Event Timing API", lalu sebut INP sebagai konsep acuan saja.

---

## Sebaiknya diperbaiki 🟡

- **Judul ≠ isi.** Judul menyebut "Svelte, Qwik, and SolidJS", padahal objek penelitiannya **SvelteKit, Qwik City, SolidStart** (kamu sendiri menegaskan ini di 3.3.3). Samakan judul. Judul juga cuma menyebut "Google Lighthouse", padahal kamu pakai Event Timing API juga.
- **Versi framework.** Di dapus ada "Solid 2.0 RC (2026)". Kunci versi tiap framework (major.minor) di Table 3.1, dan jelaskan alasan memilih versi itu. Hasil benchmark sangat sensitif terhadap versi.
- **Validasi functional equivalence.** Kriterianya sudah ada, tapi cara memverifikasinya belum. Misalnya: checklist visual + jumlah elemen DOM target dihitung via script + ukuran payload API sama.
- **Lingkungan server.** Scope poin 5 bilang "controlled server environment", tapi localhost atau VPS? Jaringan lokal atau internet? Ini memengaruhi FCP/LCP. Tulis eksplisit.
- **Bahasa.** Pastikan penulisan full bahasa Inggris memang disetujui pembimbing/prodi. Kalau iya, **konsisten**. Masih ada heading Indonesia: "3.1 Garis Besar Penelitian", "3.2 Diagram Alir Penelitian", "Halaman Sampul", "ABSTRAK (14pt)", "LAMPIRAN".
- **Tabel penelitian terdahulu** baru sekitar 4 studi. Tambah, terutama yang membandingkan meta-framework SSR atau yang memakai INP/Event Timing.

---

## Minor / kerapian 🟢
- **Daftar isi rusak:** judul subbab dobel. 2.2, 2.3, dan 2.4 semuanya "Web Application Rendering Architectures". 2.5, 2.6, dan 2.7 semuanya "Operational Workload Scenarios". 2.2.1 sama dengan 2.1.1. Perbaiki heading di isi, lalu update daftar isi.
- **Daftar pustaka berantakan.** Banyak entri tanpa nama jurnal/volume/DOI. Contoh:
  - "Equity & Pati (2025) ... A Comparative Analysis with." (terpotong, ada karakter rusak `â•ﬁ`).
  - "Gieda & Miłosz (2026) ... 38(May 2025), 1–5" (nama jurnal hilang).
  - "Deloitte (2020). Milliseconds Make Millions." (tanpa URL).
  - "Carniato Ryan" seharusnya "Carniato, R.".
  - "AlexSoft" seharusnya "AltexSoft".

  Pakai Zotero/Mendeley, lalu cek ulang semua entri satu per satu.
- Sumber blog (dev.to, AltexSoft) untuk teori inti sebaiknya diganti rujukan akademik atau dokumentasi resmi.
- Nama file masih "V1", sedangkan yang lain sudah V2. Pastikan ini versi terbaru.

---

## Prioritas kerja
1. Isi semua bagian template (sampul, persetujuan, kata pengantar, Abstrak, Abstract). Hapus riwayat penulis.
2. Isi Table 3.1 (environment) dan Table 3.2 (interaction workflows).
3. Tetapkan uji statistik, α, H0/H1, dan jumlah run (naikkan dari 5).
4. Samakan istilah INP vs lab interaction latency, dan samakan judul dengan objek penelitian.
5. Rapikan daftar isi dan daftar pustaka.
