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
   - **WAJIB MEMBERIKAN REKOMENDASI TEMA & TEORI WARNA TERBAIK:** Analisis studi kasus pengguna (fungsi, industri/domain, durasi pakai, konsumsi layar), lalu beritahu pengguna 1 tema utama paling ideal dari Katalog 22 Tema Mobile (Bagian 1) serta pendekatan teori harmoni warna yang paling sesuai (Bagian 4) beserta alasan objektifnya (dan 1 opsi alternatif bila perlu) sebelum masuk ke tahap perancangan.

2. **Penyusunan Alur Pengguna & Arsitektur Navigasi (User Flow & IA)**
   - Memetakan perjalanan pengguna dari membuka aplikasi (Splash/Onboarding/Home) hingga menyelesaikan tujuan utama (conversion/goal).
   - Menetapkan struktur navigasi inti (Bottom Navigation Bar 3–5 tab, Stack Navigation, Modal/Bottom Sheet, Deep Link) beserta skenario error, empty, dan kondisi tanpa internet (offline flow).

3. **Pembuatan Kerangka Kasar Layar (Mobile Wireframing)**
   - Menyusun sketsa tata letak hitam-putih vertikal (ASCII wireframe berdimensi layar mobile 390×844pt / 360×800dp) untuk memetakan hierarki informasi, batas **Safe-Area Contents**, penempatan tombol di zona jempol (*Thumb Zone*), dan alur baca tanpa terganggu warna atau dekorasi.

4. **Perancangan Sistem Desain Mobile (Mobile Design System)**
   - Menetapkan aturan baku token desain untuk **Mode Terang & Mode Gelap** yang selaras dengan karakter proyek:
     - Palet warna semantik (4–6 nilai hex bernama: latar/background, permukaan/surface, teks utama, teks sekunder, garis/outline, aksen) berdasarkan teori harmoni warna terpilih dan rasio 60-30-10.
     - Tipografi mobile (maksimal 2 keluarga huruf beserta skala ukuran `sp`/`pt` yang mendukung Dynamic Type / Font Scaling).
     - Ukuran spasi berbasis 8-Point Grid (`dp`/`pt`), sistem radius konsentris, elevasi/tonal surface, keluarga ikon seragam, dan spesifikasi komponen inti (App Bar, Bottom Bar, Card, Bottom Sheet, Input, Button, Toast).

5. **Desain Visual & Adaptasi Platform (UI High-Fidelity)**
   - Menerapkan elemen visual dan Design System ke dalam wireframe serta memastikan kepatuhan terhadap ergonomi platform (iOS HIG / Material Design 3), standar kurasi tata letak modern (Bagian 1D), dan batas **Safe-Area Contents** (Notch, Dynamic Island, Status Bar, Home Indicator).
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
    - Membandingkan hasil akhir dengan spesifikasi desain awal dan mengujinya terhadap seluruh poin pada Bagian 9 (Anti-AI Slop Mobile) dan Bagian 10 (Definition of Done) untuk memastikan kontras terjaga, Safe Area aman, target sentuh nyaman, aksesibel, bebas *jank* (60/120fps), dan siap dirilis.

---

## 1. Katalog Tema Aplikasi Mobile & Panduan Rekomendasi Studi Kasus

Tidak semua tema web cocok untuk layar sempit, penggunaan satu tangan, dan kondisi cahaya luar ruangan. Berikut **22 tema** yang telah dikurasi dan diselaraskan khusus untuk ekosistem Android dan iOS:

### [A. Katalog 22 Tema Visual Mobile]

**Kelompok 1 — Tema Native & Modern Populer Mobile:**
01. **Minimalism (Clean Native)**
    - *Karakter:* Ruang lega (*whitespace*), tipografi tajam, garis pemisah halus, minim ornamen agar mata cepat memindai konten di layar kecil.
    - *Cocok:* Aplikasi produktivitas, perbankan digital, catatan, kesehatan, layanan premium.
02. **Material You (Material Design 3)**
    - *Karakter:* Sistem warna dinamis/harmonis, bentuk pil/membulat ekspresif, kontainer tonal (*tonal surface elevation*) tanpa bergantung pada bayangan berat, serta navigasi ramah jempol.
    - *Cocok:* Aplikasi Android modern, layanan publik, edukasi, utilitas harian, aplikasi produktivitas lintas perangkat.
03. **Liquid Glass / Native Translucent**
    - *Karakter:* Permukaan kaca tembus cahaya terkendali (*vibrancy/blur* ala iOS) khusus pada bar navigasi, floating tab bar, atau mini-player dengan kontras teks tetap tajam.
    - *Cocok:* Aplikasi iOS flagship, pemutar media/musik, galeri, cuaca, aplikasi gaya hidup modern.
04. **Bento Grid Mobile**
    - *Karakter:* Susunan kartu modular 1–2 kolom yang terstruktur rapi, tiap blok menonjolkan satu metrik, pintasan, atau status utama.
    - *Cocok:* Dashboard kesehatan/kebugaran, smart-home, ringkasan dompet digital, profil kreator, widget layar utama.
05. **Soft Glassmorphism (Terkendali)**
    - *Karakter:* Lapisan kaca buram halus di atas latar lembut, digunakan secara selektif (kartu saldo, overlay media, bottom sheet) tanpa mengorbankan keterbacaan teks atau performa GPU.
    - *Cocok:* Fintech modern, aplikasi AI assistant, aplikasi travel & cuaca.
06. **Claymorphism**
    - *Karakter:* Elemen 3D matte menyerupai tanah liat lembut dengan sudut sangat membulat dan warna pastel ramah sentuhan.
    - *Cocok:* Aplikasi edukasi anak, onboarding ramah pengguna, habit tracker, aplikasi parenting & gaya hidup ceria.

**Kelompok 2 — Tema Ekspresif, Kreatif & Niche Mobile:**
07. **Neo-Brutalism Mobile**
    - *Karakter:* Garis tepi hitam tegas (2dp–3dp), bayangan keras (*hard shadow*), warna kontras tinggi, tombol blok yang sangat jelas batas sentuhnya, dan tipografi berani.
    - *Cocok:* Komunitas Gen-Z, aplikasi tiket event, finance kreatif, sosial media indie, katalog streetwear.
08. **Swiss Editorial Mobile**
    - *Karakter:* Grid presisi, hierarki tipografi sans-serif/serif kontras, perataan disiplin, fokus penuh pada keterbacaan artikel dan foto.
    - *Cocok:* Aplikasi berita, pembaca buku/jurnal, majalah digital, kurasi seni, portofolio arsitek.
09. **Tactile Skeuomorphism (Modern)**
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

**Kelompok 4 — Tema Tematik, Gaya Hidup & Editorial Khusus (Adaptasi Mobile):**
17. **Japandi Mobile**
    - *Karakter:* Perpaduan minimalis Jepang dan kehangatan Skandinavia; palet kayu alami, batu pucat, krem lembut, ruang napas lega, dan ketenangan visual.
    - *Cocok:* Aplikasi interior/arsitektur, katalog furnitur, produk wellness/teh/spa, aplikasi mindfulness & eco-living.
18. **Art Deco Luxury**
    - *Karakter:* Simetri geometris elegan, garis aksen emas/kuningan halus di atas latar gelap pekat (emerald/navy/hitam), dan tipografi berkelas.
    - *Cocok:* Aplikasi reservasi hotel butik, fine dining, membership klub eksklusif, tiket gala/opera, brand perhiasan.
19. **Retro 70s Warm**
    - *Karakter:* Palet hangat earthy (oranye bakar, kuning mustard, cokelat karamel, hijau alpukat), tipografi bulat ramah, dan kartu bersudut organik.
    - *Cocok:* Aplikasi pemesanan kedai kopi specialty, pemutar vinyl/podcast indie, brand kuliner kasual, aplikasi gaya hidup hangat.
20. **Holographic Iridescent**
    - *Karakter:* Efek kilau spektral prismatik lembut pada kartu member, tiket digital, atau tombol aksen di atas permukaan bersih modern.
    - *Cocok:* Aplikasi tiket konser/event digital, loyalty card, produk kecantikan modern, aplikasi musik & kreator muda.
21. **Newspaper / Editorial Reader**
    - *Karakter:* Tata letak kolom bacaan disiplin, garis pemisah tipis (*hairline rules*), tipografi serif nyaman baca panjang, dan mode baca bebas gangguan.
    - *Cocok:* Aplikasi berita/jurnalisme, pembaca buletin/Substack, arsip riset, aplikasi membaca esai & literatur.
22. **Blueprint Technical**
    - *Karakter:* Latar biru teknis atau kertas teknik bersih dengan garis grid presisi, anotasi ukuran, dan tipografi teknis yang sangat terstruktur.
    - *Cocok:* Aplikasi ukur ruangan/AR, kalkulator konstruksi/teknik sipil, kontrol perangkat IoT/manufaktur, dokumentasi lapangan insinyur.

> **Catatan Tema Web yang Disaring dari Katalog Utama Mobile:**
> *Retro Windows*, *Neumorphism Murni*, *Vaporwave*, *Manga*, dan *Cinema Marquee* tidak dimasukkan sebagai tema utama mobile karena detail ornamen tepi atau kontras rendahnya menyulitkan keterbacaan di layar kecil dan di bawah sinar matahari. Hanya boleh dipakai sebagai eksperimen khusus bila diminta eksplisit dalam brief.

### [B. Matriks Rekomendasi Tema Mobile Berdasarkan Studi Kasus]
Pada Tahap 1 (Discovery), AI wajib menganalisis aplikasi mobile yang sedang dibuat pengguna, lalu memberitahu pengguna pilihan tema terbaik dari seluruh 22 tema:
- **Mobile POS, Kurir, Absensi, Operasional Lapangan** → Functional / Utility-First (14).
- **Mobile Banking, E-Wallet, Investasi, Keuangan** → Data-Dense Mobile Fintech (15) atau Minimalism (01).
- **E-Commerce, Pesan-Antar Makanan, Travel** → E-Commerce Editorial (16) atau Minimalism (01).
- **Kesehatan, Kebugaran, Smart-Home** → Bento Grid Mobile (04) atau Material You (02).
- **Interior, Furnitur, Spa, Mindfulness, Eco-Living** → Japandi Mobile (17) atau Minimalism (01).
- **Hotel Butik, Fine Dining, Membership Eksklusif** → Art Deco Luxury (18).
- **Kedai Kopi, Kuliner Kasual, Podcast/Musik Indie** → Retro 70s Warm (19) atau Hand-drawn (11).
- **Tiket Konser Digital, Loyalty Card, Beauty App** → Holographic Iridescent (20) atau Liquid Glass (03).
- **Berita, Buletin, Buku, Edukasi Serius** → Newspaper / Editorial Reader (21) atau Swiss Editorial Mobile (08).
- **Alat Ukur AR, Konstruksi, IoT, Aplikasi Insinyur** → Blueprint Technical (22) atau Functional / Utility-First (14).
- **Meditasi, Wellness, Asisten AI** → Aurora Gradient (10), Liquid Glass (03), atau Japandi Mobile (17).
- **Edukasi Anak, Habit Tracker Santai** → Claymorphism (06), Hand-drawn (11), atau Pixel Art (12).
- **Event, Komunitas Muda, Musik** → Neo-Brutalism Mobile (07) atau Holographic Iridescent (20).
- **Aplikasi Flagship iOS / Android** → Liquid Glass (03) untuk iOS / Material You (02) untuk Android.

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

### [D. Referensi Standar Kualitas Visual & Eksplorasi Layout Mobile]
- **Benchmark Estetika & Komposisi:**
  - Gunakan pendekatan kurasi tipografi, hierarki visual bersih, dan eksplorasi tata letak berkarakter seperti referensi **Readymag Templates** (`https://share.google/cfF7hCe5e4PKZPktb`) yang diadaptasi secara disiplin ke dalam batas ergonomi layar mobile, *Safe-Area Contents*, dan *Thumb Zone*.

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
  - **[OPSI OPSIONAL — GOLDEN RATIO 1.618]:** Untuk aplikasi bertema editorial, pembaca berita, atau showcase visual berkarakter, skala ukuran judul dan jarak vertikal antar-blok boleh memakai rasio `1.618` (misal base `16pt` → `26pt` → `42pt`) selama tetap menghormati batas layar sempit dan Dynamic Type.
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

### [A. Teori Harmoni Warna & Pemilihan Berbasis Domain Aplikasi]
AI wajib memilih teori harmoni dan suhu/psikologi warna yang paling selaras dengan jenis aplikasi, industri, dan konteks pemakaian (dalam/luar ruangan, durasi tatap layar) yang dikerjakan pengguna:

1. **Aturan 60-30-10 (Wajib sebagai Struktur Proporsi):**
   - **60%:** Latar netral utama (Light Mode: putih/abu sangat lembut; Dark Mode: dark grey `#121212`–`#16181D` atau true black `#000000` terukur untuk layar OLED).
   - **30%:** Permukaan sekunder (card, bottom bar, input field, bottom sheet).
   - **10%:** Warna aksen utama (primary CTA, tab aktif, indikator penting).
2. **Monokromatik (Monochromatic):**
   - Gunakan satu warna dasar dengan variasi tingkat kecerahan (*tint* dan *shade*) untuk menciptakan tampilan bersih, minimalis, dan aman dari tabrakan warna.
   - *Cocok untuk:* Aplikasi produktivitas, catatan, utilitas fokus tinggi, dan perbankan minimalis.
3. **Analog (Analogous):**
   - Padukan 2–3 warna yang bersebelahan di roda warna (misalnya biru, biru-hijau, hijau) agar antarmuka terasa harmonis, tenang, dan nyaman dipandang lama di layar kecil.
   - *Cocok untuk:* Aplikasi kesehatan/wellness, meditasi, operasional lapangan/kasir yang dipakai berjam-jam, dan layanan keuangan tepercaya.
4. **Komplementer (Complementary):**
   - Gunakan dua warna yang saling berseberangan di roda warna untuk menciptakan kontras tinggi; sangat efektif memisahkan tombol aksi utama (CTA) dari latar belakangnya agar mudah dipindai satu tangan.
   - *Cocok untuk:* E-commerce, pesan-antar makanan, aplikasi transaksi cepat, dan kasir mobile.
5. **Komplementer Terpisah (Split-Complementary):**
   - Ambil satu warna utama lalu pasangkan dengan dua warna di samping lawan warnanya; memberi kontras kuat seperti komplementer namun lebih lembut dan tidak melelahkan mata di layar OLED.
   - *Cocok untuk:* Aplikasi konsumen modern, platform edukasi, dan aplikasi gaya hidup.
6. **Triadik (Triadic):**
   - Gunakan tiga warna yang berjarak sama rata di roda warna (membentuk segitiga) untuk membangun palet yang dinamis dan energik—cocok untuk grafik keuangan, kategori anggaran, atau aplikasi edukasi kreatif dengan satu warna tetap dominan.

### [B. Token Desain, Grid, Proporsi & Elevasi]
- **Semantic Design Tokens:**
  - Definisikan warna berdasarkan peran semantik (`background`, `surface`, `surfaceElevated`, `onSurface`, `onSurfaceMuted`, `primary`, `onPrimary`, `outline`, `error`, `success`, `warning`) untuk Mode Terang dan Mode Gelap sekaligus.
  - Dilarang menulis nilai hex berulang secara hardcode di dalam komponen.
- **8-Point Grid System (`dp` / `pt`):**
  - Semua margin, padding, dan gap wajib kelipatan 8dp/pt (`8, 16, 24, 32, 48`).
  - Margin horizontal tepi layar standar: `16dp/pt` (kompak) atau `20dp/pt` (lega).
  - Nilai `4dp/pt` hanya diizinkan untuk jarak mikro di dalam komponen kecil (misal jarak ikon dengan teks di dalam badge/chip).
- **Proporsi Golden Ratio (`1.618` - Opsi Opsional Mobile):**
  - Bila diperlukan untuk proporsi visual harmonis pada kartu unggulan (*featured card*), rasio gambar hero (`1.618 : 1`), atau pembagian area kartu utama terhadap kartu sekunder di layar lebar/tablet, gunakan rasio `1.618`. Tetap gunakan kelipatan `8dp/pt` untuk padding dan jarak internal.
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