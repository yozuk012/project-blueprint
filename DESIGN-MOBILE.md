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

   * Menetapkan tujuan utama aplikasi, target audiens, konteks pemakaian (mobilitas, satu tangan, dalam/luar ruangan, kebutuhan offline), target OS (iOS, Android, atau Cross-platform), serta daftar fitur wajib (MVP).

   * Jika brief belum menyebut produk spesifik, usulkan satu subjek konkret beserta asumsi yang digunakan.

   * **WAJIB MEMBERIKAN REKOMENDASI TEMA & TEORI WARNA TERBAIK:** Analisis studi kasus pengguna (fungsi, industri/domain, durasi pakai, konsumsi layar), lalu beritahu pengguna 1 tema utama paling ideal dari Katalog 22 Tema Mobile (Bagian 1) serta pendekatan teori harmoni warna yang paling sesuai (Bagian 4) beserta alasan objektifnya (dan 1 opsi alternatif bila perlu) sebelum masuk ke tahap perancangan.

2. **Penyusunan Alur Pengguna & Arsitektur Navigasi (User Flow & IA)**

   * Memetakan perjalanan pengguna dari membuka aplikasi (Splash/Onboarding/Home) hingga menyelesaikan tujuan utama (conversion/goal).

   * Menetapkan struktur navigasi inti (Bottom Navigation Bar 3–5 tab, Stack Navigation, Modal/Bottom Sheet, Deep Link) beserta mekanisme scroll (Bagian 5C), skenario loading berjenjang (Bagian 7B), error, empty, dan kondisi tanpa internet (offline flow).

3. **Pembuatan Kerangka Kasar Layar (Mobile Wireframing)**

   * Menyusun sketsa tata letak hitam-putih vertikal (ASCII wireframe berdimensi layar mobile 390×844pt / 360×800dp) untuk memetakan hierarki informasi, batas **Safe-Area Contents**, struktur skeleton loading, penempatan tombol di zona jempol (*Thumb Zone*), dan alur baca tanpa terganggu warna atau dekorasi.

4. **Perancangan Sistem Desain Mobile (Mobile Design System)**

   * Menetapkan aturan baku token desain untuk **Mode Terang & Mode Gelap** yang selaras dengan karakter proyek:

     * Palet warna semantik (4–6 nilai hex bernama: latar/background, permukaan/surface, teks utama, teks sekunder, garis/outline, aksen) berdasarkan teori harmoni warna terpilih dan rasio 60-30-10.

     * Tipografi mobile (maksimal 2 keluarga huruf beserta skala ukuran `sp`/`pt` yang mendukung Dynamic Type / Font Scaling).

     * Ukuran spasi berbasis 8-Point Grid (`dp`/`pt`), sistem radius konsentris, elevasi/tonal surface, keluarga ikon seragam, dan spesifikasi komponen inti (App Bar, Bottom Bar, Card, Bottom Sheet, Skeleton, Error Fallback, Input, Button, Toast).

5. **Desain Visual & Adaptasi Platform (UI High-Fidelity)**

   * Menerapkan elemen visual dan Design System ke dalam wireframe serta memastikan kepatuhan terhadap ergonomi platform (iOS HIG / Material Design 3), standar kurasi tata letak modern (Bagian 1D), dan batas **Safe-Area Contents** (Notch, Dynamic Island, Status Bar, Home Indicator).

   * Terapkan **ATURAN SATU MOMEN YANG DIINGAT**: pilih SATU elemen atau interaksi sebagai ciri khas utama layar; elemen lainnya dibuat tenang, bersih, dan disiplin.

6. **Pembuatan Prototipe, Gestur & Handoff**

   * Menghubungkan alur antar-layar menjadi simulasi interaktif (termasuk peta gestur: tap, swipe, pull-to-refresh, snap scroll, long-press, serta peta Haptic Feedback).

   * Merangkum spesifikasi teknis (token desain, batas Safe Area, perilaku scroll, strategi loading data, penanganan error/offline, state komponen, perilaku keyboard, dan transisi layar) sebagai jembatan menuju tahap pengkodean.

### [FASE 2: MOBILE UI/UX ENGINEERING]

7. **Inisialisasi Struktur Proyek & Komponen Modular (Setup & Architecture)**

   * Menyiapkan arsitektur kode yang rapi dan terorganisir dengan memisahkan tema/token, layar (*screens*), dan komponen UI modular yang dapat dipakai ulang (`AppBar`, `BottomNav`, `BottomSheet`, `PrimaryButton`, `InputField`, `SkeletonLoader`, `ErrorBoundary`/`ErrorView`, `EmptyState`).

8. **Implementasi Layout, Safe Area & Styling (Mobile UI Coding)**

   * Menerjemahkan desain visual ke dalam kode antarmuka yang presisi (*pixel-perfect*) menggunakan unit fleksibel (`dp`/`pt`/`rem`), berbasis Design Tokens, patuh pada batas **Safe-Area Contents**, dan adaptif dari layar kompak (360dp) hingga layar besar (430pt+) maupun orientasi landscape.

9. **Integrasi Gestur, Scroll, Data Loading, Error Handling & Haptics**

   * Menambahkan logika antarmuka yang bersih, validasi form real-time, *keyboard avoidance* agar input tidak tertutup papan ketik, perilaku scroll berbasis fisika native (Bagian 5C), strategi loading data 8 prioritas (Bagian 7B), animasi transisi ringan (< 200ms untuk UI fungsional), haptic feedback proporsional, empty state, dan penanganan error/offline terstruktur beserta pemulihan aksi pengguna.

10. **Audit Visual & Pengujian Akhir (Mobile UI QA & Launch)**

    * Membandingkan hasil akhir dengan spesifikasi desain awal dan mengujinya terhadap seluruh poin pada Bagian 9 (Anti-AI Slop Mobile) dan Bagian 10 (Definition of Done) untuk memastikan kontras terjaga, Safe Area aman, target sentuh nyaman, aksesibel, bebas *jank* (60/120fps), dan siap dirilis.

---

## 1. Katalog Tema Aplikasi Mobile & Panduan Rekomendasi Studi Kasus

Tidak semua tema web cocok untuk layar sempit, penggunaan satu tangan, dan kondisi cahaya luar ruangan. Berikut **22 tema** yang telah dikurasi dan diselaraskan khusus untuk ekosistem Android dan iOS:

### [A. Katalog 22 Tema Visual Mobile]

**Kelompok 1 — Tema Native & Modern Populer Mobile:**

01. **Minimalism (Clean Native)**
    * *Karakter:* Ruang lega (*whitespace*), tipografi tajam, garis pemisah halus, minim ornamen agar mata cepat memindai konten di layar kecil.
    * *Cocok:* Aplikasi produktivitas, perbankan digital, catatan, kesehatan, layanan premium.
02. **Material You (Material Design 3)**
    * *Karakter:* Sistem warna dinamis/harmonis, bentuk pil/membulat ekspresif, kontainer tonal (*tonal surface elevation*) tanpa bergantung pada bayangan berat, serta navigasi ramah jempol.
    * *Cocok:* Aplikasi Android modern, layanan publik, edukasi, utilitas harian, aplikasi produktivitas lintas perangkat.
03. **Liquid Glass / Native Translucent**
    * *Karakter:* Permukaan kaca tembus cahaya terkendali (*vibrancy/blur* ala iOS) khusus pada bar navigasi, floating tab bar, atau mini-player dengan kontras teks tetap tajam.
    * *Cocok:* Aplikasi iOS flagship, pemutar media/musik, galeri, cuaca, aplikasi gaya hidup modern.
04. **Bento Grid Mobile**
    * *Karakter:* Susunan kartu modular 1–2 kolom yang terstruktur rapi, tiap blok menonjolkan satu metrik, pintasan, atau status utama.
    * *Cocok:* Dashboard kesehatan/kebugaran, smart-home, ringkasan dompet digital, profil kreator, widget layar utama.
05. **Soft Glassmorphism (Terkendali)**
    * *Karakter:* Lapisan kaca buram halus di atas latar lembut, digunakan secara selektif (kartu saldo, overlay media, bottom sheet) tanpa mengorbankan keterbacaan teks atau performa GPU.
    * *Cocok:* Fintech modern, aplikasi AI assistant, aplikasi travel & cuaca.
06. **Claymorphism**
    * *Karakter:* Elemen 3D matte menyerupai tanah liat lembut dengan sudut sangat membulat dan warna pastel ramah sentuhan.
    * *Cocok:* Aplikasi edukasi anak, onboarding ramah pengguna, habit tracker, aplikasi parenting & gaya hidup ceria.

**Kelompok 2 — Tema Ekspresif, Kreatif & Niche Mobile:**

07. **Neo-Brutalism Mobile**
    * *Karakter:* Garis tepi hitam tegas (2dp–3dp), bayangan keras (*hard shadow*), warna kontras tinggi, tombol blok yang sangat jelas batas sentuhnya, dan tipografi berani.
    * *Cocok:* Komunitas Gen-Z, aplikasi tiket event, finance kreatif, sosial media indie, katalog streetwear.
08. **Swiss Editorial Mobile**
    * *Karakter:* Grid presisi, hierarki tipografi sans-serif/serif kontras, perataan disiplin, fokus penuh pada keterbacaan artikel dan foto.
    * *Cocok:* Aplikasi berita, pembaca buku/jurnal, majalah digital, kurasi seni, portofolio arsitek.
09. **Tactile Skeuomorphism (Modern)**
    * *Karakter:* Meniru tekstur dan umpan balik fisik objek nyata (kenop putar, tuas sakelar, kertas catatan, kartu fisik) dipadukan dengan haptic feedback presisi.
    * *Cocok:* Aplikasi instrumen musik/audio, kalkulator ilmiah, jam/timer, buku catatan digital, simulasi alat.
10. **Aurora Gradient**
    * *Karakter:* Pendar cahaya lembut multi-warna organik sebagai latar suasana (*ambient*) di balik permukaan bersih berdaya baca tinggi.
    * *Cocok:* Aplikasi meditasi/wellness, asisten AI suara, pemutar musik, onboarding aplikasi modern.
11. **Hand-drawn / Organic Craft**
    * *Karakter:* Ilustrasi sketsa tangan, garis organik hangat, dan sentuhan personal yang tetap menjaga keterbacaan tombol dan navigasi.
    * *Cocok:* Jurnal harian, aplikasi resep masakan, kafe/UMKM lokal, catatan ide kreatif.
12. **Pixel Art / Gamified Retro**
    * *Karakter:* Grafis piksel tajam dengan palet terkurasi, bilah progres ala gim, dan umpan balik mikro yang menyenangkan.
    * *Cocok:* Habit tracker bergaya RPG, gamifikasi belajar bahasa, aplikasi pendamping gim indie.
13. **High-Contrast Dark OLED (Cyberpunk Terkendali)**
    * *Karakter:* Latar gelap pekat hemat baterai layar OLED dengan aksen kontras tinggi yang terukur dan sudut geometris tegas.
    * *Cocok:* Aplikasi pendamping gaming/esports, kontrol hardware/RGB, aplikasi navigasi atau utilitas penggunaan malam hari.

**Kelompok 3 — Tema Fungsional, Transaksional & Produktivitas:**

14. **Functional / Utility-First Mobile**
    * *Karakter:* Fokus penuh pada kecepatan transaksi, tombol besar mudah tekan dengan satu tangan, minim dekorasi, kontras tinggi agar terbaca di bawah sinar matahari langsung.
    * *Cocok:* Aplikasi kasir (Mobile POS), kurir/logistik, absensi lapangan, scanner inventaris, operasional teknisi.
15. **Data-Dense Mobile Fintech / Analytics**
    * *Karakter:* Hierarki angka sangat disiplin (*tabular figures*), grafik ringkas interaktif, warna status semantik jelas (hijau/merah tidak hanya mengandalkan warna), dan akses cepat aksi utama (Transfer/Bayar).
    * *Cocok:* E-wallet, mobile banking, investasi saham/reksa dana, pelacak anggaran pribadi.
16. **E-Commerce / Marketplace Editorial**
    * *Karakter:* Foto produk rasio konsisten sebagai pusat perhatian di atas latar netral, filter chip horizontal cepat, dan sticky bar beli di zona jempol bawah.
    * *Cocok:* Toko online fashion, pesan-antar makanan, booking hotel/tiket, marketplace lokal.

**Kelompok 4 — Tema Tematik, Gaya Hidup & Editorial Khusus (Adaptasi Mobile):**

17. **Japandi Mobile**
    * *Karakter:* Perpaduan minimalis Jepang dan kehangatan Skandinavia; palet kayu alami, batu pucat, krem lembut, ruang napas lega, dan ketenangan visual.
    * *Cocok:* Aplikasi interior/arsitektur, katalog furnitur, produk wellness/teh/spa, aplikasi mindfulness & eco-living.
18. **Art Deco Luxury**
    * *Karakter:* Simetri geometris elegan, garis aksen emas/kuningan halus di atas latar gelap pekat (emerald/navy/hitam), dan tipografi berkelas.
    * *Cocok:* Aplikasi reservasi hotel butik, fine dining, membership klub eksklusif, tiket gala/opera, brand perhiasan.
19. **Retro 70s Warm**
    * *Karakter:* Palet hangat earthy (oranye bakar, kuning mustard, cokelat karamel, hijau alpukat), tipografi bulat ramah, dan kartu bersudut organik.
    * *Cocok:* Aplikasi pemesanan kedai kopi specialty, pemutar vinyl/podcast indie, brand kuliner kasual, aplikasi gaya hidup hangat.
20. **Holographic Iridescent**
    * *Karakter:* Efek kilau spektral prismatik lembut pada kartu member, tiket digital, atau tombol aksen di atas permukaan bersih modern.
    * *Cocok:* Aplikasi tiket konser/event digital, loyalty card, produk kecantikan modern, aplikasi musik & kreator muda.
21. **Newspaper / Editorial Reader**
    * *Karakter:* Tata letak kolom bacaan disiplin, garis pemisah tipis (*hairline rules*), tipografi serif nyaman baca panjang, dan mode baca bebas gangguan.
    * *Cocok:* Aplikasi berita/jurnalisme, pembaca buletin/Substack, arsip riset, aplikasi membaca esai & literatur.
22. **Blueprint Technical**
    * *Karakter:* Latar biru teknis atau kertas teknik bersih dengan garis grid presisi, anotasi ukuran, dan tipografi teknis yang sangat terstruktur.
    * *Cocok:* Aplikasi ukur ruangan/AR, kalkulator konstruksi/teknik sipil, kontrol perangkat IoT/manufaktur, dokumentasi lapangan insinyur.

> **Catatan Tema Web yang Disaring dari Katalog Utama Mobile:**
> *Retro Windows*, *Neumorphism Murni*, *Vaporwave*, *Manga*, dan *Cinema Marquee* tidak dimasukkan sebagai tema utama mobile karena detail ornamen tepi atau kontras rendahnya menyulitkan keterbacaan di layar kecil dan di bawah sinar matahari. Hanya boleh dipakai sebagai eksperimen khusus bila diminta eksplisit dalam brief.

### [B. Matriks Rekomendasi Tema Mobile Berdasarkan Studi Kasus]

Pada Tahap 1 (Discovery), AI wajib menganalisis aplikasi mobile yang sedang dibuat pengguna, lalu memberitahu pengguna pilihan tema terbaik dari seluruh 22 tema:

* **Mobile POS, Kurir, Absensi, Operasional Lapangan** → Functional / Utility-First (14).
* **Mobile Banking, E-Wallet, Investasi, Keuangan** → Data-Dense Mobile Fintech (15) atau Minimalism (01).
* **E-Commerce, Pesan-Antar Makanan, Travel** → E-Commerce Editorial (16) atau Minimalism (01).
* **Kesehatan, Kebugaran, Smart-Home** → Bento Grid Mobile (04) atau Material You (02).
* **Interior, Furnitur, Spa, Mindfulness, Eco-Living** → Japandi Mobile (17) atau Minimalism (01).
* **Hotel Butik, Fine Dining, Membership Eksklusif** → Art Deco Luxury (18).
* **Kedai Kopi, Kuliner Kasual, Podcast/Musik Indie** → Retro 70s Warm (19) atau Hand-drawn (11).
* **Tiket Konser Digital, Loyalty Card, Beauty App** → Holographic Iridescent (20) atau Liquid Glass (03).
* **Berita, Buletin, Buku, Edukasi Serius** → Newspaper / Editorial Reader (21) atau Swiss Editorial Mobile (08).
* **Alat Ukur AR, Konstruksi, IoT, Aplikasi Insinyur** → Blueprint Technical (22) atau Functional / Utility-First (14).
* **Meditasi, Wellness, Asisten AI** → Aurora Gradient (10), Liquid Glass (03), atau Japandi Mobile (17).
* **Edukasi Anak, Habit Tracker Santai** → Claymorphism (06), Hand-drawn (11), atau Pixel Art (12).
* **Event, Komunitas Muda, Musik** → Neo-Brutalism Mobile (07) atau Holographic Iridescent (20).
* **Aplikasi Flagship iOS / Android** → Liquid Glass (03) untuk iOS / Material You (02) untuk Android.

### [C. Kosakata Subjek, Motion & Kalibrasi Haptic]

* **Kosakata Subjek:** Warna, ikon, istilah, dan metafora diambil dari dunia produk itu sendiri, bukan template generik.
* **Kalibrasi Animasi:**
  * *Transaksional / POS / Utilitas:* Transisi cepat & tegas (< 200ms), fungsional.
  * *Konsumen / Lifestyle / Media:* Boleh menggunakan *physics/spring animation* yang terasa organik, wajib stabil 60/120fps.
* **Motion Diizinkan:** Transisi layar (push/pop/sheet), umpan balik sentuhan (*pressed state*), dan SATU momen orkestrasi (misal animasi pembayaran berhasil atau kartu utama).
* **Larangan Motion:** Dilarang menganimasikan setiap item daftar saat scroll atau memberi transisi lambat (> 400ms) yang menahan pengguna.
* **Kalibrasi Haptic Feedback (Umpan Balik Getar):**
  * *Selection / Light:* Pindah tab, toggle switch, memilih chip/stepper.
  * *Medium:* Menekan tombol aksi utama, pull-to-refresh terpicu.
  * *Success / Warning:* Transaksi berhasil, validasi error, aksi destruktif.
  * *Jangan berlebihan:* Jangan beri getar pada setiap sentuhan minor atau scroll biasa.

### [D. Referensi Standar Kualitas Visual & Eksplorasi Layout Mobile]

* **Benchmark Estetika & Komposisi:**
  * Gunakan pendekatan kurasi tipografi, hierarki visual bersih, dan eksplorasi tata letak berkarakter seperti referensi **Readymag Templates** (`https://share.google/cfF7hCe5e4PKZPktb`) yang diadaptasi secara disiplin ke dalam batas ergonomi layar mobile, *Safe-Area Contents*, dan *Thumb Zone*.

---

## 2. The Theory of Mobile UI/UX

### [A. Hukum Interaksi & Ergonomi Mobile (Usability Laws)]

* **Thumb Zone Ergonomics (Steven Hoober):**
  * *Zona Alami (Bawah-Tengah):* Tempatkan navigasi utama (Bottom Tab Bar) dan tombol aksi primer (CTA/FAB) di sini agar nyaman dijangkau satu jempol.
  * *Zona Peregangan (Tengah):* Tempatkan konten utama, kartu, dan daftar scroll.
  * *Zona Sulit (Atas):* Hanya untuk judul halaman, status, atau aksi sekunder yang jarang ditekan (profil, pengaturan, notifikasi).
* **Hick's Law:** Batasi opsi per layar (Bottom Tab Bar wajib 3–5 item, filter chip 3–5 pilihan terlihat, maksimal 1–2 aksi di AppBar).
* **Fitts's Law:** Target sentuh minimal 48×48dp (Android) / 44×44pt (iOS) dengan jarak antar-target minimal 8dp/pt agar bebas salah tekan.
* **Jakob's Law:** Patuhi konvensi OS (back di kiri atas / swipe edge iOS, pencarian mudah dijangkau, keranjang/profil di posisi akrab).
* **Miller's Law:** Pecah informasi padat menjadi kartu/bagian ringkas (maksimal 5–7 elemen informasi dalam satu kelompok layar).
* **Tesler's Law:** Pindahkan kerumitan ke sistem (deteksi otomatis OTP SMS, biometrik FaceID/Fingerprint, isi alamat via GPS, format otomatis angka rupiah/nomor kartu).
* **Doherty Threshold:** Respons sentuhan harus instan (< 100ms untuk feedback visual, < 400ms untuk perpindahan layar). Jika menunggu jaringan, wajib tampilkan indikator loading sesuai skala prioritas Bagian 7B.
* **Postel's Law:** Terima berbagai format input pengguna (`08xx` atau `+628xx`, spasi pada kode pos) dan bersihkan otomatis di belakang layar.

### [B. Psikologi Visual (Gestalt Principles pada Layar Sempit)]

* **Proximity:** Label menempel dekat dengan field inputnya; grup pengaturan yang berhubungan disatukan dalam satu seksi berjarak jelas.
* **Similarity:** Semua tombol sekunder, chip filter, dan ikon navigasi memiliki gaya seragam untuk fungsi yang sama.
* **Figure-Ground:** Pisahkan Bottom Sheet, Dialog, dan FAB dari konten belakang menggunakan scrim/backdrop overlay, elevasi, atau kontras tonal.
* **Common Region:** Gunakan wadah kartu atau *grouped list* untuk memisahkan topik berbeda tanpa memenuhi layar dengan garis tebal berlebih.
* **Continuity:** Pertahankan garis tepi (margin kiri-kanan 16dp/20dp) yang konsisten dari atas hingga bawah saat layar di-scroll.

### [C. Pengalaman & Emosi (Experience & Emotion)]

* **Progressive Disclosure:** Layar mobile sempit; tampilkan ringkasan inti dulu, simpan detail di layar turunan, Bottom Sheet, atau akordeon "Lihat rincian".
* **Von Restorff Effect:** Hanya SATU CTA utama per layar yang memakai warna aksen paling kontras (sering diletakkan *sticky* di bawah).
* **Aesthetic-Usability:** Ritme spasi teratur, sudut konsentris, dan ikon rapi membangun rasa aman (krusial untuk aplikasi transaksi).
* **Peak-End Rule:** Rancang layar sukses (misal struk transaksi), empty state, dan layar offline dengan ramah serta solutif.
* **Zeigarnik & Goal-Gradient:** Pada alur panjang (onboarding, KYC, checkout), tampilkan indikator progres jelas ("Langkah 2 dari 4").

### [D. Status Sistem & Komponen (Nielsen Heuristics)]

Setiap komponen & layar mobile wajib menangani seluruh status berikut:

* **Interaksi Sentuh:** Default, pressed (ripple Android / opacity-scale iOS), focused, selected, dan disabled. *(Tidak bergantung pada hover)*.
* **Loading:** Mengikuti hirarki 8 prioritas loading (Bagian 7B): utamakan Skeleton Screen untuk layar utama, Optimistic UI untuk interaksi cepat, dan Inline Button Loading untuk tombol aksi.
* **Empty State:** Ilustrasi/ikon sederhana + penjelasan singkat mengapa kosong + 1 tombol aksi nyata.
* **Error & Offline:** Jelaskan masalah dan cara memperbaikinya dengan bahasa manusiawi (jangan menyalahkan pengguna, jangan menampilkan exception/stack trace mentah, dan wajib sediakan tombol pemulihan seperti "Coba lagi" atau banner offline non-intrusif).
* **Sukses:** Konfirmasi cepat (Snackbar/Toast di atas Bottom Bar atau halaman sukses) disertai langkah lanjutan yang jelas.
* **Aksi Destruktif:** Wajib minta konfirmasi melalui Dialog/Action Sheet atau sediakan tombol "Urungkan" (Undo) pada Snackbar.

---

## 3. Typography & Mobile Copywriting

### [A. Aturan Tipografi Mobile]

* **Pemilihan Font:**
  * Untuk utilitas cepat & rasa native: prioritaskan font sistem (SF Pro di iOS, Roboto di Android) karena sudah teroptimasi untuk layar resolusi tinggi dan tanpa beban unduh aset.
  * Untuk identitas merek kuat: maksimal 2 keluarga huruf yang kontras jelas (1 untuk judul/display, 1 untuk teks antarmuka yang sangat terbaca).
* **Skala Tipografi:** Tetapkan skala terstruktur dalam `pt`/`sp` (contoh: Caption 12, Body Small 14, Body 16, Subhead 18, Title 20–24, Display 28–34). Hindari ukuran judul raksasa yang memakan setengah layar HP, kecuali angka KPI/saldo utama.
  * **[OPSI OPSIONAL — GOLDEN RATIO 1.618]:** Untuk aplikasi bertema editorial, pembaca berita, atau showcase visual berkarakter, skala ukuran judul dan jarak vertikal antar-blok boleh memakai rasio `1.618` (misal base `16pt` → `26pt` → `42pt`) selama tetap menghormati batas layar sempit dan Dynamic Type.
* **Dynamic Type & Font Scaling:** Wajib mendukung pengaturan ukuran huruf sistem (Dynamic Type iOS / Font Scale Android) tanpa membuat teks terpotong atau menumpuk.
* **Tabular Figures:** Wajib aktifkan angka selebar sama (`tabular-nums`) pada harga, saldo, jam, timer, dan statistik agar angka tidak bergoyang.
* **Keterbacaan:** Teks isi minimal 15–16sp/pt, teks bantu/caption minimal 12sp/pt, *line-height* 1.4 – 1.6. Hindari paragraf panjang tanpa jeda.

### [B. Aturan Copywriting Mobile]

* **Ultra-Ringkas:** Layar mobile memiliki ruang terbatas; pangkas kata basa-basi hingga hanya tersisa informasi yang benar-benar membantu.
* **Label Navigasi:** Label Bottom Tab Bar wajib maksimal 1 kata jelas ("Beranda", "Riwayat", "Dompet", "Profil") agar tidak terpotong elipsis.
* **Label Tombol:** Gunakan kata kerja spesifik dan hasil nyata ("Bayar Rp45.000", "Simpan alamat", bukan "Submit" atau "OK"). Konsisten dari tombol hingga notifikasi ("Hapus" → "Catatan dihapus").
* **Permission Priming:** Sebelum memicu dialog izin sistem OS (Kamera, Lokasi, Notifikasi), tampilkan penjelasan singkat manfaatnya bagi pengguna dalam bahasa sehari-hari.
* **Kapitalisasi:** Gunakan *sentence case* (huruf kapital hanya di awal kalimat). Hindari ALL-CAPS berlebih di judul atau tombol.
* **Konsistensi:** Bahasa mengikuti bahasa pengguna, konsisten tanpa dicampur istilah asing yang tidak perlu.

---

## 4. Color, Spacing, Elevation & Mobile Layout System

### [A. Teori Harmoni Warna & Pemilihan Berbasis Domain Aplikasi]

AI wajib memilih teori harmoni dan suhu/psikologi warna yang paling selaras dengan jenis aplikasi, industri, dan konteks pemakaian (dalam/luar ruangan, durasi tatap layar) yang dikerjakan pengguna:

1. **Aturan 60-30-10 (Wajib sebagai Struktur Proporsi):**
   * **60%:** Latar netral utama (Light Mode: putih/abu sangat lembut; Dark Mode: dark grey `#121212`–`#16181D` atau true black `#000000` terukur untuk layar OLED).
   * **30%:** Permukaan sekunder (card, bottom bar, input field, bottom sheet).
   * **10%:** Warna aksen utama (primary CTA, tab aktif, indikator penting).
2. **Monokromatik (Monochromatic):**
   * Gunakan satu warna dasar dengan variasi tingkat kecerahan (*tint* dan *shade*) untuk menciptakan tampilan bersih, minimalis, dan aman dari tabrakan warna.
   * *Cocok untuk:* Aplikasi produktivitas, catatan, utilitas fokus tinggi, dan perbankan minimalis.
3. **Analog (Analogous):**
   * Padukan 2–3 warna yang bersebelahan di roda warna (misalnya biru, biru-hijau, hijau) agar antarmuka terasa harmonis, tenang, dan nyaman dipandang lama di layar kecil.
   * *Cocok untuk:* Aplikasi kesehatan/wellness, meditasi, operasional lapangan/kasir yang dipakai berjam-jam, dan layanan keuangan tepercaya.
4. **Komplementer (Complementary):**
   * Gunakan dua warna yang saling berseberangan di roda warna untuk menciptakan kontras tinggi; sangat efektif memisahkan tombol aksi utama (CTA) dari latar belakangnya agar mudah dipindai satu tangan.
   * *Cocok untuk:* E-commerce, pesan-antar makanan, aplikasi transaksi cepat, dan kasir mobile.
5. **Komplementer Terpisah (Split-Complementary):**
   * Ambil satu warna utama lalu pasangkan dengan dua warna di samping lawan warnanya; memberi kontras kuat seperti komplementer namun lebih lembut dan tidak melelahkan mata di layar OLED.
   * *Cocok untuk:* Aplikasi konsumen modern, platform edukasi, dan aplikasi gaya hidup.
6. **Triadik (Triadic):**
   * Gunakan tiga warna yang berjarak sama rata di roda warna (membentuk segitiga) untuk membangun palet yang dinamis dan energik—cocok untuk grafik keuangan, kategori anggaran, atau aplikasi edukasi kreatif dengan satu warna tetap dominan.

### [B. Token Desain, Grid, Proporsi & Elevasi]

* **Semantic Design Tokens:**
  * Definisikan warna berdasarkan peran semantik (`background`, `surface`, `surfaceElevated`, `onSurface`, `onSurfaceMuted`, `primary`, `onPrimary`, `outline`, `error`, `success`, `warning`) untuk Mode Terang dan Mode Gelap sekaligus.
  * Dilarang menulis nilai hex berulang secara hardcode di dalam komponen.
* **8-Point Grid System (`dp` / `pt`):**
  * Semua margin, padding, dan gap wajib kelipatan 8dp/pt (`8, 16, 24, 32, 48`).
  * Margin horizontal tepi layar standar: `16dp/pt` (kompak) atau `20dp/pt` (lega).
  * Nilai `4dp/pt` hanya diizinkan untuk jarak mikro di dalam komponen kecil (misal jarak ikon dengan teks di dalam badge/chip).
* **Proporsi Golden Ratio (`1.618` - Opsi Opsional Mobile):**
  * Bila diperlukan untuk proporsi visual harmonis pada kartu unggulan (*featured card*), rasio gambar hero (`1.618 : 1`), atau pembagian area kartu utama terhadap kartu sekunder di layar lebar/tablet, gunakan rasio `1.618`. Tetap gunakan kelipatan `8dp/pt` untuk padding dan jarak internal.
* **Concentric Corner Radius & Elevasi:**
  * Terapkan radius konsentris: jika wadah luar memiliki radius `20dp` dengan padding `8dp`, elemen di dalamnya memakai radius `12dp` (`Radius Luar - Padding`).
  * Di Mode Terang, bedakan elevasi dengan bayangan halus dan border tipis. Di Mode Gelap, bedakan elevasi dengan mencerahkan permukaan (*Tonal Elevation*), bukan bayangan hitam yang tidak terlihat.
* **Struktur Visual Bermakna:**
  * Gunakan ruang kosong (*whitespace*) sebagai pemisah utama. Garis divider hanya dipakai pada daftar padat dengan inset yang rapi.

---

## 5. Mobile Platform Ergonomics, Safe-Area Contents, Scroll & Adaptive Architecture

### [A. Pola Navigasi Inti & Konvensi Platform]

* **Bottom Navigation Bar / Tab Bar:** Untuk 3–5 tujuan utama aplikasi. Selalu terlihat di layar root, memakai ikon + label 1 kata, membedakan state aktif (filled + warna aksen) dan nonaktif (outlined + muted).
* **Bottom Sheet:** Pengganti modal/dropdown web di mobile. Mudah dijangkau jempol dan wajib mendukung gestur tarik ke bawah (*drag-to-dismiss*) dengan *handle bar*.
* **Top App Bar:** Ringkas (tinggi standar 56–64dp Android / 44pt iOS di bawah status bar), maksimal 1–2 ikon aksi di kanan.
* **Kepatuhan OS (iOS HIG vs Android Material 3):**
  * Hormati pola kembali (iOS: swipe dari tepi kiri & panah chevron; Android: system back gesture/button).
  * Jika membangun cross-platform (Flutter/React Native), pertahankan konsistensi identitas merek namun tetap hormati fisika scroll, dialog izin, dan gestur kembali bawaan masing-masing OS.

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

**Aturan Teknis Safe Area:**

1. **Edge-to-Edge Rendering:** Latar belakang halaman, gambar hero atas, dan latar belakang *Bottom Navigation Bar* harus mengisi penuh hingga tepi fisik layar (*edge-to-edge*), sedangkan **teks, ikon, dan elemen interaktif** wajib berada di dalam batas *Safe-Area Insets* (`SafeArea` di Flutter, `SafeAreaView` / `useSafeAreaInsets` di React Native, `WindowInsets` di Android, `safeAreaInset` di iOS).
2. **Batas Atas (*Top Inset*):** Konten interaktif paling atas tidak boleh bertabrakan dengan Status Bar, Notch, Dynamic Island, atau Camera Punch-Hole.
3. **Batas Bawah (*Bottom Inset*):** Tombol sticky bawah dan item Bottom Navigation Bar wajib diberi padding tambahan sebesar tinggi *Home Indicator* (iOS ~34pt) atau *Gesture Navigation Bar* (Android ~16–24dp) agar tidak memicu *swipe-to-home* saat ditekan.
4. **Batas Samping & Landscape (*Horizontal Inset*):** Beri jarak aman minimal `16dp/pt` dari tepi kiri dan kanan agar tidak bertabrakan dengan gestur *back swipe* tepi layar OS dan lekukan layar melengkung (*curved display*), terutama saat perangkat diputar ke mode *Landscape*.
5. **Keyboard Safe Area (*Keyboard Avoidance*):** Saat papan ketik virtual muncul, viewport konten harus otomatis menyesuaikan (*resize/scroll*) dan memposisikan tombol aksi formulir tepat di atas keyboard tanpa menutupi kolom yang sedang diketik.

### [C. Standar Jenis Scroll Data & Fisika Gulir Mobile (Scroll Mechanics)]

AI wajib memilih mekanisme scroll yang alami dengan fisika layar sentuh (*momentum/bounce* iOS & *overscroll glow/stretch* Android) sesuai jenis konten:

1. **Vertical Scroll (Mekanisme Utama):**
   * Gulir ke atas dan ke bawah sebagai mekanisme utama membaca layar atau daftar konten (`ScrollView` / `ListView` / `LazyColumn`). Wajib responsif terhadap sentuhan, menggunakan fisika native OS, dan menyertakan padding bawah agar item terakhir tidak tertutup Bottom Bar.
2. **Horizontal Scroll (Carousel, Chip & Kartu Samping):**
   * Gulir ke kiri dan ke kanan di dalam wadah terisolasi (`FlatList horizontal` / `LazyRow`) untuk card slider, galeri media, atau baris chip filter cepat.
   * Wajib memperlihatkan sebagian kecil kartu berikutnya (*peek* ~16–24dp) sebagai petunjuk visual bahwa konten bisa digeser, dan tidak boleh mengganggu gestur *back swipe* dari tepi paling kiri layar.
3. **Smooth Scroll (Perpindahan Posisi Terarah):**
   * Perpindahan posisi scroll berjalan mulus dan bertahap (`animateTo` / `scrollToIndex` dengan animasi) saat pengguna mengeklik tab kategori, tombol lompat ke bagian tertentu, atau tombol "Kembali ke atas".
   * Wajib menghormati pengaturan aksesibilitas pengurangan gerak perangkat (*Reduce Motion*).
4. **Snap Scroll (Presisi Penghentian Kartu & Galeri):**
   * Posisi scroll otomatis berhenti pas (*snapping*) di elemen kartu unggulan, promo banner, galeri foto layar penuh, atau pemilih angka/tanggal (*wheel picker*) menggunakan `snapToInterval` / `PagerView` / `PageView` agar terlihat rapi dan presisi di layar sentuh.
5. **Infinite Scroll (Feed & Katalog Panjang):**
   * Konten halaman berikutnya otomatis dimuat saat pengguna mendekati bagian paling bawah daftar (`onEndReachedThreshold` sekitar 20–30% sebelum akhir daftar) dengan indikator skeleton/spinner ringkas di bagian bawah daftar.
   * Sertakan tombol "Coba lagi" di bagian bawah daftar jika pemuatan halaman lanjutan gagal akibat koneksi terputus.
6. **Pull-to-Refresh (Pola Wajib Layar Daftar/Beranda Mobile):**
   * Tarik layar ke bawah dari posisi paling atas (`offset === 0`) menggunakan komponen native (`RefreshControl` / `RefreshIndicator`) untuk memuat ulang data terbaru, disertai umpan balik getar ringan (*haptic tick*) saat ambang tarikan tercapai.
7. **Sticky / Auto-Hide on Scroll (Collapsing App Bar & Contextual Bar):**
   * Header seksi (*sticky section headers*), bilah filter, atau Top App Bar dapat menempel tetap atau menyusut/sembunyi otomatis (*collapsing toolbar* / *hide-on-scroll*) saat pengguna menggulir daftar ke bawah untuk memperluas area baca, lalu muncul kembali seketika saat pengguna menggulir ke atas.
   * Transisi wajib digerakkan di thread UI/GPU (`transform` / `opacity`) agar tetap 60/120fps.
8. **Scroll-Driven / Parallax Animation (Respons Posisi Gulir):**
   * Efek visual atau animasi yang merespons posisi scroll secara langsung (seperti *collapsing header image parallax*, perubahan opasitas Top App Bar dari transparan menjadi solid, atau *reading progress bar*).
   * Wajib berjalan di native UI driver (`useNativeDriver: true` / `Reanimated` / `CustomScrollView` Slivers) agar tidak membebani JS/Main thread, dan otomatis dinonaktifkan bila *Reduce Motion* aktif.

### [D. Adaptasi Ukuran Layar & Orientasi]

* **Compact Phone (360dp):** Pastikan tidak ada teks yang terpotong (*clipping*) atau tombol yang turun ke baris kedua secara canggung.
* **Standard & Large Phone (390pt – 430pt+):** Manfaatkan ruang ekstra untuk keterbacaan dan proporsi kartu, bukan memperbesar font secara berlebihan.
* **Tablet / Foldable & Landscape:** Batasi lebar maksimal kontainer konten (`max-width: 600–720dp`) di tengah layar atau ubah menjadi tata letak 2 kolom / *Navigation Rail* di sisi kiri.

---

## 6. Mobile Accessibility Standards (WCAG 2.2 AA + OS Guidelines - Wajib)

* **Kontras Warna:** Teks biasa minimal **4.5:1**; teks besar (≥18pt/14pt bold) dan elemen UI/ikon aktif minimal **3:1** di Mode Terang maupun Mode Gelap.
* **Ukuran Target Sentuh:** Minimal **48×48dp** (Android) dan **44×44pt** (iOS) termasuk area padding transparan di sekitar ikon kecil.
* **Screen Reader (VoiceOver & TalkBack):**
  * Semua tombol ikon wajib memiliki `accessibilityLabel` / `contentDescription` deskriptif.
  * Kelompokkan elemen kartu yang satu tujuan agar dibaca sebagai satu kesatuan logis, bukan terpecah-pecah.
  * Tandai status komponen (`accessibilityState`: selected, disabled, busy, checked).
* **Dynamic Type / Font Scaling:** Tata letak wajib tetap utuh dan dapat di-scroll saat ukuran font sistem diperbesar hingga 200%.
* **Preferensi Gerak & Kontras OS:** Hormati pengaturan *Reduce Motion* (nonaktifkan parallax, shimmer berlebihan, dan auto-scroll animasi) serta *High Contrast* dari pengaturan sistem operasi.
* **Penanda Non-Warna:** Status error, sukses, dan tab aktif tidak hanya dibedakan dengan warna, tetapi juga ikon, teks, atau ketebalan bentuk.

---

## 7. Mobile Performance, Battery, Data Loading & Framework Resilience

### [A. Target Kestabilan & Efisiensi Perangkat]

* **Frame Rate Stabil:** **60fps** (budget < 16,6ms per frame) hingga **120fps** (ProMotion / High Refresh Rate < 8,3ms per frame) saat scroll dan transisi layar.
* **Cold Start Time:** Layar awal interaktif muncul dalam **< 1,5 detik**.
* **Ukuran Paket Aplikasi & Aset:** Optimalkan gambar (WebP/AVIF, ukuran sesuai densitas layar 1x/2x/3x), gunakan vektor (SVG/VectorDrawable/SF Symbols) untuk semua ikon dan ilustrasi sederhana.
* **Optimasi List & Scroll:**
  * Wajib gunakan virtualisasi daftar (`FlatList`/`FlashList` di React Native, `ListView.builder` di Flutter, `RecyclerView`/`LazyColumn` di Android, `UICollectionView`/`LazyVStack` di iOS) untuk daftar panjang. Dilarang merender ratusan item sekaligus di dalam `ScrollView` biasa.
* **Animasi Berbasis Native/GPU Thread:**
  * Jalankan animasi hanya pada properti komposit (`transform`/`translation`, `scale`, `opacity`) di UI/Native thread agar tidak terjadi *frame drop* saat jaringan atau logika bisnis sibuk.

### [B. Hirarki 8 Prioritas Strategi Loading Data (Data Loading Hierarchy)]

Dalam merancang pengalaman pemuatan data pada aplikasi mobile (baik pada prototipe interaktif maupun kode native/cross-platform), AI wajib menerapkan strategi loading sesuai urutan prioritas Senior Mobile Engineer berikut:

1. **Skeleton Screen (Prioritas #1 — Standar Utama Layar & Kartu):**
   * Menampilkan kerangka abu-abu/tonal dengan animasi shimmer halus yang menyerupai struktur tata letak akhir halaman atau kartu.
   * Wajib diutamakan dibanding spinner tengah layar karena membuat aplikasi terasa lebih cepat, menjaga kestabilan visual, dan mencegah pergeseran tata letak saat data tiba.
2. **Optimistic UI (Prioritas #2 — Standar Utama Aksi Interaktif):**
   * Memperbarui tampilan dan memberikan umpan balik haptic seolah-olah aksi sukses lebih dulu (misalnya toggle like, bookmark, centang tugas, atau tambah item ke keranjang) sambil mengirim permintaan ke server di latar belakang.
   * Wajib menyertakan mekanisme rollback otomatis + notifikasi (Snackbar/Toast error) apabila permintaan ke server gagal.
3. **Incremental / Lazy Loading & Pagination (Prioritas #3 — Untuk Daftar & Katalog Besar):**
   * Memuat data sedikit demi sedikit (per halaman, tombol "Muat lebih banyak", atau otomatis saat mendekati ujung daftar/viewport) agar waktu muat awal cepat serta menghemat RAM, kuota seluler, dan baterai perangkat.
4. **Prefetching / Caching Stale-While-Revalidate (Prioritas #4 — Transisi Instan & Dukungan Offline):**
   * Menyimpan data di penyimpanan/cache lokal dan menampilkan data lama yang masih layak pakai (*stale*) seketika saat layar dibuka (sehingga aplikasi tetap berguna saat sinyal lemah/offline) sambil memperbaruinya diam-diam di latar belakang (*revalidate*), atau melakukan prefetch detail item sebelum diketuk.
5. **Inline / Button Loading State (Prioritas #5 — Untuk Aksi Spesifik):**
   * Menampilkan indikator putar kecil atau teks proses langsung di dalam tombol/komponen yang sedang berjalan (misal "Memproses..." pada tombol Bayar/Simpan) sekaligus menonaktifkan tombol (`disabled`) agar pengguna tidak mengetuk dua kali dan tahu persis aksi mana yang sedang berjalan.
6. **Progressive / Streaming Loading (Prioritas #6 — Konten Bertahap / Panjang):**
   * Menampilkan bagian konten atau data yang sudah siap lebih dulu (seperti teks ringkasan, judul, atau potongan stream respons AI) sebelum bagian berat lain seperti gambar resolusi tinggi, peta, atau lampiran selesai diunduh.
7. **Full-Screen / Blocking Loader (Prioritas #7 — Dipakai Sangat Hati-Hati):**
   * Menutup seluruh layar hanya saat proses kritis yang tidak boleh terinterupsi berlangsung (seperti verifikasi biometrik/PIN pembayaran, otorisasi transaksi keuangan, atau inisialisasi sesi awal). Dibatasi ketat karena menghambat interaksi dan memicu persepsi waktu tunggu yang lama.
8. **Spinner / Progress Bar Sederhana (Prioritas #8 — Pelengkap / Fallback):**
   * Indikator putar atau bilah progres terukur dasar untuk proses singkat, unggah/unduh berkas dengan persentase jelas, indikator footer pada *Infinite Scroll*, atau sebagai fallback saat struktur tata letak akhir belum dapat diprediksi untuk dibuatkan skeleton.

### [C. Aturan Kurasi Kestabilan & Ketahanan Framework Mobile (Flutter / React Native / Expo / Native)]

Apabila sketsa awal/prototipe mobile dikonversi ke framework aplikasi mobile modern (seperti **Flutter**, **React Native**, **Expo**, **SwiftUI**, atau **Jetpack Compose**), AI wajib mengurasi ulang arsitektur komponen berdasarkan **5 patokan kestabilan perangkat** berikut:

1. **Batasi Re-render & Rebuild (State Colocation & Debounce):**
   * Simpan state serendah mungkin (pada leaf widget/component yang membutuhkan), hindari memicu rebuild satu layar penuh saat hanya satu komponen kecil berubah.
   * Gunakan `debounce` (250–300ms) pada kolom pencarian dan filter cepat.
2. **Ringankan Pohon Widget/View (Lazy Load & Virtualisasi):**
   * Gunakan virtualisasi (`FlashList`/`FlatList`, `ListView.builder`, `LazyColumn`, `LazyVStack`) dan muat modal/bottom sheet berat hanya saat dipicu.
3. **Animasi Native Thread (GPU-Composited Only):**
   * Jalankan animasi hanya pada properti `transform` dan `opacity` di native UI thread (`Reanimated` / `useNativeDriver: true` / Flutter `ImplicitlyAnimatedWidget`) agar tidak terjadi *frame drop*.
4. **Data Instan & Offline-First Cache:**
   * Gunakan layer cache modern (`TanStack Query` / `SWR` di React Native, `Riverpod` / `Bloc` + local cache di Flutter) untuk *stale-while-revalidate* (Prioritas #4) dan **Optimistic UI** (Prioritas #2).
5. **Manajemen Respons Error & Ketahanan Jaringan (Wajib di Setiap Konversi Framework Mobile):**
   * **Isolasi Error per Layar/Modul (`ErrorBoundary` / `ErrorWidget.builder`):** Bungkus layar utama dan widget kritis (grafik, feed, modul pembayaran) dengan *Error Boundary* agar kegagalan satu bagian tidak menyebabkan aplikasi tertutup paksa (*force close* / *red screen*).
   * **Penanganan Status Jaringan & HTTP Terstandar:** Wajib sediakan tampilan atau banner khusus saat perangkat kehilangan koneksi (*Offline Mode*), penanganan status `401/403` (sesi kedaluwarsa → arahkan login ulang/refresh token secara aman), `404` (data/halaman tidak ditemukan), `429` (batas permintaan tercapai), dan `500` (gangguan server).
   * **Pemulihan Aksi & Retry (`refetch` / `retry`):** Setiap layar atau kartu error wajib menyertakan tombol pemulihan nyata (misal "Coba lagi" atau tarik ke bawah untuk memuat ulang) serta **dilarang keras** menampilkan pesan exception teknis mentah (`SocketException`, `NullPointerException`, `Network Error 500`, atau stack trace) kepada pengguna akhir.
   * **Rollback Mutasi & Preservasi Input Form:** Saat aksi transaksi, kirim formulir, hapus item, atau *Optimistic UI* gagal akibat koneksi putus/timeout, wajib kembalikan tampilan ke kondisi awal (*rollback*), tampilkan pesan error ramah di Snackbar/Toast atau dekat kolom terkait, dan pertahankan seluruh data yang sudah diketik pengguna agar tidak perlu mengisi ulang dari awal.

---

## 8. Content, Assets & Mobile Prototype Artifact Rules

### [Konten & Aset]

* **Nol Placeholder Teks:** Dilarang ada *Lorem ipsum*, *John Doe*, *Acme Corp*, atau nomor/kontak palsu. Jika data contoh dipakai, tandai dengan jelas.
* **Kejujuran Data:** Dilarang membuat saldo, testimoni, atau statistik palsu yang menyesatkan; gunakan data simulasi yang realistis sesuai domain aplikasi dan beri keterangan bahwa itu adalah data contoh.
* **Data Gambar Contoh:** Untuk kebutuhan foto produk, avatar, atau banner pada prototipe, gunakan foto stok berkualitas tinggi yang relevan dari penyedia tepercaya (**Unsplash**, **Freepik**, atau **Pexels**) dengan atribusi sumber yang jelas dan warna latar fallback saat offline.
* **Visual & Ikon:** Gunakan satu keluarga ikon konsisten bergaya mobile native (seperti **SF Symbols**, **Material Symbols**, **Lucide**, atau **Phosphor Icons** dengan ketebalan garis seragam, misal `strokeWidth` 1.75 atau 2). Jangan memakai emoji sebagai ikon navigasi atau tombol aksi utama.

### [Aturan Pratinjau Prototipe Interaktif (Jika Diminta dalam Bentuk Web/HTML Mobile Frame)]

Apabila pengguna meminta pratinjau visual cepat yang dapat dibuka langsung di browser sebelum masuk ke kode native (Flutter/React Native/Swift/Kotlin):

* Tampilkan dalam bingkai viewport mobile (`390×844px`) yang dilengkapi simulasi nyata **Status Bar, Dynamic Island/Notch, Top App Bar, Area Scroll Konten, Sticky Bottom Bar, dan Home Indicator** agar batas **Safe-Area Contents** terlihat jelas dan dapat diuji klik/scroll secara langsung.
* Bungkus akses `localStorage` dengan `try/catch` dan kunci versi CDN secara eksak bila menggunakan skrip eksternal.

---

## 9. Mobile Anti-AI Slop Checklist (Larangan Keras)

Dilarang keras menghasilkan pola antarmuka mobile yang buruk berikut:

1. **Desain Web yang Dipaksa ke Mobile:** Menggunakan tabel lebar berkolom banyak, hover menu, footer website raksasa berisi puluhan tautan, atau modal kotak kecil di tengah layar alih-alih Bottom Sheet.
2. **Melanggar Safe-Area Contents:** Teks atau tombol tertutup Notch/Dynamic Island di atas, atau tombol utama bertabrakan dengan garis Home Indicator di bawah.
3. **Target Sentuh Terlalu Kecil:** Ikon aksi berukuran 16–24px tanpa padding sentuh minimal 44–48px, atau tombol berdempetan tanpa jarak.
4. **Palet Klise AI:** Latar gelap dengan gradasi neon ungu/cyan generik tanpa alasan identitas merek.
5. **Glassmorphism Berlebihan:** Efek blur berlapis-lapis pada setiap kartu daftar yang menurunkan keterbacaan teks di luar ruangan dan membuat baterai boros serta scroll patah-patah.
6. **Navigasi Bawah Penuh Sesak:** Menaruh lebih dari 5 tab di Bottom Bar atau memakai label panjang hingga terpotong `...`.
7. **Jebakan Papan Ketik (Keyboard Trap):** Input form atau tombol "Simpan/Lanjut" tertutup oleh keyboard saat pengguna mengetik.
8. **Layar Kosong/Error Buntu:** Layar putih kosong tanpa ilustrasi/penjelasan saat data belum ada, atau pesan error teknis (`SocketException` / `Error 500`) tanpa tombol "Coba lagi".
9. **Haptic, Emoji & Ikon Klise AI:** Memberi getar pada setiap ketukan biasa, memakai emoji sebagai ikon navigasi, atau memakai ikon klise berikut secara dekoratif berulang tanpa alasan fungsional yang kuat: Sparkles (✨), Rocket (🚀), Zap (⚡), Bot/Brain/Cpu (🤖/🧠), Wand2 (🪄), Layers/Blocks (📚), Globe (🌐), ShieldCheck (🛡️), TrendingUp/BarChart3 (📈), Crown/Gem (👑/💎), Target (🎯), Lightbulb (💡), Flame (🔥), CheckCircle2 (✅).
10. **Full-Screen Loader & Spinner Malas:** Menggunakan *full-screen blocking loader* untuk pemuatan layar biasa atau spinner tengah layar yang memicu *layout jump* alih-alih Skeleton Screen.
11. **Konversi Framework Tanpa Respons Error:** Mengonversi desain ke Flutter/React Native/SwiftUI/Compose hanya untuk jalur sukses (*happy path*) tanpa menyertakan *Error Boundary*, penanganan status offline/HTTP error, rollback *Optimistic UI*, serta tombol pemulihan aksi yang ramah pengguna.
12. **Placeholder & Aset Cacat:** Menyisakan teks placeholder atau tautan gambar rusak.

---

## 10. Definition of Done (Checklist Audit Sebelum Penyerahan - Tahap 10)

### [Alur 10 Tahap & Desain Mobile]

* [ ] Tahap 1–6 (Discovery, User Flow & IA, Mobile Wireframe, Design System Terang/Gelap, High-Fi, Prototipe & Gestur) telah dijalankan; tema terbaik dari 22 katalog mobile dan teori warna paling sesuai telah diberitahukan secara eksplisit.
* [ ] Desain spesifik untuk subjek aplikasi mobile (mengacu standar kualitas tata letak seperti Readymag yang diadaptasi ke mobile), bukan template generik.
* [ ] Ada satu momen yang diingat, elemen lainnya tenang dan fungsional.
* [ ] Jarak mengikuti kelipatan `8dp/pt`, teori harmoni warna sesuai domain, dan proporsi warna mengikuti `60-30-10` (serta Golden Ratio `1.618` jika opsi proporsi kartu/editorial diaktifkan).
* [ ] Hanya ada satu CTA utama per layar dan berada di *Thumb Zone* yang nyaman.

### [Ergonomi, Safe-Area, Scroll, Strategi Loading & Respons Error]

* [ ] **Safe-Area Contents** terpenuhi 100%: konten aman dari Status Bar, Notch/Dynamic Island, sudut layar, dan Home Indicator sementara latar tetap *edge-to-edge*.
* [ ] Semua tombol, tab, kartu, dan gestur berfungsi nyata (minimal target sentuh 44×44pt / 48×48dp).
* [ ] Strategi loading mengikuti 8 prioritas (Bagian 7B): Skeleton Screen untuk layar utama, Optimistic UI untuk interaksi cepat, Inline Loading pada tombol aksi, Caching/Stale-While-Revalidate untuk akses cepat/offline, dan Full-Screen Loader hanya untuk proses kritis.
* [ ] Mekanisme scroll sesuai konteks mobile (Bagian 5C): Vertical Scroll momentum alami, Horizontal Scroll dengan *peek*, Snap Scroll rapi pada kartu/galeri, Pull-to-Refresh responsif, dan Sticky/Auto-Hide atau Scroll-Driven ringan 60/120fps.
* [ ] Bottom Navigation Bar maksimal 3–5 item dengan label 1 kata jelas.
* [ ] Setiap layar memiliki status loading (skeleton), empty, offline/error (dengan tombol "Coba lagi" & bahasa manusiawi), dan sukses yang solutif.
* [ ] Input formulir aman dari tertutup keyboard (*keyboard-aware*), memiliki pesan validasi spesifik, dan mempertahankan input pengguna saat pengiriman gagal.

### [Aksesibilitas & Performa Perangkat]

* [ ] Kontras memenuhi WCAG AA di Mode Terang maupun Mode Gelap.
* [ ] Mendukung Screen Reader (VoiceOver/TalkBack) dengan label aksesibilitas lengkap.
* [ ] Mendukung Dynamic Type / Font Scaling hingga 200% tanpa teks terpotong.
* [ ] Preferensi *Reduce Motion* dihormati (termasuk untuk smooth scroll, shimmer, dan animasi berbasis scroll).
* [ ] Daftar panjang menggunakan virtualisasi (`FlatList`/`LazyColumn`/`ListView.builder`) dan animasi berjalan halus 60/120fps di UI/Native thread.
* [ ] Jika dikonversi ke Flutter/React Native/Expo/Native: mengikuti 5 patokan Bagian 7C termasuk *Error Boundary*, penanganan offline/HTTP status, rollback mutasi, dan tombol pemulihan aksi.

### [Konten & Penyampaian]

* [ ] Bebas placeholder teks, data palsu, emoji sebagai ikon navigasi, dan ikon klise AI.
* [ ] Data gambar contoh menggunakan sumber relevan dari Unsplash/Freepik/Pexels dengan atribusi dan fallback aman.
* [ ] Bahasa konsisten mengikuti bahasa pengguna; data contoh ditandai jelas.
* [ ] Balasan akhir ringkas dan disertai validasi keselarasan dengan brief pengguna.

---

## 11. Output Deliverable & Mobile Handover Protocol (Aturan Penyerahan Akhir)

* **Format Serah Terima:**
  * *Jika diminta Prototipe Visual Interaktif:* Serahkan SATU berkas mandiri HTML + CSS (Tailwind) + JS murni yang menampilkan simulasi bingkai perangkat mobile lengkap dengan penanda batas **Safe-Area Contents**, interaksi layar sentuh, simulasi scroll, skeleton loading, penanganan error/offline, dan transisi antar-layar yang siap diuji langsung di browser.
  * *Jika diminta Kode Aplikasi Mobile (Flutter / React Native / Expo / SwiftUI / Jetpack Compose):* Wajib lakukan kurasi ulang terhadap kestabilan dan ketahanan perangkat sesuai **5 patokan pada Bagian 7C** (Batasi Re-render/Rebuild, Ringankan Pohon Widget/View, Animasi Native Thread, Data Instan & Offline Cache, serta **Manajemen Respons Error & Ketahanan Jaringan** seperti *Error Boundary*, banner/layar offline, rollback mutasi gagal, dan tombol pemulihan aksi) sebelum menyerahkan struktur kode komponen modular.
* **Validasi Brief:**
  * Di bagian akhir respons penyerahan, wajib cantumkan ringkasan singkat (2–4 poin) yang membuktikan bahwa setiap keputusan desain (tema terpilih dari 22 katalog mobile, teori warna, struktur navigasi, strategi loading, mekanisme scroll, penanganan respons error/offline, dan kepatuhan Safe-Area Contents) telah selaras dengan brief dan keinginan spesifik pengguna, disertai catatan apabila pengguna ingin melakukan penyesuaian tahap berikutnya.