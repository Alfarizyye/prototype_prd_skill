# Acceptance Criteria — Access by KAI (E-Wallet Payment Status & Recovery)

> **Sumber Kebenaran (*Single Source of Truth*)**: Dokumen ini merinci kriteria penerimaan (*Acceptance Criteria*) untuk proyek **Fitur Kejelasan Status Pembayaran E-Wallet pada Access by KAI** (*E-Wallet Payment Status & Recovery*), selaras dengan PRD di [README.md](file:///d:/Semester%207/Rekayasa%20Interaksi/prd_skill/README.md), [SKILL.md](file:///d:/Semester%207/Rekayasa%20Interaksi/prd_skill/.agent/skills/access-by-kai-ux/SKILL.md), dan implementasi aktual di `src/`.

---

## 1. Tujuan & Format Evaluasi

Dokumen ini digunakan oleh Product Manager, Desainer UX, Frontend Developer, dan QA Engineer untuk memvalidasi apakah setiap fitur telah memenuhi kebutuhan produk menggunakan format:
- **ID Kriteria** (`AC-01` s/d `AC-06` sesuai PRD asli + sub-kriteria teknis).
- **Given / When / Then** (skenario pengujian deterministik).
- **Status Implementasi** yang jujur berdasarkan kondisi kode aktual saat ini.

---

## 2. Acceptance Criteria Utama (PRD: AC-01 s/d AC-06)

### AC-01 — Status Pembayaran (`FR-01`, `UX-02`, `NFR-01`)
> *Pengguna dapat melihat status pembayaran yang sesuai dengan hasil konfirmasi transaksi dari penyedia pembayaran.*

| Sub-ID | Kriteria (Given / When / Then) | Referensi Implementasi | Status |
|---|---|---|---|
| **AC-01.1** | **Given** transaksi berada pada salah satu dari 4 status (`Success`, `Pending`, `Failed`, `Unknown`), **When** halaman status atau `Detail Transaksi` dibuka, **Then** sistem menampilkan `PaymentStatusBadge` dengan warna, ikon Lucide, dan teks label eksplisit (`BERHASIL`, `SEDANG DIPROSES`, `GAGAL`, `BELUM DAPAT DIPASTIKAN`). | `StatusBadge.jsx`, `formatters.js`, `TransactionContext.jsx` | **PASSED** |
| **AC-01.2** | **Given** status berubah melalui `DemoControlBar`, `PaymentProcessingPage`, atau tombol verifikasi status, **When** pengguna berpindah halaman (`Home`, halaman status, `Detail Transaksi`), **Then** seluruh halaman menampilkan status yang sama dari satu sumber state (`TransactionContext`). | `TransactionContext.jsx` + `localStorage` | **PASSED** |
| **AC-01.3** | **Given** status transaksi adalah `Pending` atau `Unknown`, **When** pengguna berada di `HomePage`, **Then** banner peringatan dinamis tampil di bagian atas Beranda dengan ID transaksi dan dapat diklik menuju halaman status terkait. | `HomePage.jsx` | **PASSED** |

---

### AC-02 — Konfirmasi Pembayaran (`FR-02`, `UX-03`)
> *Ketika pembayaran berhasil dikonfirmasi, sistem menampilkan status berhasil dan informasi pemesanan tiket.*

| Sub-ID | Kriteria (Given / When / Then) | Referensi Implementasi | Status |
|---|---|---|---|
| **AC-02.1** | **Given** pembayaran berhasil (`paymentStatus: 'Success'`) dan tiket sudah terbit (`ticketStatus: 'Ticket Issued'`), **When** `PaymentSuccessPage` tampil, **Then** halaman menampilkan ikon centang hijau, pesan keberhasilan, kode booking dummy (`KAI-88A9F1`) dengan tombol **Salin**, rincian kereta/rute/kursi/nominal, serta tombol **Lihat Tiket (Boarding Pass)**. | `PaymentSuccessPage.jsx`, `TicketModal.jsx` | **PASSED** |
| **AC-02.2** | **Given** pembayaran berhasil (`Success`) tetapi tiket masih menunggu penerbitan (`Waiting for Ticket Issuance`), **When** `PaymentSuccessPage` atau `TransactionDetailPage` dibuka, **Then** kedua status ditampilkan terpisah, tombol **Lihat Tiket (Boarding Pass)** tidak ditampilkan, dan muncul kotak penjelasan amber disertai tombol **Sinkronkan Tiket Sekarang**. | `PaymentSuccessPage.jsx`, `DemoControlBar.jsx` (`Tiket Pending`) | **PASSED** |
| **AC-02.3** | **Given** status sudah `Success`, **When** pengguna membuka `PaymentSuccessPage`, **Then** tidak ada tombol untuk melakukan pembayaran ulang. | `PaymentSuccessPage.jsx` | **PASSED** |

---

### AC-03 — Notifikasi Kesalahan (`FR-03`, `UX-01`)
> *Ketika pembayaran gagal, sistem menampilkan pesan yang menjelaskan kondisi dan tindakan selanjutnya.*

| Sub-ID | Kriteria (Given / When / Then) | Referensi Implementasi | Status |
|---|---|---|---|
| **AC-03.1** | **Given** transaksi berstatus `Failed`, **When** `PaymentFailedPage` tampil, **Then** sistem menampilkan pesan Bahasa Indonesia yang sederhana tanpa kode error teknis mentah (tidak ada `HTTP 500`, `ERR_504`, dll.), dan tidak mengasumsikan saldo pasti terpotong atau tidak terpotong. | `PaymentFailedPage.jsx` | **PASSED** |
| **AC-03.2** | **Given** pengguna berada di `PaymentFailedPage`, **When** pengguna memilih **Ya, Terpotong** pada asisten cek saldo, **Then** sistem menampilkan peringatan **"JANGAN MEMBAYAR ULANG!"** dan tombol **Buka Form Lapor Saldo Terpotong**. | `PaymentFailedPage.jsx`, `ReportIssueModal.jsx` | **PASSED** |
| **AC-03.3** | **Given** pengguna berada di `PaymentFailedPage`, **When** pengguna memilih **Tidak Terpotong** pada asisten cek saldo, **Then** sistem menampilkan konfirmasi aman dan mengaktifkan tombol **Coba Pembayaran Kembali Sekarang** (`canRetryPayment === true`). | `PaymentFailedPage.jsx`, `TransactionContext.jsx` | **PASSED** |
| **AC-03.4** | **Given** transaksi berstatus `Unknown`, **When** `PaymentUnknownPage` tampil, **Then** status dibedakan secara visual (indigo/ungu, bukan merah `Failed`) dan menampilkan peringatan **"PERINGATAN: STATUS BUKAN GAGAL"** beserta 3 langkah aman. | `PaymentUnknownPage.jsx` | **PASSED** |

---

### AC-04 — Verifikasi Transaksi & Pencegahan Pembayaran Ganda (`FR-04`, `UX-04`, `NFR-01`)
> *Ketika status transaksi sebelumnya masih diproses, sistem tidak langsung mengarahkan pengguna untuk membayar ulang.*

| Sub-ID | Kriteria (Given / When / Then) | Referensi Implementasi | Status |
|---|---|---|---|
| **AC-04.1** | **Given** transaksi berstatus `Pending` atau `Unknown`, **When** pengguna berada di `PaymentPendingPage` atau `PaymentUnknownPage`, **Then** tidak ada tombol pembayaran ulang dan tersedia tombol **Periksa Status Pembayaran Sekarang** / **Periksa Status Transaksi Sekarang**. | `PaymentPendingPage.jsx`, `PaymentUnknownPage.jsx` | **PASSED** |
| **AC-04.2** | **Given** validator `canRetryPayment(status, isBalanceDeducted)` dipanggil, **When** status adalah `Pending`, `Unknown`, `Success`, atau `Failed` dengan `isBalanceDeducted === true`, **Then** fungsi mengembalikan `false`. Fungsi mengembalikan `true` hanya saat `Failed` dan `isBalanceDeducted === false`. | `TransactionContext.jsx` | **PASSED** |
| **AC-04.3** | **Given** pengguna menekan tombol **Periksa Status**, **When** verifikasi berjalan, **Then** tombol menampilkan spinner loading (`1.2 detik`), status diperbarui ke `Success` / `Ticket Issued`, entri baru tercatat di `statusHistory`, dan pengguna diarahkan ke `PaymentSuccessPage`. | `TransactionContext.jsx` (`verifyTransactionStatus`) | **PASSED** |
| **AC-04.4** | **Given** transaksi berstatus `Pending` atau `Unknown`, **When** pengguna kembali ke `BookingSummaryPage`, **Then** banner peringatan *"Transaksi Sebelumnya Masih Aktif!"* tampil **dan** tombol **Bayar Sekarang** idealnya dinonaktifkan (`disabled`). | `BookingSummaryPage.jsx` | **NEEDS FIX** *(saat ini banner tampil, namun tombol `Bayar Sekarang` belum diberi atribut `disabled={isPending || isUnknown}`)* |
| **AC-04.5** | **Given** pengguna menunggu di `PaymentPendingPage`, **When** hitung mundur *"Sinkronisasi Otomatis: Dalam 30 detik"* mencapai `0`, **Then** sistem idealnya memicu pengecekan status otomatis. | `PaymentPendingPage.jsx` | **NEEDS FIX** *(saat ini counter reset ke `30` tanpa memanggil `verifyTransactionStatus()`)* |

---

### AC-05 — Detail Transaksi (`FR-05`, `UX-03`, `NFR-05`)
> *Pengguna dapat melihat metode pembayaran, nominal, waktu transaksi, dan status pemesanan dalam halaman detail transaksi.*

| Sub-ID | Kriteria (Given / When / Then) | Referensi Implementasi | Status |
|---|---|---|---|
| **AC-05.1** | **Given** pengguna membuka `TransactionDetailPage`, **When** halaman dirender, **Then** ID Transaksi, Kode Booking, Metode Pembayaran, Nominal, Waktu Transaksi, rincian kereta/rute/kursi, `Status Pembayaran`, dan `Status Tiket` tampil lengkap dan konsisten dengan halaman status. | `TransactionDetailPage.jsx` | **PASSED** |
| **AC-05.2** | **Given** status transaksi berubah beberapa kali, **When** pengguna melihat bagian **Riwayat Perubahan Status (Audit Trail)**, **Then** seluruh perubahan tercatat berurutan beserta waktu, status pembayaran, status tiket, dan deskripsi singkat. | `TransactionDetailPage.jsx`, `TransactionContext.jsx` | **PASSED** |

---

### AC-06 — Bantuan Pengguna (`FR-06`, `UX-05`)
> *Pengguna dapat mengakses layanan bantuan ketika mengalami kendala pembayaran.*

| Sub-ID | Kriteria (Given / When / Then) | Referensi Implementasi | Status |
|---|---|---|---|
| **AC-06.1** | **Given** pengguna berada di halaman `Header`, `BottomNav`, `PaymentPendingPage`, `PaymentFailedPage`, `PaymentUnknownPage`, atau `TransactionDetailPage`, **When** pengguna menekan tombol bantuan/lapor kendala, **Then** pengguna langsung diarahkan ke `HelpCenterPage` atau membuka `ReportIssueModal`. | `Header.jsx`, `BottomNav.jsx`, `HelpCenterPage.jsx`, `ReportIssueModal.jsx` | **PASSED** |
| **AC-06.2** | **Given** pengguna membuka `HelpCenterPage`, **When** pengguna mengetik kata kunci atau mengklik pertanyaan FAQ, **Then** hasil pencarian memfilter 5 FAQ inti PRD dan accordion membuka/menutup jawaban dengan jelas. | `HelpCenterPage.jsx`, `mockData.js` | **PASSED** |
| **AC-06.3** | **Given** pengguna mengirim `ReportIssueModal`, **When** formulir disubmit, **Then** sistem menampilkan konfirmasi sukses beserta nomor aduan otomatis berformat `CS-KAI-XXXXXX` (simulasi). | `ReportIssueModal.jsx` | **PASSED** |

---

## 3. Acceptance Criteria Tambahan (Prototype & Quality Gates)

| ID | Kriteria | Verifikasi | Status |
|---|---|---|---|
| **AC-P1** | **Demo Controls Lab** mendukung simulasi `Success`, `Pending`, `Failed`, `Unknown`, `Tiket Pending` (`Success` + `Waiting for Ticket Issuance`), `Cek Status`, `Reset`, dan toggle `Frame Ponsel` / `Layar Penuh`. | `DemoControlBar.jsx` | **PASSED** |
| **AC-P2** | **Reset Simulation** mengembalikan state transaksi ke kondisi awal bersih dan memperbarui `localStorage`. | `TransactionContext.jsx` | **PASSED** |
| **AC-P3** | **Build Produksi Vite** (`npm run build`) selesai tanpa error. | `dist/` terbangun bersih | **PASSED** |
| **AC-P4** | **Sinkronisasi Pencarian Beranda → Jadwal**: input rute & tanggal di `HomePage` diteruskan ke `SchedulePage`. | `HomePage.jsx`, `SchedulePage.jsx` | **NEEDS FIX** *(saat ini `SchedulePage` masih menampilkan header statis `Gambir (GMR) → Bandung (BD)`)* |

---

## 4. Ringkasan Kesiapan Rilis

- **Kriteria Inti PRD (`AC-01` s/d `AC-06`)**: Seluruh alur utama, pemisahan status, 4 kondisi transaksi, asisten saldo, audit trail, dan akses bantuan telah **PASSED**.
- **Catatan Iterasi Lanjutan (berasal dari audit kode & Worksheet 13)**: `AC-04.4`, `AC-04.5`, dan `AC-P4` ditandai **NEEDS FIX** untuk penyempurnaan pada iterasi berikutnya.
