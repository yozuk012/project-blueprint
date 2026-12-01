# DESIGN-3D-WEB.md — Interactive 3D Web, Motion Physics & High-Performance WebGL Protocol

Dokumen ini adalah standar teknis mutlak untuk pengembangan **Website Interaktif, Animasi Kompleks, Scrollytelling, dan Visualisasi 3D (WebGL / CSS 3D)**. Dokumen ini melengkapi standar dasar UI/UX dan memastikan visual kelas dunia tetap ringan di RAM serta berjalan mulus pada **60–120fps**.

> **ATURAN ROUTING & FOKUS DOKUMEN (WAJIB DIPATUHI DI `AGENTS.MD`):**
> 1. **Jika membuat Website / Web App:** Wajib berfokus dan patuh pada **`DESIGN.md`** sebagai fondasi utama tata letak, tipografi, warna, dan aksesibilitas. Gunakan **`DESIGN-3D-WEB.md`** ini sebagai lapisan peningkatan interaktivitas & 3D bila proyek memerlukannya.
> 2. **Jika membuat Aplikasi Mobile (Android / iOS / Flutter / React Native):** Wajib berfokus pada **`DESIGN-MOBILE.md`** dan **DILARANG** memaksakan efek WebGL berat desktop ke layar ponsel.
> 3. **Prioritas Utama:** Keterbacaan, performa browser (hemat RAM & CPU/GPU), dan aksesibilitas (`prefers-reduced-motion`) selalu menang di atas dekorasi visual.

---

## 1. Gerbang Keputusan: Kapan Website Boleh Menggunakan Animasi 3D Berat?

Tidak semua website cocok menggunakan animasi 3D atau *micro-interaction* kompleks. **Landing page jualan produk massal, promo cepat (*flash sale*), atau toko e-commerce harian** wajib menghindari animasi berat karena memperlambat waktu muat (*loading*) dan menurunkan tingkat konversi pembeli.

Gaya animasi 3D dan rekayasa visual interaktif hanya diizinkan pada **10 Kategori Website Berikut** (di mana kepercayaan pengguna dibangun melalui *craftsmanship* dan inovasi visual):

| No | Kategori Website | Contoh Referensi Industri | Pola Animasi & 3D yang Tepat |
| :--- | :--- | :--- | :--- |
| **1** | **SaaS & Infrastruktur Developer** | Stripe, Linear, Vercel | *Dotted globe*, gradien mesh bergerak halus, dan *spotlight hover* untuk memvisualisasikan kecepatan & keandalan jaringan. |
| **2** | **Startup AI & Produk Deep-Tech** | Runway, ElevenLabs, OpenAI | Partikel 3D interaktif, *shader* gelombang suara, dan transisi halaman mulus untuk memberi kesan teknologi masa depan. |
| **3** | **Showcase Hardware & Gadget Flagship** | Apple, Nothing, Teenage Engineering | *Scrollytelling 3D* (produk berputar dan terurai komponennya saat di-scroll) agar pengguna seolah memegang fisik produk. |
| **4** | **Agensi Kreatif & Studio Desain** | Active Theory, Studio Freight, Locomotive | *Custom cursor*, distorsi gambar WebGL, dan tipografi kinetik sebagai etalase kemampuan teknis studio. |
| **5** | **Platform Web3, Fintech & Kripto Modern** | Phantom, Uniswap, Revolut | Kartu 3D interaktif (*perspective tilt*), *morphing* grafik data, dan transisi cepat untuk menyederhanakan konsep finansial. |
| **6** | **Portofolio Creative Developer & Desainer** | Bruno Simon, Rauno Freiberg | Eksperimen fisika 3D ringan, *FLIP layout transition*, dan *micro-interaction* presisi sebagai bukti keahlian. |
| **7** | **Peluncuran Game AAA & Hiburan** | PlayStation, Riot Games | Latar lingkungan 3D, efek paralaks berlapis, dan transisi sinematik untuk membangun atmosfer dunia cerita. |
| **8** | **Brand Otomotif & Kendaraan Listrik** | Porsche, Rivian, Polestar | Konfigurator 3D *real-time* di browser untuk memutar sudut pandang kendaraan dan mengganti warna/velg. |
| **9** | **Fashion Streetwear & Koleksi Terbatas** | Off-White, Gentle Monster | Tata letak eksperimental, *infinite marquee*, dan animasi hover tegas untuk membangun kesan eksklusif. |
| **10** | **Pameran Virtual, Museum & Event Tech** | Config by Figma, Awwwards Conference | Ruang eksplorasi 3D ringan, kartu pembicara berputar (*3D card flip*), dan jadwal interaktif. |

> **Aturan Rem Otomatis:** Jika proyek user berada di luar 10 kategori di atas (misalnya POS kasir, sistem ERP, blog berita, atau toko sembako online), **tolak penggunaan WebGL/3D berat** dan kembalikan fokus sepenuhnya ke **`DESIGN.md`**.

---

## 2. Teori Fisika Gerak, Kurva Waktu & Aturan Performa GPU

Setiap gerakan pada antarmuka tidak boleh kaku atau acak. Seluruh animasi wajib mengikuti hukum fisika gerak dan aturan optimasi perangkat keras berikut:

### [A. Hukum Kurva & Fisika Gerak]
1. **Ease-Out (`cubic-bezier(0.16, 1, 0.3, 1)`):** Gerakan cepat di awal lalu melambat sangat halus di akhir. **Wajib** dipakai saat elemen masuk ke layar (*enter*) atau merespons klik agar terasa sigap.
2. **Ease-In (`cubic-bezier(0.7, 0, 0.84, 0)`):** Gerakan lambat di awal lalu mempercepat saat keluar dari layar (*exit*) agar tidak menghalangi interaksi pengguna berikutnya.
3. **Ease-In-Out (`cubic-bezier(0.65, 0, 0.35, 1)`):** Akselerasi dan deselerasi seimbang; dipakai saat elemen berpindah posisi di dalam layar (seperti perpindahan kartu dari posisi A ke posisi B).
4. **Spring Physics (Fisika Pegas):** Menghitung gerak berdasarkan *Stiffness* (kekakuan tarikan), *Damping* (redaman pantulan), dan *Mass* (berat objek) alih-alih durasi waktu kaku agar interaksi terasa organik.
5. **Linear Interpolation / Lerp (`current + (target - current) * 0.1`):** Digunakan di dalam `requestAnimationFrame` untuk mengejar koordinat tujuan secara halus pada rotasi objek 3D, *custom cursor*, dan *smooth scroll*.
6. **Staggering (Jeda Beruntun):** Memberi selisih waktu singkat (**30ms – 80ms**) saat memunculkan deretan kartu atau baris teks agar mata manusia mudah mengikuti alur visual tanpa kewalahan.
7. **Anticipation & Follow-Through:** Elemen sedikit mengecil sebelum melesat (*anticipation*, misal `scale(0.97)`) dan sedikit melewati titik henti sebelum kembali presisi (*overshoot*) agar objek terasa memiliki bobot fisik.
8. **Spatial Continuity (Kontinuitas Ruang):** Menjaga arah keluar-masuk elemen tetap konsisten dengan asal posisinya di tata letak (jika laci muncul dari kanan, ia harus menutup kembali ke kanan).

### [B. Aturan Durasi Berdasarkan Skala Layar]
- **Micro-interactions** (tombol, hover, toggle, ikon): **`100ms – 200ms`**
- **Transisi komponen** (kartu berpindah, modal, dropdown): **`250ms – 450ms`**
- **Transisi halaman penuh atau perpindahan kamera 3D**: **`500ms – 800ms`** *(Dilarang melebihi 800ms agar pengguna tidak merasa menunggu)*.

### [C. Aturan Wajib GPU & Hemat RAM (Anti-Lag 60–120fps)]
1. **GPU-Accelerated Properties Only:** Animasikan **HANYA** properti `transform` (`translate3d`, `scale`, `rotate`) dan `opacity`. Dilarang keras menganimasikan `width`, `height`, `top`, `left`, `margin`, atau `padding` karena memicu kalkulasi ulang tata letak browser (*Layout Reflow*).
2. **Manajemen Siklus Hidup WebGL (`IntersectionObserver` & `dispose`):**
   - **Pause Saat Tidak Terlihat:** Loop `requestAnimationFrame` untuk `<canvas>` 3D/WebGL **WAJIB dijeda (*pause*)** otomatis menggunakan `IntersectionObserver` ketika elemen keluar dari area pandang layar (*viewport*) atau saat tab browser tidak aktif (`visibilitychange`).
   - **Batasi Pixel Ratio (`dpr`):** Kunci `devicePixelRatio` maksimum pada **`Math.min(window.devicePixelRatio, 2)`** agar layar 4K/Retina tidak membakar GPU dan RAM secara sia-sia.
   - **Wajib Bersihkan Memori (*Memory Cleanup*):** Hapus *geometry*, *material*, *texture*, dan panggil `renderer.dispose()` / `globe.destroy()` saat komponen dilepas (*unmount*) untuk mencegah kebocoran memori (*memory leak*).
3. **Aksesibilitas Gerak:** Wajib bungkus animasi gerak besar di dalam `@media (prefers-reduced-motion: reduce)` atau matikan rotasi otomatis jika pengguna mengaktifkan pengurangan gerak di OS mereka.

---

## 3. Katalog 20 Gaya Referensi Animasi & Interaksi 3D

Pilih **maksimal 2 hingga 3 kombinasi** gaya berikut dalam satu halaman agar tetap fokus dan hemat memori (jangan menumpuk semuanya sekaligus):

1. **Scroll-Linked 3D Camera (Scrollytelling):** Menggerakkan sudut pandang kamera 3D atau memutar objek secara sinkron mengikuti persentase guliran halaman (`ScrollTrigger`).
2. **Dotted Interactive Globe & Arcs:** Bola bumi berbasis titik-titik (*dot-matrix*) ringan dengan garis lengkung bercahaya yang menghubungkan koordinat antar-kota (ideal memakai library ringan `COBE` atau `Globe.gl`).
3. **Particle Galaxy / Vortex:** Ribuan partikel kecil berbasis titik (`Points` / shader) yang membentuk pusaran dan dapat berpencar atau berkumpul ulang sesuai kategori filter.
4. **FLIP Layout Transition:** Perpindahan posisi dan ukuran elemen atau kartu secara mulus dan cepat dari titik A ke titik B saat diklik atau difilter (*First, Last, Invert, Play*).
5. **3D Card Flip & Perspective Tilt:** Kartu yang miring mengikuti koordinat kursor (`perspective` + `rotateX/Y`) atau berputar `180deg` di ruang 3D saat ditekan.
6. **Spotlight / Radial Glow Hover:** Efek cahaya berpendar lembut di permukaan kartu dan garis tepi (*border*) yang mengikuti posisi kursor menggunakan variabel CSS `--mouse-x` dan `--mouse-y`.
7. **Magnetic Button & Elements:** Tombol atau ikon utama yang tertarik sedikit mendekati kursor saat berada di radius dekatnya, lalu memantul kembali dengan fisika pegas.
8. **Kinetic / Split-Text Reveal:** Teks judul yang muncul bertahap per karakter, kata, atau baris dari balik garis batas tersembunyi (*masked overflow reveal*) saat masuk ke layar.
9. **Infinite Marquee / Ticker:** Deretan logo klien, teks, atau kartu yang berjalan melingkar tanpa henti berbasis CSS/GPU transform dan melambat halus saat diarahkan kursor.
10. **Bento Grid Stagger Reveal:** Susunan kartu kotak-kotak (*bento*) yang muncul berurutan dengan jeda milidetik (`30ms–60ms`) yang presisi.
11. **Parallax Depth Layers:** Elemen latar belakang, objek 3D, dan teks depan yang bergerak dengan kecepatan berbeda saat di-scroll untuk menciptakan ilusi kedalaman ruang.
12. **Glassmorphism & Fluid Mesh Gradient:** Latar belakang gradasi warna organik yang bergerak sangat lambat di balik lapisan kaca buram terkendali (`backdrop-filter: blur(12px)`).
13. **Morphing SVG / Blob:** Bentuk vektor atau lingkaran organik ringan yang berubah wujud secara elastis saat berinteraksi dengan pengguna.
14. **WebGL Image Distortion / Ripple:** Efek riak air, gelombang, atau distorsi RGB halus pada gambar saat kursor melintas di atasnya atau saat halaman digulir cepat.
15. **Sticky Horizontal Scroll:** Bagian halaman yang mengunci guliran vertikal sementara waktu untuk menggerakkan galeri kartu secara horizontal.
16. **Smooth Momentum Scroll (Inertia):** Efek guliran halaman yang terasa halus dan memiliki daya luncur (*inertia*) sebelum berhenti sepenuhnya (misal menggunakan `Lenis` yang ringan).
17. **Interactive Custom Cursor:** Kursor buatan minimalis (diaktifkan hanya pada perangkat mouse/pointer akurat) yang membesar atau menampilkan label konteks ("Lihat", "Putar") saat menyentuh elemen interaktif.
18. **3D Floating & Levitation Loop:** Objek 3D utama yang melayang naik-turun dan berotasi halus secara otomatis di bagian hero.
19. **Number Counter & Data Morph:** Angka statistik atau grafik batang/garis yang beranimasi naik dari nol menuju nilai akhir saat masuk ke viewport atau saat data filter berubah.
20. **Shared-Element Page Transition:** Transisi perpindahan antar-tampilan di mana gambar atau judul dari kartu yang diklik membesar langsung menjadi header halaman berikutnya tanpa kedipan putih.

---

## 4. Direktori Referensi Desain & Komponen Kurasi

Gunakan direktori referensi berikut sebagai tolok ukur kualitas eksplorasi visual, tipografi, tata letak, dan ide komponen interaktif:

- **Komponen UI & Micro-Interactions:**
  - `https://boardui.com` — Referensi komponen UI interaktif modern
  - `https://bencho.dev` — Eksplorasi komponen antarmuka presisi
  - `https://uiarc.dev` — Pola interaksi dan arsitektur komponen UI
  - `https://affectui.com` — Referensi efek visual dan transisi komponen
  - `https://kobra.systems` — Sistem desain & komponen teknis modern
- **Desain 3D, Inspirasi Website & Pemilihan Font:**
  - `https://motionsites.ai` & `https://studio.motionsites.ai` — Referensi prompt dan struktur website 3D berbasis scroll
  - `https://godly.website` — Kurasi website interaktif tingkat penghargaan (*Awwwards-tier*)
  - `https://land-book.com` — Inspirasi landing page terkurasi berdasarkan industri
  - `https://fontinlogo.com` — Referensi identifikasi tipografi merek ternama
- **Struktur Halaman Klien & Bagian Komponen:**
  - `https://jiro.build` — Referensi struktur landing page dan pola kode komponen
  - `https://landdding.com` — Inspirasi tata letak landing page konversi
  - `https://header.design` — Koleksi pola desain navigasi atas (*header*)
  - `https://footer.design` — Inspirasi tata letak bagian kaki halaman (*footer*)
  - `https://cta.gallery` — Inspirasi desain bagian ajakan bertindak (*Call-to-Action*)

---

## 5. Arsitektur Eksekusi: Sketsa Awal HTML vs Konversi Framework

### [A. Aturan Pengiriman Output ke User]
- **Default (Jika user tidak meminta framework spesifik):** Wajib kirimkan dalam bentuk **1 File HTML Mandiri (`index.html`)** sebagai sketsa awal yang langsung dapat dibuka di browser tanpa proses *build*.
- **Jika user meminta framework spesifik (React, Next.js, Vue, dll.):** Wajib kirimkan struktur komponen sesuai spesifikasi user dengan mematuhi aturan konversi di bawah ini dan batas ukuran file **maksimal 150–200 baris per file** (`AGENTS.MD`).

### [B. 10 Stack Standar Sketsa 1 File HTML (Vanilla JS + CDN Terkunci)]
Gunakan kombinasi stack ringan berikut saat membuat prototipe 1 file HTML (selalu kunci nomor versi CDN):
1. **HTML5 Semantik:** Struktur halaman (`header`, `main`, `section`, `footer`) dan wadah `<canvas>` dengan atribut aksesibilitas.
2. **Tailwind CSS (Play CDN):** Styling tata letak grid, spasi kelipatan 8px, dan mode gelap/terang secara instan.
3. **Bootstrap Icons (CDN):** Penyedia ikon UI ringan berbasis kelas CSS (`<i class="bi-...">`).
4. **Vanilla JavaScript (ES6+):** Pengatur *event listener* klik, koordinat kursor (`--mouse-x/y`), dan manipulasi kelas DOM.
5. **CSS 3D Transforms & Perspective:** Mengatur kedalaman ruang (`perspective`, `transform-style: preserve-3d`, `rotateY`, `translate3d`) tanpa membebani GPU.
6. **GSAP Core (CDN):** Mesin utama untuk menjalankan animasi berbasis kurva waktu yang mulus.
7. **GSAP Flip Plugin (CDN):** Menghitung dan menganimasikan perpindahan kartu secara presisi dari posisi A ke posisi B.
8. **GSAP ScrollTrigger (CDN):** Memicu animasi elemen atau memutar objek 3D secara sinkron saat halaman di-scroll.
9. **COBE (ES Module CDN):** Pilihan utama untuk merender bola bumi titik-titik (*dotted globe*) WebGL super ringan (~5KB) tanpa memuat file tekstur peta berat.
10. **Three.js / Globe.gl (CDN):** Digunakan **hanya jika** membutuhkan objek 3D kompleks, partikel galaksi, atau garis lengkung (*arcs*) antar-kota.

### [C. Poin Wajib Saat Konversi ke Framework (React / Next.js)]
Apabila sketsa HTML dikonversi ke proyek React atau Next.js, lakukan 7 penyesuaian teknis berikut agar bebas *memory leak* dan *hydration error*:
1. **Pemecahan Struktur File:** Pecah 1 file HTML menjadi komponen modular terpisah di `src/components/` (misalnya `SectionHeroGlobe.jsx`, `InteractiveFlipGrid.jsx`) dengan batas maksimal 200 baris per file.
2. **Sintaks HTML ke JSX:** Ubah atribut `class` menjadi `className`, `for` menjadi `htmlFor`, dan tutup seluruh tag tunggal (`<br />`, `<img />`, `<input />`).
3. **Tailwind & Ikon Lokal:** Hapus `<script>` CDN Tailwind dan tag `<link>` ikon CDN; gunakan instalasi `tailwindcss` via NPM serta paket ikon modular (`lucide-react` atau `bootstrap-icons`).
4. **Manipulasi DOM ke React State:** Ganti `document.querySelector` dan manipulasi kelas manual dengan state React (`useState`) untuk mengatur status kartu aktif atau filter kategori.
5. **Siklus Hidup Canvas 3D & Pencegahan Kebocoran RAM:** Bungkus inisialisasi `COBE` atau `Three.js` di dalam `useRef` dan `useEffect`, serta **wajib** mengembalikan fungsi pembersih (`return () => { globe.destroy(); }`) dan menghentikan `requestAnimationFrame` saat komponen *unmount*.
6. **Integrasi Library Animasi:** Gunakan paket `@gsap/react` dengan hook `useGSAP()` (untuk pembersihan animasi otomatis) atau gunakan `motion` (*Framer Motion*) dengan properti `layoutId` untuk transisi perpindahan kartu A ke B.
7. **Client-Side Rendering (Khusus Next.js App Router):** Tambahkan direktif `"use client";` di baris paling atas komponen interaktif karena animasi kursor, `window`, dan `<canvas>` WebGL hanya berjalan di browser klien, serta muat komponen 3D berat menggunakan `next/dynamic` dengan `{ ssr: false }`.

---

## 6. Checklist Audit Performa & Visual 3D (Sebelum Penyerahan)

- [ ] **Routing Tepat:** Proyek memang termasuk 10 kategori website interaktif/3D (bukan e-commerce massal/kasir) dan tetap mematuhi fondasi UI/UX di `DESIGN.md`.
- [ ] **Hemat RAM & GPU:** Animasi hanya memakai `transform` & `opacity`; WebGL `<canvas>` otomatis *pause* saat di luar layar (`IntersectionObserver`), `dpr` dibatasi maks `2`, dan memiliki fungsi `destroy()`/`dispose()`.
- [ ] **Fisika Gerak & Durasi:** Kurva `Ease-Out` / `Spring` terasa natural, durasi *micro-interaction* `100–200ms`, dan *stagger* antar-elemen `30–80ms`.
- [ ] **Responsif & Aksesibel:** Kontras teks di atas latar 3D/glass tetap memenuhi WCAG AA, efek hover/kursor khusus hanya aktif di perangkat pointer akurat (`@media (hover: hover)`), dan menghormati `prefers-reduced-motion`.
- [ ] **Output Sesuai Permintaan:** Dikirim dalam 1 file HTML mandiri siap buka (jika tanpa permintaan framework) atau komponen React/Next.js bersih (jika diminta spesifik).