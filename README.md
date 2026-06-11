# Sistem SmartRetail

Sistem SmartRetail adalah aplikasi untuk mengelola transaksi penjualan, manajemen produk & stok, dan laporan penjualan di toko retail.

---

## 📋 Dokumentasi Diagram Sistem

### 1. Context Diagram - Sistem SmartRetail

![Context Diagram](context_diagram.png)

#### Penjelasan:
Context diagram menunjukkan gambaran umum interaksi antara entitas eksternal dengan Sistem SmartRetail.

**Entitas Eksternal:**
- **Admin**: Pengguna dengan akses pengelolaan data produk dan user
- **Kasir**: Pengguna yang menangani transaksi penjualan
- **Manajer**: Penerima laporan penjualan berkala

**Alur Data:**
- **Admin → Sistem**: Input Data Produk & User
- **Sistem → Admin**: Laporan Stok & Konfirmasi
- **Kasir → Sistem**: Input Data Transaksi
- **Sistem → Kasir**: Cetak Struk Belanja
- **Sistem → Manajer**: Laporan Penjualan Berkala

---

### 2. Use Case Diagram - Sistem SmartRetail

![Use Case Diagram](use_case_diagram.png)

#### Penjelasan:
Use case diagram menunjukkan interaksi antara aktor dengan fitur-fitur yang tersedia dalam sistem.

**Aktor:**
- **Admin**: Pengguna dengan akses pengelolaan data produk dan pengguna
- **Kasir**: Pengguna yang menangani transaksi penjualan
- **Manajer**: Pengguna yang hanya memiliki akses untuk melihat laporan

**Fitur Utama Sistem:**
1. **Kelola Data Produk & Stok**: Menambah, mengubah, atau menghapus data produk dan stok (diakses oleh Admin)
2. **Kelola Data Pengguna**: Mengelola data akun pengguna sistem (diakses oleh Admin; menggunakan `<<include>>` ke Kelola Data Produk & Stok)
3. **Input Transaksi Penjualan**: Mencatat transaksi penjualan saat pelanggan membeli (diakses oleh Kasir)
4. **Cetak Struk**: Mencetak struk belanja untuk pelanggan (diakses oleh Kasir)
5. **Lihat Laporan Penjualan**: Melihat laporan penjualan berkala (diakses oleh Manajer)

**Relasi:**
- Garis solid dengan panah menunjukkan interaksi langsung pengguna dengan fitur
- Garis dashed dengan `<<include>>` menunjukkan Kelola Data Pengguna memerlukan akses ke fitur Kelola Data Produk & Stok

---

### 3. Entity Relationship Diagram (ERD) - Struktur Database

![ERD Diagram](erd_diagram.png)

#### Penjelasan:
ERD menunjukkan struktur database dan relasi antar tabel dalam sistem.

**Tabel dan Atribut:**

**1. Tabel `USER`** (Data Pengguna Sistem)
| Atribut | Tipe | Keterangan |
|---|---|---|
| `id_user` | INT | Primary Key |
| `nama` | string | Nama lengkap pengguna |
| `email` | string | Email pengguna |
| `role` | string | Peran pengguna (Admin/Kasir/Manajer) |

**2. Tabel `PRODUK`** (Data Produk)
| Atribut | Tipe | Keterangan |
|---|---|---|
| `id_produk` | INT | Primary Key |
| `nama_produk` | string | Nama produk |
| `harga` | int | Harga satuan produk |
| `stok` | int | Jumlah stok tersedia |
| `id_kategori` | INT | Foreign Key → KATEGORI |

**3. Tabel `KATEGORI`** (Kategori Produk)
| Atribut | Tipe | Keterangan |
|---|---|---|
| `id_kategori` | INT | Primary Key |
| `nama_kategori` | string | Nama kategori produk |

**4. Tabel `TRANSAKSI`** (Catatan Transaksi)
| Atribut | Tipe | Keterangan |
|---|---|---|
| `id_transaksi` | INT | Primary Key |
| `tanggal` | date | Tanggal transaksi |
| `total_harga` | int | Total harga keseluruhan |
| `id_user` | INT | Foreign Key → USER |

**5. Tabel `DETAIL_TRANSAKSI`** (Detail Item per Transaksi)
| Atribut | Tipe | Keterangan |
|---|---|---|
| `id_detail` | INT | Primary Key |
| `id_transaksi` | INT | Foreign Key → TRANSAKSI |
| `id_produk` | INT | Foreign Key → PRODUK |
| `jumlah` | int | Jumlah item yang dibeli |
| `subtotal` | int | Total harga untuk item tersebut |

**Relasi Tabel:**
- `USER` → `TRANSAKSI`: Satu pengguna dapat memproses banyak transaksi (relasi 1:N via `id_user`)
- `TRANSAKSI` → `DETAIL_TRANSAKSI`: Satu transaksi memiliki banyak detail item (relasi 1:N)
- `PRODUK` → `DETAIL_TRANSAKSI`: Satu produk dapat termasuk dalam banyak detail transaksi (relasi 1:N via `id_produk`)
- `KATEGORI` → `PRODUK`: Satu kategori mengelompokkan banyak produk (relasi 1:N via `id_kategori`)

---

### 4. Data Flow Diagram (DFD) - Alur Data Sistem

![DFD Diagram](dfd_diagram.png)

#### Penjelasan:
DFD menunjukkan alur data yang mengalir antar proses, entitas, dan data store dalam sistem.

**Entitas:**
- **Admin**: Menginput data produk ke sistem
- **Kasir**: Menginput data penjualan dan menerima struk belanja
- **Manajer**: Menerima laporan penjualan

**Proses:**

**1.0 Kelola Produk**
- Menerima input data produk dari Admin
- Menyimpan dan memperbarui data ke **D1: Produk**

**2.0 Transaksi Penjualan**
- Menerima input penjualan dari Kasir
- Mengecek stok & harga dari **D1: Produk**
- Mengupdate stok di **D1: Produk** setelah transaksi
- Menyimpan transaksi ke **D2: Transaksi**
- Mengirimkan struk belanja kembali ke Kasir

**3.0 Pembuatan Laporan**
- Mengambil data transaksi dari **D2: Transaksi**
- Menghasilkan laporan penjualan untuk Manajer

**Data Store:**
- **D1: Produk** — Menyimpan data produk dan stok
- **D2: Transaksi** — Menyimpan riwayat seluruh transaksi

---

## 🔧 Fitur Utama Sistem

- ✅ **Manajemen Produk & Stok**: CRUD data produk, harga, dan stok secara real-time
- ✅ **Manajemen Pengguna**: Kelola akun dengan role-based access (Admin/Kasir/Manajer)
- ✅ **Proses Transaksi Penjualan**: Input pesanan dan pembayaran oleh kasir
- ✅ **Cetak Struk Belanja**: Generate struk otomatis setiap transaksi selesai
- ✅ **Update Stok Otomatis**: Stok berkurang otomatis setiap terjadi transaksi
- ✅ **Laporan Penjualan Berkala**: Rekap penjualan yang dapat diakses Manajer

---

## 💾 Struktur Database

Sistem menggunakan 5 tabel utama:
1. **USER** — Data pengguna sistem
2. **KATEGORI** — Kategori produk
3. **PRODUK** — Data produk dan stok
4. **TRANSAKSI** — Catatan setiap transaksi
5. **DETAIL_TRANSAKSI** — Detail item per transaksi

Relasi antar tabel dirancang untuk memastikan integritas data dan kemudahan dalam pembuatan laporan penjualan.

---

Dibuat sebagai dokumentasi Sistem SmartRetail.
