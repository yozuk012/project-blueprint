================================================================================
DATABASE.MD - DATABASE ARCHITECTURE & SCHEMA DESIGN RULES (FINAL REV. 2)
================================================================================
Pasang instruksi ini di AGENTS.md:
"Setiap kali merancang, membuat, atau mengubah struktur database/SQL, wajib baca 
dan patuhi DATABASE.md."


================================================================================
1. PEMISAHAN ENVIRONMENT SCHEMA (DEV & PROD) & MIGRASI
================================================================================
- Setiap perancangan database wajib memisahkan lingkungan pengembangan (dev) 
  dan produksi (prod) untuk mencegah kerusakan data asli saat pengujian.
- Terapkan pemisahan melalui salah satu pendekatan berikut sesuai infrastruktur:
  * Pemisahan Schema SQL : Membuat schema eksplisit (misal: schema `dev` dan 
    `prod`, atau isolasi dari `public`) lengkap dengan hak akses masing-masing.
  * Pemisahan Instance   : Menggunakan proyek/database terpisah untuk dev dan 
    prod dengan skrip migrasi yang identik.
- Aturan Migrasi Berurutan (Dev ke Prod):
  * Setiap pembuatan atau perubahan tabel wajib ditulis dalam skrip migrasi 
    bernomor urut (misal: `001_init_schema.sql`, `002_add_transactions.sql`).
  * Skrip SQL wajib bersifat aman dijalankan ulang (idempotent), seperti memakai 
    `CREATE TABLE IF NOT EXISTS` dan `ADD COLUMN IF NOT EXISTS`.
  * Dilarang menjalankan perintah destruktif (`DROP`, `TRUNCATE`, atau penghapusan 
    kolom) langsung di `prod` tanpa pengujian menyeluruh di `dev`.


================================================================================
2. EFEKTIVITAS DATA, PROTEKSI & KESESUAIAN KEBUTUHAN USER
================================================================================
- Sesuaikan struktur tabel murni berdasarkan alur bisnis dan kebutuhan nyata 
  pengguna (hindari membuat tabel atau kolom spekulatif yang belum dipakai).
- Efektivitas Mobilisasi Data (Read/Write Performance):
  * Pilih tipe data paling efisien dan presisi:
    - `VARCHAR(32)` / `TEXT` untuk Prefixed Alphanumeric ID.
    - `NUMERIC` atau `INTEGER` untuk nominal uang (DILARANG memakai `FLOAT` 
      atau `DOUBLE` untuk keuangan).
    - `TIMESTAMPTZ` untuk pencatatan waktu agar aman terhadap zona waktu.
  * Hindari penggabungan berlebih (over-normalization) yang memaksa terlalu 
    banyak JOIN saat membaca data harian, maupun duplikasi data yang tidak perlu.
  * Wajib pasang `INDEX` pada kolom yang sering dipakai untuk pencarian, filter 
    (`WHERE`), pengurutan (`ORDER BY`), dan setiap kolom Foreign Key.
- Proteksi Data Kritis & Audit:
  * Sertakan kolom audit standar (`created_at`, `updated_at`) pada setiap tabel utama.
  * Soft Delete: Untuk data master yang terikat riwayat transaksi (seperti 
    `products` atau `users`), gunakan kolom `deleted_at` (`TIMESTAMPTZ NULL`) 
    alih-alih perintah `DELETE` permanen agar riwayat lama tidak rusak.
  * Data Snapshot: Tabel transaksi/nota wajib menyimpan salinan nilai penting 
    saat kejadian berlangsung (misal: `price_at_purchase`), bukan hanya 
    bergantung pada harga saat ini di tabel produk.
  * Keamanan Akses: Pastikan kebijakan keamanan baris (seperti Row Level Security / 
    RLS pada Supabase) aktif sebelum tabel digunakan di lingkungan produksi.


================================================================================
3. STANDAR ID UNIK & RELASI ANTAR-TABEL
================================================================================
[A. Aturan Primary Key / ID Unik (Prefixed Alphanumeric ID)]
- DILARANG menggunakan angka berurutan sederhana (`1, 2, 3, 4, 5` / `SERIAL`) 
  sebagai Primary Key untuk mencegah tebakan jumlah data (enumeration attack) 
  serta memudahkan pelacakan asal tabel saat debugging.
- Format Standar : `[KODE_TABEL]-[ACAK_HURUF_ANGKA]` (minimal 8-10 karakter acak 
  alphanumeric untuk mencegah bentrokan data / collision).
  * Tabel `users`             -> `USR-8K92M4A1B9` (atau `usr_8k92m4a1b9`)
  * Tabel `products`          -> `PRD-3X71P9C4D2` (atau `prd_3x71p9c4d2`)
  * Tabel `transactions`      -> `TRX-5N48Q2E7F5` (atau `trx_5n48q2e7f5`)
  * Tabel `transaction_items` -> `TRI-9W15R8G3H6` (atau `tri_9w15r8g3h6`)
- Lokasi Generator ID:
  * ID wajib di-generate pada lapisan aplikasi di dalam folder `lib/` 
    (misal: `lib/idGenerator.js` menggunakan `crypto` atau `nanoid`) sebelum 
    dikirim ke lapisan `repositories/` untuk operasi `INSERT`.
- Tipe data kolom Foreign Key wajib sama persis (`VARCHAR(32)` / `TEXT`) dengan 
  Primary Key tabel induknya.

[B. Konvensi Penamaan & Integritas Relasi]
- Gunakan konvensi penamaan yang konsisten, deskriptif, dan seragam:
  * Nama tabel  : Jamak (plural) dan `snake_case` (misal: `users`, `products`, 
                  `transactions`, `transaction_items`).
  * Primary Key : Selalu bernama `id`.
  * Foreign Key : Format `[nama_tabel_tunggal]_id` (misal: `user_id`, 
                  `product_id`, `transaction_id`).
- Definisikan aturan integritas referensial secara eksplisit pada setiap relasi 
  (`ON DELETE RESTRICT`, `CASCADE`, atau `SET NULL`) sesuai logika bisnis agar 
  tidak meninggalkan data yatim (orphan records).
- Untuk relasi Many-to-Many, wajib menggunakan tabel perantara (junction table) 
  dengan nama yang jelas mewakili kedua entitas.


================================================================================
4. STANDAR OUTPUT & DOKUMENTASI FUNGSI TABEL UNTUK USER
================================================================================
Setiap kali merancang atau mengusulkan skema database baru, AI wajib menyajikan 
jawaban dalam urutan terstruktur berikut menggunakan bahasa yang mudah dipahami:

1. Ringkasan Alur Relasi
   - Jelaskan hubungan antar-tabel secara sederhana dalam bahasa sehari-hari 
     (misal: "Satu transaksi dimiliki oleh satu kasir dan bisa memuat banyak 
     item produk").

2. Fungsi Setiap Tabel & Penjelasan Tiap Field
   - Sebutkan peran utama setiap tabel di dalam aplikasi.
   - Rinci setiap kolom (field): nama kolom, tipe data, sifat (Wajib / Opsional / 
     Unik / Foreign Key), format prefix ID yang dipakai, dan kegunaan praktisnya.

3. Skrip SQL Lengkap Siap Eksekusi
   - Sertakan kode SQL migrasi lengkap beserta pemisahan schema (`dev` & `prod`), 
     definisi relasi, pembuatan `INDEX`, serta kebijakan keamanan akses (RLS).
================================================================================