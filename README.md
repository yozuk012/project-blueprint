# Universal Project Blueprint & Documentation

Repositori ini berisi kumpulan dokumen kerangka kerja (*blueprint*) dan instruksi standar untuk membantu merancang arsitektur sistem, logika backend, basis data, serta desain antarmuka (Web, 3D/Motion, & Mobile) secara terstruktur saat bekerja bersama AI *coding assistant*.

## Latar Belakang & Disclaimer

> **Catatan Penting Sebelum Menggunakan:**
> Kumpulan instruksi dalam repositori ini disusun secara mandiri—mulai dari mencari referensi, merumuskan aturan, hingga melakukan pengujian langsung—dengan niat awal untuk membantu saya merancang sistem yang rapi, konsisten, dan tahan lama.
>
> Karena dikerjakan seorang diri (*solo project*), seluruh dokumen di dalamnya **masih memiliki kekurangan dan terus berevolusi**. Mohon baca rincian status masing-masing file di bawah ini sebelum menerapkannya pada proyek produksi Anda.

---

## Struktur & Status Dokumentasi

| File / Direktori | Status | Fungsi & Cakupan |
| :--- | :--- | :--- |
| **`AGENTS.MD`** | **Diperbarui (Aktif)** | Berperan sebagai **Master Curator & Execution Protocol** (mindset arsitek senior 40 tahun). Mengatur alur 4 Gerbang Eksekusi, 10 pondasi rekayasa perangkat lunak, standar komentar/keterbacaan kode (*human-first*, maks. 150–200 baris/file), delegasi antar-dokumen, serta orkestrasi *Global Skills* (`ponytail`, `modern-web-guidance`, `UNSLOP`, `caveman`, `RTK`). |
| **`BACKEND.md`** | **Baru (Siap Uji)** | *Blueprint* arsitektur backend & logika bisnis. Mencakup 10 lapisan alur backend (API Gateway hingga Database), matriks keputusan **BaaS vs Backend Terpisah**, pemisahan struktur folder (*Separation of Concerns*: `hooks/`, `repositories/`, `lib/`), serta standar keamanan autentikasi (*Argon2id/bcrypt*, *HttpOnly cookies*, *rate limiting*, & audit log). |
| **`DESIGN.MD`** | **Final / Teruji** | *Blueprint* perancangan UI/UX Web standar agar terhindar dari tampilan generik (*Anti-AI Slop*). Memuat alur 10 tahap, **34 katalog tema visual**, teori warna 60-30-10, WCAG 2.2 AA, serta aturan optimasi performa saat konversi ke Next.js/React. |
| **`DESIGN-3D-WEB.md`** | **Baru (Teruji)** | Protokol khusus untuk website interaktif berbasis **3D WebGL, Scrollytelling, & Motion**. Mengatur hukum fisika gerak (*Spring*, *Lerp*, kurva *bezier*), 20 gaya animasi referensi, batas kelayakan proyek, protokol penghematan RAM/GPU 60–120fps, serta panduan konversi sketsa HTML ke Next.js/React. |
| **`DESIGN-MOBILE.md`** | **Pengembangan (Tahap Tes)** | Adaptasi protokol desain khusus aplikasi *mobile* (Android & iOS). Memuat **22 katalog tema mobile**, ergonomi *Thumb Zone*, batas *Safe-Area Contents* (Notch/Dynamic Island), serta kalibrasi *Haptic Feedback*. |
| **`DATABASE.MD`** | **Draft (Belum Diuji)** | *Blueprint* standar pembuatan skema basis data dan relasi tabel agar rapi sesuai praktik industri (pemisahan *dev/prod*, migrasi berurutan, *prefixed alphanumeric ID*, dan *soft delete*). **Belum melalui tahap uji coba nyata dan masih memerlukan penyempurnaan.** |
| **`PRD/`** | **Contoh / Template** | **Hanya berisi contoh dokumen kebutuhan produk (*Product Requirement Document*)** sebagai referensi struktur penulisan. **Harap dibaca dan disesuaikan kembali** dengan spesifikasi proyek nyata Anda sebelum digunakan untuk mengarahkan AI. |
| **`demo/`** | **Live Preview** | Kumpulan hasil keluaran HTML mandiri dari pengujian protokol `DESIGN.MD` dan `DESIGN-3D-WEB.md`. |

---

## Ringkasan Teknis Ekosistem Dokumen

### 1. Orkestrasi & Kurasi (`AGENTS.MD` + `BACKEND.md`)
* **Kurator Sebelum Eksekusi:** AI dilarang langsung menulis kode tanpa memetakan dampak (*Blast Radius*), memeriksa spesifikasi kebutuhan di folder `PRD/`, dan membaca file aturan domain yang relevan (`BACKEND.md`, `DATABASE.MD`, `DESIGN.MD`, `DESIGN-3D-WEB.md`, atau `DESIGN-MOBILE.md`).
* **Modularitas & Keterbacaan:** Setiap file dibatasi **150–200 baris**, diawali komentar *path* file, dan setiap fungsi wajib diberi komentar tujuan yang mudah dipahami orang awam. Pemisahan tegas diterapkan antara lapisan UI, logika bisnis (*Hooks/Services*), akses data (*Repositories*), dan fungsi murni (*Lib*).
* **10 Pondasi Rekayasa & Backend:** Menggabungkan standar ketahanan sistem (kontrak API sejak awal, *observability*, *Zero Trust*, *idempotency*, *caching*, *message broker*, hingga *feature flags*) dengan efisiensi kode ala `ponytail` agar tetap adaptif untuk proyek kecil maupun skala besar.

### 2. Sistem Desain & Interaksi (`DESIGN.MD` + `DESIGN-3D-WEB.md` + `DESIGN-MOBILE.md`)
* **Alur Kerja 10 Tahap Berurutan:** AI wajib melewati fase *Discovery* & rekomendasi tema/teori warna, *User Flow*, *ASCII Wireframe*, *Design System*, *High-Fidelity*, hingga *UI QA* sebelum menyerahkan kode akhir.
* **Katalog Tema Terkurasi & Anti-AI Slop:** Menyediakan **34 tema Web**, **22 tema Mobile**, serta **20 referensi gaya animasi 3D/Motion** untuk mencegah pola klise AI (gradasi neon generik, kartu seragam, jargon kosong, atau animasi berat yang membebani RAM).
* **Performa & Aksesibilitas Ketat:** Wajib memenuhi standar **WCAG 2.2 Level AA**, prinsip *Mobile-First* (`360px`), *Safe-Area Contents* untuk perangkat mobile, serta pembatasan rendering GPU (`transform`/`opacity`, jeda otomatis kanvas WebGL di luar layar) agar stabil di **60–120fps**.

---

## Live Preview Hasil Desain (`demo/`)

Berikut adalah beberapa contoh hasil uji coba antarmuka yang dibuat menggunakan panduan dalam repositori ini:

* [**Demo 1 — Uji Coba Gemini 1**](https://yozuk012.github.io/project-blueprint/demo/demo-gemini-neon.html) *(Protokol `DESIGN.MD`)*
* [**Demo 2 — Uji Coba Gemini 2**](https://yozuk012.github.io/project-blueprint/demo/demo-gemini-neon-2.html) *(Protokol `DESIGN.MD`)*
* [**Demo 3 — Uji Coba GPT Models**](https://yozuk012.github.io/project-blueprint/demo/demo-gpt-models.html) *(Protokol `DESIGN.MD`)*
* [**Demo 4 — Uji Coba Qwen Models**](https://yozuk012.github.io/project-blueprint/demo/demo-qwen-models.html) *(Protokol `DESIGN.MD`  DAN `DESIGN-3D-WEB.md`)*

* [**Demo 5 - Uji Coba Copilot Models**](https://yozuk012.github.io/project-blueprint/demo/demo-copilot-models.html) *(Protokol `DESIGN.MD`)*

* *Uji Coba Lanjutan (`DESIGN-3D-WEB.md`):* Eksplorasi *Dotted 3D Globe* (KILN Studio) serta *Interactive 3D Product Showcase* (Kelana Atelier & SEKAR Parfum Nusantara) dengan kontrol performa render real-time.

---

## Cara Menggunakan Sesuai Kebutuhan

Anda memiliki kebebasan penuh untuk menggunakan dokumen di repositori ini secara terpisah maupun menyeluruh:

1. **Clone Repositori**
   ```bash
   git clone https://github.com/yozuk012/project-blueprint.git nama-proyek-baru
   cd nama-proyek-baru
   ```

2. **Sesuaikan Dokumen `PRD/` (Wajib Dibaca & Diubah)**
   * File yang tersedia di dalam direktori **`PRD/`** **hanyalah contoh (*sample*)** untuk menunjukkan format penulisan spesifikasi produk.
   * Sebelum mulai membangun aplikasi, **baca struktur contoh di `PRD/`**, lalu tulis ulang atau sesuaikan isinya dengan fitur, alur pengguna, dan kebutuhan bisnis proyek Anda sendiri agar AI tidak salah mengacu pada fitur contoh.

3. **Pilih Blueprint Sesuai Kebutuhan Proyek**
   * **Proyek Fullstack / Terstruktur:** Simpan seluruh file (`AGENTS.MD`, `BACKEND.md`, `DATABASE.MD`, dan `DESIGN*.md`) beserta `PRD/` yang sudah Anda sesuaikan di *root* direktori proyek agar AI menjadikannya panduan utama secara otomatis.
   * **Khusus UI/UX Web Standar:** Cukup salin `DESIGN.MD` ke proyek Anda dan instruksikan AI: *"Baca dan patuhi aturan di `DESIGN.MD` sebelum membuat tampilan."*
   * **Khusus Website 3D / Animasi Interaktif:** Gunakan `DESIGN.MD` bersama `DESIGN-3D-WEB.md` untuk menjaga estetika motion sekaligus efisiensi RAM/GPU.
   * **Khusus Aplikasi Mobile (iOS / Android):** Gunakan `DESIGN-MOBILE.md` sebagai acuan utama tata letak, *Safe-Area*, dan ergonomi sentuhan.

4. **Mulai dari Sketsa hingga Produksi**
   * Secara default, AI akan mengirimkan sketsa awal antarmuka dalam bentuk **1 file HTML mandiri** agar mudah ditinjau langsung di browser.
   * Jika sudah sesuai, instruksikan AI untuk mengonversinya ke *framework* pilihan Anda (seperti **Next.js, React, Vue, Flutter, atau React Native**) dengan tetap mematuhi arsitektur modular di `AGENTS.MD` dan `BACKEND.md`.