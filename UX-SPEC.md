# UX Specification — Access by KAI (E-Wallet Payment Status & Recovery)

> Dokumen ini merangkum spesifikasi pengalaman pengguna (*UX Specification*) untuk fitur **E-Wallet Payment Status & Recovery** pada prototype **Access by KAI**, selaras dengan PRD di [README.md](file:///d:/Semester%207/Rekayasa%20Interaksi/prd_skill/README.md), panduan agen di [SKILL.md](file:///d:/Semester%207/Rekayasa%20Interaksi/prd_skill/.agent/skills/access-by-kai-ux/SKILL.md), dan hasil pengujian pengguna (Worksheet 13 & 14).

---

## 1. UX Vision & Problem Framing

- **Masalah Utama**: Ketidakpastian status transaksi dan risiko pembayaran ganda (*double payment*) saat pengguna membayar tiket kereta api menggunakan dompet digital (*e-wallet*) ketika terjadi latensi atau gangguan jaringan.
- **Target UX Outcome**:
  1. Pengguna mengenali status pembayaran dan status tiket dalam `< 2 detik`.
  2. Pengguna tidak terburu-buru membayar ulang saat status `Pending` atau `Unknown`.
  3. Pengguna mengetahui langkah pemulihan yang aman sesuai kondisi saldo e-wallet mereka.
  4. Pengguna dapat mengakses `Detail Transaksi` dan bantuan pelanggan dalam 1–2 klik.

---

## 2. Persona & Context of Use

| Atribut | Detail |
|---|---|
| **Nama Persona** | Muhammad Senopati (21 Tahun, Mahasiswa) |
| **Perilaku** | Memesan tiket kereta api menggunakan metode e-wallet (`GoPay`, `DANA`, `OVO`, `LinkAja`). |
| **Konteks Emosional** | *Time-critical & heightened anxiety*: khawatir kursi habis, saldo berkurang tanpa kepastian tiket, dan bingung harus melapor ke mana. |
| **Kebutuhan Utama** | Bahasa sederhana tanpa jargon teknis, transparansi status dana vs tiket, pencegahan bayar ganda, dan jalur bantuan cepat. |

---

## 3. UX Requirements Mapping (`UX-01` s/d `UX-05`)

| ID | Prinsip UX | Penerapan pada Prototype |
|---|---|---|
| **UX-01** | **Bahasa yang Mudah Dipahami** | Semua pesan memakai Bahasa Indonesia sederhana dan empatik. Tidak ada kode error mentah seperti `HTTP 504` atau `ECONNRESET`. |
| **UX-02** | **Indikator Status yang Jelas** | Kombinasi warna + ikon Lucide + label teks eksplisit pada `PaymentStatusBadge` dan `TicketStatusBadge`. |
| **UX-03** | **Informasi Transparan** | Kondisi dana dan kondisi tiket ditampilkan terpisah; `TransactionDetailPage` menyertakan rincian nominal, waktu, kursi, dan *Audit Trail Timeline*. |
| **UX-04** | **Pencegahan Pembayaran Ganda** | Banner aktif di Beranda & Ringkasan Pemesanan, kotak peringatan tegas di `Pending` dan `Unknown`, serta penghilangan tombol bayar ulang selama status belum aman. |
| **UX-05** | **Kemudahan Akses Informasi** | Navigasi bawah (`BottomNav`) selalu terjangkau; ikon `HelpCircle` dan `Bell` tersedia di `Header`; tombol lapor kendala hadir di setiap halaman bermasalah. |

---

## 4. Information Architecture

```text
Access by KAI — E-Wallet Payment Status & Recovery
├── HomePage (Beranda)
│   ├── Prototype Disclaimer Banner
│   ├── Dynamic Active Transaction Alert (jika Pending / Unknown)
│   ├── Hero & Form Pencarian Tiket
│   └── Quick Simulation CTA (Argo Parahyangan)
├── SchedulePage (Pilih Kereta Api)
│   └── Filter Kelas (Semua, Eksekutif, Ekonomi) & Daftar Jadwal
├── BookingSummaryPage (Ringkasan Pemesanan)
│   ├── Warning Banner Transaksi Aktif (jika Pending / Unknown)
│   ├── Rincian Perjalanan, Penumpang (pre-filled), Kursi
│   ├── Pilihan E-Wallet (GoPay, DANA, OVO, LinkAja)
│   └── Rincian Biaya & Tombol Bayar Sekarang
├── PaymentProcessingPage (Memproses Pembayaran)
│   ├── Spinner, Timer 15 Menit, Ringkasan Transaksi
│   └── Simulasi Hasil Gateway (Sukses / Pending / Gagal / Unknown)
├── Status Outcomes (4 Status Terpisah)
│   ├── PaymentSuccessPage (BERHASIL + Tiket Diterbitkan / Menunggu Penerbitan)
│   ├── PaymentPendingPage (SEDANG DIPROSES + Anti-Double Payment Lock)
│   ├── PaymentFailedPage (GAGAL + Asisten Interaktif Cek Saldo)
│   └── PaymentUnknownPage (BELUM DAPAT DIPASTIKAN + Peringatan Bukan Gagal)
├── TransactionDetailPage (Detail Transaksi & Audit Trail)
├── HelpCenterPage (Pencarian FAQ, 5 FAQ Inti, Kanal 24 Jam)
└── Global Overlays
    ├── TicketModal (E-Boarding Pass & QR Code Dummy)
    ├── ReportIssueModal (Form Aduan CS-KAI-XXXXXX)
    └── DemoControlBar (Floating Lab Controls)
```

---

## 5. UX Copy & Microcopy Guidelines

| Kondisi | Tone of Voice | Contoh Pesan Aktual di Prototype |
|---|---|---|
| **Success (Tiket Terbit)** | Meyakinkan, jelas | *"Terima kasih, dana Anda telah dikonfirmasi oleh pihak [E-Wallet]."* |
| **Success (Tiket Pending)** | Menenangkan, transparan | *"Pembayaran Anda telah lunas. Namun, server penerbitan tiket sedang mengalami antrean. Kursi Anda tetap aman direservasi."* |
| **Pending** | Protektif, sabar | *"PENTING: JANGAN LAKUKAN PEMBAYARAN ULANG. Pembayaran Anda sedang diverifikasi..."* |
| **Failed** | Empatik, tidak menyalahkan | *"Pembayaran belum berhasil dikonfirmasi. Silakan periksa riwayat transaksi e-wallet Anda sebelum mencoba melakukan pembayaran kembali."* |
| **Unknown** | Waspada, tegas | *"PERINGATAN: STATUS BUKAN GAGAL. Pembayaran Anda mungkin sudah berhasil di sisi e-wallet namun laporannya tertunda..."* |

**Aturan Salinan (Copy Rules)**:
1. Hindari kalimat menyalahkan pengguna (seperti *"Anda salah memasukkan..."*).
2. Jangan menjanjikan *refund* instan tanpa verifikasi mutasi.
3. Jangan menyamakan `Unknown` dengan `Failed`.
4. Selalu sertakan **langkah berikutnya (*next action*)** di setiap layar kendala.

---

## 6. Pemisahan Status Pembayaran dan Status Tiket

| `paymentStatus` | `ticketStatus` | Pengalaman yang Harus Dirasakan Pengguna |
|---|---|---|
| `Success` | `Ticket Issued` | Yakin bahwa transaksi selesai dan tiket siap dipakai boarding. |
| `Success` | `Waiting for Ticket Issuance` | Tenang bahwa uang sudah aman, hanya menunggu antrean cetak tiket digital. |
| `Pending` | `Waiting for Payment Confirmation` | Sabar menunggu verifikasi gateway dan menahan diri untuk tidak bayar ulang. |
| `Failed` | `Booking Not Completed` | Memahami pemesanan batal dan memeriksa mutasi saldo sebelum mencoba lagi. |
| `Unknown` | `Booking Status Not Confirmed` | Waspada karena status belum pasti; memeriksa status/lapor bantuan sebelum transaksi baru. |

---

## 7. Responsive & Mobile-First Experience

- **Smartphone (`< 640px`)**: Tampilan layar penuh menyerupai aplikasi mobile asli tanpa dekorasi desktop berlebih.
- **Tablet & Desktop (`>= 640px`)**: Ditampilkan dalam bingkai simulator smartphone `max-w-[430px]` secara default, dengan opsi toggle **Layar Penuh** (`max-w-2xl`) pada `DemoControlBar`.
- **Anti-Occlusion**: Wrapper luar diberi `pb-28` dan `DemoControlBar` memiliki tombol collapse sehingga pengguna tetap dapat menjangkau seluruh tombol di bagian bawah halaman.

---

## 8. Temuan UX Saat Ini & Prioritas Iterasi Selanjutnya

Berdasarkan peninjauan implementasi kode dan evaluasi usability (Worksheet 13 & 14), prioritas perbaikan UX berikutnya adalah:
1. **High**: Menonaktifkan (`disabled`) tombol **Bayar Sekarang** pada `BookingSummaryPage.jsx` ketika transaksi sebelumnya masih berstatus `Pending` atau `Unknown`.
2. **Medium**: Memicu pengecekan status otomatis saat hitung mundur `30 detik` di `PaymentPendingPage.jsx` selesai (bukan sekadar reset ke 30).
3. **Medium**: Menyinkronkan input pencarian rute dan tanggal dari `HomePage.jsx` ke `SchedulePage.jsx`.
4. **Low**: Memperjelas pembedaan visual antara panel `DemoControlBar` dan UI aplikasi asli agar responden usability testing baru tidak bingung pada percobaan pertama.
