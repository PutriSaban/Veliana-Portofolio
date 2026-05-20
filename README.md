# Veliana Putri Ayu Saban — Portfolio Website

Portfolio fotografer profesional berbasis di Tangerang Selatan.

## Struktur Folder

```
veliana-portfolio/
├── index.html          ← halaman utama
├── css/
│   └── style.css       ← semua styling
├── js/
│   └── main.js         ← interaksi & animasi
├── images/             ← letakkan semua foto di sini
│   ├── profile.jpg     ← foto profil (rasio 3:4, contoh 600x800px)
│   ├── work-1.jpg      ← karya portfolio 1 (foto utama/wide)
│   ├── work-2.jpg      ← karya portfolio 2
│   ├── work-3.jpg      ← karya portfolio 3
│   ├── work-4.jpg      ← karya portfolio 4
│   └── work-5.jpg      ← karya portfolio 5
└── README.md
```

## Cara Upload ke GitHub Pages

1. Buat akun di [github.com](https://github.com) jika belum punya
2. Klik **New repository** → beri nama, contoh: `veliana-portfolio`
3. Upload semua file ini ke repository tersebut
4. Masuk ke **Settings → Pages**
5. Di bagian **Source**, pilih branch `main` → folder `/ (root)` → klik **Save**
6. Website kamu akan live di: `https://[username].github.io/veliana-portfolio`

## Cara Ganti Konten

### Ganti Foto
- Letakkan foto di folder `images/`
- Nama file harus sama persis: `profile.jpg`, `work-1.jpg` dst
- Rekomendasi ukuran:
  - `profile.jpg` → portrait, minimal 600×800px
  - `work-1.jpg` (foto wide) → minimal 1200×600px
  - `work-2` sampai `work-5` → square, minimal 600×600px

### Edit Teks Bio
- Buka `index.html` → cari bagian `<!-- ABOUT -->`
- Ganti teks paragraf sesuai kebutuhan

### Ganti Statistik
- Cari `3+`, `150+`, `500+` di `index.html` → edit angkanya

### Tambah Karya Portfolio
- Duplikat salah satu blok `<div class="portfolio-item">` di `index.html`
- Tambahkan foto baru di folder `images/`

### Ubah Judul Karya
- Di `index.html`, cari `portfolio-overlay-title` dan `portfolio-overlay-cat`
- Ganti teks sesuai nama & kategori foto kamu

## Kontak & Sosmed

Sudah terhubung ke:
- WhatsApp: 0812-3991-1198
- Instagram: @putrisaban
- TikTok: @putrisaban
