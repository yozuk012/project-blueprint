# BACKEND.md — Principal Backend Architecture & Logic Blueprint

Dokumen ini adalah standar teknis mutlak untuk seluruh pengembangan **Backend, Alur Logika Bisnis, Struktur Folder, Keamanan Data, Autentikasi, dan Integrasi API**. File ini merupakan delegasi langsung dari `AGENTS.MD` dan wajib dibaca sebelum menulis kode logika maupun akses data.

> **Keterkaitan Dokumen:**
>
> * Prinsip kurasi, batas baris file, dan orkestrasi skill $\rightarrow$ Rujuk **`AGENTS.MD`**
>
> * Detail skema tabel, indeks, dan migrasi SQL $\rightarrow$ Rujuk **`DATABASE.MD`**

---

## 1. Standar Fundamental Kode & Batas Modularitas

1. **Batas Ukuran File Ketat:** Maksimal **150–200 baris per file**. Jika logika membesar, pecah menjadi modul kecil berbasis tanggung jawab tunggal (*Single Responsibility*).

2. **Keterbacaan Tingkat Tinggi (*Human-First*):** Nama fungsi, variabel, dan alur eksekusi harus mudah dipahami oleh developer junior maupun orang awam dalam sekali baca.

3. **Dokumentasi Wajib di Setiap File & Fungsi:**

   * **Baris 1 wajib berisi *path* file.**

   * **Setiap fungsi wajib diawali komentar ringkas** mengenai tujuan bisnis/teknis fungsi tersebut sebelum deklarasi kode.

4. **Dilarang *God Service* / *God Hook*:** Jangan menumpuk validasi, kalkulasi bisnis, pemanggilan database, dan pengiriman email dalam satu fungsi raksasa.

### Contoh Standar Penulisan Kode (Layer Logika & Repository)

```javascript
// repositories/transactionRepository.js

// Fungsi 1: Mengambil detail transaksi berdasarkan ID menggunakan parameterized query
export const findTransactionById = async (dbClient, transactionId) => {
  const { data, error } = await dbClient
    .from('transactions')
    .select('id, user_id, total_amount, status')
    .eq('id', transactionId)
    .single();

  if (error) throw new Error(`Gagal mengambil transaksi: ${error.message}`);
  return data;
};

// Fungsi 2: Memperbarui status pembayaran transaksi secara atomik
export const updateTransactionStatus = async (dbClient, transactionId, newStatus) => {
  const { data, error } = await dbClient
    .from('transactions')
    .update({ status: newStatus, updated_at: new Date().toISOString() })
    .eq('id', transactionId)
    .select()
    .single();

  if (error) throw new Error(`Gagal memperbarui status: ${error.message}`);
  return data;
};
```

---

## 2. Sepuluh (10) Fondasi Alur Logika Backend (Lapisan 1 ke 10)

Setiap permintaan (*request*) yang masuk ke sistem **WAJIB** melewati urutan 10 lapisan arsitektur berikut dari pintu terluar hingga penyimpanan permanen:

1. **API Gateway & Edge Layer**

   * Menyaring lalu lintas masuk melalui pembatasan laju permintaan (*rate limiting*), enkripsi HTTPS/TLS, CORS, dan kebijakan keamanan sebelum menyentuh server aplikasi.

2. **Authentication (AuthN)**

   * Memverifikasi identitas pengguna menggunakan mekanisme sesi terenkripsi (*HttpOnly Cookie*) atau token singkat (*JWT / OAuth 2.0*) untuk memastikan keabsahan pengirim permintaan.

3. **Authorization (AuthZ)**

   * Memeriksa hak akses pengguna berdasarkan peran (*RBAC*) atau kepemilikan atribut data (*ABAC* / Row-Level Security) agar mereka hanya bisa mengakses fitur dan data yang diizinkan.

4. **Validation & Serialization**

   * Memvalidasi tipe, format, dan batasan input mentah menjadi objek terstruktur (*DTO — Data Transfer Object*) serta melakukan sanitasi untuk mencegah injeksi kode berbahaya dan kegagalan tipe data.

5. **Controller / Transport Layer**

   * Menerima permintaan yang sudah bersih, meneruskannya ke lapisan logika bisnis, lalu mengembalikan kode status HTTP dan struktur respons JSON yang standar (tanpa menaruh logika bisnis di dalamnya).

6. **Service / Business Logic Layer**

   * Mengeksekusi aturan inti bisnis, menjaga sifat *idempotency* pada transaksi penting (mencegah transaksi ganda akibat klik/retry berulang), serta mengendalikan batas transaksi ACID agar data tetap konsisten.

7. **Caching Layer**

   * Mempercepat waktu respons sistem dengan menyimpan dan membaca data yang sering diakses melalui memori berkecepatan tinggi seperti Redis sebelum membebani database utama.

8. **Asynchronous Messaging (Message Broker)**

   * Memisahkan tugas-tugas berat atau lambat (seperti pengiriman email, notifikasi, pembuatan laporan PDF, atau pemrosesan file) ke antrean latar belakang (*queue/worker*) agar pengguna tidak perlu menunggu lama.

9. **Repository / Data Access Layer**

   * Mengisolasi kueri database menggunakan *parameterized queries* / ORM dan mengelola *connection pooling* agar komunikasi dengan penyimpanan berjalan aman, efisien, dan bebas dari celah SQL Injection.

10. **Database & Storage Layer**

    * Menyimpan data terstruktur secara permanen di database relasional terindeks (`DATABASE.MD`) serta memisahkan file biner besar (gambar, video, dokumen) ke layanan *Object Storage* khusus (seperti S3 / Supabase Storage) demi skalabilitas jangka panjang.

---

## 3. Keputusan Arsitektur: Kapan Menggunakan BaaS vs Backend Terpisah?

Gunakan matriks skala proyek berikut sebagai acuan mutlak sebelum menentukan arsitektur sistem:

| Kriteria Proyek | Gunakan BaaS *(Supabase, Firebase, Appwrite)* | Gunakan Backend Terpisah *(Node.js/Go/Python/Java API)* |
| :--- | :--- | :--- |
| **Skala & Fase Proyek** | **Skala Kecil – Menengah:** MVP, validasi produk awal, aplikasi internal, sistem CRUD standar, atau tim kecil (1–3 developer). | **Skala Menengah – Besar:** SaaS kompleks, *high-traffic* (>10.000 RPM), sistem finansial/pembayaran inti, atau kebutuhan *compliance* ketat. |
| **Kompleksitas Logika Bisnis** | Logika bisnis ringan hingga sedang yang cukup ditangani oleh validasi client/edge, *Database Functions/Triggers*, dan *Row-Level Security (RLS)*. | Logika bisnis bertingkat, orkestrasi transaksi lintas banyak layanan, perhitungan finansial rumit, atau aturan otorisasi dinamis (*ABAC*). |
| **Kebutuhan Pemrosesan Berat** | Minim pemrosesan latar belakang; cukup mengandalkan *Edge Functions* atau *Webhooks* sederhana. | Wajib memiliki *Message Broker* (RabbitMQ/BullMQ/Kafka), *background workers* berat, *cron jobs* kompleks, atau *real-time streaming* khusus. |
| **Kontrol Performa & Caching** | Mengandalkan caching bawaan platform dan indeks database standar. | Butuh kontrol penuh atas *Redis caching*, *connection pooling* kustom, optimasi memori, dan arsitektur *microservices*. |
| **Pendekatan Hybrid (Rekomendasi)** | Mulai dengan **BaaS** untuk kecepatan rilis (*time-to-market*). Pindahkan hanya endpoint yang berat/kritis ke **Backend Terpisah** saat trafik tumbuh. | — |

---

## 4. Blueprint Struktur Folder Standar (Separation of Concerns)

Pilih salah satu blueprint di bawah ini sesuai keputusan arsitektur proyek:

### Opsi A: Struktur Proyek Berbasis BaaS / Fullstack Frontend-Driven

Memisahkan secara ketat antara **UI**, **Hooks (Orchestrator & Sub-Hooks)**, **Repositories (Akses BaaS/API)**, dan **Lib (Pure Functions & Validators)**.

```text
src/
├── app/ (atau pages/)       # Entry point halaman (merakit Section UI saja)
├── components/              # Komponen UI murni (DILARANG panggil DB/API langsung)
│   └── [nama-halaman]/
│       ├── SectionNavbar.js
│       ├── SectionContent.js
│       └── SectionFooter.js
├── hooks/                   # Lapisan Logika State & Alur Bisnis Frontend
│   ├── useTransaction.js    # Orchestrator Hook (pintu masuk tunggal ke UI)
│   ├── useCartLogic.js      # Sub-hook: manipulasi item keranjang
│   ├── usePriceCalc.js      # Sub-hook: kalkulasi diskon & pajak
│   └── useSubmitOrder.js    # Sub-hook: pemanggilan repository + try-catch + isLoading
├── repositories/            # Lapisan Akses Data (Isolasi SDK Supabase/Firebase/Fetch)
│   ├── productRepository.js
│   └── transactionRepository.js
└── lib/                     # Pure functions, sanitizers, validators, & formatters
    ├── validators.js        # Validasi format email, angka, batas karakter
    ├── sanitizers.js        # Pembersih input anti-XSS
    └── formatters.js        # Format mata uang & tanggal
```

### Opsi B: Struktur Proyek Backend Terpisah (Dedicated API Server)

Mengimplementasikan **10 Fondasi Alur Logika** secara eksplisit dalam lapisan terpisah:

```text
src/
├── routes/                  # Definisi endpoint & pemasangan middleware (AuthN, AuthZ, Rate Limit)
├── middlewares/             # Lapisan 1–4: Rate limiter, JWT/Session AuthN, RBAC AuthZ, Error Handler
├── validators/              # Lapisan 4: Skema DTO & validasi/sanitasi input (Zod/Joi)
├── controllers/             # Lapisan 5: Terima request bersih -> panggil Service -> return JSON standar
├── services/                # Lapisan 6: Logika bisnis inti, idempotency, & orkestrasi transaksi ACID
├── repositories/            # Lapisan 9: Kueri database terisolasi (Parameterized / ORM)
├── cache/                   # Lapisan 7: Manajemen get/set/invalidate Redis cache
├── jobs/                    # Lapisan 8: Producer & Worker antrean asinkron (Email, PDF, Webhook)
└── lib/                     # Pure helpers, custom error classes, logger, & kriptografi (Argon2id/SHA-256)
```

---

## 5. Standar Autentikasi, Sesi & Keamanan Kredensial (Auth Blueprint)

Seluruh mekanisme login, registrasi, sesi, dan pemulihan akun **WAJIB** mematuhi 7 pilar keamanan berikut:

1. **Kredensial & Strategi Hashing (Argon2id / bcrypt vs SHA-256 / MD5):**
   - **Password Pengguna:** Wajib disimpan menggunakan algoritma *hashing* lambat yang tahan serangan GPU (**Argon2id** atau **bcrypt**), wajib panjang **minimal 8–12 karakter**, dan dicek terhadap daftar password umum/bocor (*breached password list*). Dilarang keras menyimpan *plain text* maupun mencetak password di log.
   - **Penggunaan SHA-256 & MD5:** Gunakan **SHA-256** khusus untuk *hashing* token berentropi tinggi (seperti *Refresh Token*, *API Key*, atau *token reset password* sekali pakai di database) serta verifikasi integritas file/payload (*checksum*). Gunakan **MD5** *hanya* untuk *non-security checksum* cepat (misalnya *ETag* cache atau deteksi duplikasi file non-kritis), **bukan** untuk keamanan password.

2. **Sesi & Token Aman:**
   - **Aplikasi Web:** Prioritaskan **Session Cookie** dengan atribut wajib `HttpOnly`, `Secure`, dan `SameSite=Lax` (atau `Strict` untuk aksi sensitif) guna mencegah pencurian sesi lewat XSS maupun CSRF.
   - **Aplikasi Mobile / API Lintas Domain:** Gunakan **Access Token (JWT)** berumur pendek (5–15 menit) yang dipasangkan dengan **Refresh Token** ter-hash (`SHA-256`) di database sehingga dapat dicabut (*revoke*) sewaktu-waktu saat logout atau terdeteksi anomali.

3. **Verifikasi & Pemulihan Akun:**
   - Wajibkan **verifikasi email** saat pendaftaran akun baru sebelum akses penuh diberikan.
   - Tautan *reset password* wajib bersifat **sekali pakai** (*single-use*), disimpan dalam bentuk *hash* (`SHA-256`), dan memiliki masa kedaluwarsa singkat (**15–30 menit**).

4. **Anti-Brute Force & Proteksi Bot:**
   - Terapkan pembatasan laju percobaan login gagal (*rate limiting* / *account lockout* sementara) berdasarkan **kombinasi IP + Email**.
   - Pasang verifikasi tantangan bot seperti **Cloudflare Turnstile** atau **reCAPTCHA** pada endpoint registrasi, login, dan lupa password.

5. **Anti-User Enumeration:**
   - Dilarang membocorkan apakah suatu email sudah terdaftar atau belum. Gunakan selalu pesan error generik seperti `"Email atau password salah"` saat login, dan `"Jika email terdaftar, tautan pemulihan telah dikirim"` saat *reset password*.

6. **Autentikasi Berlapis (MFA / 2FA — Kondisional Sesuai Kebutuhan Sistem):**
   - Sediakan opsi **2FA** (aplikasi *Authenticator / TOTP* atau *Passkeys / WebAuthn*) sebagai lapisan pelindung kedua apabila password pengguna bocor.
   - **Aturan Penerapan:** Terapkan 2FA secara **kontekstual (ketika perlu saja)** agar tidak menghambat pengalaman pengguna pada aplikasi sederhana. **Wajibkan** hanya pada sistem berisiko tinggi (finansial, transaksi dana, panel admin/superadmin, data medis/sensitif) atau saat pengguna mengakses fitur kritis/perubahan pengaturan keamanan.

7. **Enkripsi Transport & Audit Log:**
   - Seluruh lalu lintas autentikasi wajib berjalan di atas **HTTPS/TLS**.
   - Catat **Audit Log** terstruktur untuk setiap aktivitas login berhasil/gagal, perubahan password, perubahan status 2FA, dan pencabutan sesi (mencakup *User ID, Timestamp, IP Address,* dan *User-Agent*) guna mendeteksi aktivitas mencurigakan.

---

## 6. Validasi Input, Kontrak Respons & Penanganan Error

1. **Validasi & Sanitasi di Batas Kepercayaan (*Trust Boundary*):**
   - **Email & String:** Wajib di-`trim()`, dicek formatnya, dan dibersihkan dari tag berbahaya (`<`, `>`, `script`, `onerror`, `javascript:`) untuk mencegah **XSS**.
   - **Numerik:** Wajib dipastikan bertipe angka murni sebelum masuk ke perhitungan atau database.
   - **Anti-SQL Injection:** Dilarang keras menggabungkan string input pengguna ke dalam kueri SQL. Gunakan *Parameterized Queries* atau *Query Builder* resmi di dalam `repositories/`.

2. **Standar Kontrak Respons JSON (Lapisan 5):**
   Seluruh endpoint API wajib mengembalikan format respons yang seragam agar mudah dikonsumsi oleh frontend:

   ```json
   {
     "success": true,
     "message": "Transaksi berhasil diproses",
     "data": { "transactionId": "TRX-20261201-001" },
     "error": null
   }
   ```

3. **Penanganan Error Terpusat:**
   - `repositories/` bertugas melempar error (`throw error`).
   - `hooks/` (pada Opsi A) atau `middlewares/errorHandler` (pada Opsi B) bertugas menangkap error (`try-catch`), mencatat *structured log* untuk observabilitas, dan mengembalikan pesan aman tanpa membocorkan struktur internal server ke pengguna.

---

## 7. Protokol Eksekusi Backend (Selaras `AGENTS.MD`)

1. **Terapkan `ponytail` & `UNSLOP`:** Jangan membuat *abstraction wrapper*, *factory pattern*, atau *message broker* jika skala proyek belum membutuhkannya. Mulai dari struktur paling ringkas yang aman.

2. **Cek Batas File:** Pastikan tidak ada file di folder `hooks/`, `services/`, maupun `repositories/` yang melampaui **200 baris**.

3. **Verifikasi Jalur Kritis:** Sebelum menyelesaikan tugas backend, wajib pastikan alur autentikasi, validasi input, penanganan error, dan perlindungan hak akses (AuthZ/RLS) sudah teruji pada kasus normal maupun kasus gagal (*edge cases*).