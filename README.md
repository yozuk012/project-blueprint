# Universal Project Blueprint & Documentation

Repositori standar yang berisi templat dan kerangka dokumentasi arsitektur perangkat lunak, sistem desain antarmuka (Web & Mobile), struktur basis data, serta panduan instruksi AI Agent yang dirancang universal untuk berbagai proyek pengembangan aplikasi.

## Struktur Dokumentasi

| File / Direktori | Fungsi & Cakupan |
| :--- | :--- |
| **`PRD/`** | *Product Requirement Document* — Wadah spesifikasi kebutuhan produk, alur fitur, *user stories*, dan batasan ruang lingkup tiap proyek. |
| **`DATABASE.MD`** | Standar perancangan skema basis data, konvensi penamaan tabel/kolom, relasi antar entitas, dan strategi *indexing*. |
| **`DESIGN.MD`** | Sistem desain utama (*Design System*) untuk platform Web/Desktop, mencakup prinsip UI/UX, tipografi, warna, dan tata letak komponen. |
| **`DESIGN-MOBILE.md`** | Panduan adaptasi antarmuka dan pola interaksi khusus perangkat *mobile* agar selaras dengan sistem desain utama. |
| **`AGENTS.MD`** | Aturan main, standar *clean code*, batasan arsitektur, dan konteks instruksi bagi AI *coding assistant* / Agent selama proses pengembangan. |

## Cara Menggunakan untuk Proyek Baru

Anda dapat menjadikan repositori ini sebagai titik awal (*boilerplate* dokumentasi) setiap kali memulai proyek baru:

1. **Salin atau Gunakan sebagai Template**
   ```bash
   git clone [https://github.com/](https://github.com/)<username-github-anda>/project-blueprint.git nama-proyek-baru
   cd nama-proyek-baru