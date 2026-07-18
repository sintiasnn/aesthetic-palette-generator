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

## Architecture (kondisi saat ini)

Priority 1 & 2 lengkap, plus sebagian P3 (ekstraksi gambar, edit hex, lock/re-roll, badge kontras). Lihat "Feature Reference" di bawah untuk daftar akurat mana yang sudah/belum ada. Ubah kode secukupnya sesuai permintaan; jaga agar tetap konsisten dengan pola berikut.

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
`hexToRgb`, `hexToHsl`, `hslToHex`, `rgbToHex`, `relativeLuminance`, `contrastRatio`, `wcagLevel`, `getTextColor` (pilih dark/light dengan kontras tertinggi via `TEXT_DARK`/`TEXT_LIGHT`), `simulateCVD` (+ `CVD_MATRICES`), `cloneColors`, `circularHueMean`, `harmoniousColorsAround`, `hashString`, `mulberry32`, `makeName`.

### Render & edit helper (reuse)
- `renderSwatches(colors, animate)` — `animate=false` melewati stagger animation (untuk update in-place seperti edit/lock).
- `refreshCurrent(animate)` — render ulang `state.current` (swatch + background + description + preset highlight).
- `applyResolved(resolved)` — set `state.current` lalu `refreshCurrent(true)`; default-kan `locked=false`.
- `buildResolvedFromHexes(hexes, keyword, description)` — bangun objek resolved dari array hex (dipakai Share URL & ekstraksi gambar).
- Edit: `openColorEditor(idx)` → `#colorPicker`; `setSwatchColor(idx, hex)`; `toggleLock(idx)`; `rerollUnlocked()`; `randomHarmoniousColors()`.
- Gambar: `handleImageFile(file)` → `extractPalette(pixels, count)` (median cut) → `channelRange`/`averageColor`.
- Tiap warna di `state.current.colors` punya `locked` (boolean). Edit/re-roll set `keyword='Custom'` & `moodKey=null` via `markCustom()`.

## Code Conventions

- **Match gaya kode yang sudah ada:** ES5-style di dalam IIFE — pakai `var` + function declaration (bukan `const`/`let`/arrow), agar konsisten dengan file & kompatibel lintas browser tanpa transpile.
- Nama fungsi deskriptif dan verb-based (`generateAndRender`, `resolvePalette`, `copyText`, `saveFavorite`, `applyTheme`).
- Bungkus akses `localStorage` dan clipboard dengan `try/catch` + fallback (lihat `copyText`, `persistFavorites`) — jangan asumsikan tersedia.
- Register event listener setelah DOM siap (kode berjalan di akhir `<body>` dalam IIFE).

## Design System

- Font: Playfair Display (heading, sering italic) + Inter (body). Angka hex/kbd/badge pakai stack monospace lewat var `--mono` (bukan Inter).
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

## Feature Reference

Daftar ini mencerminkan kondisi kode `index.html` yang sebenarnya. Jangan menandai fitur "sudah ada" kecuali benar-benar terimplementasi.

### Sudah terimplementasi
- Generation (keyword / preset / fallback deterministik).
- 8 preset button (sunset, ocean, forest, y2k, cottagecore, vintage, minimalist, neon).
- 5 swatch: hover `scale(1.03)`, klik hex → copy + toast, teks kontras otomatis (max-contrast dark/light).
- Mood description + background sync (gradient warna ke-1 & ke-5).
- Export: Copy CSS Variables, Copy All Hex, Download PNG (Canvas).
- Favorites + naming modal sebelum save + hapus individual.
- Auto history (10 terakhir) dengan section "Recent Palettes" yang bisa diklik.
- Dark/light toggle (persist ke `palette-theme`).
- Keyboard shortcut: Enter = generate, Ctrl/Cmd+S = save (buka naming modal), Esc = clear input / close modal.
- Share URL (`?palette=...`) dengan load saat init + `history.replaceState`.
- **Ekstraksi palette dari gambar** (upload button + drag-drop ke area palette → median-cut quantization di canvas).
- **Edit hex manual per swatch** (klik swatch / Enter → native color picker; nama & kontras regenerate).
- **Lock swatch + Re-roll** (kunci warna, generate ulang hanya yang tidak terkunci). Re-roll menjaga hue family palet lewat `circularHueMean` + `harmoniousColorsAround` (bukan acak total).
- **Badge kontras WCAG per swatch** (rasio + label AA/AAA/Fail).
- **Simulasi color blindness** (protanopia/deuteranopia/tritanopia) via matriks CVD sRGB (`simulateCVD`). View-layer saja: `state.cbMode` + `displayColors()`; `state.current.colors` tetap warna asli, hex label memakai `trueHex`.
- Persistensi bersih: `cloneColors()` membuang flag `locked` saat simpan ke favorites/history; `applyResolved` meng-clone colors agar entry tersimpan tidak termutasi saat editing.

### Belum diimplementasi (kandidat lanjutan, JANGAN diklaim sudah ada)
- Tints/shades per warna.
- Search / filter favorites.
- Harmony visualizer + skema harmoni formal (complementary/analogous/triadic/monochromatic) untuk fallback (catatan: re-roll sudah pakai analogous di sekitar hue mean, tapi belum ada pemilih skema eksplisit).
- Export tambahan (JSON/SCSS/Tailwind/ASE).

## File Structure

```
aesthetic-palette-generator/
├── index.html          ← satu-satunya file aplikasi (semua inline)
├── Dockerfile
├── docker-compose.yml
└── .kiro/steering/project.md
```
