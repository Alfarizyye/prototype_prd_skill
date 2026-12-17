# Perbandingan: PRD Only vs PRD + UX Skill

> **Proyek**: Access by KAI — E-Wallet Payment Status & Recovery (UX Prototype)  
> **Tujuan Dokumen**: Membandingkan hasil perancangan, dokumentasi, arsitektur teknis, dan kualitas UX antara pendekatan **PRD Only (Non-Skill)** dan pendekatan **PRD + UX Skill** (`prd_skill`).

---

## 1. Ringkasan Eksekutif

Pendekatan **PRD Only** sudah mampu menghasilkan purwarupa fungsional dengan 3 status pembayaran utama (`SUCCESS`, `PENDING`, `FAILED`) dan alur pemesanan tiket lengkap. Namun, pendekatan **PRD + UX Skill** (menambahkan `.agent/skills/access-by-kai-ux/SKILL.md`, `AGENTS.md`, dan rangkaian dokumen spesifikasi) menghasilkan produk yang **lebih tajam pada kejelasan status transaksi, lebih aman terhadap risiko pembayaran ganda, lebih terstruktur secara arsitektur dan dokumentasi, serta lebih mudah diuji dan ditelusuri ke setiap requirement**.

---

## 2. Tabel Perbandingan Menyeluruh

| Aspek | PRD Only (`Non-Skill`) | PRD + UX Skill (`prd_skill`) | Dampak / Nilai Tambah UX Skill |
|---|---|---|---|
| **Pendekatan & Tooling AI** | Hanya mengandalkan satu dokumen PRD tanpa `SKILL.md` / `AGENTS.md`. | Menggunakan `README.md` (PRD) + `.agent/skills/access-by-kai-ux/SKILL.md` + `AGENTS.md` sebagai panduan UX & aturan kerja agen. | Keputusan desain, *tone of voice*, dan konsistensi komponen lebih terjaga saat iterasi. |
| **Jumlah Status Pembayaran** | **3 status**: `SUCCESS`, `PENDING`, `FAILED`. | **4 status**: `Success`, `Pending`, `Failed`, dan **`Unknown` (`BELUM DAPAT DIPASTIKAN`)**. | Mengatasi kasus nyata *network timeout* tanpa salah melabeli transaksi sebagai gagal (`FAILED`). |
| **Pemisahan Status Pembayaran vs Status Tiket** | Menyatu / otomatis: saat `SUCCESS`, tiket diasumsikan langsung `Berhasil Diterbitkan`. | **Terpisah secara independen** (`paymentStatus` vs `ticketStatus`), termasuk skenario **`Success` + `Waiting for Ticket Issuance` (`Tiket Pending`)**. | Transparan dan menenangkan pengguna saat uang sudah masuk tetapi penerbitan tiket sedang antre. |
| **Pencegahan Pembayaran Ganda** | Ditekankan di UI/pesan pada halaman `PENDING` (*Anti-Double Payment Alert*). | Diterapkan di UI (banner aktif di `HomePage`, peringatan di `Pending` & `Unknown`, tanpa tombol bayar ulang) **dan** validasi logika `canRetryPayment()` di `TransactionContext.jsx`. | Perlindungan sistemik, bukan sekadar teks imbauan (dengan catatan tombol `Bayar Sekarang` di `BookingSummaryPage` masih perlu di-`disable` pada iterasi berikutnya). |
| **Asisten Pemulihan Status `FAILED`** | 4 langkah terpandu + asisten *Ya, Saldo Terpotong* vs *Tidak Terpotong*. | Dipertahankan dan diselaraskan dengan state `isBalanceDeducted` + `canRetryPayment()` + tautan langsung ke `ReportIssueModal` (`CS-KAI-XXXXXX`). | Alur pemulihan terhubung langsung ke logika izin bayar ulang. |
| **Penanganan Status `UNKNOWN`** | **Tidak tersedia**. | Halaman khusus `PaymentUnknownPage.jsx` berwarna **indigo/ungu** dengan peringatan tegas **"PERINGATAN: STATUS BUKAN GAGAL"**, 3 langkah aman, tombol cek status, dan tombol lapor. | Mencegah pengguna panik dan melakukan *double payment* akibat salah paham mengira koneksi terputus = gagal. |
| **Detail Transaksi & Audit Trail** | Menampilkan status, nomor transaksi, waktu, metode, rincian kereta, dan tombol cetak/bagikan. | Ditambah **pemisahan 2 badge status** (`PaymentStatusBadge` & `TicketStatusBadge`) dan **Riwayat Perubahan Status (*Audit Trail Timeline*)**. | Pengguna bisa melacak kronologi perubahan status secara transparan dan auditabel. |
| **State Management & Persistensi** | `useState` lokal (*client-side state*). | **React Context API (`TransactionContext`)** terpusat + sinkronisasi otomatis ke **`localStorage`**. | Satu sumber kebenaran (*Single Source of Truth*); data simulasi tidak hilang saat refresh halaman. |
| **Kontrol Pengujian (Demo Controls)** | 3 tombol simulasi di halaman `Payment Simulation Lab` + shortcut di `Pending`. | 4 tombol simulasi di `PaymentProcessingPage` **ditambah** floating **`DemoControlBar` (7 kontrol)**: `Success`, `Pending`, `Failed`, `Unknown`, `Tiket Pending`, `Cek Status`, `Reset`, serta toggle `Frame Ponsel / Layar Penuh`. | Penguji/dosen dapat menguji seluruh skenario dari halaman mana saja secara instan. |
| **Identifikasi Requirement** | `FR-01` s/d `FR-09` per halaman, tanpa kode terpisah untuk `UX`, `AC`, `NFR`. | Penomoran terstruktur & terlacak penuh: **`FR-01..FR-06`**, **`UX-01..UX-05`**, **`AC-01..AC-06`**, **`NFR-01..NFR-05`**. | Memudahkan evaluasi, QA, dan pemetaan ke matriks penelusuran (`Requirement-Traceability.md`). |
| **Struktur Dokumentasi** | Fokus pada `PRD.md`, `README.md`, dan `CHANGELOG.md`. | Ekosistem dokumentasi lengkap: `README.md`, `CHANGELOG.md`, `AGENTS.md`, `ACCEPTANCE-CRITERIA.md`, `DESIGN-SYSTEM.md`, `INTERACTION-SPEC.md`, `UX-SPEC.md`, `SKILL.md`, dan 5 dokumen di `docs/`. | Siap dipakai kolaborasi tim desain, engineering, QA, maupun evaluasi akademis. |
| **Desain Sistem & Aksesibilitas** | Palet KAI Blue + 3 warna status (`Emerald`, `Amber`, `Rose`), font `Inter`, Lucide React. | Token formal di `tailwind.config.js` + 4 warna status (+ `Indigo` untuk `Unknown`) + 5 status tiket + aturan wajib *non-color coding* (warna + ikon + teks label eksplisit). | Lebih ramah bagi pengguna dengan keterbatasan persepsi warna dan lebih konsisten secara visual. |
| **Fokus Alur Pemesanan (Trade-off)** | Lebih menekankan kelengkapan UI pemesanan (*date strip picker*, sorting harga/waktu). | Sengaja menjaga pemesanan tetap ringkas sebagai konteks simulasi (*in-scope* ketat), lalu memfokuskan kedalaman fitur pada **status pembayaran, pemulihan, dan pencegahan bayar ganda**. | Ruang lingkup tetap terkendali sesuai PRD; tidak melebar ke sistem booking penuh. |

---

## 3. Analisis Kelebihan & Kekurangan Masing-Masing

### 3.1 Pendekatan PRD Only
- **Kelebihan**:
  - Lebih cepat dimulai untuk membuat prototipe alur utama (*booking* → *payment* → 3 status).
  - Deskripsi halaman pemesanan cukup detail (termasuk ide *date strip picker* dan *sorting*).
- **Kekurangan**:
  - Tidak membedakan kasus **`UNKNOWN` (status belum pasti akibat gangguan jaringan)** dari **`FAILED`**.
  - Menggabungkan status pembayaran dan penerbitan tiket sehingga tidak menangani kasus *uang sudah terpotong tetapi tiket masih antre terbit*.
  - Tidak memiliki `SKILL.md` / `AGENTS.md` maupun dokumen spesifikasi terpisah (`DESIGN-SYSTEM.md`, `INTERACTION-SPEC.md`, `UX-SPEC.md`, `ACCEPTANCE-CRITERIA.md`), sehingga lebih rawan inkonsistensi saat dikembangkan lebih lanjut.
  - Pengelolaan state hanya dengan `useState` lokal tanpa `localStorage` dan tanpa *Audit Trail Timeline*.

### 3.2 Pendekatan PRD + UX Skill
- **Kelebihan**:
  - **Cakupan UX lebih realistis**: memiliki 4 status pembayaran (termasuk `Unknown`) dan pemisahan independen antara `paymentStatus` dan `ticketStatus`.
  - **Keamanan pengguna lebih kuat**: validasi `canRetryPayment()` di `TransactionContext.jsx` + peringatan visual berlapis di `HomePage`, `BookingSummaryPage`, `PaymentPendingPage`, dan `PaymentUnknownPage`.
  - **Transparansi & akuntabilitas lebih tinggi**: *Audit Trail Timeline* pada `TransactionDetailPage` dan persistensi `localStorage`.
  - **Siap diuji & diaudit**: `DemoControlBar` mengambang, `Requirement-Traceability.md`, `Testing-Documentation.md`, serta `ACCEPTANCE-CRITERIA.md` berbasis *Given/When/Then*.
  - **Standar UX terdokumentasi**: setiap keputusan warna, tipografi, *microcopy*, dan interaksi mengacu ke `SKILL.md` dan `AGENTS.md`.
- **Kekurangan / Catatan Iterasi** *(berdasarkan audit kode aktual & Worksheet 13/14)*:
  - Membutuhkan waktu penyusunan dokumentasi awal lebih banyak dibanding *PRD Only*.
  - Beberapa detail teknis masih perlu disempurnakan pada iterasi berikutnya:
    1. Men-`disable` tombol **Bayar Sekarang** pada `BookingSummaryPage.jsx` saat transaksi masih `Pending` atau `Unknown`.
    2. Menghubungkan timer *"Sinkronisasi Otomatis: Dalam 30 detik"* pada `PaymentPendingPage.jsx` agar otomatis memicu pengecekan status.
    3. Menyinkronkan parameter pencarian rute dan tanggal dari `HomePage.jsx` ke `SchedulePage.jsx`.
    4. Memperjelas pemisahan visual antara area aplikasi mobile dan `DemoControlBar` bagi responden baru saat *usability testing*.

---

## 4. Kesimpulan

Penambahan **UX Skill** di atas **PRD** memberikan peningkatan yang signifikan pada kualitas **desain interaksi, ketepatan penanganan kondisi nyata (`Unknown` & `Tiket Pending`), pencegahan *human error* (pembayaran ganda), konsistensi arsitektur (`TransactionContext` + `localStorage`), dan kelengkapan dokumentasi produk/rekayasa**.

Dengan kata lain:
- **PRD Only** efektif untuk mendefinisikan *apa* fitur dasar yang harus dibangun.
- **PRD + UX Skill** memastikan *bagaimana* fitur tersebut dirancang, ditulis pesannya, dilindungi dari *human error*, distandarkan secara visual, dan diverifikasi sesuai pengalaman pengguna nyata.
