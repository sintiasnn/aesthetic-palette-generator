# Aesthetic Palette Generator

Aplikasi satu file untuk membuat palet warna dari mood, kata kunci, atau gambar. Ketik sesuatu seperti `golden hour` atau `ocean`, atau tarik sebuah gambar, dan dapatkan lima warna lengkap dengan nama puitis, peran, deskripsi vibe, badge kontras, plus opsi export dan simpan.

Murni HTML + CSS + vanilla JavaScript. Tanpa framework, tanpa build step, tanpa backend.

## Cara menjalankan

**Paling gampang:** buka `index.html` langsung di browser (double-click). Itu saja.

**Via Docker (opsional):**

```bash
docker compose up
# lalu buka http://localhost:8080
```

Satu-satunya request eksternal adalah Google Fonts (Playfair Display + Inter). Semua data palet di-hardcode; tidak ada panggilan API.

## Fitur

- **Generate dari keyword/mood** — 12 mood dasar + ~60 alias. Keyword tak dikenal menghasilkan palet harmonis yang deterministik (keyword sama → hasil sama).
- **8 preset mood** — Sunset, Ocean, Forest, Y2K, Cottagecore, Vintage, Minimalist, Neon.
- **Ekstraksi dari gambar** — upload atau tarik-jatuhkan gambar; warna dominan diambil lewat Canvas (median-cut), semuanya di sisi klien.
- **Edit & kunci** — klik swatch untuk ubah hex lewat color picker; kunci warna favorit lalu Re-roll sisanya.
- **Badge kontras WCAG** — tiap swatch menampilkan rasio kontras + level AA/AAA.
- **Warna dengan identitas** — tiap warna punya nama puitis, peran (primary/secondary/accent/neutral/highlight), dan teks kontras otomatis.
- **Export** — Copy CSS Variables, Copy All Hex, Download PNG (via Canvas).
- **Simpan & riwayat** — favorit (dengan penamaan) di `localStorage`, plus 10 palet terakhir otomatis di section Recent Palettes.
- **Share URL** — encode 5 hex ke `?palette=...`; membuka link langsung memuat palet itu.
- **Dark / light mode** dan **keyboard shortcut** (Enter = generate, Ctrl/Cmd+S = save, Esc = clear).

## Keyboard shortcuts

| Tombol | Aksi |
| --- | --- |
| `Enter` | Generate palet dari input |
| `Ctrl/Cmd + S` | Simpan palet (buka dialog nama) |
| `Esc` | Kosongkan input / tutup dialog |

## Penyimpanan

Preferensi dan data disimpan di `localStorage`:

- `palette-favorites` — palet favorit
- `palette-history` — 10 palet terakhir
- `palette-theme` — pilihan dark/light

## Struktur file

```
aesthetic-palette-generator/
├── index.html          # seluruh aplikasi (HTML + CSS + JS inline)
├── Dockerfile
├── docker-compose.yml
├── README.md
└── .kiro/steering/project.md
```
