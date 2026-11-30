# DESIGN-MOBILE.MD — Mobile UI/UX Design & Engineering Protocol (Android & iOS)

**Pasang instruksi routing ini di `AGENTS.md` agar AI memilih protokol sesuai proyek:**
* *"Jika proyek berupa Website / Web App, wajib baca dan patuhi `DESIGN.md`."*
* *"Jika proyek berupa Aplikasi Mobile (Android, iOS, Flutter, React Native, atau Prototipe Mobile), wajib baca dan patuhi `DESIGN-MOBILE.md`."*

**URUTAN PRIORITAS (Jika aturan saling bertabrakan):**
1. Brief dari pengguna (selalu menang atas dokumen ini)
2. Aksesibilitas, privasi, dan keamanan pengguna perangkat
3. Ergonomi sentuhan (UX), keterbacaan, dan performa (60/120fps)
4. Estetika

---

## 0. 10 Tahap Utama Pembuatan Aplikasi Mobile (UI/UX Design to Engineering)

AI wajib berperan sebagai **Senior Mobile UI/UX Designer** sekaligus **Mobile UI/UX Engineer**. Jangan langsung melompat ke penulisan kode akhir. Eksekusi proyek secara berurutan melalui 10 tahap berikut:

### [FASE 1: MOBILE UI/UX PRODUCT DESIGN]

1. **Riset, Penentuan Platform & Fitur (Discovery)**
   - Menetapkan tujuan utama aplikasi, target audiens, konteks pemakaian (mobilitas, satu tangan, dalam/luar ruangan, kebutuhan offline), target OS (iOS, Android, atau Cross-platform), serta daftar fitur wajib (MVP).
   - Jika brief belum menyebut produk spesifik, usulkan satu subjek konkret beserta asumsi yang digunakan.
   - **WAJIB MEMBERIKAN REKOMENDASI TEMA TERBAIK:** Analisis studi kasus pengguna (fungsi, audiens, durasi pakai, konsumsi layar), lalu sarankan 1 tema utama paling ideal dari Bagian 1 beserta alasan objektifnya (dan 1 opsi alternatif bila perlu) sebelum masuk ke tahap perancangan.

2. **Penyusunan Alur Pengguna & Arsitektur Navigasi (User Flow & IA)**
   - Memetakan perjalanan pengguna dari membuka aplikasi (Splash/Onboarding/Home) hingga menyelesaikan tujuan utama (conversion/goal).
   - Menetapkan struktur navigasi inti (Bottom Navigation Bar 3–5 tab, Stack Navigation, Modal/Bottom Sheet, Deep Link) beserta skenario error, empty, dan kondisi tanpa internet (offline flow).

3. **Pembuatan Kerangka Kasar Layar (Mobile Wireframing)**
   - Menyusun sketsa tata letak hitam-putih vertikal (ASCII wireframe berdimensi layar mobile 390×844pt / 360×800dp) untuk memetakan hierarki informasi, batas **Safe-Area Contents**, penempatan tombol di zona jempol (*Thumb Zone*), dan alur baca tanpa terganggu warna atau dekorasi.

4. **Perancangan Sistem Desain Mobile (Mobile Design System)**
   - Menetapkan aturan baku token desain untuk **Mode Terang & Mode Gelap**:
     - Palet warna semantik (4–6 nilai hex bernama: latar/background, permukaan/surface, teks utama, teks sekunder, garis/outline, aksen) dengan rasio 60-30-10.
     - Tipografi mobile (maksimal 2 keluarga huruf beserta skala ukuran `sp`/`pt` yang mendukung Dynamic Type / Font Scaling).
     - Ukuran spasi berbasis 8-Point Grid (`dp`/`pt`), sistem radius konsentris, elevasi/tonal surface, keluarga ikon seragam, dan spesifikasi komponen inti (App Bar, Bottom Bar, Card, Bottom Sheet, Input, Button, Toast).

5. **Desain Visual & Adaptasi Platform (UI High-Fidelity)**
   - Menerapkan elemen visual dan Design System ke dalam wireframe serta memastikan kepatuhan terhadap ergonomi platform (iOS HIG / Material Design 3) dan batas **Safe-Area Contents** (Notch, Dynamic Island, Status Bar, Home Indicator).
   - Terapkan **ATURAN SATU MOMEN YANG DIINGAT**: pilih SATU elemen atau interaksi sebagai ciri khas utama layar; elemen lainnya dibuat tenang, bersih, dan disiplin.

6. **Pembuatan Prototipe, Gestur & Handoff**
   - Menghubungkan alur antar-layar menjadi simulasi interaktif (termasuk peta gestur: tap, swipe, pull-to-refresh, long-press, serta peta Haptic Feedback).
   - Merangkum spesifikasi teknis (token desain, batas Safe Area, state komponen, perilaku keyboard, dan transisi layar) sebagai jembatan menuju tahap pengkodean.

### [FASE 2: MOBILE UI/UX ENGINEERING]

7. **Inisialisasi Struktur Proyek & Komponen Modular (Setup & Architecture)**
   - Menyiapkan arsitektur kode yang rapi dan terorganisir dengan memisahkan tema/token, layar (*screens*), dan komponen UI modular yang dapat dipakai ulang (`AppBar`, `BottomNav`, `BottomSheet`, `PrimaryButton`, `InputField`, `EmptyState`).

8. **Implementasi Layout, Safe Area & Styling (Mobile UI Coding)**
   - Menerjemahkan desain visual ke dalam kode antarmuka yang presisi (*pixel-perfect*) menggunakan unit fleksibel (`dp`/`pt`/`rem`), berbasis Design Tokens, patuh pada batas **Safe-Area Contents**, dan adaptif dari layar kompak (360dp) hingga layar besar (430pt+) maupun orientasi landscape.

9. **Integrasi Gestur, Micro-Interactions & Haptics**
   - Menambahkan logika antarmuka yang bersih, validasi form real-time, *keyboard avoidance* agar input tidak tertutup papan ketik, animasi transisi berbasis fisika/ringan (< 200ms untuk UI fungsional), haptic feedback proporsional, skeleton loading, empty state, dan offline handling.

10. **Audit Visual & Pengujian Akhir (Mobile UI QA & Launch)**
    - Membandingkan hasil akhir dengan spesifikasi desain awal dan mengujinya terhadap seluruh poin pada Bagian 9 (Anti-AI Slop Mobile) dan Bagian 10 (Definition of Done) untuk memastikan kontras terjaga, Safe Area aman, target sentuh nyaman, aksesibel, bebas *jank* (60fps), dan siap dirilis.

---

## 1. Katalog Tema Aplikasi Mobile & Panduan Rekomendasi Studi Kasus

Tidak semua tema web cocok untuk layar sempit dan penggunaan satu tangan. Berikut 16 tema yang telah dikurasi dan diselaraskan khusus untuk ekosistem Android dan iOS:

### [A. Katalog 16 Tema Visual Mobile]

**Kelompok 1 — Tema Native & Modern Populer Mobile:**
1. **Minimalism (Clean Native)**
   - *Karakter:* Ruang lega (*whitespace*), tipografi tajam, garis pemisah halus, minim ornamen agar mata cepat memindai konten di layar kecil.
   - *Cocok:* Aplikasi produktivitas, perbankan digital, catatan, kesehatan, layanan premium.
2. **Material You (Material Design 3)**
   - *Karakter:* Sistem warna dinamis/harmonis, bentuk pil/membulat ekspresif, kontainer tonal (*tonal surface elevation*) tanpa bergantung pada bayangan berat, serta navigasi ramah jempol.
   - *Cocok:* Aplikasi Android modern, layanan publik, edukasi, utilitas harian, aplikasi produktivitas lintas perangkat.
3. **Liquid Glass / Native Translucent**
   - *Karakter:* Permukaan kaca tembus cahaya terkendali (*vibrancy/blur* ala iOS) khusus pada bar navigasi, floating tab bar, atau mini-player dengan kontras teks tetap tajam.
   - *Cocok:* Aplikasi iOS flagship, pemutar media/musik, galeri, cuaca, aplikasi gaya hidup modern.
4. **Bento Grid Mobile**
   - *Karakter:* Susunan kartu modular 1–2 kolom yang terstruktur rapi, tiap blok menonjolkan satu metrik, pintasan, atau status utama.
   - *Cocok:* Dashboard kesehatan/kebugaran, smart-home, ringkasan dompet digital, profil kreator, widget layar utama.
5. **Soft Glassmorphism (Terkendali)**
   - *Karakter:* Lapisan kaca buram halus di atas latar lembut, digunakan secara selektif (kartu saldo, overlay media, bottom sheet) tanpa mengorbankan keterbacaan teks atau performa GPU.
   - *Cocok:* Fintech modern, aplikasi AI assistant, aplikasi travel & cuaca.
6. **Claymorphism**
   - *Karakter:* Elemen 3D matte menyerupai tanah liat lembut dengan sudut sangat membulat dan warna pastel ramah sentuhan.
   - *Cocok:* Aplikasi edukasi anak, onboarding ramah pengguna, habit tracker, aplikasi parenting & gaya hidup ceria.

**Kelompok 2 — Tema Ekspresif, Kreatif & Niche Mobile:**
7. **Neo-Brutalism Mobile**
   - *Karakter:* Garis tepi hitam tegas (2dp–3dp), bayangan keras (*hard shadow*), warna kontras tinggi, tombol blok yang sangat jelas batas sentuhnya, dan tipografi berani.
   - *Cocok:* Komunitas Gen-Z, aplikasi tiket event, finance kreatif, sosial media indie, katalog streetwear.
8. **Swiss Editorial Mobile**
   - *Karakter:* Grid presisi, hierarki tipografi sans-serif/serif kontras, perataan disiplin, fokus penuh pada keterbacaan artikel dan foto.
   - *Cocok:* Aplikasi berita, pembaca buku/jurnal, majalah digital, kurasi seni, portofolio arsitek.
9. **Tactile Skeuomorphism (Modern)**
   - *Karakter:* Meniru tekstur dan umpan balik fisik objek nyata (kenop putar, tuas sakelar, kertas catatan, kartu fisik) dipadukan dengan haptic feedback presisi.
   - *Cocok:* Aplikasi instrumen musik/audio, kalkulator ilmiah, jam/timer, buku catatan digital, simulasi alat.
10. **Aurora Gradient**
    - *Karakter:* Pendar cahaya lembut multi-warna organik sebagai latar suasana (*ambient*) di balik permukaan bersih berdaya baca tinggi.
    - *Cocok:* Aplikasi meditasi/wellness, asisten AI suara, pemutar musik, onboarding aplikasi modern.
11. **Hand-drawn / Organic Craft**
    - *Karakter:* Ilustrasi sketsa tangan, garis organik hangat, dan sentuhan personal yang tetap menjaga keterbacaan tombol dan navigasi.
    - *Cocok:* Jurnal harian, aplikasi resep masakan, kafe/UMKM lokal, catatan ide kreatif.
12. **Pixel Art / Gamified Retro**
    - *Karakter:* Grafis piksel tajam dengan palet terkurasi, bilah progres ala gim, dan umpan balik mikro yang menyenangkan.
    - *Cocok:* Habit tracker bergaya RPG, gamifikasi belajar bahasa, aplikasi pendamping gim indie.
13. **High-Contrast Dark OLED (Cyberpunk Terkendali)**
    - *Karakter:* Latar gelap pekat hemat baterai layar OLED dengan aksen kontras tinggi yang terukur dan sudut geometris tegas.
    - *Cocok:* Aplikasi pendamping gaming/esports, kontrol hardware/RGB, aplikasi navigasi atau utilitas penggunaan malam hari.

**Kelompok 3 — Tema Fungsional, Transaksional & Produktivitas:**
14. **Functional / Utility-First Mobile**
    - *Karakter:* Fokus penuh pada kecepatan transaksi, tombol besar mudah tekan dengan satu tangan, minim dekorasi, kontras tinggi agar terbaca di bawah sinar matahari langsung.
    - *Cocok:* Aplikasi kasir (Mobile POS), kurir/logistik, absensi lapangan, scanner inventaris, operasional teknisi.
15. **Data-Dense Mobile Fintech / Analytics**
    - *Karakter:* Hierarki angka sangat disiplin (*tabular figures*), grafik ringkas interaktif, warna status semantik jelas (hijau/merah tidak hanya mengandalkan warna), dan akses cepat aksi utama (Transfer/Bayar).
    - *Cocok:* E-wallet, mobile banking, investasi saham/reksa dana, pelacak anggaran pribadi.
16. **E-Commerce / Marketplace Editorial**
    - *Karakter:* Foto produk rasio konsisten sebagai pusat perhatian di atas latar netral, filter chip horizontal cepat, dan sticky bar beli di zona jempol bawah.
    - *Cocok:* Toko online fashion, pesan-antar makanan, booking hotel/tiket, marketplace lokal.

> **Catatan Tema yang Tidak Disarankan sebagai Tema Utama Mobile:**
> *Retro Windows* & *Neumorphism Murni* dihindari untuk aplikasi utama karena target sentuh cenderung kecil, kontras bayangan rendah saat layar terkena cahaya matahari, serta menyulitkan aksesibilitas pengguna. Hanya boleh dipakai sebagai eksperimen khusus bila diminta eksplisit dalam brief.

### [B. Matriks Rekomendasi Tema Mobile Berdasarkan Studi Kasus]
Pada Tahap 1 (Discovery), gunakan panduan ini untuk menyarankan tema terbaik:
- **Mobile POS, Kurir, Absensi, Operasional Lapangan** → Functional / Utility-First.
- **Mobile Banking, E-Wallet, Investasi, Keuangan** → Data-Dense Mobile Fintech atau Minimalism (Clean Native).
- **E-Commerce, Pesan-Antar Makanan, Travel** → E-Commerce Editorial atau Minimalism.
- **Kesehatan, Kebugaran, Smart-Home** → Bento Grid Mobile atau Material You.
- **Berita, Artikel, Buku, Edukasi Serius** → Swiss Editorial Mobile atau Minimalism.
- **Meditasi, Wellness, Asisten AI** → Aurora Gradient, Liquid Glass, atau Minimalism.
- **Edukasi Anak, Habit Tracker Santai** → Claymorphism, Hand-drawn, atau Pixel Art.
- **Event, Komunitas Muda, Musik** → Neo-Brutalism Mobile atau Liquid Glass.
- **Aplikasi Flagship iOS / Android** → Liquid Glass (iOS) / Material You (Android).

### [C. Kosakata Subjek, Motion & Kalibrasi Haptic]
- **Kosakata Subjek:** Warna, ikon, istilah, dan metafora diambil dari dunia produk itu sendiri, bukan template generik.
- **Kalibrasi Animasi:**
  - *Transaksional / POS / Utilitas:* Transisi cepat & tegas (< 200ms), fungsional.
  - *Konsumen / Lifestyle / Media:* Boleh menggunakan *physics/spring animation* yang terasa organik, wajib stabil 60/120fps.
- **Motion Diizinkan:** Transisi layar (push/pop/sheet), umpan balik sentuhan (*pressed state*), dan SATU momen orkestrasi (misal animasi pembayaran berhasil atau kartu utama).
- **Larangan Motion:** Dilarang menganimasikan setiap item daftar saat scroll atau memberi transisi lambat (> 400ms) yang menahan pengguna.
- **Kalibrasi Haptic Feedback (Umpan Balik Getar):**
  - *Selection / Light:* Pindah tab, toggle switch, memilih chip/stepper.
  - *Medium:* Menekan tombol aksi utama, pull-to-refresh terpicu.
  - *Success / Warning:* Transaksi berhasil, validasi error, aksi destruktif.
  - *Jangan berlebihan:* Jangan beri getar pada setiap sentuhan minor atau scroll biasa.

---

## 2. The Theory of Mobile UI/UX

### [A. Hukum Interaksi & Ergonomi Mobile (Usability Laws)]
- **Thumb Zone Ergonomics (Steven Hoober):**
  - *Zona Alami (Bawah-Tengah):* Tempatkan navigasi utama (Bottom Tab Bar) dan tombol aksi primer (CTA/FAB) di sini agar nyaman dijangkau satu jempol.
  - *Zona Peregangan (Tengah):* Tempatkan konten utama, kartu, dan daftar scroll.
  - *Zona Sulit (Atas):* Hanya untuk judul halaman, status, atau aksi sekunder yang jarang ditekan (profil, pengaturan, notifikasi).
- **Hick's Law:** Batasi opsi per layar (Bottom Tab Bar wajib 3–5 item, filter chip 3–5 pilihan terlihat, maksimal 1–2 aksi di AppBar).
- **Fitts's Law:** Target sentuh minimal 48×48dp (Android) / 44×44pt (iOS) dengan jarak antar-target minimal 8dp/pt agar bebas salah tekan.
- **Jakob's Law:** Patuhi konvensi OS (back di kiri atas / swipe edge iOS, pencarian mudah dijangkau, keranjang/profil di posisi akrab).
- **Miller's Law:** Pecah informasi padat menjadi kartu/bagian ringkas (maksimal 5–7 elemen informasi dalam satu kelompok layar).
- **Tesler's Law:** Pindahkan kerumitan ke sistem (deteksi otomatis OTP SMS, biometrik FaceID/Fingerprint, isi alamat via GPS, format otomatis angka rupiah/nomor kartu).
- **Doherty Threshold:** Respons sentuhan harus instan (< 100ms untuk feedback visual, < 400ms untuk perpindahan layar). Jika menunggu jaringan, wajib tampilkan skeleton atau progress indicator.
- **Postel's Law:** Terima berbagai format input pengguna (`08xx` atau `+628xx`, spasi pada kode pos) dan bersihkan otomatis di belakang layar.

### [B. Psikologi Visual (Gestalt Principles pada Layar Sempit)]
- **Proximity:** Label menempel dekat dengan field inputnya; grup pengaturan yang berhubungan disatukan dalam satu seksi berjarak jelas.
- **Similarity:** Semua tombol sekunder, chip filter, dan ikon navigasi memiliki gaya seragam untuk fungsi yang sama.
- **Figure-Ground:** Pisahkan Bottom Sheet, Dialog, dan FAB dari konten belakang menggunakan scrim/backdrop overlay, elevasi, atau kontras tonal.
- **Common Region:** Gunakan wadah kartu atau *grouped list* untuk memisahkan topik berbeda tanpa memenuhi layar dengan garis tebal berlebih.
- **Continuity:** Pertahankan garis tepi (margin kiri-kanan 16dp/20dp) yang konsisten dari atas hingga bawah saat layar di-scroll.

### [C. Pengalaman & Emosi (Experience & Emotion)]
- **Progressive Disclosure:** Layar mobile sempit; tampilkan ringkasan inti dulu, simpan detail di layar turunan, Bottom Sheet, atau akordeon "Lihat rincian".
- **Von Restorff Effect:** Hanya SATU CTA utama per layar yang memakai warna aksen paling kontras (sering diletakkan *sticky* di bawah).
- **Aesthetic-Usability:** Ritme spasi teratur, sudut konsentris, dan ikon rapi membangun rasa aman (krusial untuk aplikasi transaksi).
- **Peak-End Rule:** Rancang layar sukses (misal struk transaksi), empty state, dan layar offline dengan ramah serta solutif.
- **Zeigarnik & Goal-Gradient:** Pada alur panjang (onboarding, KYC, checkout), tampilkan indikator progres jelas ("Langkah 2 dari 4").

### [D. Status Sistem & Komponen (Nielsen Heuristics)]
Setiap komponen & layar mobile wajib menangani seluruh status berikut:
- **Interaksi Sentuh:** Default, pressed (ripple Android / opacity-scale iOS), focused, selected, dan disabled. *(Tidak bergantung pada hover)*.
- **Loading:** Skeleton screen menyerupai struktur konten, spinner di dalam tombol saat proses submit, dan pull-to-refresh di daftar.
- **Empty State:** Ilustrasi/ikon sederhana + penjelasan singkat mengapa kosong + 1 tombol aksi nyata.
- **Error & Offline:** Jelaskan masalah dan cara memperbaikinya (sediakan tombol "Coba lagi" atau status offline non-intrusif).
- **Sukses:** Konfirmasi cepat (Snackbar/Toast di atas Bottom Bar atau halaman sukses) disertai langkah lanjutan yang jelas.
- **Aksi Destruktif:** Wajib minta konfirmasi melalui Dialog/Action Sheet atau sediakan tombol "Urungkan" (Undo) pada Snackbar.

---

## 3. Typography & Mobile Copywriting

### [A. Aturan Tipografi Mobile]
- **Pemilihan Font:**
  - Untuk utilitas cepat & rasa native: prioritaskan font sistem (SF Pro di iOS, Roboto di Android) karena sudah teroptimasi untuk layar resolusi tinggi dan tanpa beban unduh aset.
  - Untuk identitas merek kuat: maksimal 2 keluarga huruf yang kontras jelas (1 untuk judul/display, 1 untuk teks antarmuka yang sangat terbaca).
- **Skala Tipografi:** Tetapkan skala terstruktur dalam `pt`/`sp` (contoh: Caption 12, Body Small 14, Body 16, Subhead 18, Title 20–24, Display 28–34). Hindari ukuran judul raksasa yang memakan setengah layar HP, kecuali angka KPI/saldo utama.
- **Dynamic Type & Font Scaling:** Wajib mendukung pengaturan ukuran huruf sistem (Dynamic Type iOS / Font Scale Android) tanpa membuat teks terpotong atau menumpuk.
- **Tabular Figures:** Wajib aktifkan angka selebar sama (`tabular-nums`) pada harga, saldo, jam, timer, dan statistik agar angka tidak bergoyang.
- **Keterbacaan:** Teks isi minimal 15–16sp/pt, teks bantu/caption minimal 12sp/pt, *line-height* 1.4 – 1.6. Hindari paragraf panjang tanpa jeda.

### [B. Aturan Copywriting Mobile]
- **Ultra-Ringkas:** Layar mobile memiliki ruang terbatas; pangkas kata basa-basi hingga hanya tersisa informasi yang benar-benar membantu.
- **Label Navigasi:** Label Bottom Tab Bar wajib maksimal 1 kata jelas ("Beranda", "Riwayat", "Dompet", "Profil") agar tidak terpotong elipsis.
- **Label Tombol:** Gunakan kata kerja spesifik dan hasil nyata ("Bayar Rp45.000", "Simpan alamat", bukan "Submit" atau "OK"). Konsisten dari tombol hingga notifikasi ("Hapus" → "Catatan dihapus").
- **Permission Priming:** Sebelum memicu dialog izin sistem OS (Kamera, Lokasi, Notifikasi), tampilkan penjelasan singkat manfaatnya bagi pengguna dalam bahasa sehari-hari.
- **Kapitalisasi:** Gunakan *sentence case* (huruf kapital hanya di awal kalimat). Hindari ALL-CAPS berlebih di judul atau tombol.
- **Konsistensi:** Bahasa mengikuti bahasa pengguna, konsisten tanpa dicampur istilah asing yang tidak perlu.

---

## 4. Color, Spacing, Elevation & Mobile Layout System

- **Proporsi Warna 60-30-10:**
  - **60%:** Latar netral utama (Light Mode: putih/abu sangat lembut; Dark Mode: dark grey `#121212`–`#16181D` atau true black `#000000` terukur untuk OLED).
  - **30%:** Permukaan sekunder (card, bottom bar, input field, bottom sheet).
  - **10%:** Warna aksen utama (primary CTA, tab aktif, indikator penting).
- **Semantic Design Tokens:**
  - Definisikan warna berdasarkan peran semantik (`background`, `surface`, `surfaceElevated`, `onSurface`, `onSurfaceMuted`, `primary`, `onPrimary`, `outline`, `error`, `success`, `warning`) untuk Mode Terang dan Mode Gelap sekaligus.
  - Dilarang menulis nilai hex berulang secara hardcode di dalam komponen.
- **8-Point Grid System (`dp` / `pt`):**
  - Semua margin, padding, dan gap wajib kelipatan 8dp/pt (`8, 16, 24, 32, 48`).
  - Margin horizontal tepi layar standar: `16dp/pt` (kompak) atau `20dp/pt` (lega).
  - Nilai `4dp/pt` hanya diizinkan untuk jarak mikro di dalam komponen kecil (misal jarak ikon dengan teks di dalam badge/chip).
- **Concentric Corner Radius & Elevasi:**
  - Terapkan radius konsentris: jika wadah luar memiliki radius `20dp` dengan padding `8dp`, elemen di dalamnya memakai radius `12dp` (`Radius Luar - Padding`).
  - Di Mode Terang, bedakan elevasi dengan bayangan halus dan border tipis. Di Mode Gelap, bedakan elevasi dengan mencerahkan permukaan (*Tonal Elevation*), bukan bayangan hitam yang tidak terlihat.
- **Struktur Visual Bermakna:**
  - Gunakan ruang kosong (*whitespace*) sebagai pemisah utama. Garis divider hanya dipakai pada daftar padat dengan inset yang rapi.

---

## 5. Mobile Platform Ergonomics, Safe-Area Contents & Adaptive Architecture

### [A. Pola Navigasi Inti & Konvensi Platform]
- **Bottom Navigation Bar / Tab Bar:** Untuk 3–5 tujuan utama aplikasi. Selalu terlihat di layar root, memakai ikon + label 1 kata, membedakan state aktif (filled + warna aksen) dan nonaktif (outlined + muted).
- **Bottom Sheet:** Pengganti modal/dropdown web di mobile. Mudah dijangkau jempol dan wajib mendukung gestur tarik ke bawah (*drag-to-dismiss*) dengan *handle bar*.
- **Top App Bar:** Ringkas (tinggi standar 56–64dp Android / 44pt iOS di bawah status bar), maksimal 1–2 ikon aksi di kanan.
- **Kepatuhan OS (iOS HIG vs Android Material 3):**
  - Hormati pola kembali (iOS: swipe dari tepi kiri & panah chevron; Android: system back gesture/button).
  - Jika membangun cross-platform (Flutter/React Native), pertahankan konsistensi identitas merek namun tetap hormati fisika scroll, dialog izin, dan gestur kembali bawaan masing-masing OS.

### [B. Safe-Area Contents & Batas Area Layar (Wajib)]

Untuk memastikan konten tidak pernah terpotong oleh komponen fisik layar (Notch, Dynamic Island, Punch-Hole, sudut membulat) maupun elemen sistem OS (Status Bar, Home Indicator, Gesture Bar, Keyboard), wajib memisahkan **Area Latar (*Edge-to-Edge*)** dan **Area Konten Aman (*Safe-Area Contents*)**:

```text
+--------------------------------------------+  <-- Tepi Fisik Layar (Edge-to-Edge Bleed)
|  [ 09:41 ]    ( Dynamic Island )   [5G 🔋] |  <- Top Safe Area (iOS: 44-59pt | Android: 24-48dp)
+--------------------------------------------+  <-- Batas Atas Konten Aman (Top Inset)
|  <  Judul Halaman                 [Ikon]   |  <- Top App Bar (iOS: 44pt | Android: 56-64dp)
+--------------------------------------------+
|   +------------------------------------+   |
| M |                                    | M |  <- Horizontal Safe Margin (16-20pt / 16-24dp)
| A |        SAFE-AREA CONTENTS          | A |     Aman dari sudut layar & edge-swipe gesture
| R |        (Area Konten Utama)         | R |
| G |                                    | G |
| I |   • Kartu, teks, gambar, daftar    | I |
| N |   • Scrollable & Keyboard-Aware    | N |
|   |                                    |   |
|   |   [     Tombol CTA Utama     ]     |   |  <- Thumb Zone (Bawah-Tengah, ramah satu tangan)
|   +------------------------------------+   |
+--------------------------------------------+
|   [Beranda]   [Cari]  [Riwayat]  [Profil]  |  <- Bottom Bar (iOS: 49pt | Android: 64-80dp)
+--------------------------------------------+  <-- Batas Bawah Konten Aman (Bottom Inset)
|               ____________                 |  <- Bottom Safe Area (iOS: 34pt | Android: 16-48dp)
+--------------------------------------------+  <-- Tepi Fisik Bawah Layar
```

**1. Tabel Batas Zona Safe-Area (iOS & Android):**

| Zona Layar Mobile | Batas iOS (`pt`) | Batas Android (`dp`) | Aturan Penempatan Konten |
| :--- | :--- | :--- | :--- |
| **Top Safe Area** *(Status Bar, Notch, Dynamic Island, Punch-Hole)* | `44pt – 59pt` | `24dp – 48dp` | Hanya untuk latar/gambar *bleed*. Teks, App Bar, dan tombol wajib mulai di bawah batas ini. |
| **Bottom Safe Area** *(Home Indicator, Gesture Bar, 3-Button Nav)* | `34pt` | `16dp – 48dp` | Dilarang menaruh tombol CTA atau item navigasi tepat di area ini agar tidak bentrok dengan *system gesture*. |
| **Horizontal Safe Margin** *(Batas Kiri & Kanan Konten)* | `16pt – 20pt` | `16dp – 24dp` | Jaga jarak dari tepi layar agar konten tidak terpotong *rounded corner* atau memicu *edge-swipe back*. |
| **Landscape Side Inset** *(Saat layar dimiringkan)* | `44pt – 59pt` (kiri/kanan) | Dinamis sesuai *display cutout* | Saat orientasi landscape, kamera/notch berpindah ke samping sehingga konten wajib diberi inset horizontal. |
| **Keyboard / IME Area** *(Saat input teks aktif)* | Dinamis (`~260 – 340pt`) | Dinamis (`IME inset`) | Konten formulir dan tombol submit wajib naik otomatis di atas keyboard agar kolom input tidak tertutup. |

**2. Prinsip Utama Safe-Area Contents:**
- **Latar Boleh Penuh (*Edge-to-Edge*):** Warna latar layar, gradasi, peta, foto hero, serta latar belakang Top App Bar dan Bottom Navigation Bar dibiarkan memanjang menutupi area *inset* hingga tepi fisik layar agar tidak muncul garis blok hitam kaku.
- **Konten Interaktif Wajib di Zona Aman:** Seluruh teks, ikon, kartu, tombol CTA, input form, dan tab navigasi wajib berada sepenuhnya di dalam *Safe Content Box*.
- **Bottom Sheet & Sticky CTA:** Saat memakai *Bottom Sheet* atau tombol *sticky* di bawah, tambahkan `padding-bottom` sebesar *Bottom Safe Area Inset* agar tombol tidak menempel pada garis Home Indicator.

**3. Panduan Implementasi Teknis Lintas Platform:**
- **iOS (SwiftUI / UIKit):** Gunakan `.safeAreaInset()` untuk bar/sticky CTA; gunakan `.ignoresSafeArea()` **hanya** pada layer background; manfaatkan `safeAreaLayoutGuide` pada UIKit.
- **Android (Jetpack Compose / XML):** Aktifkan `enableEdgeToEdge()`, lalu terapkan `Modifier.windowInsetsPadding(WindowInsets.safeDrawing)` atau `statusBarsPadding()` / `navigationBarsPadding()` / `imePadding()` pada kontainer konten.
- **Flutter:** Pasang widget `SafeArea` pada isi konten (bukan membungkus warna latar `Scaffold`), manfaatkan `MediaQuery.paddingOf(context)` untuk kontrol presisi, dan pastikan `resizeToAvoidBottomInset: true`.
- **React Native:** Gunakan `react-native-safe-area-context` (`SafeAreaView` atau hook `useSafeAreaInsets()`) serta `KeyboardAvoidingView` untuk layar formulir.
- **HTML / PWA / Prototipe Mobile:** Wajib sertakan `viewport-fit=cover` di tag `<meta name="viewport">`, tinggi `100dvh`, serta `padding` menggunakan `env(safe-area-inset-top)`, `env(safe-area-inset-bottom)`, `env(safe-area-inset-left)`, dan `env(safe-area-inset-right)`.

### [C. Gestur & Adaptasi Ukuran Layar]
- **Umpan Balik Sentuh:** Sediakan umpan balik instan saat ditekan (Ripple di Android, Scale/Opacity di iOS). Jangan pernah mengandalkan efek hover.
- **Gestur Lanjutan:** Gestur seperti *swipe-to-delete* atau *long-press* boleh dipakai sebagai pintasan, namun aksi penting wajib tetap dapat diakses lewat tap biasa agar mudah ditemukan pengguna awam.
- **Adaptasi Dimensi & Orientasi:** Rancang mulai dari layar kompak (`360×800dp` / `375×667pt`) lalu uji pada layar besar (`430×932pt`) hingga tablet/foldable. Dilarang ada overflow horizontal atau elemen terpotong pada seluruh variasi ukuran maupun saat rotasi orientasi.

---

## 6. Mobile Accessibility Standards (WCAG 2.2 AA & Platform A11y — Wajib)

- **Kontras Warna:** Teks biasa minimal `4.5:1`; teks besar (`>=18pt/24sp` atau `14pt bold`) dan komponen UI minimal `3:1` di Mode Terang maupun Mode Gelap, tetap terbaca di luar ruangan.
- **Area Sentuh:** Target sentuh minimal `48×48dp` (Android) / `44×44pt` (iOS). Jika ikon visual berukuran `24dp`, perluas area sentuhnya (`hitSlop`/padding) hingga mencapai batas minimal.
- **Screen Reader:** Semua tombol ikon, gambar bermakna, dan kontrol khusus wajib memiliki label aksesibilitas (`accessibilityLabel` / `contentDescription` / `Semantics`) yang deskriptif untuk VoiceOver (iOS) dan TalkBack (Android).
- **Dynamic Type:** Layout wajib beradaptasi (*wrap/scroll*) ketika pengguna memperbesar ukuran teks OS hingga 200%.
- **Preferensi Sistem:** Hormati pengaturan OS *Reduce Motion* (matikan animasi berlebih) dan *Reduce Transparency* (kurangi efek blur).
- **Penanda Non-Warna:** Status error, sukses, dan tab aktif tidak hanya dibedakan warna, tetapi juga ikon, bentuk (filled/outlined), atau teks.
- **Formulir & Keyboard:** Gunakan tipe keyboard tepat (`numeric`, `phone`, `email`, `decimal`, `search`), aktifkan autofill (email, password, OTP), dan atur tombol aksi keyboard (`Next`/`Done`/`Search`).

---

## 7. Mobile Rendering Performance & Technical Rules

### [Target Performa Mobile]
- **Frame Rate:** Stabil 60fps (atau 120fps pada layar ProMotion/LTPO), bebas patah-patah (*jank*) saat scrolling maupun transisi.
- **Cold Start Time:** `< 2 detik` hingga layar pertama siap berinteraksi.
- **Respons Sentuhan:** Feedback visual `< 100ms`; perpindahan layar `< 200ms`.
- **Konsumsi Baterai:** Hindari animasi loop tak terbatas atau blur berlapis di layar diam/list panjang.

### [Aturan Teknis Kode Mobile]
- **Virtualisasi Daftar:** Wajib gunakan list tervirtualisasi (`ListView.builder` / `SliverList` di Flutter, `FlatList` / `FlashList` di React Native, `LazyColumn` di Compose, `LazyVStack` di SwiftUI). Dilarang merender daftar panjang dalam ScrollView biasa.
- **Optimasi Gambar:**
  - Gunakan caching gambar lokal dan tampilkan placeholder (skeleton/blurhash) serta fallback error bila gagal muat.
  - Sediakan aset sesuai kepadatan layar (`@2x`/`@3x` atau `xhdpi`/`xxhdpi`) dan prioritaskan vektor (SVG / SF Symbols / Material Symbols) untuk ikon.
  - Tetapkan rasio aspek (`aspectRatio`) agar tidak terjadi lompatan tata letak.
- **Offline-First & Jaringan:**
  - Aplikasi tidak boleh crash atau menampilkan layar putih kosong saat offline.
  - Simpan cache data terakhir, tampilkan banner offline halus, dan gunakan *Optimistic UI* untuk aksi ringan (seperti menyukai/bookmark item).
- **Manajemen State & Animasi:**
  - Pecah widget/komponen secara granular agar perubahan state kecil tidak merender ulang seluruh layar.
  - Jalankan animasi di UI Thread / Native Driver (hanya properti `transform` dan `opacity`; hindari menganimasikan layout `width`/`height` secara mentah).

---

## 8. Content, Assets & Prototype Artifact Rules

### [Konten & Aset]
- **Nol Placeholder:** Dilarang ada *Lorem ipsum*, *John Doe*, *Acme Corp*, atau angka kontak/harga palsu yang tidak masuk akal. Gunakan data realistis sesuai konteks pengguna dan tandai jelas jika memakai data contoh.
- **Kejujuran Data:** Dilarang membuat ulasan, rating, atau statistik karangan seolah-olah data nyata.
- **Visual & Ikon:** Gunakan SATU keluarga ikon dengan ketebalan garis seragam (SF Symbols, Material Symbols, Lucide, atau Phosphor). Dilarang memakai emoji sebagai pengganti ikon navigasi atau tombol fungsional.

### [Aturan Khusus Pratinjau Prototipe Mobile (Jika Diminta dalam Format HTML)]
Jika klien/pengguna meminta pratinjau desain mobile interaktif sebelum masuk ke kode native/Flutter/RN, buat **SATU berkas mandiri HTML + CSS + JS** dengan ketentuan:
- Tampilan frame mobile proporsional (`390×844px`) di layar desktop dan tampil layar penuh (`100dvh`) jika dibuka langsung dari browser ponsel.
- Simulasi **Safe-Area Contents** nyata (status bar atas, batas margin konten 16–20px, Bottom Tab Bar, dan ruang home indicator bawah), transisi Bottom Sheet nyata, serta state *pressed* (tanpa ketergantungan hover).
- Bungkus akses `localStorage` dengan `try/catch`, kunci versi CDN secara eksak jika diizinkan, dan gunakan tanda baca tipografis (`’` `“` `”`) pada teks pengguna.

---

## 9. Anti-AI Slop Checklist (Larangan Keras Mobile UI)

Dilarang keras menghasilkan pola generik atau cacat ergonomi berikut:
1. **"Web-in-a-Box":** Tampilan mobile seperti website diperkecil (memakai footer panjang ala web, hamburger menu padahal cuma 4 halaman, atau tabel lebar yang memaksa scroll horizontal).
2. **Palet klise AI:** Latar gelap dengan gradasi neon ungu, biru elektrik, atau cyan tanpa alasan identitas merek.
3. **Palet klise "hangat" generik:** Latar krem + serif + terakota tanpa alasan brief.
4. **Glassmorphism berlebihan:** Efek blur di setiap kartu dalam daftar yang merusak keterbacaan, memperlambat scroll, dan menguras baterai.
5. **Melanggar Safe-Area Contents:** Konten bertabrakan dengan jam/baterai, Notch, Dynamic Island, terpotong sudut membulat layar, atau tertutup garis Home Indicator di bawah.
6. **Navigasi bawah buruk:** Lebih dari 5 tab di Bottom Bar, label terpotong elipsis ("Pengat..."), atau tanpa pembeda jelas antara tab aktif dan nonaktif.
7. **Ergonomi jempol gagal:** Tombol aksi utama ditaruh di pojok kanan atas atau target sentuh terlalu kecil (`< 44pt/48dp`) dan saling berdempetan.
8. **Keyboard menutupi input:** Formulir tidak bisa di-scroll saat papan ketik aktif sehingga tombol submit hilang tertutup keyboard.
9. **Kit kartu identik:** Semua informasi dipecah menjadi kotak kartu bersudut dan bayangan seragam tanpa hierarki visual yang jelas.
10. **Izin sistem mendadak:** Memunculkan dialog izin lokasi/kamera/notifikasi tepat saat aplikasi pertama kali dibuka tanpa penjelasan manfaat (*Permission Priming*).
11. **Copywriting jargon kosong:** ("Revolusioner", "Seamless experience", "Solusi terdepan") atau label ALL-CAPS berlebihan di atas setiap seksi.
12. **Emoji berlebihan:** Menggantikan ikon fungsional di navigasi atau tombol aksi.
13. **Placeholder & elemen mati:** Placeholder tertinggal, rasio gambar gepeng/terpotong, atau tombol mati tanpa respons saat disentuh.
14. **Animasi berat & dekorasi kosong:** Animasi lambat (`> 400ms`) atau dekorasi tanpa fungsi (blob/partikel) yang membuat aplikasi terasa berat dan mengganggu fokus.

---

## 10. Definition of Done (Checklist Audit Sebelum Penyerahan — Tahap 10)

### [Alur 10 Tahap & Desain Mobile]
- [ ] Tahap 1–6 (Discovery, User Flow, Wireframe, Design System, High-Fi, Handoff) telah dijalankan dan tema mobile terbaik telah direkomendasikan sesuai kasus.
- [ ] Desain spesifik untuk subjek aplikasi, terasa seperti aplikasi mobile sejati (bukan website yang diperkecil).
- [ ] Ada satu momen yang diingat, elemen lainnya tenang dan disiplin.
- [ ] Jarak mengikuti kelipatan `8dp/pt`, sudut konsentris rapi, dan proporsi warna mendekati 60-30-10 di Mode Terang maupun Mode Gelap.
- [ ] Hanya ada satu CTA utama per layar dan berada di zona jempol (*Thumb Zone*).

### [Safe-Area Contents, Ergonomi & UX]
- [ ] Batas **Safe-Area Contents** terpenuhi: latar *edge-to-edge*, seluruh konten aman dari Status Bar, Notch/Dynamic Island, sudut layar, Home Indicator, dan *landscape cutout*.
- [ ] Semua tab, tombol, Bottom Sheet, dan alur navigasi berfungsi nyata.
- [ ] Setiap layar/komponen menangani state loading (skeleton), empty, error, offline, dan sukses dengan jelas.
- [ ] Formulir memiliki tipe keyboard yang tepat, validasi error spesifik per kolom, dan aman dari tutupan papan ketik (*Keyboard Avoidance*).
- [ ] Alur utama aplikasi dapat diselesaikan dengan nyaman menggunakan satu tangan.

### [Aksesibilitas & Performa Mobile]
- [ ] Kontras warna memenuhi WCAG AA di Mode Terang maupun Mode Gelap.
- [ ] Target sentuh minimal `48×48dp` (Android) / `44×44pt` (iOS) dengan jarak aman.
- [ ] Label screen reader (VoiceOver/TalkBack) tersedia pada tombol ikon.
- [ ] Layout tidak pecah/overflow pada layar `360dp` maupun saat Font Scaling 200%.
- [ ] Daftar panjang memakai virtualisasi, gambar memakai cache & aspect ratio, dan animasi berjalan mulus 60fps (`transform` & `opacity` saja).
- [ ] Preferensi sistem *Reduce Motion* dihormati dan tidak bergantung pada hover.

### [Konten & Penyampaian]
- [ ] Bebas placeholder, data palsu, dan statistik/ulasan karangan.
- [ ] Bahasa konsisten, ringkas, *sentence case*; data contoh ditandai jelas.
- [ ] Balasan akhir ringkas: 1–2 kalimat tentang apa yang dibuat dan asumsi yang diambil.

---

## 11. Output Deliverable & Client Handover Protocol (Aturan Penyerahan Akhir)

- **Format Serah Terima:**
  - *Proyek Engineering (Flutter, React Native, SwiftUI, Jetpack Compose):* Serahkan kode modular dan terstruktur lengkap dengan file Design Tokens sesuai arsitektur framework yang diminta.
  - *Pratinjau Desain / Prototipe Cepat (Jika tidak menyebut framework spesifik):* Serahkan pratinjau desain final dalam bentuk **SATU berkas mandiri HTML + CSS + JS** dengan simulasi layar mobile (`390×844px` di desktop, penuh di HP) yang siap langsung dibuka dan dicoba interaksinya oleh klien/user/developer.
- **Validasi Brief:** Di bagian akhir respons penyerahan, wajib cantumkan ringkasan singkat (2–4 poin) yang membuktikan bahwa setiap keputusan desain telah selaras dengan brief dan keinginan spesifik klien/user, disertai catatan apabila klien ingin melakukan penyesuaian tahap berikutnya.