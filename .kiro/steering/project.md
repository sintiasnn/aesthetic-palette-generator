---
inclusion: always
---

# Aesthetic Palette Generator

Single-page app: ketik mood/keyword → dapat 5 warna dengan nama puitis, peran, deskripsi vibe, plus export & simpan. UI berbahasa Indonesia; nama warna & deskripsi berbahasa Inggris.

## Hard Constraints (jangan dilanggar)

- **Satu file saja: `index.html`.** Semua CSS di `<style>`, semua JS di `<script>`. Jangan buat file `.js`/`.css` terpisah.
- **Zero dependency, zero build.** Tanpa framework/library (React, Vue, jQuery, dll) dan tanpa build tool (Webpack, Vite, dll). Harus jalan dengan double-click `index.html`.
- **Tanpa backend / network call.** Satu-satunya request eksternal yang boleh: Google Fonts (Playfair Display + Inter). Semua data palette hardcoded; tidak ada fetch/API.
- **Persistensi hanya via `localStorage`.** Key: `palette-favorites`, `palette-history`, `palette-theme`.

## Architecture (kondisi saat ini — sudah lengkap)

Semua fitur Priority 1–3 sudah terimplementasi. Ubah kode secukupnya sesuai permintaan; jaga agar tetap konsisten dengan pola berikut.

- Seluruh JS dibungkus satu IIFE dengan `'use strict'`.
- **`PALETTES`**: object 12 base mood (`sunset`, `ocean`, `forest`, `y2k`, `cottagecore`, `vintage`, `minimalist`, `neon`, `cherry blossom`, `desert`, `midnight`, `spring`), masing-masing punya `description` + 5 `colors` (`hex`, `name`). Role di-assign otomatis via `ROLE_ORDER`.
- **`ROLE_ORDER`** = `['primary','secondary','accent','neutral','highlight']`. Selalu 5 warna, urutan peran ini tetap.
- **`ALIASES`**: 50+ keyword tambahan yang dipetakan ke 12 base mood.
- **Resolusi keyword** (`matchMood`): exact match → alias → substring → `null`.
- **Fallback** (`generateFallback`): keyword tak dikenal → palette harmonis via seeded RNG (`hashString` + `mulberry32`), jadi hasil deterministik per keyword. Warna dibuat di ruang HSL (`hslToHex`) dengan nama dari pool `ADJ`/`NOUNS`/`SUFFIX`.
- **State**: object `state.current` menyimpan palette aktif (`keyword`, `moodKey`, `colors`, `description`).
- **Share URL**: `?palette=FF5733,C70039,...` (max 5 hex). Di-load saat init; refleksikan lewat `history.replaceState`.
- **Export PNG**: Canvas API, digambar manual per swatch.

### Color utility yang sudah ada (reuse, jangan duplikasi)
`hexToRgb`, `hexToHsl`, `hslToHex`, `relativeLuminance`, `getTextColor` (hitam/putih otomatis by luminance), `hashString`, `mulberry32`.

## Code Conventions

- **Match gaya kode yang sudah ada:** ES5-style di dalam IIFE — pakai `var` + function declaration (bukan `const`/`let`/arrow), agar konsisten dengan file & kompatibel lintas browser tanpa transpile.
- Nama fungsi deskriptif dan verb-based (`generateAndRender`, `resolvePalette`, `copyText`, `saveFavorite`, `applyTheme`).
- Bungkus akses `localStorage` dan clipboard dengan `try/catch` + fallback (lihat `copyText`, `persistFavorites`) — jangan asumsikan tersedia.
- Register event listener setelah DOM siap (kode berjalan di akhir `<body>` dalam IIFE).

## Design System

- Font: Playfair Display (heading, sering italic) + Inter (body/mono).
- Radius: `--card-radius` 16px (card), `--btn-radius` 8px (button). Transition dasar `--ease` = `0.3s ease`.
- Warna UI **wajib** lewat CSS custom properties. Dark/light via `[data-theme]` di `<html>`; setiap variabel punya versi light & dark.
- Palette-sync: background body = gradient `--bg-c1`/`--bg-c2` (warna ke-1 & ke-5), di-set via JS saat generate.
- Stagger animation swatch pakai `animation-delay` bertahap (0/100/200/300/400ms), lewat CSS `@keyframes`, bukan JS.
- Soft box-shadow, latar pastel, glassmorphism (`backdrop-filter: blur`).

## Accessibility (pertahankan saat edit)

- Semua tombol/kontrol punya `aria-label`; label input di-hide secara visual (bukan dihapus).
- `:focus-visible` outline yang jelas; kontras teks minimal WCAG AA.
- Hormati `prefers-reduced-motion` (sudah ada rule yang menonaktifkan animasi).
- Swatch pakai `role="list"`/`listitem`; modal pakai `role="dialog"` + `aria-modal`.

## Feature Reference (semua sudah ada)

Generation (keyword/preset/fallback) · 8 preset button · 5 swatch (hover scale, klik hex → copy + toast, teks kontras otomatis) · mood description · background sync · export (Copy CSS Variables, Copy All Hex, Download PNG) · favorites + auto history (10 terakhir) + hapus individual · dark/light toggle · shortcut (Enter=generate, Ctrl/Cmd+S=save, Esc=clear/close) · naming modal sebelum save · Share URL · tints/shades · search favorites · harmony visualizer.

## File Structure

```
aesthetic-palette-generator/
├── index.html          ← satu-satunya file aplikasi (semua inline)
├── Dockerfile
├── docker-compose.yml
└── .kiro/steering/project.md
```
