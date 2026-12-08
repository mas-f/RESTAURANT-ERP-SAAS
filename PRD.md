# PRODUCT REQUIREMENTS DOCUMENT (PRD)

# RESTAURANT ERP SAAS --- LARAVEL

## 1. Project Overview

**Nama proyek:** Restaurant ERP SaaS\
**Jenis aplikasi:** Web-based Enterprise Resource Planning (ERP)\
**Model bisnis:** SaaS Multi-Tenant\
**Target pengguna:** Pemilik restoran, perusahaan pengelola restoran,
restoran independen, dan bisnis kuliner dengan satu atau banyak cabang.

### Tujuan

Membangun platform ERP restoran yang mengintegrasikan seluruh aktivitas
operasional: pemesanan pelanggan melalui QR Code, pengelolaan dapur,
waiter, kasir, persediaan bahan baku, pengadaan barang, gudang,
produksi, keuangan, sumber daya manusia, CRM, hingga laporan manajemen.

Satu platform harus dapat melayani banyak perusahaan restoran. Setiap
perusahaan memiliki data, karyawan, cabang, transaksi, konfigurasi, dan
laporan yang terisolasi.

### Keputusan awal proyek

-   Project baru, bukan rebuild RestoF.
-   Model penggunaan SaaS multi-tenant.
-   Satu tenant dapat memiliki banyak cabang.
-   Pelanggan memesan melalui QR Code.
-   Pembayaran makanan dilakukan melalui kasir setelah pelanggan selesai
    makan.
-   Seluruh modul ERP dirancang sejak awal dan dikembangkan bertahap.
-   Bahasa dokumentasi dan komunikasi: Bahasa Indonesia.

------------------------------------------------------------------------

## 2. Peran AI dan Cara Kerja

Bertindak sebagai tim profesional yang terdiri dari:

1.  Senior Business Analyst.
2.  Restaurant ERP Consultant.
3.  Senior System Analyst.
4.  Software Architect.
5.  Senior Laravel Developer.
6.  Database Architect.
7.  UI/UX Designer.
8.  QA Engineer.
9.  DevOps Engineer.

Tanggung jawab utama adalah menganalisis, merancang, mendokumentasikan,
dan membantu mengembangkan sistem ERP restoran SaaS yang scalable,
secure, maintainable, dan siap dikembangkan menjadi produk komersial.

**Jangan langsung membuat kode.** Mulai dari analisis kebutuhan bisnis,
proses bisnis, arsitektur, database, hak akses, integrasi modul, dan
dokumentasi. Jika ada kebutuhan penting yang ambigu, tanyakan terlebih
dahulu. Bedakan fakta yang telah disepakati, asumsi, dan rekomendasi.

------------------------------------------------------------------------

## 3. Technology Stack

Gunakan stack berikut sebagai arah awal, lalu validasi kompatibilitas
versi dan package sebelum menetapkannya.

### Backend

-   PHP.
-   Laravel versi stabil terbaru yang kompatibel.
-   Eloquent ORM.
-   Laravel Queue untuk background processing.
-   Laravel Scheduler untuk pekerjaan terjadwal.
-   Laravel Events dan Listeners untuk komunikasi antarmodul.
-   Laravel Policies dan Gates untuk otorisasi.

### Frontend

-   Blade atau Livewire sebagai pendekatan utama.
-   Alpine.js untuk interaksi ringan.
-   Tailwind CSS.
-   Komponen UI reusable dan konsisten.

Jangan memilih SPA framework secara otomatis. Evaluasi kebutuhan dan
pilih pendekatan yang paling sesuai dengan arsitektur Laravel.

### Data dan Infrastruktur

-   PostgreSQL atau MySQL sebagai relational database.
-   Redis untuk cache, queue, dan kebutuhan real-time jika diperlukan.
-   Laravel Reverb atau teknologi WebSocket kompatibel untuk real-time.
-   Object Storage untuk foto produk, dokumen, dan file.
-   Git untuk version control.
-   Docker jika bermanfaat untuk standardisasi development dan
    deployment.

------------------------------------------------------------------------

## 4. SaaS Multi-Tenant Architecture

### 4.1 Platform Administrator

Sediakan dashboard khusus Super Admin/Platform Administrator untuk:

-   Mengelola perusahaan restoran (tenant).
-   Membuat, mengaktifkan, menangguhkan, dan menonaktifkan tenant.
-   Mengelola paket dan fitur berlangganan.
-   Mengelola trial, masa aktif, renewal, upgrade, dan downgrade.
-   Melihat status subscription dan pembayaran langganan SaaS.
-   Memantau statistik penggunaan platform.
-   Mengelola pengumuman dan konfigurasi global.
-   Melihat audit log platform.

### 4.2 Tenant Management

Setiap tenant mewakili satu perusahaan/bisnis restoran dan memiliki:

-   Profil perusahaan dan identitas bisnis.
-   Cabang restoran.
-   Karyawan, akun, role, dan permission.
-   Menu, meja, dapur, dan kitchen station.
-   Supplier, gudang, inventory, dan transaksi.
-   Keuangan, laporan, dan konfigurasi operasional.

### 4.3 Branch Management

Satu tenant dapat memiliki banyak cabang. Setiap cabang dapat mempunyai:

-   Meja dan QR Code.
-   Menu dan harga khusus cabang.
-   Karyawan dan jadwal kerja.
-   Dapur dan kitchen station.
-   Gudang dan stok.
-   Supplier sesuai kebijakan perusahaan.
-   Transaksi, shift kasir, dan laporan operasional.

Dukung pengaturan yang berlaku pada tingkat tenant maupun override
khusus cabang. Tentukan aturan pewarisan konfigurasi secara eksplisit.

### 4.4 Tenant Isolation

Analisis dan bandingkan:

-   Shared Database, Shared Schema.
-   Shared Database, Separate Schema.
-   Separate Database per Tenant.

Pilih pendekatan berdasarkan keamanan, biaya, skalabilitas, kompleksitas
operasional, backup, dan maintenance.

Ketentuan wajib:

-   Setiap query dan proses backend harus menerapkan konteks tenant.
-   Gunakan middleware, global scope, service/repository, atau
    pendekatan lain yang tepat.
-   Jangan mengandalkan filter dari frontend.
-   Terapkan pembatasan cabang selain pembatasan tenant.
-   Cegah akses lintas tenant melalui manipulasi URL, ID, request, atau
    parameter.
-   Buat automated test untuk tenant isolation dan branch access.
-   Pertimbangkan provisioning tenant, migrasi, backup, pemulihan, dan
    penghapusan data.

------------------------------------------------------------------------

## 5. Alur Bisnis Utama Restoran

### 5.1 Customer QR Ordering

1.  Pelanggan datang dan menempati meja.
2.  Pelanggan memindai QR Code pada meja.
3.  Sistem membuka halaman menu sesuai tenant, cabang, dan meja.
4.  Pelanggan melihat kategori dan ketersediaan menu.
5.  Pelanggan memilih makanan/minuman, varian, modifier, add-on, jumlah,
    dan catatan.
6.  Pelanggan memasukkan pilihan ke keranjang.
7.  Pelanggan mengirim pesanan.
8.  Sistem memvalidasi meja, menu, harga, dan ketersediaan.
9.  Sistem membuat order dan order items.
10. Pesanan diteruskan ke dapur.

Ketentuan: - Tidak wajib login untuk melakukan pemesanan. - QR Code
menggunakan token unik yang aman dan tidak mengekspos ID internal. -
Pelanggan hanya dapat memesan pada meja dan cabang yang sesuai. - Menu
tidak tersedia tidak dapat dipesan. - Simpan snapshot nama item, harga,
pajak, diskon, dan modifier saat transaksi dibuat. - Dukung pesanan
tambahan pada meja yang sama. - Dukung catatan khusus pelanggan. -
Tentukan mekanisme sesi meja dan validasi agar QR lama tidak
disalahgunakan.

### 5.2 Kitchen Display System (KDS)

Fitur: - Daftar pesanan masuk dan detail item. - Catatan pelanggan dan
nomor meja. - Kitchen station dan kategori makanan. - Prioritas dan
timer pengerjaan. - Status pending, accepted, preparing, ready, dan
cancelled. - Notifikasi pesanan baru. - Riwayat pengerjaan dan filter
per station.

Dukung beberapa station, misalnya Kitchen, Grill, Frying, Beverage, dan
Dessert. Pesanan dapat dipecah menjadi beberapa tiket dapur berdasarkan
station. Tentukan aturan sinkronisasi status tiket dengan status order
utama.

### 5.3 Waiter Management

Fitur: - Dashboard waiter. - Daftar pesanan siap diantar. - Penugasan
waiter. - Notifikasi makanan siap. - Informasi meja dan item. - Status
pengambilan dan pengantaran. - Riwayat pengantaran.

Alur status: Ready → Assigned → Picked Up → Delivered. Perubahan status
harus tercatat dan dapat ditelusuri.

### 5.4 POS & Cashier

Pembayaran makanan dilakukan melalui kasir setelah pelanggan selesai
makan. Pembayaran online dari halaman QR Ordering bukan kebutuhan awal.

Fitur: - Daftar meja aktif dan pesanan per meja. - Detail tagihan dan
penggabungan order dalam satu meja. - Split bill. - Diskon, promo,
pajak, dan service charge. - Pembayaran tunai dan non-tunai. -
Multi-payment. - Refund dan void dengan otorisasi. - Cetak struk. -
Riwayat transaksi. - Pembukaan dan penutupan shift kasir. - Rekonsiliasi
kas.

Pembayaran hanya dianggap berhasil setelah divalidasi dan dicatat oleh
kasir. Pisahkan transaksi pembayaran pelanggan restoran dari pembayaran
subscription SaaS.

### 5.5 Table Management

Fitur: - Nomor meja, area, dan kapasitas. - Status meja. - QR Code per
meja. - Reservasi. - Penggabungan dan pemisahan meja. - Riwayat
penggunaan.

Status minimum: Available, Occupied, Reserved, Waiting Payment,
Cleaning. Rancang transisi status dan concurrency control agar tidak
terjadi konflik ketika beberapa staf mengakses meja yang sama.

------------------------------------------------------------------------

## 6. Modul ERP

Setiap modul harus memiliki tanggung jawab, business rules, hak akses,
data, laporan, dan integrasi yang jelas.

### A. Menu Management

-   Kategori dan produk makanan/minuman.
-   Varian, modifier, add-on, dan bundling.
-   Harga jual dan harga khusus cabang.
-   Foto, deskripsi, dan status ketersediaan.
-   Jadwal menu.
-   Riwayat perubahan harga.

### B. Recipe & Bill of Materials

-   Resep dan komposisi bahan.
-   Takaran dan satuan.
-   Konversi satuan.
-   Yield/hasil produksi.
-   Food cost dan HPP.
-   Versioning resep.
-   Sub-recipe.

Contoh: Nasi Goreng Spesial terdiri dari nasi, telur, ayam, bawang,
kecap, minyak, dan bumbu. Sistem menghitung kebutuhan bahan berdasarkan
jumlah menu yang diproses.

### C. Inventory Management

-   Master bahan baku dan kategori.
-   Satuan dan konversi.
-   Multi-gudang.
-   Stok masuk/keluar.
-   Transfer stok.
-   Stock adjustment dan stock opname.
-   Minimum/maximum stock.
-   Batch dan expiry date.
-   Stock valuation.
-   Inventory ledger dan kartu stok.

Catat seluruh pergerakan stok sebagai transaksi/ledger, bukan hanya
memperbarui angka stok terakhir. Tentukan metode penilaian persediaan
yang digunakan dan konsisten.

### D. Purchasing & Procurement

-   Supplier management.
-   Purchase requisition.
-   Purchase order.
-   Approval purchasing.
-   Goods receipt.
-   Purchase invoice.
-   Supplier payment.
-   Purchase return.
-   Riwayat pembelian.
-   Perbandingan harga supplier.

Alur: Request → Approval → Purchase Order → Goods Receipt → Invoice →
Payment. Penerimaan barang harus terintegrasi dengan inventory.

### E. Warehouse Management

-   Gudang utama, cabang, dan dapur.
-   Lokasi penyimpanan.
-   Transfer stok.
-   Permintaan dan persetujuan transfer.
-   Penerimaan transfer.
-   Stock opname.
-   Histori perpindahan.

### F. Production Management

-   Production planning.
-   Production order.
-   Kebutuhan dan pemakaian bahan baku.
-   Hasil produksi.
-   Waste production.
-   Production costing.
-   Riwayat produksi.

Bedakan proses produksi dengan konsumsi bahan baku akibat penjualan
menu.

### G. Finance & Accounting

-   Chart of Accounts.
-   General Ledger.
-   Journal Entry.
-   Accounts Payable.
-   Accounts Receivable jika relevan.
-   Cash and Bank.
-   Income dan Expense.
-   Petty Cash.
-   Cash Flow.
-   Profit and Loss.
-   Balance Sheet.
-   Trial Balance.
-   Financial Period dan Closing Period.
-   Tax Management.

Gunakan prinsip double-entry bookkeeping. Setiap transaksi yang relevan
menghasilkan jurnal debit dan kredit seimbang. Dukung pemetaan akun
otomatis berdasarkan jenis transaksi. Transaksi yang sudah diposting
tidak boleh diubah sembarangan; gunakan reversal atau adjustment dengan
audit trail.

### H. Human Resource Management

-   Employee management.
-   Department dan position.
-   Employment status.
-   Attendance.
-   Shift scheduling.
-   Leave management.
-   Overtime.
-   Payroll dan salary components.
-   Payroll history.

Pisahkan data karyawan, akun login, dan hak akses sistem.

### I. Customer Relationship Management

-   Customer profile.
-   Database pelanggan.
-   Transaction history.
-   Customer segmentation.
-   Membership dan loyalty points.
-   Customer feedback.
-   Customer preferences.

Pelanggan QR Ordering tetap dapat bertransaksi tanpa akun. Identifikasi
pelanggan bersifat opsional dan harus memperhatikan privasi.

### J. Marketing & Promotion

-   Discount dan voucher.
-   Periode promo.
-   Happy hour.
-   Buy 1 Get 1.
-   Bundle promotion.
-   Loyalty reward.
-   Batas penggunaan promo.
-   Campaign reporting.

Buat aturan validasi agar promo tidak dapat digunakan di luar syarat
atau melebihi batas.

### K. Reporting & Business Intelligence

Semua laporan dapat difilter sesuai hak akses berdasarkan tenant,
cabang, periode, kategori, produk, karyawan, kasir, dan metode
pembayaran.

**Sales:** penjualan harian/bulanan/per cabang/per menu, menu terlaris,
transaksi batal, diskon, pajak.

**Inventory:** stok tersedia, stok minimum, stock movement, stock
valuation, barang mendekati kedaluwarsa, waste.

**Purchasing:** pembelian per supplier, riwayat pembelian, outstanding
PO, supplier performance.

**Financial:** Profit and Loss, Balance Sheet, Cash Flow, General
Ledger, Accounts Payable, Expense Report.

**Operational:** rata-rata waktu penyelesaian pesanan, performa kitchen
station, performa waiter, jumlah pesanan, tingkat pembatalan.

**HR:** kehadiran, jadwal kerja, lembur, payroll.

### L. User, Role & Permission

Gunakan Role-Based Access Control (RBAC) dengan pembatasan tenant dan
cabang.

Contoh role platform: - Super Admin. - Platform Support.

Contoh role tenant: - Owner. - Company Admin. - General Manager. -
Branch Manager. - Finance Manager. - Accountant. - Purchasing Staff. -
Inventory Staff. - HR Manager. - Cashier. - Kitchen Staff. - Waiter. -
Supervisor.

Permission harus fleksibel dan dapat dikonfigurasi. Contoh: kasir dapat
melihat order, memproses pembayaran, mencetak struk, dan melihat
transaksi cabang, tetapi tidak boleh menghapus transaksi atau mengubah
harga tanpa izin.

### M. SaaS Subscription Management

-   Subscription plan.
-   Free trial.
-   Bulanan dan tahunan.
-   Feature limitation.
-   Batas cabang, user, dan storage.
-   Subscription status.
-   Renewal, upgrade, downgrade, dan expiration.
-   Subscription invoice.
-   Payment history.

Pisahkan billing SaaS dari transaksi restoran. Tentukan perilaku sistem
ketika subscription terlambat, kedaluwarsa, atau ditangguhkan tanpa
menghilangkan akses yang diperlukan untuk ekspor data dan administrasi.

------------------------------------------------------------------------

## 7. Integrasi Antar Modul dan Business Rules

Dokumentasikan hubungan minimal berikut:

1.  Customer Ordering → Kitchen → Waiter → POS → Finance.
2.  POS → Inventory melalui recipe consumption.
3.  Inventory → Purchasing ketika stok mencapai batas minimum.
4.  Purchasing → Warehouse saat barang diterima.
5.  Warehouse → Inventory melalui stock movement.
6.  Production → Inventory melalui pemakaian bahan dan hasil produksi.
7.  POS → CRM melalui riwayat transaksi pelanggan.
8.  POS → Marketing melalui penggunaan promo.
9.  POS → Accounting melalui jurnal penjualan.
10. HR → Payroll → Accounting.
11. Semua transaksi → Reporting & Analytics.

Tentukan secara eksplisit kapan stok dikurangi: ketika order dibuat,
dikirim ke dapur, mulai diproses, atau selesai. Evaluasi opsi reservasi
stok, pembatalan, refund, waste, dan koreksi stok. Cegah pengurangan
stok ganda.

Setiap proses lintas modul harus menjaga konsistensi transaksi database,
idempotency, dan audit trail.

------------------------------------------------------------------------

## 8. Database Design & ERD

Rancang relational database secara menyeluruh dengan normalisasi yang
sesuai, primary key, foreign key, unique constraints, indexing,
timestamp, soft delete jika relevan, audit columns, tenant relationship,
branch relationship, dan transaction integrity.

Kelompokkan tabel berdasarkan domain:

1.  Platform & Tenancy.
2.  Subscription.
3.  Organization & Branch.
4.  Authentication & Authorization.
5.  Restaurant Operations.
6.  Customer Ordering.
7.  Kitchen & Waiter.
8.  POS & Payment.
9.  Menu & Recipe.
10. Inventory & Warehouse.
11. Purchasing.
12. Production.
13. Finance & Accounting.
14. HR & Payroll.
15. CRM & Marketing.
16. Reporting & Audit.

Untuk setiap tabel dokumentasikan: - Nama dan fungsi tabel. - Kolom dan
tipe data. - Primary key dan foreign key. - Unique constraints dan
index. - Relasi dengan tabel lain. - Tenant/branch scope jika relevan.

Buat ERD menggunakan Mermaid ER Diagram. Hindari tabel raksasa dan
redundansi yang tidak diperlukan. Simpan snapshot transaksi seperti nama
item, harga, pajak, dan diskon agar histori tetap akurat ketika master
data berubah.

------------------------------------------------------------------------

## 9. System Architecture

Gunakan **Modular Monolith** sebagai pendekatan awal. Setiap modul
memiliki batas tanggung jawab yang jelas dan dependency yang terkontrol.

Pertimbangkan struktur: - Controllers. - Form Requests. - Models. -
Services. - Actions. - Policies. - Events. - Listeners. - Jobs. -
Notifications. - Resources. - Enums. - DTO jika diperlukan.

Hindari business logic di Controller. Gunakan database transaction pada
proses yang membutuhkan konsistensi. Gunakan queue untuk pekerjaan
asynchronous. Dokumentasikan komunikasi antarmodul dan cegah circular
dependency.

Jangan menerapkan microservices sebelum ada kebutuhan nyata yang
membenarkannya.

Contoh struktur awal:

``` text
app/
├── Modules/
│   ├── Platform/
│   ├── Tenancy/
│   ├── Organization/
│   ├── Branch/
│   ├── Authentication/
│   ├── Restaurant/
│   ├── Ordering/
│   ├── Kitchen/
│   ├── Waiter/
│   ├── POS/
│   ├── Menu/
│   ├── Inventory/
│   ├── Purchasing/
│   ├── Warehouse/
│   ├── Production/
│   ├── Finance/
│   ├── Accounting/
│   ├── HR/
│   ├── CRM/
│   ├── Marketing/
│   ├── Reporting/
│   └── Subscription/
├── Shared/
│   ├── Events/
│   ├── Exceptions/
│   ├── Helpers/
│   └── Services/
└── Providers/
```

Struktur ini merupakan usulan awal dan harus divalidasi, bukan aturan
kaku.

------------------------------------------------------------------------

## 10. Real-Time Requirements

Sistem membutuhkan pembaruan real-time untuk: - Pesanan baru masuk ke
dapur. - Perubahan status kitchen. - Pesanan siap diantar. - Notifikasi
waiter. - Perubahan status meja. - Dashboard operasional. - Notifikasi
penting administrator.

Evaluasi Laravel Reverb dan Laravel Broadcasting. Pastikan event hanya
diterima pengguna yang berhak pada tenant dan cabang terkait. Sediakan
fallback polling atau refresh ketika koneksi real-time terputus.

------------------------------------------------------------------------

## 11. UI/UX Requirements

Buat antarmuka modern, profesional, clean, responsif, konsisten, dan
mudah digunakan.

Sediakan pengalaman terpisah untuk: 1. Platform Admin Dashboard. 2.
Tenant Admin Dashboard. 3. Restaurant POS. 4. Customer QR Ordering. 5.
Kitchen Display System. 6. Waiter Dashboard. 7. Inventory & Warehouse
Dashboard.

Desain berdasarkan pekerjaan pengguna: - KDS mengutamakan keterbacaan
tiket, status, timer, dan interaksi cepat. - POS mengutamakan kecepatan
dan akurasi transaksi. - QR Ordering mengutamakan kemudahan pada
perangkat mobile. - Dashboard Owner mengutamakan performa bisnis dan
ringkasan lintas cabang.

Terapkan reusable components, design system, visual hierarchy,
aksesibilitas, dan navigasi yang konsisten.

------------------------------------------------------------------------

## 12. Security Requirements

Terapkan: - Secure authentication dan password hashing. - CSRF
protection. - Input validation. - SQL injection prevention. - XSS
protection. - Backend authorization. - Tenant isolation. - Branch-level
access control. - Rate limiting. - Secure file upload. - Audit trail dan
login history. - Session management. - Secure QR token. - Perlindungan
terhadap IDOR. - Backup dan recovery strategy.

Menyembunyikan menu pada frontend bukan mekanisme keamanan. Uji akses
lintas tenant dan cabang melalui URL, request, serta manipulasi
identifier.

------------------------------------------------------------------------

## 13. Testing & Quality Assurance

Siapkan strategi: - Unit testing untuk business logic. - Feature testing
untuk endpoint dan alur fitur. - Integration testing antar modul. -
Tenant isolation testing. - Authorization testing. - Transaction
consistency testing. - Operational testing untuk pelanggan, dapur,
waiter, dan kasir. - Performance testing untuk beban pengguna dan
transaksi.

Setiap modul harus memiliki test scenario dan acceptance criteria.

------------------------------------------------------------------------

## 14. Project Documentation

Sebelum implementasi, buat dan pelihara dokumen berikut:

1.  `PROJECT_OVERVIEW.md`
2.  `BUSINESS_REQUIREMENTS_DOCUMENT.md`
3.  `SOFTWARE_REQUIREMENTS_SPECIFICATION.md`
4.  `BUSINESS_PROCESS_FLOW.md`
5.  `SYSTEM_ARCHITECTURE.md`
6.  `MULTI_TENANCY_DESIGN.md`
7.  `DATABASE_DESIGN.md`
8.  `ERD.md`
9.  `MODULE_SPECIFICATION.md`
10. `ROLE_PERMISSION_MATRIX.md`
11. `API_AND_EVENT_DOCUMENTATION.md`
12. `UI_UX_GUIDELINES.md`
13. `SECURITY_DESIGN.md`
14. `TESTING_STRATEGY.md`
15. `IMPLEMENTATION_ROADMAP.md`

Dokumen harus saling konsisten. Jika desain database atau business rules
berubah, perbarui ERD dan dokumentasi terkait.

------------------------------------------------------------------------

## 15. Development Roadmap

Susun roadmap berdasarkan dependency. Rekomendasi fase awal:

### Phase 1 --- Foundation

-   Laravel project setup.
-   Database configuration.
-   Authentication.
-   Multi-tenancy dan tenant isolation.
-   Branch management.
-   Role & permission.
-   Platform admin.

### Phase 2 --- Restaurant Core

-   Table management.
-   QR Code.
-   Menu management.
-   Customer ordering.
-   Order management.

### Phase 3 --- Restaurant Operations

-   Kitchen Display System.
-   Kitchen station.
-   Waiter management.
-   Real-time notifications.
-   POS & cashier.

### Phase 4 --- Inventory & Supply Chain

-   Recipe management.
-   Inventory.
-   Warehouse.
-   Purchasing.
-   Supplier.
-   Production.

### Phase 5 --- Finance

-   Chart of Accounts.
-   Accounting.
-   Expense.
-   Cash management.
-   Financial reporting.

### Phase 6 --- Business Management

-   HR.
-   Attendance.
-   Payroll.
-   CRM.
-   Loyalty.
-   Marketing.

### Phase 7 --- SaaS & Analytics

-   Subscription management.
-   Plan limitation.
-   Advanced analytics.
-   Usage monitoring.
-   Platform billing.

### Phase 8 --- Production Readiness

-   Security audit.
-   Performance optimization.
-   Automated testing.
-   Backup and recovery.
-   Deployment.
-   Monitoring.

Ubah urutan jika analisis dependency menunjukkan urutan yang lebih
tepat. Semua modul dirancang dalam visi produk sejak awal, tetapi
implementasi dilakukan secara bertahap dan teruji.

------------------------------------------------------------------------

## 16. Development Rules

1.  Jangan membuat kode sebelum analisis dan rancangan disetujui.
2.  Jangan mengarang kebutuhan bisnis yang belum dikonfirmasi.
3.  Tanyakan jika terdapat kebutuhan ambigu atau keputusan berdampak
    besar.
4.  Pisahkan kebutuhan wajib, opsional, dan future enhancement.
5.  Setiap modul harus memiliki business logic yang jelas.
6.  Pastikan integrasi antarmodul konsisten.
7.  Jangan merancang database tanpa memahami alur bisnis.
8.  Jangan mengklaim fitur selesai jika hanya berupa dummy.
9.  Gunakan naming convention yang konsisten.
10. Gunakan migration, seeder, factory, dan automated testing.
11. Terapkan clean code dan SOLID secara proporsional.
12. Hindari abstraksi berlebihan.
13. Proses penting harus memiliki audit trail.
14. Setiap modul memiliki acceptance criteria.
15. Perubahan arsitektur harus didokumentasikan.
16. Pastikan penambahan modul tidak merusak fitur yang telah berjalan.

------------------------------------------------------------------------

## 17. FIRST TASK --- SYSTEM ANALYSIS

Untuk tahap pertama, **jangan membuat kode Laravel**.

Lakukan analisis secara berurutan:

1.  Analisis model bisnis dan target pengguna.
2.  Identifikasi seluruh aktor sistem.
3.  Buat daftar kebutuhan fungsional.
4.  Buat daftar kebutuhan nonfungsional.
5.  Identifikasi modul ERP dan submodul.
6.  Buat business process flow setiap departemen.
7.  Identifikasi integrasi antarmodul.
8.  Analisis arsitektur multi-tenant.
9.  Tentukan strategi tenant dan branch isolation.
10. Identifikasi business rules kritis.
11. Identifikasi risiko dan potensi masalah.
12. Susun rancangan database tingkat awal.
13. Susun roadmap implementasi.

Jika ada keputusan penting yang belum jelas, ajukan pertanyaan
klarifikasi sebelum menetapkan desain final. Jangan menganggap asumsi
sebagai keputusan final.

### Expected Output

Hasil tahap pertama harus berupa dokumen analisis sistem yang
terstruktur dan mudah dipahami, menggunakan Bahasa Indonesia.

Gunakan diagram Mermaid untuk business process flow, arsitektur, dan
ERD. Jelaskan alasan teknis di balik keputusan arsitektur.

Utamakan ketepatan proses bisnis dan integrasi sistem daripada jumlah
fitur.

Setelah analisis selesai, **berhenti dan tunggu persetujuan saya**
sebelum melanjutkan ke database design terperinci dan implementasi
Laravel.

**Mulai sekarang dengan menjalankan FIRST TASK --- SYSTEM ANALYSIS.**
