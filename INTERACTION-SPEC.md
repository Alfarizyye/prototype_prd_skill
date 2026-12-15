# Interaction Specification — Access by KAI (E-Wallet Payment Status & Recovery)

> Dokumen ini mendefinisikan perilaku interaktif, transisi state, validasi, micro-interaction, loading state, serta *edge case* pada seluruh halaman prototype di `src/`.

---

## 1. Global State Machine (`TransactionContext.jsx`)

Seluruh interaksi aplikasi berpusat pada `TransactionProvider` (`localStorage` key: `kai_ux_transaction_v1` dan `kai_ux_mobile_frame_v1`).

### 1.1 Struktur Data Transaksi Aktif
```js
{
  transactionId: "TRX-20261124-8841",
  bookingId: "KAI-88A9F1",
  passengerName: "Muhammad Senopati",
  passengerId: "3271020401030005",
  trainName: "Argo Parahyangan",
  trainNumber: "KA 34",
  trainClass: "Eksekutif",
  origin: "Gambir (GMR)",
  destination: "Bandung (BD)",
  travelDate: "25 Nov 2026",
  departureTime: "08:00 WIB",
  arrivalTime: "10:45 WIB",
  seatNumber: "Eks-1 / 12A",
  paymentMethod: "GoPay",
  amount: 150000,
  adminFee: 0,
  totalAmount: 150000,
  paymentStatus: "Pending", // 'Success' | 'Pending' | 'Failed' | 'Unknown'
  ticketStatus: "Waiting for Payment Confirmation",
  transactionTime: "24 Nov 2026, 16:45 WIB",
  statusHistory: [{ time, paymentStatus, ticketStatus, description }]
}
```

### 1.2 Matriks Transisi Status

| Trigger / Aksi | State Awal | State Tujuan (`paymentStatus` / `ticketStatus`) | Navigasi Otomatis |
|---|---|---|---|
| Klik `Success` / `Simulasi Sukses` | Apa saja | `Success` / `Ticket Issued` | `→ success` |
| Klik `Pending` / `Simulasi Pending` | Apa saja | `Pending` / `Waiting for Payment Confirmation` | `→ pending` |
| Klik `Failed` / `Simulasi Gagal` | Apa saja | `Failed` / `Booking Not Completed` | `→ failed` |
| Klik `Unknown` / `Simulasi Unknown` | Apa saja | `Unknown` / `Booking Status Not Confirmed` | `→ unknown` |
| Klik `Tiket Pending` (Demo Bar) | Apa saja | `Success` / `Waiting for Ticket Issuance` | `→ success` |
| Klik `Periksa Status` / `Sinkronkan Tiket` / `Cek Status` | `Pending` / `Unknown` / `Failed` / `Tiket Pending` | `isVerifying: true` (1200ms) → `Success` / `Ticket Issued` | `→ success` |
| Klik `Reset` (Demo Bar) | Apa saja | `Pending` / `Waiting for Payment Confirmation` (ID baru) | `→ home` |

---

## 2. Spesifikasi Interaksi Per Halaman

### 2.1 `HomePage.jsx`
- **Tukar Stasiun**: Tombol `ArrowRightLeft` menukar nilai `origin` dan `destination` seketika (`active:scale-90`).
- **Banner Transaksi Aktif**: Muncul otomatis bila `paymentStatus === 'Pending' || paymentStatus === 'Unknown'`. Klik banner langsung mengarahkan ke halaman `pending` atau `unknown`.
- **Submit Pencarian / Rute Uji Cepat**:
  - Tombol *Cari Tiket Kereta Api* menavigasi ke `schedule`.
  - Kartu *Argo Parahyangan (Eksekutif)* memanggil `selectTrain(...)` lalu langsung ke `booking`.
  - *Catatan implementasi*: Parameter pencarian di `HomePage` belum diteruskan ke `SchedulePage` (masih menggunakan state lokal).

### 2.2 `SchedulePage.jsx`
- **Filter Kelas**: Chip `Semua`, `Eksekutif`, `Ekonomi` memfilter `TRAIN_SCHEDULES` secara instan.
- **Pilih Kereta**: Menekan *Pilih & Lanjut ke Pembayaran* memperbarui data kereta/jam/harga di `TransactionContext` dan menavigasi ke `booking`.

### 2.3 `BookingSummaryPage.jsx`
- **Pilih Metode E-Wallet**: Kartu pilihan (`GoPay`, `DANA`, `OVO`, `LinkAja`) berganti border menjadi `border-2` dengan tint provider dan ikon `CheckCircle2`.
- **Peringatan Transaksi Aktif**: Jika `Pending` atau `Unknown`, muncul kotak peringatan kuning dengan tautan *"Lihat Transaksi Sebelumnya →"*.
- **Tombol Bayar Sekarang**: Memanggil `selectPaymentMethod(selectedWallet.name)` dan menavigasi ke `processing`.
  - *Catatan iterasi*: Saat ini tombol belum diberi `disabled={isPending || isUnknown}` meskipun banner peringatan sudah tampil.

### 2.4 `PaymentProcessingPage.jsx`
- **Animasi & Progress Copy**: Ring spinner berputar konstan; teks status berganti otomatis pada `t=0ms` (*Menghubungkan...*), `t=1500ms` (*Memvalidasi saldo...*), dan `t=3000ms` (*Menunggu konfirmasi gateway...*).
- **Countdown**: Menghitung mundur dari `15:00` setiap 1 detik (`mm:ss`).
- **Simulasi Hasil Gateway**: 4 tombol simulasi (`Sukses`, `Pending`, `Gagal`, `Unknown`) langsung memanggil `setPaymentScenario(...)`.

### 2.5 `PaymentSuccessPage.jsx`
- **Salin Kode Booking**: `navigator.clipboard.writeText(bookingId)` mengubah ikon `Copy` menjadi `Check` dan teks menjadi `Tersalin` selama `2000ms`.
- **Mode `Ticket Issued`**: Tombol **Lihat Tiket (Boarding Pass)** aktif dan membuka `TicketModal`.
- **Mode `Waiting for Ticket Issuance`**: Tombol Boarding Pass disembunyikan; kotak amber tampil dengan tombol **Sinkronkan Tiket Sekarang** (`verifyTransactionStatus`).

### 2.6 `PaymentPendingPage.jsx`
- **Anti-Double Payment**: Tidak ada tombol bayar ulang. Kotak peringatan tegas `border-2 border-amber-500` selalu tampil di atas lipatan layar.
- **Countdown Sinkronisasi**: Menghitung mundur dari `30` ke `1` detik lalu kembali ke `30`.
  - *Catatan iterasi*: Pada implementasi saat ini timer hanya melakukan loop tampilan dan belum otomatis memanggil `verifyTransactionStatus()`.
- **Periksa Status Pembayaran Sekarang**: Disabled saat `isVerifying`, menampilkan spinner + teks *"Sedang Memeriksa ke Gateway..."*.

### 2.7 `PaymentFailedPage.jsx`
- **Asisten Kondisi Saldo (Interaktif)**:
  - Default `isBalanceDeducted = null` (belum ada box tindak lanjut yang terbuka).
  - Klik **Ya, Terpotong** → `isBalanceDeducted = true` → tampil peringatan amber *"JANGAN MEMBAYAR ULANG!"* + tombol membuka `ReportIssueModal`.
  - Klik **Tidak Terpotong** → `isBalanceDeducted = false` → tampil konfirmasi hijau + tombol **Coba Pembayaran Kembali Sekarang** (menavigasi ke `booking`).

### 2.8 `PaymentUnknownPage.jsx`
- **Perlakuan Khusus**: Tidak ada tombol bayar ulang. Kotak peringatan indigo menegaskan *"STATUS BUKAN GAGAL"*.
- **Aksi Utama**: `Periksa Status Transaksi Sekarang` → `Lapor Transaksi Belum Terkonfirmasi` (buka `ReportIssueModal`) → `Lihat Detail & Riwayat Transaksi` → `Kembali ke Beranda`.

### 2.9 `TransactionDetailPage.jsx`
- **Contextual Primary Action**:
  - Jika `Pending` atau `Unknown`: tampil tombol *Periksa Status Transaksi Ini*.
  - Jika `Ticket Issued`: tampil tombol *Buka E-Boarding Pass*.
- **Audit Trail Timeline**: Menampilkan `statusHistory` dengan entri terbaru berada di paling atas (`[newHistoryEntry, ...prev.statusHistory]`).
- **Cetak / Bagikan Bukti**: Memicu `alert(...)` simulasi browser.

### 2.10 `HelpCenterPage.jsx` & Modals
- **Live Search FAQ**: Input memfilter `FAQ_DATA` secara *case-insensitive* pada pertanyaan dan jawaban; menampilkan *empty state* bila tidak ada kecocokan.
- **Accordion FAQ**: Hanya 1 item terbuka dalam satu waktu (`openFaqId`, default `1`).
- **ReportIssueModal**: Submit form menghasilkan kode aduan acak `CS-KAI-XXXXXX` dan berpindah ke state konfirmasi; saat modal ditutup, `submitted` dan `description` di-reset.
- **TicketModal**: Dibuka dari tombol Boarding Pass atau tab `Tiket Saya` (saat `Success` + `Ticket Issued`).

---

## 3. Navigation Rules (`BottomNav.jsx` & `Header.jsx`)

| Kontrol | Perilaku |
|---|---|
| `BottomNav → Beranda` | Navigasi ke `home`. |
| `BottomNav → Jadwal` | Navigasi ke `schedule`. |
| `BottomNav → Tiket Saya` | Jika `Success` + `Ticket Issued`, buka `TicketModal`. Selain itu, navigasi ke `detail`. |
| `BottomNav → Bantuan` | Navigasi ke `help`. |
| `Header → HelpCircle` | Navigasi ke `help`. |
| `Header → Bell` | Navigasi ke `detail` (menampilkan dot ping oranye saat `Pending`). |
| `DemoControlBar → Frame Ponsel / Layar Penuh` | Toggle `isMobileFrame` dan simpan ke `localStorage`. |
| `DemoControlBar → Chevron` | Expand/collapse isi bar agar layar mobile lebih lega. |

---

## 4. Duplicate Payment Prevention Logic

```js
const canRetryPayment = (status, balanceDeductedState) => {
  if (status === 'Pending' || status === 'Unknown') return false;
  if (status === 'Success') return false;
  if (status === 'Failed') return balanceDeductedState === false;
  return true;
};
```
Seluruh aturan pencegahan pembayaran ganda dievaluasi melalui fungsi ini di `TransactionContext.jsx`.
