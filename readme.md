# Pure Manga Midnight - Blogger Creator Hub Template

Template Blogger bertema **Pure Manga Midnight** (panel koma manga gelap beraksen emas dan biru malam) yang dirancang khusus untuk **Creator Hub, Link-in-Bio, Katalog Alat/Game Web, dan Rate Card Kerja Sama** langsung di Blogger tanpa perlu hosting berbayar.

**Live Demo:** [https://www.yoratsuki.my.id/](https://www.yoratsuki.my.id/)

## Preview

<p>
  <img src="markas.png" alt="Preview Halaman Markas" width="100%" />
</p>
<p>
  <img src="kerjasama.png" alt="Preview Halaman Kerja Sama" width="100%" />
</p>

## Fitur Utama

- **Estetika Manga Midnight Responsif:** Desain panel koma (`koma-wari`), latar kolase manga gelap, balon dialog interaktif yang bisa diklik, dan margin vertikal bergaya buku tankobon.
- **2 Tab Utama Tanpa Reload:** Beralih mulus antara tab **Markas** (profil, daftar sosmed, format & playlist, katalog alat & mainan) dan tab **Kerja Sama** (statistik jangkauan, filter tarif per platform, paket bundling, FAQ, dan tombol salin email otomatis).
- **Modal Dukungan QRIS + SociaBuzz:** Popup donasi bawaan lengkap dengan tombol unduh gambar QRIS dan tautan dukungan eksternal.
- **Siap Halaman Statis (`/p/`):** Sudah dilengkapi shell khusus halaman statis Blogger sehingga kamu bisa menanamkan mini-game atau web app HTML langsung di menu **Halaman (Pages)** Blogger dengan tombol kembali otomatis.
- **URL Bersih:** Skrip ringan bawaan untuk menyembunyikan parameter `?m=1` di mobile browser.
- **Ringan & Tanpa Framework Berat:** 100% HTML, CSS, dan Vanilla JavaScript dalam satu file XML Blogger.

## Cara Pasang di Blogger

1. Unduh file `pure-manga-midnight-blogger.xml` dari repositori ini.
2. Masuk ke dashboard **Blogger** > menu **Tema (Theme)**.
3. Klik ikon panah di samping tombol **Sesuaikan (Customize)** > pilih **Cadangkan (Backup)** dulu untuk jaga-jaga.
4. Klik panah yang sama lagi > pilih **Edit HTML** (atau pilih **Pulihkan / Restore** lalu upload file `.xml`).
5. Jika lewat **Edit HTML**, hapus semua kode lama, tempel isi `pure-manga-midnight-blogger.xml`, lalu klik **Simpan**.

## Panduan Kustomisasi Cepat

Buka **Edit HTML** di Blogger lalu gunakan `Ctrl + F` untuk mencari dan mengganti kata kunci berikut:

| Kata Kunci (`Ctrl + F`) | Bagian yang Diganti |
| :--- | :--- |
| `NAMABRAND` / `NAMA KAMU` | Nama brand, judul situs, dan nama profil utama |
| `@usernamekamu` | Handle media sosial (YouTube, TikTok, Instagram, dll) |
| `emailbisnis@example.com` | Email kerja sama (muncul di tampilan dan tombol Salin Email) |
| `https://example.com/` | URL gambar favicon, logo, avatar, background manga, thumbnail playlist, dan QRIS |
| `PLAYLIST_ID_1` s.d. `4` | Link playlist YouTube pada bagian Format & Playlist |
| `/p/` | Link halaman statis Blogger pada bagian Alat & Mainan |
| `INVITE_DISCORD_KAMU` | Link undangan server Discord komunitas |

## Struktur Repositori

```text
pure-manga-midnight-blogger/
├── pure-manga-midnight-blogger.xml   # File template Blogger siap pasang
├── preview/
│   ├── markas.png                    # Screenshot tab Markas
│   └── kerjasama.png                 # Screenshot tab Kerja Sama
└── README.md                         # Dokumentasi & panduan pasang
```

## Lisensi & Kredit

Dirilis di bawah lisensi **MIT License** oleh **YORATSUKI**. Bebas digunakan, dimodifikasi, dan dipasang di blog pribadi kamu selama tetap mencantumkan kredit pembuat aslinya.
