================================================================================
GLOBAL CODING STANDARDS & ARCHITECTURE RULES
================================================================================
Terapkan prinsip Clean Code, Modularitas, dan Separation of Concerns (SoC) 
secara ketat pada setiap pengembangan web. Tujuan utamanya adalah menjaga 
ukuran file tetap ringkas (maksimal 150-200 baris per file), mudah dibaca oleh 
tim, serta memisahkan tanggung jawab antara tampilan, logika bisnis, dan akses data.


================================================================================
1. STRUKTUR FOLDER STANDAR (Directory Blueprint)
================================================================================
Selalu ikuti struktur folder berikut saat membuat atau memodifikasi file:

src/
├── app/ (atau pages/)   # Entry point halaman (page.js) yang merakit sections
├── components/          # UI Sections per halaman & komponen reusable (murni tampilan)
│   └── homepage/        # Contoh pengelompokan section berdasarkan nama halaman
│       ├── SectionNavbar.js
│       ├── SectionHero.js
│       ├── SectionContent.js
│       └── SectionFooter.js
├── hooks/               # Custom hooks (orchestrator & sub-hooks)
├── repositories/        # Query database & pemanggilan API eksternal (Supabase, dll.)
└── lib/                 # Pure functions, formatters, & helpers kecil


================================================================================
2. PEMISAHAN UI & LOGIC (Separation of Concerns)
================================================================================
- Dilarang menaruh business logic, state management kompleks, maupun pemanggilan 
  API/database secara langsung di dalam komponen UI.
- UI Components (components/[nama-halaman]/): Fokus murni pada tampilan 
  (presentation) dan interaksi pengguna. Pecah setiap halaman ke dalam subfolder 
  spesifik dengan awalan nama Section... (contoh: SectionNavbar.js, SectionHero.js, 
  SectionContent.js, SectionFooter.js).
- Halaman Utama (page.js): File page.js hanya bertugas mengimpor dan menyusun ulang 
  seluruh komponen Section* tersebut secara bersih tanpa menuliskan kode tampilan 
  yang panjang di dalamnya.
- Logic Layer (hooks/): Seluruh state, event handler, dan alur logika halaman 
  wajib diekstrak ke dalam Custom Hooks.


================================================================================
3. HIERARKI & MODULARITAS LOGIC (2 Tingkat Pemisahan)
================================================================================
Hindari membuat satu hook raksasa yang menangani terlalu banyak tugas (God Hook). 
Pecah logika menjadi dua tingkatan:

[A. Utility & Pure Functions (lib/ atau utils/) - Fungsi Kecil]
- Tempatkan fungsi-fungsi pembantu (helper) yang bersifat murni (pure functions), 
  tidak bergantung pada React state, dan dapat digunakan ulang (reusable).
- Contoh: Konversi mata uang (formatCurrency), pemformatan tanggal, validasi 
  input, atau kalkulasi matematika sederhana.

[B. Modular Hooks & Composable Hooks (hooks/) - Fungsi Besar]
- Jangan menggabungkan seluruh alur bisnis dalam satu file hook (misalnya 
  menyatukan manajemen keranjang, kalkulasi total, dan panggilan API dalam satu 
  useTransaction yang panjang).
- Pecah hook besar menjadi beberapa sub-hooks berdasarkan tanggung jawab tunggal 
  (Single Responsibility):
  * useCartLogic          : Khusus manipulasi item keranjang
  * usePriceCalculation   : Khusus kalkulasi diskon, pajak, dan subtotal
  * useTransactionSubmit  : Khusus pengiriman data transaksi & penanganan response
- Hook Utama (Orchestrator): Gabungkan sub-hooks tersebut ke dalam satu hook 
  utama (misalnya useTransaction) sebagai pintu masuk tunggal bagi komponen UI.


================================================================================
4. AKSES DATA & ERROR HANDLING (repositories/ vs hooks/)
================================================================================
- Dilarang keras melakukan pemanggilan query database atau SDK secara langsung 
  (contoh: supabase.from('products')) di dalam komponen UI maupun di dalam hooks.
- Repository Layer (repositories/): Seluruh interaksi dengan database atau 
  external API wajib diisolasi ke dalam folder ini (contoh: productRepository.ts, 
  transactionRepository.ts). Repository hanya bertugas mengambil/mengirim data dan 
  melempar error (throw error) jika gagal.
- Hook Layer (hooks/): Bertugas memanggil fungsi yang disediakan oleh repository, 
  menangkap error (try-catch), mengatur state isLoading dan error, lalu 
  meneruskannya ke komponen UI agar sumber data mudah dipelihara (maintainable) 
  dan diganti sewaktu-waktu tanpa mengubah logika UI.


================================================================================
5. STANDAR DOKUMENTASI & KOMENTAR KODE
================================================================================
- Setiap file wajib diawali dengan komentar path/nama file di baris paling atas.
- Setiap fungsi atau blok logika utama wajib dilengkapi komentar ringkas yang 
  menjelaskan tujuan/kegunaan fungsi tersebut sebelum deklarasi kodenya, agar 
  pengembang lain dapat memahami alur kode dengan cepat.

[Contoh Standar Penulisan di dalam Hook]
// hooks/useCart.js

// Fungsi 1: Mengatur state buka/tutup modal keranjang belanja
const handleToggleCartModal = () => {
  setIsOpen((prev) => !prev);
};

// Fungsi 2: Mengambil dan memfilter daftar produk yang masuk ke keranjang
const getCartItems = () => {
  return items.filter((item) => item.quantity > 0);
};
================================================================================

================================================================================
6. KEAMANAN & VALIDASI INPUT (Input Validation, Sanitization & Credentials)
================================================================================
- Wajib membuat fungsi validasi dan sanitasi kecil yang terisolasi di dalam 
  folder `lib/` (misalnya `lib/validators.js` atau `lib/sanitizers.js`) untuk 
  memverifikasi seluruh data masukan pengguna sebelum diproses oleh `hooks/` 
  maupun dikirim ke `repositories/`.

- Validasi Format & Tipe Data Ketat:
  * Email             : Wajib memverifikasi format email yang valid (memiliki 
                        tanda `@`, domain yang sah, dan tanpa spasi ilegal).
  * Numerik           : Input yang hanya menerima angka (umur, harga, stok, 
                        jumlah item, nomor telepon) wajib dipastikan bertipe 
                        angka murni; tolak atau bersihkan karakter string lain.
  * Batas & Wajib Isi : Cek panjang karakter minimum/maksimum dan pastikan field 
                        wajib tidak kosong atau hanya berisi spasi (`trim()`).

- Keamanan Kredensial & Password:
  * Dilarang keras menyimpan password dalam bentuk teks biasa (plain text) ke 
    dalam database maupun mencetaknya di log/console.
  * Setiap input password wajib di-hash terlebih dahulu di sisi server (Server 
    Actions / API Route / Auth Provider resmi seperti Supabase Auth) menggunakan 
    algoritma hashing standar industri (bcrypt atau Argon2) sebelum disimpan.
  * Terapkan validasi kekuatan minimum password (misal: minimal 8 karakter) 
    di fungsi validator (`lib/validators.js`) sebelum dikirim ke server.

- Perlindungan Terhadap Injeksi (SQL Injection & XSS / Script Injection):
  * Sanitasi String (Anti-XSS) : Bersihkan atau escape tag HTML dan karakter 
    berbahaya (`<`, `>`, `script`, `onerror`, `javascript:`) dari input teks 
    sebelum disimpan atau ditampilkan kembali ke UI.
  * Anti-SQL Injection         : Dilarang keras menyusun query SQL dengan 
    menggabungkan string input pengguna secara mentah (string concatenation). 
    Seluruh operasi database di `repositories/` wajib menggunakan Parameterized 
    Queries atau Query Builder bawaan SDK resmi (seperti Supabase Client / 
    Drizzle ORM) setelah data melewati fungsi validasi di `lib/`.
================================================================================