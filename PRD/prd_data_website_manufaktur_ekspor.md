# Product Requirements Document (PRD) & Data Industri
## Website Company Profile: Perusahaan Manufaktur & Ekspor-Impor Lokal

---

## Bagian 1: Data & Karakteristik Industri Manufaktur Ekspor-Impor

Pembeli internasional (*overseas buyers*) tidak membeli berdasarkan desain yang sekadar artistik, melainkan berdasarkan **kepercayaan, transparansi kapasitas, dan data teknis**. Berikut adalah data karakteristik serta istilah standar industri yang wajib dimasukkan ke dalam konten website:

### 1. Indikator Kinerja & Data Bisnis Standar (B2B Metrics)
| Parameter Bisnis | Contoh Data Realistis (Skala Menengah) | Fungsi di Website |
| :--- | :--- | :--- |
| **Kapasitas Produksi** | 250 – 500 Metrik Ton (MT) / bulan | Membuktikan pabrik mampu memenuhi pesanan skala besar secara rutin. |
| **Minimum Order Quantity (MOQ)** | 1 x 20ft FCL (*Full Container Load*) atau ±18 Ton | Menyaring calon pembeli serius agar tidak membuang waktu tim *sales*. |
| **Lead Time Produksi** | 14 – 21 hari kerja setelah DP diterima | Memberi kepastian jadwal pengiriman kepada importir. |
| **Negara Tujuan Ekspor** | 12+ Negara (AS, Jerman, Jepang, UEA, Belanda) | Menjadi bukti sosial (*social proof*) bahwa produk sudah lolos regulasi ketat. |
| **Sertifikasi Wajib** | ISO 9001, HACCP, Halal, Phytosanitary, SVLK | Syarat mutlak agar barang bisa masuk ke pelabuhan negara tujuan. |

### 2. Istilah Teknis Ekspor-Impor yang Wajib Ada
* **HS Code (*Harmonized System Code*):** Kode klasifikasi internasional untuk produk perdagangan (misal: `0904.11` untuk lada). Pembeli mencarinya untuk menghitung pajak bea masuk di negara mereka.
* **Incoterms (*International Commercial Terms*):** Syarat pengiriman barang, seperti **FOB** (*Free On Board* — penjual menanggung biaya hingga barang naik ke kapal di pelabuhan asal) dan **CIF** (*Cost, Insurance, and Freight* — penjual menanggung biaya hingga pelabuhan tujuan).
* **COA (*Certificate of Analysis*):** Dokumen hasil uji laboratorium yang merinci spesifikasi teknis produk (kadar air, kemurnian, dll.).
* **OEM / Private Label:** Layanan di mana pabrik memproduksi barang menggunakan merek dan kemasan milik klien luar negeri.

---

## Bagian 2: Product Requirements Document (PRD)

### 1. Identitas Studi Kasus (Perusahaan Fiktif untuk Portofolio)
* **Nama Perusahaan:** PT Nusantara Bumi Ekspor (NBE Global)
* **Tagline:** *Delivering Indonesia's Finest Agricultural Commodities to the Global Market*
* **Bidang Usaha:** Manufaktur & Eksportir Produk Turunan Kelapa & Rempah Olahan (*Desiccated Coconut, Virgin Coconut Oil, & Organic Spices*)
* **Lokasi Pabrik:** Kawasan Industri Banyuwangi / Gresik, Jawa Timur, Indonesia
* **Pelabuhan Muat (*Port of Loading*):** Tanjung Perak (Surabaya)

### 2. Tujuan Produk (*Objective*)
Membangun website *company profile* B2B multibahasa (Inggris & Indonesia) yang berfungsi sebagai katalog digital, pusat verifikasi kredibilitas pabrik, dan mesin penghasil prospek (*lead generation*) melalui formulir permintaan penawaran harga (*Request for Quotation / RFQ*).

### 3. Target Pengguna (*User Persona*)
1. **Importir & Distributor Luar Negeri:** Mencari pemasok tangan pertama (*direct manufacturer*) dengan harga pabrik yang kompetitif dan sertifikasi ekspor lengkap.
2. **Procurement Manager (Perusahaan FMCG/Makanan):** Membutuhkan spesifikasi teknis produk yang akurat, sampel uji laboratorium, dan kepastian kapasitas suplai jangka panjang.

### 4. Arsitektur Informasi (*Sitemap*)
1. **Home (Beranda):** *Hero section* dengan visual pabrik, angka statistik utama, kategori produk unggulan, standar sertifikasi, dan CTA menuju RFQ.
2. **About Us (Tentang Kami):** Profil perusahaan, kapasitas mesin & luas pabrik, lini masa ekspansi ekspor, dan komitmen keberlanjutan (*sustainability*).
3. **Products (Katalog Produk):** Daftar komoditas beserta spesifikasi teknis mendalam (HS Code, kadar air, kemasan, masa simpan) dan tombol unduh *Product Spec Sheet (PDF)*.
4. **Quality & Compliance (Kualitas & Legalitas):** Galeri sertifikat resmi (ISO, HACCP, Halal, FDA) dan alur *Quality Control* dari bahan baku hingga masuk ke kontainer.
5. **Export Process (Alur Ekspor):** Penjelasan *Incoterms* (FOB/CIF), metode pembayaran (L/C, T/T), jenis kontainer (20ft/40ft), dan estimasi waktu pengiriman.
6. **Request a Quote / Contact (Minta Penawaran):** Formulir interaktif RFQ dan informasi kontak kantor pusat serta pabrik.

### 5. Spesifikasi Fitur Fungsional (*Functional Requirements*)

| Kode | Nama Fitur | Deskripsi & Kriteria Penerimaan (*Acceptance Criteria*) | Prioritas |
| :--- | :--- | :--- | :--- |
| **FR-01** | **Language Switcher (EN / ID)** | Pengguna dapat mengganti bahasa seluruh antarmuka antara Bahasa Inggris (default) dan Bahasa Indonesia secara instan tanpa merusak tata letak. | Tinggi |
| **FR-02** | **Interactive Product Spec & Filter** | Produk dapat difilter berdasarkan kategori. Setiap halaman detail produk wajib menampilkan tabel spesifikasi (HS Code, Grade, Moisture, Packaging, MOQ). | Tinggi |
| **FR-03** | **Smart RFQ Form (Request for Quotation)** | Formulir kontak khusus B2B dengan input: Nama Perusahaan, Negara Tujuan, Pilihan Produk, Volume Pesanan (MT/Kontainer), Pilihan Incoterms (FOB/CIF), dan opsi *Request Free Sample*. | Tinggi |
| **FR-04** | **Downloadable Catalog & COA** | Tombol bagi pengunjung untuk mengunduh brosur perusahaan (PDF) atau contoh dokumen *Certificate of Analysis* setelah mengisi nama dan email bisnis. | Sedang |
| **FR-05** | **Container Load Estimator (Nilai Plus Portofolio)** | Kalkulator sederhana di mana pembeli memilih produk dan jumlah tonase, lalu sistem otomatis menghitung estimasi kebutuhan kontainer (misal: `18 Ton = 1x 20ft FCL`). | Sedang |
| **FR-06** | **Floating WhatsApp Business / WeChat** | Tombol akses cepat ke tim *Export Sales* untuk komunikasi instan lintas zona waktu. | Rendah |

### 6. Kebutuhan Non-Fungsional & Desain (*UI/UX & Tech Specs*)
* **Gaya Visual (*Look & Feel*):** *Corporate Industrial Modern*. Palet warna dominan *Deep Navy* (`#0F172A`) atau *Forest Green* (`#14532D`) dipadukan dengan *Slate Grey* (`#475569`) dan aksen *Amber/Gold* (`#D97706`).
* **Tipografi:** *Plus Jakarta Sans* atau *Inter* untuk judul, serta *IBM Plex Sans* atau *Roboto* untuk tabel data teknis agar angka terbaca presisi.
* **Performa & SEO:** Waktu muat halaman (*load time*) di bawah 2,5 detik; optimasi SEO pada kata kunci komoditas (misal: *"Bulk Desiccated Coconut Supplier Indonesia"*).
* **Responsivitas:** Tampilan tabel spesifikasi teknis harus tetap mudah dibaca pada perangkat *mobile* (menggunakan *horizontal scroll* atau tata letak *card* adaptif).

---

## Bagian 3: Konten & Copywriting Siap Pakai (EN & ID)

### 1. Hero Section (Beranda)
* **English (Default):**
  * **Headline:** Trusted Indonesian Manufacturer & Global Exporter of Premium Coconut & Spice Derivatives
  * **Sub-headline:** Operating a 15,000 m² ISO & HACCP certified facility with a monthly production capacity of 450 Metric Tons. Direct from farm to global ports.
  * **Primary CTA:** Request a Quote (RFQ)
  * **Secondary CTA:** Download Product Catalog
* **Bahasa Indonesia:**
  * **Headline:** Produsen & Eksportir Terpercaya Komoditas Kelapa & Rempah Berkualitas Global
  * **Sub-headline:** Beroperasi di fasilitas seluas 15.000 m² bersertifikat ISO & HACCP dengan kapasitas produksi 450 Metrik Ton per bulan. Langsung dari pabrik ke pelabuhan dunia.
  * **Primary CTA:** Minta Penawaran Harga
  * **Secondary CTA:** Unduh Katalog Produk

### 2. Key Metrics Section (Statistik Perusahaan)
* **450+ MT:** Monthly Production Capacity / Kapasitas Produksi Bulanan
* **18 Countries:** Global Export Destinations / Negara Tujuan Ekspor
* **100% Traceable:** Direct Farmer Partnership / Kemitraan Petani Langsung
* **14 Days:** Average Production Lead Time / Rata-rata Waktu Produksi

### 3. Contoh Data Katalog Produk (Tabel Spesifikasi)

#### Produk 1: High-Fat Desiccated Coconut (Kelapa Parut Kering)
| Parameter | Specification (EN) | Spesifikasi (ID) |
| :--- | :--- | :--- |
| **HS Code** | `0801.11.00` | `0801.11.00` |
| **Grade** | Fine & Medium Grade | Grade Halus & Sedang |
| **Fat Content** | 65% ± 3% | 65% ± 3% |
| **Moisture Content** | Max 3.0% | Maksimal 3,0% |
| **Shelf Life** | 12 Months in cool, dry storage | 12 Bulan di penyimpanan sejuk & kering |
| **Packaging** | 25 kg / 50 kg Multi-wall Kraft Paper Bag with inner PE liner | Karung Kertas Kraft 25 kg / 50 kg dengan lapisan dalam PE |
| **Container Load** | 12.5 MT (20ft FCL) / 26 MT (40ft HC) | 12,5 MT (20ft FCL) / 26 MT (40ft HC) |
| **MOQ** | 1 x 20ft FCL (12.5 Metric Tons) | 1 x 20ft FCL (12,5 Metrik Ton) |

#### Produk 2: Organic Virgin Coconut Oil (VCO)
| Parameter | Specification (EN) | Spesifikasi (ID) |
| :--- | :--- | :--- |
| **HS Code** | `1513.11.00` | `1513.11.00` |
| **Process** | Cold-Pressed, Centrifuge, Unrefined | Peras Dingin (*Cold-Pressed*), Tanpa Pemurnian Kimia |
| **Free Fatty Acid (FFA)** | Max 0.1% (as Lauric Acid) | Maksimal 0,1% (sebagai Asam Laurat) |
| **Lauric Acid** | 48% – 53% | 48% – 53% |
| **Moisture & Impurities** | Max 0.1% | Maksimal 0,1% |
| **Packaging** | 190 kg Steel Drum / 920 kg IBC Tote / OEM Glass Jar | Drum Baja 190 kg / IBC Tote 920 kg / Botol Kaca OEM |
| **MOQ** | 1 x 20ft FCL (15.2 Metric Tons / 80 Drums) | 1 x 20ft FCL (15,2 Metrik Ton / 80 Drum) |

### 4. Struktur Form RFQ (*Request for Quotation*)
Gunakan daftar *field* berikut saat mendesain komponen formulir penawaran:
1. **Full Name / Nama Lengkap** *(Text Input - Required)*
2. **Company Name / Nama Perusahaan** *(Text Input - Required)*
3. **Business Email / Email Bisnis** *(Email Input - Required)*
4. **Destination Country & Port / Negara & Pelabuhan Tujuan** *(Text Input - e.g., Rotterdam, Netherlands)*
5. **Product Interest / Pilihan Produk** *(Multi-select Dropdown: Desiccated Coconut, Virgin Coconut Oil, Black Pepper, Cloves)*
6. **Estimated Order Quantity / Estimasi Volume** *(Number Input + Unit: Metric Tons / 20ft Container / 40ft Container)*
7. **Preferred Incoterms / Syarat Pengiriman** *(Radio Button: FOB Tanjung Perak / CIF Destination Port / EXW Factory)*
8. **Additional Requirements / Kebutuhan Tambahan** *(Checkbox: Request Product Sample, Request COA Document, OEM / Private Label Packaging)*