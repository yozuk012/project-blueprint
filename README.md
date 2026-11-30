# Universal Project Blueprint & Documentation

Repositori ini berisi kumpulan dokumen kerangka kerja (*blueprint*) dan instruksi standar untuk membantu merancang arsitektur sistem, basis data, serta desain antarmuka (Web & Mobile) secara terstruktur saat bekerja bersama AI *coding assistant*.

## Latar Belakang & Disclaimer

> **Catatan Penting Sebelum Menggunakan:**
> Kumpulan instruksi dalam repositori ini disusun secara mandiri—mulai dari mencari referensi, merumuskan aturan, hingga melakukan pengujian sendiri—dengan niat awal untuk membantu saya merancang sistem yang rapi dan konsisten.
>
> Karena dikerjakan seorang diri (*solo project*), seluruh dokumen di dalamnya **masih memiliki banyak kekurangan dan terus berevolusi**. Mohon baca rincian status masing-masing file di bawah ini sebelum menerapkannya pada proyek produksi Anda.

## Struktur & Status Dokumentasi

| File / Direktori | Status | Fungsi & Cakupan | 
| ----- | ----- | ----- | 
| **`DESIGN.MD`** | **Final / Teruji** | *Blueprint* khusus perancangan tampilan antarmuka Web/Desktop agar tidak monoton dan terhindar dari tampilan generik (*AI-Slop*). *(Rincian teknis ada di bagian bawah)*. | 
| **`DESIGN-MOBILE.md`** | **Pengembangan (Tahap Tes)** | Adaptasi protokol desain yang dikhususkan untuk aplikasi *mobile* (Android & iOS). Aturan belum sepenuhnya sempurna dan sedang memasuki tahap uji coba. | 
| **`DATABASE.MD`** | **Draft (Belum Diuji)** | *Blueprint* standar pembuatan skema basis data dan relasi tabel agar rapi sesuai praktik industri (pemisahan *dev/prod*, migrasi berurutan, *prefixed alphanumeric ID*, dan *soft delete*). **Belum melalui tahap uji coba nyata dan masih memerlukan perbaikan.** | 
| **`AGENTS.MD`** | **Pengembangan (Perlu Koreksi)** | Berperan sebagai "kurator" atau manajer utama yang mengatur standar *clean code*, pemisahan *UI/Logic/Repository*, serta mengarahkan AI membaca file *blueprint* yang tepat. Masih dalam tahap pengembangan dan koreksi lanjutan. | 
| **`PRD/`** | **Contoh Uji Coba** | Kumpulan contoh dokumen kebutuhan produk (*Product Requirement Document*) yang digunakan sebagai bahan tes, saat ini masih berfokus pada lingkup UI/UX dan desain. | 
| **`demo/`** | **Live Preview** | Kumpulan hasil keluaran HTML mandiri dari pengujian protokol `DESIGN.MD`. | 

## Ringkasan Teknis `DESIGN.MD`

File `DESIGN.MD` dirancang untuk memaksa AI bekerja layaknya *Senior UI/UX Designer* sekaligus *Frontend Engineer* melalui aturan teknis berikut:

* **Alur Kerja 10 Tahap Berurutan:** AI dilarang langsung menulis kode akhir, melainkan wajib melewati fase *Discovery* & rekomendasi tema, *User Flow*, *ASCII Wireframe*, *Design System*, *High-Fidelity*, hingga *UI QA*.

* **24 Katalog Tema & Anti-AI Slop:** Menyediakan matriks pemilihan 24 gaya visual (seperti *Swiss Editorial*, *Bauhaus*, *Hand-drawn*, *Skeuomorphism*, hingga *Data-Dense*) serta daftar larangan keras terhadap pola klise AI (gradasi neon generik, kartu SaaS seragam, jargon kosong, dan dekorasi tanpa fungsi).

* **Sistem Tata Letak & Tipografi:** Menerapkan rasio warna **60-30-10**, *8-Point Grid System*, skala tipografi cair (`clamp()`), serta aturan *"Satu Momen yang Diingat"* agar fokus visual halaman tetap tajam.

* **Standar Aksesibilitas & Performa:** Wajib memenuhi **WCAG 2.2 Level AA** (kontras minimal 4.5:1, navigasi keyboard, area sentuh 48px, `prefers-reduced-motion`), *Mobile-First* (mulai dari lebar `360px`), dan target *Core Web Vitals* yang ketat.

## Live Preview Hasil Uji Coba (`DESIGN.MD`)

Berikut adalah tiga contoh antarmuka statis (HTML mandiri) yang dihasilkan menggunakan aturan `DESIGN.MD` untuk menguji konsistensi tema yang berbeda-beda:

1. [**NOCTURNE® — Personal Listening Space**](https://yozuk012.github.io/project-blueprint/demo/nocturne-audio.html) *(Tema: Skeuomorphism & Y2K Chrome)*

2. [**Tinta Tugu — Percetakan Risograph Yogyakarta**](https://yozuk012.github.io/project-blueprint/demo/tinta-tugu-riso.html) *(Tema: Bauhaus & Swiss Editorial)*

3. [**Raka Pradipta — Portofolio Desainer & Ilustrator**](https://yozuk012.github.io/project-blueprint/demo/raka-pradipta.html) *(Tema: Hand-drawn)*

## Cara Menggunakan Sesuai Kebutuhan

Anda memiliki kebebasan penuh untuk menggunakan dokumen di repositori ini secara terpisah maupun menyeluruh:

1. **Clone Repositori**

   ```bash
   git clone https://github.com/yozuk012/project-blueprint.git nama-proyek-baru
   cd nama-proyek-baru
   ```

2. **Pilih Cakupan Penggunaan**
   * **Hanya Fokus pada Tampilan (UI/UX):** Anda cukup memberikan file `DESIGN.MD` (untuk Web) atau `DESIGN-MOBILE.md` (untuk aplikasi Mobile) saja kepada AI tanpa perlu menyertakan dokumen lainnya.
   * **Pengembangan Menyeluruh (*Full-Stack* / FE & BE):** Jika ingin membangun sistem secara utuh dari sisi tampilan, arsitektur kode, hingga basis data, gunakan ketiganya secara bersamaan (`DESIGN.MD` + `AGENTS.MD` + `DATABASE.MD`) sebagai acuan.