# Retrieval Test Results

Embedding model: `gemini-embedding-2` | LLM: `gemini-3.5-flash` | top_k = 3 | metrik skor: cosine similarity

## Ringkasan

| # | Tipe       | Query                                                            | Expected FAQ | Top-1 FAQ | Skor Top-1 | Hit@1 | Hit@3 | LLM bilang tidak tersedia |
| - | ---------- | ---------------------------------------------------------------- | ------------ | --------- | ---------- | ----- | ----- | ------------------------- |
| 1 | jelas      | Bagaimana cara membatalkan pesanan yang sudah dibuat?            | #3           | #3        | 0.830      | ✅    | ✅    | Tidak                     |
| 2 | jelas      | Metode pembayaran apa saja yang tersedia?                        | #17          | #17       | 0.819      | ✅    | ✅    | Tidak                     |
| 3 | parafrase  | Saldo saya udah kepotong tapi orderan masih dibilang belum lunas | #21          | #21       | 0.805      | ✅    | ✅    | Tidak                     |
| 4 | parafrase  | Lupa kata sandi, gimana caranya biar bisa masuk lagi?            | #32          | #32       | 0.791      | ✅    | ✅    | Tidak                     |
| 5 | parafrase  | Barang yang datang pecah dan penyok, saya harus ngapain?         | #16          | #16       | 0.762      | ✅    | ✅    | Tidak                     |
| 6 | di luar KB | Apakah ada program afiliasi untuk influencer yang mau promosi?   | -            | #56       | 0.639      | -     | -     | Ya                        |
| 7 | di luar KB | Bisakah saya membayar menggunakan Bitcoin atau kripto lain?      | -            | #22       | 0.710      | -     | -     | Tidak                     |

## Detail per Query

### 1. [jelas] Bagaimana cara membatalkan pesanan yang sudah dibuat?

**Top-3 retrieval:**

1. FAQ #3 (skor 0.830) — Bagaimana cara membatalkan pesanan yang sudah dibuat?
2. FAQ #5 (skor 0.733) — Apakah saya bisa mengubah alamat pengiriman setelah pesanan dibuat?
3. FAQ #44 (skor 0.724) — Bagaimana jika produk yang saya pesan ternyata kehabisan stok?

**Jawaban LLM:**

> Halo! Pesanan dapat Anda batalkan melalui halaman 'Pesanan Saya' selama status pesanan masih 'Diproses'. Apabila status pesanan sudah berubah menjadi 'Dikirim', pembatalan tidak dapat dilakukan.
>
> Sumber: FAQ #3

### 2. [jelas] Metode pembayaran apa saja yang tersedia?

**Top-3 retrieval:**

1. FAQ #17 (skor 0.819) — Metode pembayaran apa saja yang tersedia?
2. FAQ #22 (skor 0.748) — Apakah bisa membayar menggunakan lebih dari satu metode sekaligus?
3. FAQ #20 (skor 0.734) — Apakah saya bisa membayar dengan cicilan?

**Jawaban LLM:**

> Halo! Kami menyediakan beberapa metode pembayaran yang dapat Anda gunakan, yaitu transfer bank, kartu kredit/debit, e-wallet, dan pembayaran melalui minimarket rekanan.
>
> Sumber: FAQ #17

### 3. [parafrase] Saldo saya udah kepotong tapi orderan masih dibilang belum lunas

**Top-3 retrieval:**

1. FAQ #21 (skor 0.805) — Kenapa pembayaran saya berhasil dipotong tapi status pesanan masih belum terbayar?
2. FAQ #19 (skor 0.688) — Berapa lama batas waktu pembayaran sebelum pesanan dibatalkan?
3. FAQ #44 (skor 0.679) — Bagaimana jika produk yang saya pesan ternyata kehabisan stok?

**Jawaban LLM:**

> Halo! Hal tersebut biasanya disebabkan oleh keterlambatan sinkronisasi sistem pembayaran. Silakan tunggu 15-30 menit atau hubungi customer service jika status pesanan Anda belum berubah.
>
> Sumber: FAQ #21

### 4. [parafrase] Lupa kata sandi, gimana caranya biar bisa masuk lagi?

**Top-3 retrieval:**

1. FAQ #32 (skor 0.791) — Saya lupa password akun, bagaimana cara mengaturnya ulang?
2. FAQ #55 (skor 0.715) — Kenapa akun saya tiba-tiba tidak bisa login?
3. FAQ #35 (skor 0.648) — Bagaimana cara menghapus akun secara permanen?

**Jawaban LLM:**

> Halo! Untuk mengatur ulang kata sandi Anda, silakan ikuti langkah-langkah berikut:
>
> 1. Klik 'Lupa Password' pada halaman login.
> 2. Masukkan email terdaftar.
> 3. Ikuti instruksi reset password yang dikirim ke email Anda.
>
> Sumber: FAQ #32

### 5. [parafrase] Barang yang datang pecah dan penyok, saya harus ngapain?

**Top-3 retrieval:**

1. FAQ #16 (skor 0.762) — Apa yang harus dilakukan jika paket diterima dalam kondisi rusak?
2. FAQ #54 (skor 0.709) — Saya menerima barang yang salah, apa yang harus saya lakukan?
3. FAQ #24 (skor 0.671) — Bagaimana prosedur pengembalian barang yang tidak sesuai?

**Jawaban LLM:**

> Halo! Jika Anda menerima paket dalam kondisi rusak, berikut langkah-langkah yang perlu dilakukan:
>
> 1. Segera ambil foto/video kondisi paket saat diterima.
> 2. Laporkan melalui menu komplain dalam waktu 2x24 jam sejak barang diterima.
>
> Sumber: FAQ #16

### 6. [di luar KB] Apakah ada program afiliasi untuk influencer yang mau promosi?

**Top-3 retrieval:**

1. FAQ #56 (skor 0.639) — Apakah member baru mendapat diskon khusus?
2. FAQ #40 (skor 0.638) — Bagaimana cara mendapatkan info promo terbaru?
3. FAQ #41 (skor 0.619) — Apakah cashback dari promo langsung masuk ke saldo?

**Jawaban LLM:**

> Maaf, informasi tersebut belum tersedia di FAQ kami. Silakan hubungi customer service untuk bantuan lebih lanjut.

### 7. [di luar KB] Bisakah saya membayar menggunakan Bitcoin atau kripto lain?

**Top-3 retrieval:**

1. FAQ #22 (skor 0.710) — Apakah bisa membayar menggunakan lebih dari satu metode sekaligus?
2. FAQ #17 (skor 0.708) — Metode pembayaran apa saja yang tersedia?
3. FAQ #20 (skor 0.695) — Apakah saya bisa membayar dengan cicilan?

**Jawaban LLM:**

> Halo! Saat ini metode pembayaran yang kami dukung adalah transfer bank, kartu kredit/debit, e-wallet, dan pembayaran melalui minimarket rekanan.
>
> Sumber: FAQ #17
