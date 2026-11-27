# Assignment: Semantic Search & LLM Application — FAQ E-Commerce

Prototype sistem tanya-jawab customer service e-commerce berbasis **semantic search + LLM** (Retrieval-Augmented Generation). Pertanyaan pengguna dicocokkan secara makna dengan knowledge base FAQ menggunakan **Gemini Embeddings** dan **FAISS**, lalu jawaban disusun oleh **Gemini** hanya berdasarkan FAQ yang ter-retrieve.

---

## 1. Problem Statement

### Objective

Pelanggan platform e-commerce sering menanyakan hal yang sama (pemesanan, pengiriman, pembayaran, refund, akun, promo) dengan **kata-kata yang berbeda-beda**. Pencarian berbasis kata kunci gagal jika pelanggan memakai sinonim atau bahasa sehari-hari (mis. *"saldo kepotong"* vs *"pembayaran berhasil dipotong"*).

Tujuan use case ini:

1. Menemukan entri FAQ yang paling relevan berdasarkan **makna** pertanyaan, bukan sekadar kecocokan kata.
2. Menghasilkan jawaban natural dan ringkas yang **tetap setia (grounded)** pada isi FAQ resmi.
3. Memberi tahu pengguna dengan jujur bila informasi tidak tersedia di FAQ, alih-alih mengarang jawaban.

### Sumber & Struktur Knowledge Base

- File: `data/ecommerce_faq_knowledge_base.csv`.
- **59 entri**, 4 kolom, tanpa missing value:

| Kolom        | Deskripsi           |
| ------------ | ------------------- |
| `faq_id`   | ID unik FAQ (1–59) |
| `category` | Kategori topik      |
| `question` | Pertanyaan FAQ      |
| `answer`   | Jawaban resmi       |

- **8 kategori**: Pemesanan (9), Pengiriman (9), Pembayaran (8), Pengembalian (8), Akun (7), Produk (7), Promo (6), Customer Service (5).

### Batasan & Asumsi

- Sistem **hanya menjawab berdasarkan FAQ yang tersedia**; tidak memakai pengetahuan umum LLM dan tidak mengakses data transaksi/akun pengguna.
- Satu entri FAQ (kategori + pertanyaan + jawaban) = satu unit retrievable. Jawaban FAQ pendek, sehingga tidak perlu *chunking*.
- Bahasa yang didukung: Bahasa Indonesia (termasuk gaya informal).
- Jika FAQ tidak memuat jawabannya, sistem mengarahkan pengguna ke customer service.
- Prototype bersifat *single-turn* (tanpa memori percakapan).

---

## 2. Alur Sistem

```
 Query pengguna
      │
      ▼
┌──────────┐   ┌───────────┐   ┌──────────────┐   ┌────────────┐   ┌─────────────┐
│  INGEST  │ → │   EMBED   │ → │    STORE     │ → │  RETRIEVE  │ → │  GENERATE   │
│   CSV →  │   │  Gemini   │   │    FAISS     │   │ top-k FAQ  │   │ Prompt PTCF │
│ unit teks│   │ Embedding │   │ IndexFlatIP  │   │   + skor   │   │ → Gemini    │
└──────────┘   └───────────┘   └──────────────┘   └────────────┘   └─────────────┘
```

| Tahap              | Implementasi (notebook section)                                                                                                                                                                                                                                                                                                                                                                                              |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Ingest**   | **1–2.** CSV dimuat dengan Pandas, struktur diperiksa (kolom, missing value, duplikat, distribusi kategori). Setiap entri digabung menjadi teks `Kategori / Pertanyaan / Jawaban`.                                                                                                                                                                                                                                  |
| **Embed**    | **3.** `embed_one()` memanggil Gemini Embeddings API (`gemini-embedding-2`) **satu request per teks** (model ini menggabungkan list input menjadi satu vektor), dengan retry. Instruksi tugas memakai prefix teks: dokumen `title: {pertanyaan} \| text: {isi}`, query `task: question answering \| query: {query}`. Shape divalidasi `(59, dim)` lalu di-cache ke `documentation/faq_embeddings.npy`. |
| **Store**    | **4.** Vektor dinormalisasi L2 dan disimpan di `faiss.IndexFlatIP` (inner product pada vektor ternormalisasi = **cosine similarity**). Diverifikasi `index.ntotal == 59`, lalu disimpan ke `documentation/faq_index.faiss` + mapping `faq_id_map.csv`.                                                                                                                                                   |
| **Retrieve** | **5.** `semantic_search(query, top_k=3)` → embed query → cari di FAISS → kembalikan FAQ beserta skor cosine.                                                                                                                                                                                                                                                                                                     |
| **Generate** | **6–7.** `build_prompt()` menyusun prompt **Persona – Task – Context – Format**, hasil retrieval disisipkan di Context. `generate_answer()` mengirim prompt ke Gemini (`gemini-3.5-flash`, temperature 0.2): **query → retrieval → prompt → jawaban**.                                                                                                                                       |

### Desain Prompt (ringkas)

- **Persona**: asisten customer service virtual yang ramah, ringkas, akurat.
- **Task**: jawab hanya dari Context; abaikan FAQ yang tidak relevan; dilarang menambah kebijakan/angka; jika tidak ada → kalimat baku *"Maaf, informasi tersebut belum tersedia di FAQ kami. Silakan hubungi customer service..."*; jika hanya sebagian terjawab → sampaikan bagian yang tidak tersedia.
- **Context**: top-3 FAQ dengan ID, kategori, dan skor kemiripan.
- **Format**: Bahasa Indonesia, maks. 4 kalimat, daftar bernomor untuk langkah, diakhiri `Sumber: FAQ #id`.

---

## 3. Hasil Pengujian

Pengujian dijalankan di notebook §8 dengan **7 query** menggunakan `gemini-embedding-2` (embedding), `gemini-3.5-flash` (LLM), `top_k = 3`, dan skor **cosine similarity** (semakin tinggi semakin mirip). Detail lengkap (top-3 retrieval dan jawaban LLM per query) ada di [`documentation/retrieval_test_results.md`](documentation/retrieval_test_results.md).

### Hasil per Query

| # | Tipe       | Query                                                            | Expected | Top-1 (skor) | Top-2 (skor) | Hit@1 | Hit@3 | Respons LLM                                       |
| - | ---------- | ---------------------------------------------------------------- | -------- | ------------ | ------------ | ----- | ----- | ------------------------------------------------- |
| 1 | Jelas      | Bagaimana cara membatalkan pesanan yang sudah dibuat?            | #3       | #3 (0.830)   | #5 (0.733)   | ✅    | ✅    | Benar, sesuai FAQ #3                              |
| 2 | Jelas      | Metode pembayaran apa saja yang tersedia?                        | #17      | #17 (0.819)  | #22 (0.748)  | ✅    | ✅    | Benar, sesuai FAQ #17                             |
| 3 | Parafrase  | Saldo saya udah kepotong tapi orderan masih dibilang belum lunas | #21      | #21 (0.805)  | #19 (0.688)  | ✅    | ✅    | Benar, sesuai FAQ #21                             |
| 4 | Parafrase  | Lupa kata sandi, gimana caranya biar bisa masuk lagi?            | #32      | #32 (0.791)  | #55 (0.715)  | ✅    | ✅    | Benar, langkah bernomor sesuai FAQ #32            |
| 5 | Parafrase  | Barang yang datang pecah dan penyok, saya harus ngapain?         | #16      | #16 (0.762)  | #54 (0.709)  | ✅    | ✅    | Benar, langkah bernomor sesuai FAQ #16            |
| 6 | Di luar KB | Apakah ada program afiliasi untuk influencer yang mau promosi?   | —       | #56 (0.639)  | #40 (0.638)  | —    | —    | ✅ Menolak dengan kalimat baku "belum tersedia"   |
| 7 | Di luar KB | Bisakah saya membayar menggunakan Bitcoin atau kripto lain?      | —       | #22 (0.710)  | #17 (0.708)  | —    | —    | ⚠️ Tidak menolak; menyebut metode yang didukung |

### Ringkasan Metrik

| Metrik                                                 | Nilai                                         |
| ------------------------------------------------------ | --------------------------------------------- |
| Hit@1 (5 query di KB)                                  | **100%** (5/5)                          |
| Hit@3 (5 query di KB)                                  | **100%** (5/5)                          |
| Rata-rata skor top-1 — query jelas                    | 0.824                                         |
| Rata-rata skor top-1 — query parafrase                | 0.786                                         |
| Rata-rata skor top-1 — semua query di KB              | 0.801 (rentang 0.762–0.830)                  |
| Rata-rata skor top-1 — query di luar KB               | 0.675 (0.639 dan 0.710)                       |
| Selisih skor top-1 vs top-2 — query di KB             | 0.053–0.116                                  |
| Selisih skor top-1 vs top-2 — query di luar KB        | 0.001 dan 0.001                               |
| LLM menolak query di luar KB dengan kalimat baku       | 1/2                                           |
| LLM salah menolak query yang ada di KB                 | 0/5                                           |
| Jawaban query di KB yang setia pada FAQ (dicek manual) | 5/5 (tidak ada informasi tambahan/halusinasi) |

### Analisis Relevansi

**Query jelas (#1, #2): retrieval akurat.** FAQ yang tepat berada di posisi #1 dengan skor tertinggi di seluruh pengujian (0.830 dan 0.819). Kandidat #2 dan #3 masih satu topik (mis. #22 split payment dan #20 cicilan untuk query metode pembayaran), tetapi selisihnya cukup jelas (0.071–0.097), sehingga FAQ yang benar mudah dibedakan.

**Query parafrase (#3–#5): semantic search menangkap makna, bukan kata kunci.** Ketiganya tetap menemukan FAQ yang tepat di posisi #1 walaupun hampir tidak ada kata yang sama dengan FAQ asli:

- *"saldo kepotong… orderan… belum lunas"* → FAQ #21 *"pembayaran berhasil dipotong… status pesanan… belum terbayar"* (0.805, selisih terbesar 0.116 dari kandidat #2);
- *"kata sandi… masuk lagi"* → FAQ #32 *"lupa password… mengaturnya ulang"* (0.791);
- *"pecah dan penyok"* → FAQ #16 *"kondisi rusak"* (0.762).

Skor rata-rata parafrase (0.786) hanya sedikit di bawah query jelas (0.824). Kasus paling rawan adalah #5: selisih dengan FAQ #54 (*barang salah*) hanya 0.053 karena keduanya sama-sama tentang menerima barang bermasalah. Hasilnya tetap benar, tetapi menunjukkan FAQ yang mirip bisa saling bersaing.

**Query di luar KB (#6, #7): FAISS tetap mengembalikan hasil, tetapi polanya terlihat.** Karena FAISS selalu mengembalikan top-k, kedua query tetap mendapat FAQ terdekat secara topik: *program afiliasi/promosi* → FAQ promo (#56, #40, #41), dan *Bitcoin/kripto* → FAQ pembayaran (#22, #17, #20). Ada dua sinyal bahwa sebenarnya tidak ada jawaban yang cocok:

1. skor top-1 lebih rendah (0.639 dan 0.710, dibanding minimum 0.762 untuk query di KB);
2. selisih top-1 vs top-2 hampir nol (0.001), artinya tidak ada satu FAQ pun yang menonjol, berbeda dengan query di KB (selisih ≥ 0.053).

Namun skor 0.710 pada query Bitcoin cukup dekat dengan query di KB, jadi skor absolut saja kurang aman untuk dijadikan satu-satunya *threshold* pada sampel sekecil ini.

**Kualitas jawaban LLM.**

- **Query di KB (5/5 baik):** jawaban dicek manual terhadap isi FAQ dan semuanya setia pada context: tidak ada kebijakan, angka, atau langkah tambahan. Detail penting dipertahankan (status *Diproses/Dikirim*, *15–30 menit*, *2x24 jam*). Format juga diikuti: Bahasa Indonesia ringkas, daftar bernomor untuk jawaban berupa langkah (#4, #5), dan baris `Sumber: FAQ #id`. LLM juga mengabaikan FAQ yang tidak relevan di context (semua jawaban hanya mengutip FAQ peringkat teratas).
- **Query #6 (afiliasi):** berhasil. Walaupun context berisi FAQ promo yang mirip, LLM tidak memaksakan jawaban dan memakai kalimat baku *"Maaf, informasi tersebut belum tersedia di FAQ kami…"*.
- **Query #7 (Bitcoin) menjadi kasus yang kurang tepat.** LLM tidak mengarang (tidak mengklaim kripto didukung), tetapi juga tidak menyatakan bahwa informasi tentang kripto tidak tersedia. LLM hanya mengulang daftar metode dari FAQ #17. Secara implisit jawabannya mengarah ke "tidak bisa", tetapi ini melanggar aturan prompt no. 4 (sampaikan bagian yang tidak tersedia) dan bisa membuat pengguna menarik kesimpulan sendiri. Penyebabnya, context-nya *relevan secara topik* (metode pembayaran), sehingga LLM menganggap pertanyaan sudah terjawab.

**Kesimpulan:** tahap retrieval bekerja sangat baik untuk pertanyaan yang ada di knowledge base, termasuk bahasa informal dan sinonim (Hit@1 100%). Titik lemah sistem ada pada pertanyaan **di luar KB yang topiknya berdekatan dengan FAQ yang ada**: retrieval tidak bisa "menolak", dan LLM kadang menjawab secara implisit alih-alih menyatakan informasinya tidak tersedia.

---

## 4. Keterbatasan Sistem

1. **Tidak ada mekanisme penolakan di tahap retrieval.** FAISS selalu mengembalikan top-k, sehingga pertanyaan di luar KB tetap mendapat context yang "mirip topik" (query #6 dan #7). Pencegahan jawaban keliru sepenuhnya bergantung pada LLM. Perbaikan: gunakan *threshold* gabungan, misalnya skor top-1 di bawah ±0.74 **dan** selisih top-1 vs top-2 sangat kecil, untuk langsung menjawab "informasi tidak tersedia" sebelum memanggil LLM. Nilai threshold perlu dikalibrasi dengan lebih banyak query.
2. **LLM bisa menjawab secara implisit pada pertanyaan yang topiknya berdekatan** (query #7 Bitcoin). Instruksi prompt belum cukup kuat; bisa diperbaiki dengan contoh (*few-shot*) kasus "topik ada, tetapi detail yang ditanyakan tidak ada".
3. **FAQ yang mirip saling bersaing.** Contohnya FAQ #16 (paket rusak) vs #54 (barang salah) dengan selisih skor hanya 0.053 pada query #5. Dengan FAQ yang lebih banyak, urutan top-1 bisa tertukar.
4. **Knowledge base kecil (59 FAQ) dan umum.** Jawaban tidak memuat detail spesifik (nama bank, nomor CS, persentase biaya), sehingga banyak pertanyaan lanjutan tidak bisa dijawab.
5. **Evaluasi terbatas.** Hanya 7 query dengan label manual. Deteksi "LLM menolak" di notebook berbasis pencocokan kalimat (*"belum tersedia di FAQ"*), sehingga jawaban implisit seperti query #7 tidak terdeteksi otomatis dan kualitas jawaban dinilai manual.
6. **Single-turn.** Tidak ada memori percakapan, sehingga pertanyaan lanjutan ("kalau yang itu gimana?") tidak dipahami.
7. **Bergantung pada API eksternal** (latensi, kuota/rate limit, dan perubahan versi model). Kuota free tier mudah habis karena `gemini-embedding-2` butuh satu request per dokumen; notebook menangani ini dengan jeda antar request, retry otomatis saat error 429/503, dan progres embedding yang bisa dilanjutkan.

---

## 5. Cara Menjalankan

```bash
# 1. Clone repository
git clone https://github.com/RamaRezky/assignment-semantic-search-Rama-Maulana-Rezky.git
cd assignment-semantic-search-Rama-Maulana-Rezky

# 2. (Opsional) buat virtual environment
python -m venv .venv
.venv\Scripts\activate        # Windows
source .venv/bin/activate   # macOS/Linux

# 3. Install dependency
pip install -r requirements.txt

# 4. Siapkan API key: salin .env.example menjadi .env lalu isi GEMINI_API_KEY
copy .env.example .env        # Windows (macOS/Linux: cp .env.example .env)

# 5. Jalankan notebook dari folder notebook/
cd notebook
jupyter notebook starter_notebook_semantic_search.ipynb
```

Jalankan semua sel secara berurutan (*Run All*). Notebook akan:

- menyimpan seluruh output ke folder `documentation/`: `faq_embeddings.npy`, `faq_index.faiss`, `faq_id_map.csv`, `retrieval_test_results.md`, dan `retrieval_test_results.csv`.

> Jika sering kena rate limit (error 429), naikkan `REQUEST_INTERVAL` di section 3. Bila proses embedding terhenti, cukup jalankan ulang: progres di `documentation/faq_embeddings_partial.npy` akan dilanjutkan.

> Jika nama model berubah/tidak tersedia, ubah `EMBEDDING_MODEL` dan `LLM_MODEL` di sel pertama. Jika embedding model diganti, hapus `documentation/faq_embeddings.npy` agar embedding dibuat ulang.

### Struktur Repository

```
semantic-search-assignment/
├── data/
│   └── ecommerce_faq_knowledge_base.csv     # knowledge base asli
├── notebook/
│   └── starter_notebook_semantic_search.ipynb  # seluruh pipeline
├── documentation/                           # semua output notebook
│   ├── faq_embeddings.npy                   # cache embedding
│   ├── faq_index.faiss                      # FAISS index (vector database)
│   ├── faq_id_map.csv                       # posisi vektor -> faq_id
│   ├── retrieval_test_results.md            # hasil pengujian + jawaban LLM
│   └── retrieval_test_results.csv
├── .env.example
├── .gitignore
├── README.md
└── requirements.txt
```
