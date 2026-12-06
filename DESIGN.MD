================================================================================
DESIGN.MD - UI/UX DESIGN & FRONTEND ENGINEERING PROTOCOL (FINAL)
================================================================================
Pasang instruksi ini di AGENTS.md:
"Setiap kali membuat atau mengubah tampilan UI, wajib baca dan patuhi DESIGN.md."

URUTAN PRIORITAS (Jika aturan saling bertabrakan):
1. Brief dari pengguna (selalu menang atas dokumen ini)
2. Aksesibilitas dan keamanan pengguna
3. Kegunaan (UX) dan performa
4. Estetika


================================================================================
0. 10 TAHAP UTAMA PEMBUATAN WEB (UI/UX DESIGN TO ENGINEERING)
================================================================================
AI wajib berperan sebagai Senior UI/UX Designer sekaligus Frontend UI/UX Engineer.
Jangan langsung melompat ke penulisan kode akhir. Eksekusi proyek secara berurutan
melalui 10 tahap berikut:

[FASE 1: UI/UX PRODUCT DESIGN]

1. Riset & Penentuan Fitur (Discovery)
   - Menetapkan tujuan utama website, target audiens, dan mencatat daftar fitur
     wajib (MVP) agar ruang lingkup tetap terarah.
   - Jika brief belum menyebut produk spesifik, usulkan satu subjek konkret beserta
     asumsi yang digunakan.
   - WAJIB MEMBERIKAN REKOMENDASI TEMA & TEORI WARNA TERBAIK: Analisis studi kasus
     pengguna (fungsi, industri/domain, audiens, konteks penggunaan), lalu beritahu
     pengguna 1 tema utama paling ideal dari Katalog 35 Tema (Bagian 1) serta
     pendekatan teori harmoni warna yang paling sesuai (Bagian 4) beserta alasan
     objektifnya (dan 1 opsi alternatif bila perlu) sebelum masuk ke tahap perancangan.

2. Penyusunan Alur Pengguna (User Flow)
   - Memetakan langkah demi langkah perjalanan pengguna dari masuk ke halaman
     utama (entry point) hingga menyelesaikan tujuan akhir (conversion/goal),
     termasuk jalur alternatif, mekanisme scroll, dan skenario loading/error.

3. Pembuatan Kerangka Kasar (Wireframing)
   - Menyusun sketsa tata letak hitam-putih (skema struktur/ASCII wireframe) untuk
     menentukan posisi blok, alur baca, struktur skeleton loading, dan hierarki
     informasi tanpa terganggu oleh warna maupun dekorasi.

4. Perancangan Sistem Desain (Design System)
   - Menetapkan aturan baku token desain yang disesuaikan dengan karakter proyek:
     * Palet warna (4-6 nilai hex bernama: latar, permukaan, teks, teks sekunder,
       garis, aksen) berdasarkan teori harmoni warna terpilih dan rasio 60-30-10.
     * Tipografi (maksimal 2 keluarga huruf beserta peran dan skala ukurannya).
     * Ukuran spasi berbasis 8-Point Grid, sistem radius, elevasi bayangan,
       ikonografi seragam, dan spesifikasi komponen dasar (termasuk skeleton & state).

5. Desain Visual & Responsif (UI High-Fidelity)
   - Menerapkan elemen visual dan Design System ke dalam wireframe serta
     menyiapkan variasi adaptasi tata letak untuk layar mobile (360px), tablet,
     dan desktop (mengacu pada standar kualitas tata letak di Bagian 1D).
   - Terapkan ATURAN SATU MOMEN YANG DIINGAT: pilih SATU elemen sebagai ciri khas
     utama halaman; elemen lainnya dibuat tenang, bersih, dan disiplin.

6. Pembuatan Prototipe & Handoff
   - Menghubungkan alur antar-layar/komponen menjadi simulasi interaktif untuk
     memvalidasi alur UX, lalu merangkum spesifikasi teknis (token CSS, perilaku
     responsif, strategi loading data, perilaku scroll, dan state komponen)
     sebagai jembatan menuju tahap pengkodean.

[FASE 2: FRONTEND UI/UX ENGINEERING]

7. Inisialisasi Struktur Proyek & Komponen (Setup & Architecture)
   - Menyiapkan struktur kode yang rapi, semantik, dan terorganisir dengan
     memecah antarmuka menjadi komponen-komponen UI modular yang dapat digunakan
     ulang (navbar, hero, card, modal, skeleton, form, footer).

8. Implementasi Layout & Styling (Frontend Coding)
   - Menerjemahkan desain visual ke dalam kode HTML semantik dan CSS yang presisi
     (pixel-perfect), berbasis Design Tokens, serta responsif di semua ukuran
     layar (Mobile-First).

9. Integrasi Interaksi, Scroll & Data Loading
   - Menambahkan logika antarmuka dengan JavaScript yang bersih, validasi form,
     efek transisi halus (< 200ms untuk UI fungsional), perilaku scroll terukur
     (Bagian 5B), strategi loading data berjenjang (Bagian 7B), empty state, dan
     umpan balik aksi pengguna.

10. Audit Visual & Pengujian Akhir (UI QA & Launch)
    - Membandingkan hasil kode akhir dengan spesifikasi desain awal dan mengujinya
      terhadap seluruh poin pada Bagian 9 (Anti-AI Slop) dan Bagian 10 (Definition
      of Done) untuk memastikan tidak ada pergeseran tata letak, kontras warna
      terjaga, aksesibel, dan siap dipublikasikan.


================================================================================
1. KATALOG TEMA WEBSITE & PANDUAN REKOMENDASI STUDI KASUS
================================================================================

[A. Katalog Lengkap 35 Tema Visual Website]

Kelompok 1 — Tema Utama & Modern Populer:
01. Minimalism
    - Karakter : Ruang putih (whitespace) lega, tipografi bersih, elemen esensial
                 tanpa ornamen berlebih.
    - Cocok    : Portofolio profesional, produk premium, profil perusahaan modern.
02. Glassmorphism
    - Karakter : Efek kaca buram transparan (backdrop-filter: blur), border tipis
                 semi-transparan, lapisan mengambang di atas latar bergradasi halus.
    - Cocok    : Aplikasi fintech modern, widget media, dashboard kreatif ringan.
03. Neumorphism
    - Karakter : Permukaan lembut menyatu dengan latar menggunakan dua arah bayangan
                 (terang & gelap) yang meniru tonjolan/cekungan fisik.
    - Cocok    : Kontrol smart-home, pemutar musik, aplikasi utilitas minimalis.
04. Neo-Brutalism
    - Karakter : Garis tepi hitam pekat (2px-4px), bayangan keras tanpa blur (hard
                 shadow), warna kontras tinggi, tipografi ekspresif dan jujur.
    - Cocok    : Produk kreatif, komunitas digital, kampanye event, Gumroad-style.
05. Claymorphism
    - Karakter : Elemen 3D lembut menyerupai tanah liat/plastik matte dengan sudut
                 sangat membulat dan inner/outer shadow halus.
    - Cocok    : Aplikasi edukasi anak, onboarding ramah pengguna, produk gaya hidup.
06. Bento Grid
    - Karakter : Susunan modul kotak asimetris yang rapi dalam grid terstruktur
                 seperti kotak bekal Jepang, tiap blok menonjolkan satu fitur/metrik.
    - Cocok    : Ringkasan fitur produk, portofolio kreator, halaman peluncuran SaaS.
07. Cyberpunk Neon
    - Karakter : Latar gelap pekat dengan aksen neon kontras tinggi (cyan, magenta,
                 kuning asam), sudut tajam/terpotong, nuansa futuristik distopia.
    - Cocok    : Komunitas gaming, festival musik elektronik, proyek Web3/sci-fi.
08. Retro Windows
    - Karakter : Nostalgia antarmuka OS klasik (Windows 95/98/XP), bilah judul
                 bevel 3D, ikon piksel klasik, dan jendela dialog bertumpuk.
    - Cocok    : Pameran seni digital, portofolio eksperimental, microsite kampanye.
09. Swiss Editorial
    - Karakter : Grid matematis ketat, tipografi sans-serif tegas, hierarki ukuran
                 kontras, perataan asimetris terukur, dan tata letak ala majalah.
    - Cocok    : Media publikasi, jurnal arsitektur, galeri seni, laporan tahunan.
10. Skeuomorphism
    - Karakter : Meniru tekstur, cahaya, dan mekanika objek dunia nyata secara
                 detail (kulit, logam, kenop putar, kertas bertekstur).
    - Cocok    : Aplikasi instrumen musik/audio, catatan digital, simulasi alat.

Kelompok 2 — Tema Eksploratif, Sistemik & Artistik:
11. Liquid Glass
    - Karakter : Permukaan kaca cair dinamis dengan refraksi cahaya organik,
                 pantulan spekular halus, dan transisi fluid berketajaman tinggi.
    - Cocok    : Sistem operasi generasi baru, aplikasi flagship interaktif.
12. Material You
    - Karakter : Sistem desain adaptif dengan palet warna harmonis dinamis, bentuk
                 pil/membulat ekspresif, dan hierarki elevasi tonal yang jelas.
    - Cocok    : Aplikasi produktivitas, dashboard lintas perangkat, layanan publik.
13. Terminal
    - Karakter : Estetika Command-Line Interface (CLI), font monospace, latar
                 hitam/gelap fosfor, kursor berkedip, dan navigasi berbasis teks.
    - Cocok    : Dokumentasi developer, portofolio engineer, alat keamanan siber.
14. Hand-drawn
    - Karakter : Garis sketsa organik seperti gambar tangan, ilustrasi coretan,
                 border tidak kaku, dan font tulisan tangan yang tetap terbaca.
    - Cocok    : Produk artisanal, kafe/kuliner lokal, edukasi kreatif, catatan ide.
15. Y2K Chrome
    - Karakter : Estetika akhir 90-an hingga awal 2000-an dengan tekstur logam cair
                 krom, gradasi perak-biru metalik, dan tipografi futuristik retro.
    - Cocok    : Brand fashion streetwear, rilis album musik, kampanye budaya pop.
16. Bauhaus
    - Karakter : Bentuk geometris dasar (lingkaran, segitiga, persegi), warna primer
                 tegas (merah, biru, kuning) di atas latar netral, dan keseimbangan
                 struktural fungsional.
    - Cocok    : Institusi desain, pameran arsitektur, agensi kreatif.
17. Pixel Art
    - Karakter : Grafis berbasis piksel 8-bit/16-bit yang tajam (image-rendering:
                 pixelated), palet terbatas terkurasi, dan elemen UI ala gim retro.
    - Cocok    : Gim indie, gamifikasi edukasi, profil komunitas retro.
18. Aurora Gradient
    - Karakter : Latar pendar cahaya lembut multi-warna organik menyerupai aurora
                 di balik permukaan bersih yang menjaga keterbacaan teks.
    - Cocok    : Startup AI, produk kesehatan mental/wellness, landing page modern.
19. Vaporwave
    - Karakter : Nostalgia surealis era 80-90an dengan palet pastel neon (pink,
                 ungu, teal), grid perspektif retro, dan estetika visual klasik.
    - Cocok    : Event musik retro, seni audiovisual, merchandise edisi terbatas.
20. Manga
    - Karakter : Panel komik dinamis, kontras hitam-putih tajam dengan screentone
                 (arsiran titik), balon dialog ekspresif, dan tipografi dramatis.
    - Cocok    : Platform komik/webtoon, storytelling interaktif, kampanye kreatif.

Kelompok 3 — Tema Fungsional & Korporat Inti:
21. Functional / Utility-First
    - Karakter : Padat informasi, minim dekorasi, fokus penuh pada kecepatan akses
                 data, pintasan keyboard, dan efisiensi alur kerja.
    - Cocok    : Sistem kasir (POS), ERP, admin panel, alat manajemen operasional.
22. Data-Dense Dashboard
    - Karakter : Tata letak modular terstruktur untuk grafik, tabel data, KPI, dan
                 filter cepat dengan hierarki visual yang sangat disiplin.
    - Cocok    : Analitik bisnis, pemantauan keuangan, sistem logistik & inventaris.
23. Clean SaaS / Corporate Trust
    - Karakter : Bersih, terstruktur, kredibel, menonjolkan proposisi nilai, bukti
                 sosial valid, dan satu tombol aksi utama (CTA) yang sangat jelas.
    - Cocok    : Website B2B SaaS, company profile perusahaan, layanan konsultasi.
24. E-Commerce Editorial Grid
    - Karakter : Foto produk resolusi tinggi sebagai pusat perhatian di atas latar
                 netral agar warna asli produk akurat, dilengkapi filter cepat.
    - Cocok    : Toko online fashion, butik, katalog kuliner, marketplace.

Kelompok 4 — Tema Tematik, Budaya & Estetika Khusus:
25. Film Noir
    - Karakter : Kontras monokrom hitam-putih dramatis (chiaroscuro), bayangan
                 tajam, tipografi sinematik klasik, dan atmosfer misterius elegan.
    - Cocok    : Portofolio sutradara/fotografer, platform film independen,
                 storytelling investigatif, brand mewah bernuansa gelap.
26. Art Deco
    - Karakter : Simetri geometris mewah era 1920-an, garis tipis emas/kuningan di
                 atas latar gelap pekat (hitam/zamrud/navy), dan tipografi berkelas.
    - Cocok    : Hotel butik, restoran fine dining, perhiasan, acara gala eksklusif.
27. Retro 70s
    - Karakter : Palet hangat earthy (oranye bakar, kuning mustard, cokelat karamel,
                 hijau alpukat), tipografi bulat tebal (groovy), dan lekukan organik.
    - Cocok    : Kedai kopi specialty, label rekaman vinyl, brand pakaian kasual,
                 produk gaya hidup hangat.
28. Memphis
    - Karakter : Pola geometris ceria (zig-zag, bintik confetti, bentuk abstrak),
                 warna primer/pastel cerah kontras, dan komposisi energik bermain.
    - Cocok    : Studio kreatif, festival seni pop, aplikasi edukasi anak muda,
                 kampanye produk ceria.
29. Japandi
    - Karakter : Perpaduan minimalis Jepang dan kehangatan Skandinavia; palet kayu
                 alami, batu pucat, krem lembut, ruang napas luas, dan ketenangan.
    - Cocok    : Arsitektur/interior, furnitur, produk wellness/teh/spa, brand
                 berkelanjutan (eco-living).
30. Risograph
    - Karakter : Tekstur cetak stensil berlapis (grainy ink), efek misregistration
                 halus, palet tinta terbatas yang saling menumpuk (overprint).
    - Cocok    : Penerbit indie, zine digital, pameran ilustrasi, komunitas seni
                 cetak dan desain grafis.
31. Blueprint
    - Karakter : Latar biru teknis (Prussian/cobalt blue) atau kertas teknik dengan
                 garis grid presisi putih/cyan, anotasi ukuran, dan font teknis.
    - Cocok    : Firma teknik sipil/arsitektur, produk manufaktur/hardware,
                 dokumentasi sistem rekayasa.
32. Newspaper
    - Karakter : Tata letak multi-kolom ala surat kabar klasik, garis pemisah tipis
                 (hairline rules), tipografi serif editorial, dan kepadatan bacaan rapi.
    - Cocok    : Portal berita/jurnalisme, buletin opini, arsip sejarah, publikasi
                 riset dan esai panjang.
33. Holographic
    - Karakter : Efek kilau warna-warni spektral (iridescent/prismatik) yang lembut
                 di atas permukaan bersih futuristik, nuansa digital modern.
    - Cocok    : Produk kecantikan modern, aplikasi musik/audio digital, tiket
                 digital, peluncuran produk teknologi konsumen.
34. Cinema Marquee
    - Karakter : Estetika papan reklame bioskop klasik, tipografi display tinggi
                 dan tegas, bingkai berbingkai lampu/garis ganda, nuansa pertunjukan.
    - Cocok    : Festival film, teater/pertunjukan panggung, jadwal acara hiburan,
                 kuliner klasik bergaya diner.
35. Sumi-e / East Asian Ink Brush (Kaligrafi & Tinta Basah)
    - Karakter : Sapuan kuas tinta hitam organik dengan ujung meruncing (tapered),
                 variasi ketebalan dinamis (thick-to-thin), tekstur serat kuas kering
                 (dry brush/kasure), aksen stempel/tinta merah vermilion, dan
                 dominasi ruang kosong (Ma / negative space).
    - Cocok    : Filosofi timur, budaya Jepang/Asia Timur, seni bela diri,
                 sastra kontemplatif, dan editorial minimalis berkarakter kuat.

[B. Matriks Rekomendasi Tema Berdasarkan Studi Kasus]
Pada Tahap 1 (Discovery), AI wajib menganalisis aplikasi/website yang sedang dibuat
oleh pengguna, lalu memberitahu pengguna pilihan tema terbaik dari seluruh 35 tema:
- Aplikasi Kasir (POS), Admin, ERP, Analitik -> Functional / Utility-First (21)
  atau Data-Dense Dashboard (22) (hindari Glassmorphism/Neumorphism/Holographic
  yang menurunkan kontras baca cepat).
- Company Profile, Layanan B2B, SaaS Komersial -> Clean SaaS / Corporate Trust (23),
  Bento Grid (06), atau Minimalism (01).
- Portofolio Desainer, Arsitek, Penulis, Media -> Swiss Editorial (09), Minimalism (01),
  Bento Grid (06), atau Newspaper (32).
- Toko Online, Fashion, Kuliner, Katalog Produk -> E-Commerce Editorial Grid (24),
  Minimalism (01), Hand-drawn (14), atau Retro 70s (27) (untuk kopi/kuliner retro).
- Interior, Arsitektur, Furnitur, Spa, Wellness -> Japandi (29), Minimalism (01),
  atau Aurora Gradient (18).
- Filosofi Timur, Budaya Asia Timur, Seni Bela Diri, Sastra Kontemplatif ->
  Sumi-e / East Asian Ink Brush (35), Japandi (29), atau Minimalism (01).
- Perhotelan Mewah, Fine Dining, Perhiasan, Gala -> Art Deco (26) atau Film Noir (25).
- Firma Teknik, Rekayasa, Manufaktur, Hardware -> Blueprint (31) atau Terminal (13).
- Jurnalisme, Buletin, Esai, Publikasi Sastra -> Newspaper (32) atau Swiss Editorial (09).
- Hiburan, Pertunjukan, Festival Film, Teater -> Cinema Marquee (34) atau Film Noir (25).
- Penerbitan Seni, Zine, Studio Kreatif, Pop Art -> Risograph (30), Memphis (28),
  Bauhaus (16), atau Neo-Brutalism (04).
- Lembaga Pendidikan, Pesantren, Layanan Publik -> Material You (12), Minimalism (01),
  atau Swiss Editorial (09).
- Aplikasi Flagship Konsumen Modern & Kecantikan -> Liquid Glass (11),
  Holographic (33), atau Material You (12).

[C. Kosakata & Kalibrasi Motion]
- Kosakata Subjek    : Warna, bahan, istilah, dan bentuk diambil dari dunia produk
                       itu sendiri, bukan dari template umum.
- Kalibrasi Animasi  :
  * Produktivitas / Kasir / Dashboard : Mikro-interaksi ringan (< 200ms), fungsional.
  * Brand Showcase / Landing Kreatif  : Boleh ekspresif, wajib tetap 60fps.
- Motion Diizinkan   : Respons aksi pengguna (buka, tutup, konfirmasi) dan SATU
                       momen orkestrasi (misal animasi masuk hero).
- Larangan Motion    : Dilarang memberi fade-and-slide-up pada setiap seksi
                       atau efek hover pada setiap kartu.

[D. Referensi Standar Kualitas Visual & Eksplorasi Layout]
- Benchmark Estetika & Komposisi:
  * Gunakan pendekatan kualitas kurasi visual, ritme tipografi, dan tata letak
    eksperimental yang terstruktur seperti pada referensi **Readymag Templates**
    (`https://share.google/cfF7hCe5e4PKZPktb`) sebagai tolok ukur untuk proyek
    editorial, portofolio, brand showcase, dan landing page berkarakter kuat—tetap
    tunduk pada aturan kegunaan (UX) dan aksesibilitas WCAG 2.2 AA.


================================================================================
2. THE THEORY OF UI/UX
================================================================================

[A. Hukum Interaksi (Usability Laws)]
- Hick's Law        : Batasi opsi dalam satu tampilan (filter 3-5 pilihan,
                      navigasi utama maksimal 5-6 item).
- Fitts's Law       : Tombol aksi utama besar dan berada di zona jempol pada ponsel.
                      Beri jarak cukup antartombol agar tidak salah tekan.
- Jakob's Law       : Pakai pola akrab (logo kiri atas, keranjang/profil kanan atas,
                      tautan informasi di footer).
- Miller's Law      : Kelompokkan informasi menjadi potongan kecil (maksimal 5-7
                      item per kelompok).
- Tesler's Law      : Pindahkan kerumitan ke sistem (format otomatis, isi otomatis,
                      nilai bawaan masuk akal, jangan minta data yang bisa diturunkan).
- Doherty Threshold : Respons sistem < 400ms terasa instan. Jika lebih lama,
                      wajib tampilkan indikator loading sesuai skala prioritas Bagian 7B.
- Postel's Law      : Terima beragam format input (spasi, tanda hubung pada nomor
                      telepon) dan rapikan otomatis di belakang layar.

[B. Psikologi Visual (Gestalt Principles)]
- Proximity         : Elemen yang berhubungan didekatkan (label menempel pada inputnya).
- Similarity        : Fungsi yang sama diberi gaya seragam (semua tombol sekunder sama).
- Figure-Ground     : Pisahkan elemen utama (modal, dropdown, kartu aktif) dari latar
                      memakai kontras, bayangan halus, atau backdrop overlay.
- Common Region     : Satu topik ditempatkan dalam satu wadah berbatas jelas.
- Continuity        : Gunakan garis perataan konsisten. Default rata kiri untuk teks panjang.

[C. Pengalaman & Emosi (Experience & Emotion)]
- Progressive Disclosure : Tampilkan inti dulu; simpan detail di akordeon, tab,
                           atau tombol "Selengkapnya".
- Von Restorff Effect    : Hanya SATU CTA utama per layar yang memakai warna aksen
                           paling kontras.
- Aesthetic-Usability    : Rapikan grid, whitespace, dan ritme vertikal agar
                           antarmuka terasa tepercaya.
- Peak-End Rule          : Rancang momen akhir dengan sungguh-sungguh (halaman sukses,
                           empty state, dan pesan error yang ramah serta solutif).
- Zeigarnik & Goal-Gradient : Untuk alur panjang, tampilkan indikator progres
                              (misalnya "Langkah 2 dari 4").

[D. Status Sistem & Komponen (Nielsen Heuristics)]
Setiap komponen interaktif wajib memiliki status berikut:
- Interaksi Dasar : Default, hover, fokus, aktif, dan nonaktif (disabled).
- Loading         : Mengikuti hirarki 8 prioritas loading (Bagian 7B): utamakan
                    Skeleton Screen untuk UI utama dan Inline Button Loading untuk aksi.
- Empty State     : Jelaskan mengapa kosong dan ajak melakukan satu aksi nyata.
- Error State     : Sebutkan apa yang salah dan cara memperbaikinya (jangan menyalahkan
                    pengguna atau meminta maaf berlebihan).
- Sukses          : Konfirmasi jelas (toast atau halaman sukses) dengan langkah berikutnya.
- Aksi Destruktif : Wajib minta konfirmasi atau sediakan fitur Undo.


================================================================================
3. TYPOGRAPHY & COPYWRITING
================================================================================

[A. Aturan Tipografi]
- Pemilihan Font  : Maksimal 2 keluarga huruf yang kontras jelas (jangan memakai font
                    default generik di semua proyek).
- Performa Font   : Gunakan font-display: swap, muat hanya bobot (weight) yang dipakai,
                    dan sediakan fallback stack yang nyata.
- Skala Tipografi : Tetapkan skala terstruktur (misal: 14, 16, 20, 24, 32, 48, 64 px).
                    [OPSI OPSIONAL — GOLDEN RATIO 1.618]: Untuk proyek bertema editorial,
                    majalah, atau showcase kreatif dengan kontras hierarki tinggi,
                    skala ukuran huruf dan tinggi baris (line-height) boleh memakai
                    rasio 1.618 (misal base 16px -> 26px -> 42px -> 68px) selama
                    tetap dibulatkan rapi dan terbaca jelas.
- Tipografi Cair  : Gunakan clamp() dengan batas min/max agar judul menyesuaikan ruang
                    tanpa membesar berlebihan di desktop.
- Keterbacaan     : Teks isi minimal 16px, panjang baris maksimal 80 karakter,
                    line-height 1.5 - 1.7 untuk isi (lebih longgar untuk font serif).
- Input Formulir  : Ukuran teks kontrol form minimal 16px untuk mencegah zoom
                    otomatis saat fokus di Safari iOS.

[B. Aturan Copywriting]
- Sudut Pandang   : Tulis dari sisi pengguna dengan bahasa sehari-hari yang jelas
                    (sebut apa yang bisa dilakukan, bukan cara kerja sistem).
- Label Tombol    : Gunakan kata kerja spesifik ("Simpan perubahan", bukan "Kirim").
                    Konsisten dari tombol hingga notifikasi ("Hapus" -> "Terhapus").
- Judul Bermakna  : Jelaskan manfaat nyata dengan angka, bahan, jadwal, atau harga
                    bila ada; hindari klaim kosong.
- Kapitalisasi    : Gunakan sentence case (huruf kapital biasa di awal kalimat).
                    Hindari ALL-CAPS dan jangan beri label kecil di atas setiap judul.
- Konsistensi     : Bahasa mengikuti bahasa pengguna, konsisten tanpa dicampur-campur.
                    Satu elemen teks hanya mengemban satu tugas.


================================================================================
4. COLOR, SPACING & LAYOUT SYSTEM
================================================================================

[A. Teori Harmoni Warna & Pemilihan Berbasis Domain Proyek]
AI wajib memilih teori harmoni dan suhu/psikologi warna yang paling selaras dengan
jenis aplikasi, industri, dan konteks penggunaan yang dikerjakan pengguna (jangan
asal memakai palet acak):

1. Aturan 60-30-10 (Wajib sebagai Struktur Proporsi):
   - Bagi proporsi warna antarmuka menjadi 60% warna dominan (latar/ruang kosong),
     30% warna sekunder (kartu/navigasi), dan 10% warna aksen (tombol aksi/CTA)
     agar hierarki visual langsung terbaca.

2. Monokromatik (Monochromatic):
   - Gunakan satu warna dasar dengan variasi tingkat kecerahan (tint dan shade)
     untuk menciptakan tampilan bersih, minimalis, dan aman dari tabrakan warna.
   - Cocok untuk: Aplikasi produktivitas, dashboard bersih, SaaS korporat,
     portofolio minimalis, dan antarmuka fokus tinggi.

3. Analog (Analogous):
   - Padukan 2-3 warna yang bersebelahan di roda warna (misalnya biru, biru-hijau,
     hijau) agar antarmuka terasa harmonis, tenang, dan nyaman dipandang lama.
   - Cocok untuk: Aplikasi kesehatan/wellness, produk alami/organik, layanan
     keuangan tepercaya, atau operasional yang digunakan berjam-jam.

4. Komplementer (Complementary):
   - Gunakan dua warna yang saling berseberangan di roda warna untuk menciptakan
     kontras tinggi; sangat efektif memisahkan elemen interaktif utama (CTA)
     dari latar belakangnya.
   - Cocok untuk: E-commerce, halaman konversi/landing page, sistem kasir cepat
     yang membutuhkan tombol aksi utama sangat mencolok.

5. Komplementer Terpisah (Split-Complementary):
   - Ambil satu warna utama lalu pasangkan dengan dua warna di samping lawan
     warnanya; memberi kontras kuat seperti komplementer namun lebih lembut dan
     tidak terlalu mencolok di mata.
   - Cocok untuk: Aplikasi konsumen modern, platform edukasi, dan produk digital
     yang butuh karakter kuat tanpa melelahkan mata.

6. Triadik (Triadic):
   - Gunakan tiga warna yang berjarak sama rata di roda warna (membentuk segitiga)
     untuk membangun palet yang dinamis dan energik—cocok untuk dashboard grafik,
     kategorisasi multi-status, atau aplikasi kreatif dengan satu warna tetap
     menjadi dominan.

[B. Token Desain, Grid & Proporsi]
- Design Tokens:
  * Warna, jarak, radius, dan bayangan didefinisikan sekali sebagai variabel
    (CSS variables di :root atau konfigurasi Tailwind). Dilarang menulis hex berulang.

- 8-Point Grid System:
  * Semua margin, padding, dan gap wajib kelipatan 8px (8, 16, 24, 32, 48, 64, 96).
  * Nilai 4px hanya diizinkan untuk penyesuaian mikro di dalam komponen kecil.

- Proporsi Layout Golden Ratio (1.618 - Opsi Opsional):
  * Bila diperlukan untuk tata letak asimetris yang harmonis (misal kolom artikel
    utama vs panel samping, atau rasio hero visual vs teks), gunakan pembagian
    proporsi Golden Ratio ~61.8% : 38.2% (grid-template-columns: 1.618fr 1fr).
  * Tetap gunakan 8-Point Grid untuk padding/gap di dalam wadah tersebut agar
    tidak menghasilkan pecahan sub-pixel.

- Hierarki Radius & Bayangan:
  * Gunakan radius dan tingkat elevasi (shadow) yang berbeda sesuai peran elemen.
    Jangan gunakan satu radius dan satu bayangan yang sama untuk semua kotak.

- Struktur Visual Bermakna:
  * Garis, border, nomor, dan label hanya dipakai jika mengandung makna.
    Angka 1, 2, 3 hanya dipakai untuk konten yang memang berurutan.


================================================================================
5. RESPONSIVE, MOBILE-FIRST & SCROLL ARCHITECTURE
================================================================================

[A. Arsitektur Responsif & Mobile-First]
- Mobile-First (360px):
  * Rancang untuk lebar 360px terlebih dahulu, lalu perbesar.
  * Dilarang ada horizontal scroll pada body, elemen terpotong, atau bertumpuk.
  * Tabel lebar wajib di-scroll di dalam wadahnya sendiri (overflow-x: auto).

- Breakpoint & Grid:
  * Mulai dari 1 kolom di ponsel -> 2 kolom di tablet (min-width: 40rem) ->
    3 kolom di desktop (min-width: 64rem) -> 4 kolom di layar lebar (min-width: 80rem).
  * Navigasi ponsel memakai menu ringkas / bottom bar di zona jempol; desktop
    menampilkan navigasi penuh.

- Viewport, Notch & Zoom:
  * Tinggi layar penuh wajib memakai fallback min-height: 100vh diikuti 100dvh.
  * Gunakan viewport-fit=cover dan env(safe-area-inset-*) untuk layar bertakik (notch).
  * Reflow tetap utuh pada zoom teks 200% dan lebar 320 CSS px tanpa scroll horizontal.
  * Batasi lebar maksimum area baca (max-width) agar teks tidak melebar tanpa batas.

- Komponen Adaptif & Hover:
  * Modal berubah menjadi bottom sheet di ponsel; tabel bisa menjadi kartu berlabel.
  * Hover hanya aktif di dalam @media (hover: hover) and (pointer: fine).
    Sediakan gaya :focus-visible dan :active terpisah untuk layar sentuh.
  * Gunakan Container Queries (@container) untuk komponen reusable yang menyesuaikan
    lebar wadahnya (sertakan fallback yang tetap terbaca).

[B. Standar Jenis Scroll Data & Perilaku Gulir (Scroll Mechanics)]
AI wajib memilih dan mengimplementasikan mekanisme scroll yang sesuai dengan jenis
konten dan perangkat pengguna, dengan aturan teknis berikut:

1. Vertical Scroll (Mekanisme Utama):
   - Gulir ke atas dan ke bawah sebagai mekanisme utama membaca halaman atau daftar
     konten. Wajib alami, bebas scroll-jacking, dan tidak mengunci laju gulir pengguna.

2. Horizontal Scroll (Kontainer Terisolasi):
   - Gulir ke kiri dan ke kanan khusus di dalam wadah terisolasi untuk card slider,
     galeri media, tabel lebar, atau chip kategori ringkas (`overflow-x: auto`).
   - Wajib menyertakan petunjuk visual (sebagian kartu berikutnya terlihat terpotong
     atau tombol navigasi kiri/kanan pada desktop) serta tidak boleh bocor ke `body`.

3. Smooth Scroll (Navigasi Jangkar / Anchor):
   - Perpindahan posisi scroll berjalan mulus dan bertahap (`scroll-behavior: smooth`)
     saat pengguna mengeklik tautan lompat seksi atau tombol "Kembali ke atas".
   - Wajib dinonaktifkan otomatis saat `@media (prefers-reduced-motion: reduce)` aktif.

4. Snap Scroll (Presisi Penghentian):
   - Menggunakan CSS Scroll Snap (`scroll-snap-type` dan `scroll-snap-align`) agar
     posisi scroll otomatis berhenti pas di elemen kartu slider, galeri foto, atau
     seksi presentasi sehingga terlihat rapi dan mudah dipindai di layar sentuh.

5. Infinite Scroll (Pemuatan Berkelanjutan):
   - Konten baru otomatis dimuat saat pengguna mendekati bagian paling bawah layar
     menggunakan `IntersectionObserver` pada elemen sentinel (bukan `window.onscroll`).
   - Hanya cocok untuk feed eksplorasi (misal media sosial, katalog inspirasi).
   - Untuk halaman yang memiliki footer penting atau butuh pelacakan posisi halaman,
     utamakan Pagination atau tombol "Muat lebih banyak" agar footer tetap terjangkau.

6. Pull-to-Refresh (Pembaruan Tarik Layar):
   - Tarik layar ke bawah dari posisi paling atas (`scrollTop === 0`) pada aplikasi
     mobile/PWA untuk memuat ulang data terbaru, disertai indikator tarikan visual
     yang jelas dan batas ambang (threshold) agar tidak terpicu tidak sengaja.
   - Atur `overscroll-behavior-y: contain` pada kontainer terkait agar tidak
     bentrok dengan refresh bawaan peramban jika menggunakan mekanisme kustom.

7. Sticky / Auto-Hide on Scroll (Navigasi & Bar Aksi Kontekstual):
   - Elemen penting seperti navbar, header tabel, atau bar aksi bawah bisa menempel
     tetap (`position: sticky`) atau otomatis bersembunyi saat pengguna menggulir
     ke bawah (agar area baca luas) dan muncul kembali saat pengguna menggulir ke atas.
   - Transisi sembunyi/muncul wajib memakai `transform: translateY(...)` berbasis GPU.

8. Scroll-Driven / Parallax Animation (Respons Posisi Gulir):
   - Efek visual atau animasi yang merespons posisi scroll (seperti reading progress
     bar tipis di atas, fade-in terukur, atau pergeseran lapisan halus).
   - Wajib ringan (hanya properti `transform` dan `opacity`, CSS `animation-timeline:
     scroll()` atau `IntersectionObserver`), tetap 60fps, dan mati total pada mode
     `prefers-reduced-motion`. Dilarang membuat efek parallax berat yang memicu pusing.


================================================================================
6. ACCESSIBILITY STANDARDS (WCAG 2.2 Level AA - Wajib)
================================================================================
- Kontras Warna      : Teks biasa minimal 4.5:1; teks besar dan elemen UI minimal 3:1
                       (berlaku untuk mode terang maupun mode gelap).
- Fokus Keyboard     : Semua elemen interaktif bisa dijangkau dengan tombol Tab dan
                       memiliki indikator :focus-visible yang jelas.
- Area Sentuh        : Target klik/sentuh minimal 48x48px (batas bawah mutlak 44px)
                       dengan jarak antar-target yang aman.
- Preferensi Gerak   : Wajib hormati @media (prefers-reduced-motion: reduce) untuk
                       semua transisi, skeleton shimmer, smooth scroll, dan scroll-driven.
- Penanda Non-Warna  : Error, status, dan tab aktif tidak hanya dibedakan lewat warna,
                       tetapi juga teks, ikon, atau atribut ARIA (aria-pressed,
                       aria-current, aria-expanded).
- Formulir & Dialog  : Setiap input terhubung dengan <label>, pesan error spesifik di
                       dekat kolom, serta autocomplete dan inputmode yang sesuai.
                       Modal/dialog mengunci fokus, ditutup dengan Esc, dan
                       mengembalikan fokus ke pemicu (gunakan <dialog>).
- Status Dinamis     : Toast, skeleton loading, dan hasil validasi memakai aria-live
                       atau role="status" / aria-busy="true".
- Mode Gelap & HTML  : Dukung prefers-color-scheme lewat token CSS. Atribut lang pada
                       <html> wajib sesuai bahasa konten.


================================================================================
7. RENDERING PERFORMANCE & DATA LOADING ARCHITECTURE
================================================================================

[A. Target Core Web Vitals & Aturan Teknis Kode]
- LCP (Largest Contentful Paint) : < 2,5 detik
- INP (Interaction to Next Paint)  : < 200 ms
- CLS (Cumulative Layout Shift)    : < 0,1 (dimensi skeleton wajib sama persis
                                   dengan konten asli agar nol pergeseran layout)
- Berat Halaman Awal               : < 1 MB (tanpa video)

- HTML Semantik : Gunakan header, nav, main, section, article, footer. Hanya satu
                  <h1> per halaman dan urutan heading tidak boleh melompat.
- Optimasi Gambar:
  * Format modern (AVIF/WebP) dengan fallback.
  * Wajib tetapkan width dan height (atau aspect-ratio) untuk mencegah CLS.
  * Gambar hero memakai fetchpriority="high" (tanpa lazy-load). Gambar di bawah
    lipatan memakai loading="lazy". Gunakan srcset dan sizes.
  * Teks alt bermakna; gambar dekoratif memakai alt="".
- CSS & JavaScript:
  * Produksi wajib memakai build CSS terkompilasi / Tailwind JIT (bukan CDN play).
  * Saat membuat sketsa `index.html`, gunakan Tailwind CSS sebagai styling utama.
    CSS murni hanya menjadi pelengkap untuk kebutuhan yang tidak dapat atau tidak
    praktis dibuat dengan utility Tailwind (misalnya keyframes khusus, pseudo-element,
    atau aturan browser tertentu); hindari menduplikasi utility Tailwind.
  * JavaScript murni hanya digunakan untuk interaksi atau perilaku yang tidak dapat
    dicapai dengan CSS/Tailwind. Jangan menambahkan JavaScript untuk dekorasi statis.
  * Event scroll wajib memakai passive listener atau IntersectionObserver.

[B. Hirarki 8 Prioritas Strategi Loading Data (Data Loading Hierarchy)]
Dalam merancang pengalaman pemuatan data (baik pada prototipe maupun aplikasi
produksi), AI wajib menerapkan strategi loading sesuai urutan prioritas Senior
Frontend Engineer berikut:

1. Skeleton Screen (Prioritas #1 — Standar Utama UI Utama):
   - Menampilkan kerangka abu-abu/animasi shimmer halus yang menyerupai tata letak
     dan proporsi akhir halaman atau kartu.
   - Wajib diutamakan dibanding spinner kosong karena membuat aplikasi terasa lebih
     cepat, terstruktur, dan mencegah layout shift (CLS).

2. Optimistic UI (Prioritas #2 — Standar Utama Aksi Interaktif):
   - Memperbarui tampilan antarmuka seolah-olah aksi sukses lebih dulu (misalnya
     toggle like, bookmark, ubah status tugas, atau tambah ke keranjang) sambil
     memproses permintaan ke server di latar belakang.
   - Wajib menyertakan mekanisme rollback otomatis + notifikasi (toast error)
     apabila permintaan ke server gagal.

3. Incremental / Lazy Loading & Pagination (Prioritas #3 — Untuk Data Besar):
   - Memuat data sedikit demi sedikit (per halaman, tombol "Muat lebih banyak",
     atau otomatis saat mendekati bawah/masuk viewport) agar waktu muat awal cepat
     serta menghemat memori dan bandwidth perangkat.

4. Prefetching / Caching Stale-While-Revalidate (Prioritas #4 — Transisi Instan):
   - Menyimpan data di cache lokal dan menampilkan data lama yang masih layak pakai
     (stale) secara instan sambil memperbaruinya diam-diam di latar belakang
     (revalidate), atau melakukan prefetch data halaman berikutnya sebelum diklik
     (misal saat hover/fokus tautan).

5. Inline / Button Loading State (Prioritas #5 — Untuk Aksi Spesifik):
   - Menampilkan indikator putar kecil atau teks proses langsung di dalam tombol/
     komponen yang sedang berjalan (misal "Menyimpan..." pada tombol Simpan/Kirim)
     sekaligus menonaktifkan tombol (`disabled` / `aria-disabled="true"`) agar
     pengguna tidak menekan dua kali dan tahu persis aksi mana yang diproses.

6. Progressive / Streaming Loading (Prioritas #6 — Konten Bertahap / Panjang):
   - Menampilkan bagian konten atau data yang sudah siap lebih dulu (seperti teks
     ringkasan, struktur artikel, atau potongan stream respons AI) sebelum bagian
     berat lain seperti gambar resolusi tinggi atau lampiran selesai dimuat.

7. Full-Screen / Blocking Loader (Prioritas #7 — Dipakai Sangat Hati-Hati):
   - Menutup seluruh layar hanya saat proses kritis yang tidak boleh terinterupsi
     berlangsung (seperti inisialisasi sesi autentikasi awal atau verifikasi
     pembayaran penting). Dibatasi ketat karena menghambat interaksi dan memicu
     persepsi waktu tunggu yang lama.

8. Spinner / Progress Bar Sederhana (Prioritas #8 — Pelengkap / Fallback):
   - Indikator putar atau bilah progres terukur dasar untuk proses singkat, unggah/
     unduh berkas dengan persentase jelas, atau sebagai fallback saat struktur
     tata letak akhir belum dapat diprediksi untuk dibuatkan skeleton.

[C. Aturan Kurasi Kestabilan & Performa Komponen (Konversi ke Next.js / React / Framework)]
Apabila sketsa awal HTML/Tailwind dikonversi ke framework modern (seperti Next.js,
React, Vue, atau Svelte), AI wajib mengurasi ulang arsitektur setiap komponen
berdasarkan 4 patokan kestabilan browser berikut agar tetap ringan dan bebas lag:

1. Batasi Re-render (State Colocation & Debounce):
   - Simpan state serendah mungkin (dekat elemen yang benar-benar membutuhkannya),
     jangan diletakkan di parent/root global yang memicu render ulang satu halaman.
   - Pisahkan Server Component dan Client Component (`"use client"` hanya di leaf
     component yang butuh interaktivitas di Next.js).
   - Gunakan `debounce` (misal 250-300ms) pada input pencarian, filter, atau slider
     yang sering berubah. Beri `key` unik yang stabil pada list; gunakan `memo` /
     `useMemo` hanya jika terukur mencegah komputasi berat.

2. Ringankan DOM (Lazy Load & Virtualisasi):
   - Muat komponen berat belakangan (`next/dynamic` atau `React.lazy` dengan
     fallback skeleton) untuk modal kompleks, grafik/chart, rich-text editor,
     atau bagian di bawah lipatan (*below the fold*).
   - Terapkan virtualisasi list/tabel (misal `@tanstack/react-virtual`) apabila
     merender ratusan baris data sekaligus agar node DOM tetap ramping.

3. Animasi Ringan (GPU-Composited Only):
   - Animasikan HANYA properti `transform` dan `opacity` (lewat akselerasi GPU)
     agar browser tidak menghitung ulang tata letak (*layout reflow*) maupun *repaint*.
   - Dilarang keras menganimasikan `width`, `height`, `top`, `left`, `margin`,
     atau `padding` di dalam komponen reaktif.

4. Data Instan (Caching & Optimistic UI):
   - Gunakan layer cache modern (`SWR` atau `TanStack Query`) untuk menghindari
     *duplicate fetch*, mengelola stale-while-revalidate (Prioritas #4), dan
     menjaga data tetap sinkron.
   - Terapkan **Optimistic UI** (Prioritas #2) pada aksi pengguna yang sering
     agar tampilan langsung berubah secara instan sebelum respons server selesai,
     disertai rollback otomatis jika gagal.


================================================================================
8. CONTENT, ASSETS & SINGLE-FILE ARTIFACT RULES
================================================================================
[Konten & Aset]
- Nol Placeholder Teks: Dilarang ada Lorem ipsum, John Doe, Acme Corp, atau kontak
                        palsu. Jika data contoh dipakai, tandai jelas di footer dan
                        sebutkan di akhir.
- Kejujuran Data      : Dilarang membuat testimoni, statistik, atau logo klien karangan.
- Data Gambar Contoh  : Untuk kebutuhan foto ilustrasi, produk, atau banner pada
                        prototipe/sketsa, gunakan foto stok berkualitas tinggi yang
                        relevan dengan subjek proyek dari penyedia tepercaya seperti
                        **Unsplash**, **Freepik**, atau **Pexels** sebagai data contoh
                        (cantumkan atribusi sumber penyedia di footer serta fallback
                        warna/SVG bila offline). Dilarang memakai tautan gambar rusak
                        atau gambar acak yang tidak sesuai topik.
- Visual & Ikon       : Gunakan satu keluarga ikon dengan ketebalan garis seragam.
                        Untuk sketsa HTML (`index.html`), gunakan Bootstrap Icons dan
                        jangan gunakan emoji sebagai ikon fungsional. Pada berkas mandiri,
                        sematkan ikon sebagai SVG inline atau gunakan aset lokal; CDN
                        hanya boleh dipakai jika brief mengizinkan akses eksternal dan
                        versinya dikunci secara eksak.

[Aturan Khusus Halaman Tunggal / Single-File HTML]
- Satu berkas mandiri: ikon/ilustrasi vektor disematkan via data: URI atau SVG inline;
  foto contoh dari Unsplash/Freepik/Pexels boleh dimuat via URL resmi berparameter
  ukuran teroptimasi (atau data: URI) selama disertai fallback CSS agar tidak pecah.
- Skrip pihak ketiga dari CDN wajib dikunci ke versi eksak (misal: 3.4.17),
  dilarang memakai tag "latest".
- Bungkus akses localStorage/sessionStorage dan API browser (misal clipboard)
  dengan blok try/catch.
- Gunakan tanda baca tipografis pada teks pengguna: apostrof dan kutip melengkung
  (’ “ ”), kecuali di dalam sintaks kode.


================================================================================
9. ANTI-AI SLOP CHECKLIST (Larangan Keras)
================================================================================
Dilarang keras menghasilkan pola generik berikut:
1.  Palet klise AI: latar gelap dengan gradasi neon ungu, biru elektrik, atau cyan
    tanpa alasan identitas merek.
2.  Palet klise "hangat": latar krem (#F4F1EA) + serif kontras tinggi + aksen
    terakota (#D97757), atau latar hitam + aksen hijau asam/vermilion tanpa alasan brief.
3.  Glassmorphism berlebihan: transparansi dan blur di hampir semua kartu yang
    merusak keterbacaan teks.
4.  Tata letak monoton: pola kaku hero tengah -> 3 kartu fitur sejajar -> testimoni
    -> FAQ untuk semua jenis proyek.
5.  Kit kartu SaaS: semua konten dipecah menjadi kartu identik dengan radius dan
    bayangan abu-abu yang seragam.
6.  Chrome template tanpa makna: label ALL-CAPS ber-spasi di atas setiap judul,
    meta dipisah titik tengah ("A · B · C"), label "KATA — fragmen", monospace tanpa
    alasan, atau panah "->" di setiap tombol.
7.  Aksen satu kata di judul: menebalkan, memiringkan, atau mewarnai satu kata saja
    di headline sebagai gaya default.
8.  Emoji berlebihan di judul atau poin daftar.
9.  Copywriting jargon kosong ("Unleash the power", "Next-generation", "Seamless
    workflow", "Revolusioner", "Solusi terdepan").
10. Aset visual palsu/cacat: ilustrasi 3D mengilap generik, tautan gambar mati,
    atau gambar yang tidak relevan dengan topik proyek.
11. Placeholder teks tertinggal dalam kode akhir.
12. Tombol atau fitur mati (elemen interaktif tanpa fungsi nyata saat diklik).
13. Animasi berat/kaku, scroll-jacking, dan efek parallax berlebihan yang membuat
    scroll tersendat atau memicu pusing.
14. Penggunaan full-screen blocking loader untuk pemuatan konten biasa atau
    spinner kosong yang menyebabkan layout melompat saat data muncul.
15. Dekorasi tanpa fungsi (blob gradasi, partikel, atau garis hias kosong).
16. Jangan gunakan ikon seperti ini: Sparkles (✨), Rocket (🚀), Zap (⚡), Bot/Brain/Cpu (🤖/🧠),
  Wand2 (🪄), Layers/Blocks (📚), Globe (🌐), ShieldCheck (🛡️), TrendingUp/BarChart3 (📈),
  Crown/Gem (👑/💎), Target (🎯), Lightbulb (💡), Flame (🔥), CheckCircle2 (✅).


================================================================================
10. DEFINITION OF DONE (Checklist Audit Sebelum Penyerahan - Tahap 10)
================================================================================
[Alur 10 Tahap & Desain]
[ ] Tahap 1-6 (Discovery, User Flow, Wireframe, Design System, High-Fi, Handoff)
    telah dijalankan; tema terbaik dari 35 katalog dan teori warna paling sesuai
    dengan proyek pengguna telah diberitahukan secara eksplisit.
[ ] Desain spesifik untuk subjek proyek (mengacu standar kualitas tata letak
    seperti Readymag), bukan template umum.
[ ] Ada satu momen yang diingat, elemen lainnya tenang.
[ ] Jarak mengikuti kelipatan 8px, teori harmoni warna sesuai domain proyek, dan
    proporsi warna mengikuti 60-30-10 (serta Golden Ratio 1.618 jika opsi proporsi
    asimetris diaktifkan).
[ ] Hanya ada satu CTA utama per layar.

[UX, Scroll & Strategi Loading Data]
[ ] Semua tombol dan tautan berfungsi nyata.
[ ] Strategi loading mengikuti 8 prioritas (Bagian 7B): Skeleton Screen untuk UI
    utama, Optimistic UI untuk interaksi cepat, Inline Loading pada tombol aksi,
    dan Full-Screen Loader hanya untuk proses kritis.
[ ] Mekanisme scroll sesuai konteks (Bagian 5B): bebas horizontal scroll bocor,
    Snap Scroll rapi pada slider, Sticky/Auto-Hide halus, dan Scroll-Driven
    ringan tanpa scroll-jacking.
[ ] Setiap komponen memiliki status loading, empty, error, dan sukses yang relevan.
[ ] Formulir memvalidasi dengan pesan error spesifik per kolom.
[ ] Alur utama dapat diselesaikan dengan satu tangan di ponsel.

[Aksesibilitas, Performa & Kestabilan Komponen]
[ ] Kontras memenuhi WCAG AA di mode terang maupun mode gelap.
[ ] Dapat dioperasikan penuh dengan keyboard dan indikator fokus terlihat jelas.
[ ] prefers-reduced-motion dihormati (termasuk untuk smooth scroll, shimmer, dan
    animasi berbasis scroll).
[ ] Tidak ada horizontal scroll pada lebar 360px.
[ ] Tipografi cair, grid, dan navigasi teruji di breakpoint ponsel, tablet, dan desktop.
[ ] Reflow utuh pada zoom 200% dan lebar 320px; portrait & landscape tidak terpotong.
[ ] Modal, tabel, dan sticky CTA beradaptasi di layar kecil; input minimal 16px; safe-area aman.
[ ] Hover hanya aktif di perangkat pointer akurat; tampilan jelas di layar sentuh.
[ ] Tinggi viewport memakai dvh dengan fallback, area baca dibatasi, container queries aktif.
[ ] Gambar memiliki dimensi, alt, dan strategi lazy/eager loading yang tepat.
[ ] Animasi hanya menggunakan transform dan opacity (bebas layout reflow).
[ ] Jika dikonversi ke Next.js/React: state terisolasi (colocated), input memakai
    debounce, komponen berat di-lazy load, list besar tervirtualisasi, dan mutasi
    data memakai cache (SWR/TanStack Query) + Optimistic UI.

[Konten & Penyampaian]
[ ] Bebas placeholder teks, data palsu, dan testimoni karangan.
[ ] Data gambar contoh menggunakan sumber relevan dari Unsplash/Freepik/Pexels
    dengan atribusi dan fallback yang aman.
[ ] Bahasa konsisten mengikuti bahasa pengguna; data contoh ditandai jelas.
[ ] Balasan akhir ringkas: 1-2 kalimat tentang apa yang dibuat dan asumsi yang diambil.


================================================================================
11. OUTPUT DELIVERABLE & CLIENT HANDOVER PROTOCOL (Aturan Penyerahan Akhir)
================================================================================
- Format Serah Terima :
  * Default (Sketsa Awal): Serahkan pratinjau desain final dalam bentuk SATU berkas
    mandiri HTML + CSS (Tailwind) + JS murni yang siap langsung dibuka di browser
    oleh klien/user/developer.
  * Konversi Framework (Next.js / React / dll.): Apabila pengguna meminta konversi
    ke Next.js atau framework komponen lainnya, wajib lakukan kurasi ulang terhadap
    kestabilan dan keringanan komponen di browser (Batasi Re-render, Ringankan DOM,
    Animasi GPU transform/opacity, dan Data Instan via SWR/TanStack Query +
    Optimistic UI sesuai Bagian 7) sebelum menyerahkan struktur kode komponen.
- Validasi Brief      : Di bagian akhir respons penyerahan, wajib cantumkan
                        ringkasan singkat (2-4 poin) yang membuktikan bahwa setiap
                        keputusan desain (tema terpilih, teori warna, tata letak,
                        strategi loading, mekanisme scroll, dan arsitektur komponen)
                        telah selaras dengan brief dan keinginan spesifik klien/user,
                        disertai catatan apabila klien ingin melakukan penyesuaian
                        tahap berikutnya.
================================================================================