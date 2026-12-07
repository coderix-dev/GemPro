<p align="center">
  <img src="logo.png" alt="GemPro Logo" width="96" />
</p>

<h1 align="center">GemPro</h1>

<p align="center">
  Panel Kontrol Desktop (Windows) berbahasa Indonesia untuk pemeriksaan penawaran Google AI Pro &amp; manajemen MuMu Player.
</p>

---

## Unduh

<p align="center">
  <a href="https://github.com/coderix-dev/GemPro/releases/download/v1.0.0/GemPro.exe">
    <img src="https://img.shields.io/badge/Download-GemPro.exe%20(v1.0.0)-f97316?style=for-the-badge&logo=windows&logoColor=white" alt="Download GemPro.exe" />
  </a>
</p>

- **Unduh Langsung (`GemPro.exe` v1.0.0 — ~10.92 MB)**: [https://github.com/coderix-dev/GemPro/releases/download/v1.0.0/GemPro.exe](https://github.com/coderix-dev/GemPro/releases/download/v1.0.0/GemPro.exe)
- **Halaman Semua Rilis**: [https://github.com/coderix-dev/GemPro/releases/latest](https://github.com/coderix-dev/GemPro/releases/latest)
- **SHA-256**: `CA79686C22BD3DE47D265888DC99577A2B0EACFE3C67C4E49E953F243B58D5B0`

> **Catatan Windows SmartScreen:** Karena binary ini belum ditandatangani dengan sertifikat *code-signing* komersial, Windows mungkin menampilkan peringatan *"Windows protected your PC"* saat pertama kali dijalankan. Klik **More info → Run anyway** untuk melanjutkan.

---

## Fitur Utama

- **1 File `.exe` Mandiri**: Tidak membutuhkan folder repositori tambahan; seluruh aset pendukung sudah tertanam di dalam `GemPro.exe`.
- **Antarmuka 100% Bahasa Indonesia**: Desain *frameless* bergaya *glassmorphism* dengan background langit malam interaktif dan splash screen **GemPro**.
- **Deteksi & Auto-Launch MuMu Player**: Otomatis mendeteksi instalasi MuMu Player, mengaktifkan **Root (`root_permission=true`)** dan **Writable System Disk (`system_disk_readonly=false`)**, serta menghubungkan ADB secara otomatis.
- **Slot MuMu Player Terintegrasi (Docking Kanan)**: Jendela emulator Android (`MuMuNxDevice`) otomatis menempel permanen di sisi kanan aplikasi dalam mode portrait dengan garis pembatas (*splitter*) yang bisa digeser lebarnya.
- **Auto-Deteksi Akun & Pemindai Penawaran Pro**: Otomatis membuka Google One & Play Store, membaca email Google Play aktif, memindai penawaran Google AI Pro, filter durasi (*Semua*, *Tanpa 15 Bulan*, *12 Bulan ke Atas*, pilih cepat *18 / 12 / 6 Bulan*), dan membuka halaman checkout Google Play untuk konfirmasi manual.
- **Diagnostik & Pintasan Android**: Pemeriksaan environment (ADB, Root, Frida, Billing), katalog SKU, serta tombol cepat buka/restart Play Store, Google One, halaman Langganan, dan Riwayat Pesanan.

---

## Persyaratan Sistem

- **OS**: Windows 10 / Windows 11 (64-bit, dengan WebView2 bawaan Windows)
- **Python**: Python 3.10+ terpasang di PATH (untuk inisialisasi pertama kali lingkungan Frida 16.5.9)
- **Emulator**: [MuMu Player](https://www.mumuplayer.com/download/) terpasang dengan **Developer Options**:
  - **Root**: Aktif (`On Root`)
  - **ADB Debugging**: Aktif (`Enable Local & Remote Connection`)
  - **Disk Sharing**: `Writable System Disk`
- **Aplikasi di Android**: Google Play Store dan Google One terpasang serta sudah login ke akun Google tujuan.

---

## Cara Menggunakan

1. Unduh `GemPro.exe` dari halaman **[Releases](../../releases/latest)**.
2. Jalankan `GemPro.exe` (klik **Yes** saat prompt UAC Administrator muncul agar docking jendela MuMu berjalan mulus).
3. Tunggu hingga MuMu Player terhubung, **Root: Aktif**, dan email Google Play aktif terdeteksi otomatis.
4. Klik tombol **Scan Penawaran** (yang berkedip setelah email terdeteksi).
5. Pilih penawaran yang diinginkan lalu klik **Buka Checkout Terpilih** — tinjau harga, durasi trial, dan jadwal perpanjangan langsung di layar MuMu sebelum menekan **Subscribe** secara manual.

---

## Penafian & Lisensi Pihak Ketiga

- **GemPro** adalah proyek independen dan tidak berafiliasi dengan Google, Google Play, Google One, maupun NetEase/MuMuPlayer.
- Semua transaksi, kelayakan free trial, dan penagihan sepenuhnya ditentukan oleh Google Play. Selalu periksa rincian tagihan hari ini (`Rp0` / `Free`) sebelum mengonfirmasi pembayaran.
- Engine diagnostik & skrip billing yang tertanam mengacu pada proyek sumber terbuka [hoangsvit/google-ai](https://github.com/hoangsvit/google-ai). Pemberitahuan hak cipta dan lisensi pihak ketiga disertakan pada [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
