# Design System — Access by KAI (E-Wallet Payment Status & Recovery)

> **Catatan Identitas**: Palet dan bahasa visual ini terinspirasi secara wajar dari identitas aplikasi **Access by KAI** untuk keperluan prototype akademis UX. Dokumen ini mengacu langsung pada konfigurasi [tailwind.config.js](file:///d:/Semester%207/Rekayasa%20Interaksi/prd_skill/tailwind.config.js), [src/styles/index.css](file:///d:/Semester%207/Rekayasa%20Interaksi/prd_skill/src/styles/index.css), dan komponen aktual di `src/components/`.

---

## 1. Design Tokens — Color System

### 1.1 Brand Colors (`tailwind.config.js` → `theme.extend.colors.kai`)

| Token | Hex | Tailwind Class | Penggunaan |
|---|---|---|---|
| `kai.blue` | `#1D3F7A` | `bg-kai-blue`, `text-kai-blue`, `border-kai-blue` | Header aplikasi, hero gradient, tombol aksi utama, indikator tab aktif, timeline dot. |
| `kai.dark` | `#132B54` | `bg-kai-dark`, `hover:bg-kai-dark` | Hover state tombol primer, akhir gradient hero dan banner bantuan. |
| `kai.navy` | `#0E1F3D` | `bg-kai-navy` | Aksen gelap/korporat sekunder. |
| `kai.orange` | `#ED6B23` | `bg-kai-orange` | Aksen brand sekunder. |
| `kai.accent` | `#FF7300` | `bg-kai-accent`, `text-kai-accent` | Highlight harga tiket, CTA pencarian Beranda, kode kursi, aksen ikon KAI & label Demo Lab. |
| `kai.lightBlue` | `#E8F0FE` | `bg-kai-lightBlue` | Latar belakang aksen biru lembut. |
| `kai.subtle` | `#F4F7FC` | `bg-kai-subtle` | Latar belakang kartu sekunder/halus. |
| `kai.border` | `#D8E2F0` | `border-kai-border` | Garis tepi halus untuk kartu/panel. |

### 1.2 Neutral Colors

| Peran | Tailwind Token | Penggunaan |
|---|---|---|
| Backdrop luar simulator | `bg-slate-950` | Latar desktop di belakang frame smartphone (`MobileLayout.jsx`). |
| Panel Demo Controls | `bg-slate-900/95` + `border-slate-700` | Bar kontrol pengujian mengambang (`DemoControlBar.jsx`). |
| Background layar utama | `bg-slate-50` | Latar utama setiap halaman aplikasi mobile. |
| Surface kartu | `bg-white` + `border-slate-200` | Kartu jadwal, ringkasan, detail transaksi, FAQ. |
| Teks utama | `text-slate-800` / `text-slate-900` | Judul halaman, nominal total, nilai data utama. |
| Teks sekunder | `text-slate-500` / `text-slate-600` | Deskripsi, label meta, jawaban FAQ. |
| Teks non-aktif | `text-slate-400` | Ikon/tab bottom nav tidak aktif, label field huruf besar kecil. |

### 1.3 Semantic Payment Status Colors (`formatters.js` → `getPaymentStatusMeta`)

| Status | Warna | Background Light | Solid | Teks | Border | Ikon Lucide | Label Teks |
|---|---|---|---|---|---|---|---|
| **Success** | Emerald | `bg-emerald-50` | `bg-emerald-600` | `text-emerald-700` | `border-emerald-200` | `CheckCircle2` | `BERHASIL` |
| **Pending** | Amber | `bg-amber-50` | `bg-amber-500` | `text-amber-800` | `border-amber-200` | `Clock` (`animate-spin`) | `SEDANG DIPROSES` |
| **Failed** | Rose | `bg-rose-50` | `bg-rose-600` | `text-rose-700` | `border-rose-200` | `AlertCircle` | `GAGAL` |
| **Unknown** | Indigo | `bg-indigo-50` | `bg-indigo-600` | `text-indigo-700` | `border-indigo-200` | `HelpCircle` | `BELUM DAPAT DIPASTIKAN` |

### 1.4 Semantic Ticket Status Colors (`formatters.js` → `getTicketStatusMeta`)

| `ticketStatus` | Label UI | Class Badge |
|---|---|---|
| `Ticket Issued` | `Tiket Diterbitkan` | `bg-emerald-100 text-emerald-800 border-emerald-300` |
| `Waiting for Ticket Issuance` | `Menunggu Penerbitan` | `bg-amber-100 text-amber-800 border-amber-300` |
| `Waiting for Payment Confirmation` | `Menunggu Konfirmasi Bayar` | `bg-slate-100 text-slate-700 border-slate-300` |
| `Booking Not Completed` | `Pemesanan Tidak Selesai` | `bg-rose-100 text-rose-800 border-rose-300` |
| `Booking Status Not Confirmed` | `Status Tiket Ditahan` | `bg-indigo-100 text-indigo-800 border-indigo-300` |

### 1.5 E-Wallet Provider Brand Chips (`mockData.js`)

| Provider | Accent Hex | Card Selected Bg | Card Selected Border | Monogram |
|---|---|---|---|---|
| **GoPay** | `#00AED6` | `bg-sky-50` | `border-sky-300` | `GP` |
| **DANA** | `#118EEA` | `bg-blue-50` | `border-blue-300` | `DN` |
| **OVO** | `#4C3494` | `bg-purple-50` | `border-purple-300` | `OV` |
| **LinkAja** | `#ED1C24` | `bg-red-50` | `border-red-300` | `LA` |

---

## 2. Typography

- **Font Family**: `'Inter', system-ui, sans-serif` (dimuat dari Google Fonts di `index.html`).
- **Monospace**: font mono default browser (`font-mono`) khusus untuk ID Transaksi, Kode Booking (`KAI-88A9F1`), NIK, dan Nomor Aduan (`CS-KAI-XXXXXX`).

| Level | Class Tailwind | Ukuran / Weight | Penggunaan |
|---|---|---|---|
| Display / PNR | `text-xl font-black` | 20px / 900 | Kode booking, nomor aduan laporan. |
| Status Heading | `text-lg font-black tracking-tight` | 18px / 900 | Judul halaman status (*Pembayaran Berhasil!*, dll.) dan greeting nama persona. |
| Header Title | `text-base font-bold` | 16px / 700 | Judul bar atas (`Header.jsx`). |
| Card Title | `text-sm font-bold` | 14px / 700 | Nama kereta, judul modal, total pembayaran. |
| Body / Control | `text-xs font-medium` / `font-bold` | 12px / 500–700 | Konten kartu, tombol utama, isi pesan peringatan. |
| Helper / Description | `text-[11px]` | 11px | Subjudul penjelasan, jawaban FAQ, rincian perjalanan kecil. |
| Micro / Meta | `text-[10px]` / `text-[9px]` | 9–10px | Label field uppercase (`STASIUN ASAL`), badge tab bottom nav, timestamp audit trail. |

---

## 3. Layout, Spacing & Elevation

- **Mobile Frame Mode (`isMobileFrame: true`)**: lebar maks `430px` (`max-w-[430px]`), `rounded-[40px]`, `border-[6px] border-slate-800`, `shadow-2xl`, notch bar atas `h-5 bg-slate-900`.
- **Full Width Mode (`isMobileFrame: false`)**: lebar maks `max-w-2xl`, `sm:rounded-2xl`, `shadow-xl`.
- **Inner Screen Height**: `min-h-[760px]` dengan `pb-28` pada wrapper luar agar konten tidak tertutup `DemoControlBar`.
- **Spacing Standar**:
  - Padding halaman konten: `p-4` (16px).
  - Jarak antar kartu vertikal: `space-y-4` (16px) atau `space-y-3` (12px).
  - Padding kartu: `p-4` (16px) atau `p-3` (12px) untuk sub-panel.
- **Border Radius**:
  - Tombol & input: `rounded-xl` (12px).
  - Kartu utama: `rounded-2xl` (16px).
  - Hero card pencarian & modal dialog: `rounded-3xl` (24px).
  - Badge status & chip filter: `rounded-full`.

---

## 4. Core Components Catalog

| Komponen | File | Varian / State Penting |
|---|---|---|
| **Header** | `src/components/Header.jsx` | Sticky top `z-30`, menampilkan logo `KAI` di Home atau tombol Back di sub-halaman, tombol `HelpCircle` (→ `help`), tombol `Bell` (→ `detail`) dengan indikator ping oranye saat `Pending`. |
| **BottomNav** | `src/components/BottomNav.jsx` | Sticky bottom `z-30`, 4 tab (`Beranda`, `Jadwal`, `Tiket Saya`, `Bantuan`). Badge `Pending` (amber) atau `?` (indigo) pada tab `Tiket Saya`. |
| **PaymentStatusBadge** | `src/components/StatusBadge.jsx` | Ukuran `md` dan `lg`. Selalu menggabungkan warna + ikon Lucide + teks label (`UX-02`). |
| **TicketStatusBadge** | `src/components/StatusBadge.jsx` | Ukuran `md` dan `lg`. Independen dari `PaymentStatusBadge`. |
| **TicketModal** | `src/components/TicketModal.jsx` | Overlay `bg-black/70 backdrop-blur-sm`, menampilkan kode booking, QR Code dummy, rute, kursi, tombol Simpan & Bagikan. |
| **ReportIssueModal** | `src/components/ReportIssueModal.jsx` | Form modal jenis kendala, nomor e-wallet, deskripsi opsional, dan state sukses nomor aduan `CS-KAI-XXXXXX`. |
| **DemoControlBar** | `src/components/DemoControlBar.jsx` | Fixed bottom `z-40`, dapat di-expand/collapse, berisi 7 tombol simulasi/kontrol + toggle `Frame Ponsel / Layar Penuh`. |

---

## 5. Accessibility & Visual Rules

1. **Non-Color Coding**: Status transaksi **tidak pernah** disampaikan dengan warna saja; selalu disertai ikon semantik dan teks label uppercase.
2. **Kontras Teks**: Kombinasi teks `slate-800`/`slate-900` di atas `white`/`slate-50` dan teks semantik gelap (`emerald-800`, `amber-800`, `rose-700`, `indigo-700`) di atas tint terang (`-50`/`-100`).
3. **Focus & Press Feedback**: Elemen input memakai `focus:outline-none focus:ring-2 focus:ring-kai-blue`. Tombol utama memakai `active:scale-[0.98] transition-all`.
4. **Reduced Ambiguity**: Area pengujian (`DemoControlBar`) diberi latar gelap (`slate-900`) dan label `DEMO CONTROLS LAB` agar kontras dengan antarmuka aplikasi (`white`/`slate-50`).
