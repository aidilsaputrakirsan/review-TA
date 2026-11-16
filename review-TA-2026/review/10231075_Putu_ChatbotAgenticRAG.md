# Review Proposal TA — 10231075

- **Nama:** Putu Ngurah Semara
- **Judul:** Prototipe Chatbot Agentic RAG Lokal untuk Layanan Informasi Tugas Akhir, Kerja Praktik, dan Magang
- **Bentuk TA:** Prototipe (metode PXP)
- **File:** `proposal/10231075_Proposal TA_V2.pdf`
- **Status:** **Paling siap** di antara proposal-proposal ini. Struktur lengkap, TKT 5 sudah dibahas, dan tujuan punya indikator keberhasilan. Yang perlu dipertajam: **desain evaluasi** (baseline, jumlah soal, target angka) dan beberapa detail teknis.

---

## Yang sudah oke 👍
- Latar belakang runtut: dokumen tersebar + panjang + sering berubah → LLM halusinasi → RAG → RAG linier belum bisa pertanyaan kondisional → Agentic RAG. Rujukannya juga baru (2025–2026).
- **Contoh kondisional diambil langsung dari Panduan TA** (≥120 SKS, tenggat sidang 14–45 minggu), dan sudah saya cek sesuai panduan. Ini bikin kebutuhan tool calling jadi konkret.
- **TKT 5** sudah disebut eksplisit di latar belakang, batasan, dan abstrak.
- **Setiap tujuan punya indikator keberhasilan.** Jarang ada yang begini. Contohnya tujuan 2: "tidak munculnya potongan dokumen versi lama setelah dokumen diganti".
- Penilaian akurasi dan halusinasi oleh dua penilai independen (bukan pengembang). Bagus.
- Jadwal sudah memperhitungkan aturan jarak Sempro–Sidang (21 minggu).

---

## WAJIB diperbaiki sebelum daftar Sempro 🔴

### 1. Baseline pembanding terlalu lemah
Kriteria tujuan 4: "akurasi lebih tinggi & halusinasi lebih rendah **dibanding LLM tanpa retrieval**". Itu hampir pasti menang, jadi penguji akan bilang "ya jelas lah".
Klaim kebaruanmu adalah **Agentic** RAG vs RAG **linier** (kritikmu ke Saman dkk., 2025). Jadi tambahkan pembanding:
- **(a) LLM tanpa retrieval**: tetap boleh dipakai sebagai batas bawah.
- **(b) RAG linier (naive)** dengan model, embedding, dan chunking yang sama.
- **(c) Agentic RAG**: sistemmu.

Terutama untuk pertanyaan **kondisional** (kelayakan/tenggat), tunjukkan bahwa (c) lebih baik dari (b). Di situ kontribusimu kelihatan.

### 2. Desain dataset uji & target angka belum ditetapkan
Di 3.3.11 belum ada:
- **Jumlah pertanyaan uji** dan komposisinya (misal 60 soal: 20 TA, 15 KP, 15 Magang, 10 out-of-scope, termasuk N soal kondisional).
- **Nilai k** untuk Recall@k (misal k = 3 dan 5).
- **Target minimal** tiap metrik, misalnya MRR ≥ 0,5 (merujuk Saman dkk.), faithfulness ≥ 0,8, dan latensi median < X detik. Tanpa target, penguji susah menilai "berhasil atau tidak".
- **Kesepakatan antar-penilai**: laporkan Cohen's kappa sebelum diskusi konsensus.

### 3. RAGAS butuh LLM "judge". Pakai apa?
RAGAS (faithfulness, answer relevance, context relevance) menghitung skornya **pakai LLM sebagai evaluator**. Kalau judge-nya model cloud, itu bertentangan dengan klaim "seluruh pemrosesan lokal" dan "dokumen tidak dikirim ke pihak ketiga". Tulis eksplisit model judge-nya. Kalau lokal, sebut modelnya dan akui keterbatasannya.

### 4. HKI belum disebut
TKT 5 sudah, tapi **HKI wajib** untuk bentuk Prototipe (Panduan 1.4.3 poin 7) belum disebut sama sekali. Tambahkan rencana pencatatan Hak Cipta program komputer di manfaat/luaran.

---

## Sebaiknya diperbaiki 🟡

- **Lingkungan UAT/deploy.** Batasan 2 bilang pengembangan di PC lokal (Threadripper + RTX 3090). Untuk TKT 5 ("lingkungan relevan") dan UAT oleh mahasiswa: mahasiswa akses chatbot-nya dari mana? LAN kampus? Tunneling? Server ITK? Tulis rencana hosting saat UAT dan berapa pengguna bersamaan yang realistis untuk model 9B di satu GPU.
- **UAT:** sebut jumlah responden mahasiswa. **Administrator cuma 1 dosen**, jadi akui itu sebagai keterbatasan. Tetapkan juga ambang "diterima" (misal rata-rata ≥ 4,0 dari 5).
- **Cek kelayakan pakai data yang diketik mahasiswa** (SKS, nilai). Tambahkan disclaimer di jawaban bahwa ini simulasi, bukan keputusan resmi, dan bahwa data tidak disimpan (atau jelaskan kalau disimpan).
- **Urgensi masalah.** Wawancara Kaprodi menyebut "frekuensinya **tidak tinggi**". Penguji bisa pakai itu untuk mempertanyakan urgensi. Perkuat dengan data kuesioner. Di 3.3.11 kamu menyebut "jawaban terbuka kuesioner", tapi kuesionernya **belum ada di lampiran**. Lampiran B (observasi) juga baru 3 entri, jadi tambah lagi.
- **Model:** pastikan tag `qwen3.5:9b` persis sesuai di Ollama library, dan **kunci versinya** (tag + digest) supaya eksperimen bisa diulang.
- **Bab 2:** teori inti (RAG & Agentic RAG) malah ditaruh di "2.4 Dasar Teori Pendukung **(Optional)**" di paling belakang. Pindahkan ke awal Bab 2 dan hapus kata "(Optional)".

---

## Minor / kerapian 🟢
- Kata pengantar: "...agar **laporan magang** ini dapat bermanfaat". Salah copy-paste, harusnya "proposal tugas akhir".
- Halaman sampul dalam (hal. 2): "Fakultas Sains dan Teknologi" kurang kata "**Informasi**".
- Lembar persetujuan: NIP pembimbing masih kosong.
- Daftar isi masih ada "(14 pt, bold)" dan mencantumkan Lembar Pengesahan / pernyataan yang tidak ada di dokumen. Sesuaikan.
- Sitasi campur: "Saman dkk." dan "Saman et al.", "Santoso et al." Pilih satu (template ITK bahasa Indonesia: "dkk.").
- Spasi: "(Kuriakose dkk., 2026)dan". Kalimat abstract: "allows administrator acting as administrators".

---

## Prioritas kerja
1. Tambah baseline **RAG linier** + rancang dataset uji (jumlah, komposisi, k, target metrik, kappa).
2. Tentukan LLM judge untuk RAGAS.
3. Tambah rencana HKI + rencana hosting saat UAT.
4. Lengkapi kuesioner/observasi di lampiran, dan tetapkan jumlah responden & ambang UAT.
5. Rapikan minor.
