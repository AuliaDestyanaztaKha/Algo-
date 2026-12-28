---
date: 2026-12-28T09:06:00+07:00
title: "Tailwind CSS v2: Functions and Directives"
group: 3C
sorts: 1
terms: "programing"
owner: Aulia Destyanazta Khairunnisa
description: "Penjelasan @tailwind, @apply, @layer, dan @screen di Tailwind CSS v2"
---

## General

Directive adalah perintah khusus Tailwind yang ditulis di file CSS dan diawali tanda `@`. Tailwind mengubahnya menjadi CSS biasa saat proses build.

## Attribute

| Directive | Pengertian |
|---|---|
| `@tailwind` | Memasukkan gaya bawaan Tailwind ke file CSS |
| `@apply` | Memakai class utility di dalam CSS buatan sendiri |
| `@layer` | Menentukan kelompok gaya buatan sendiri: `base`, `components`, atau `utilities` |
| `@screen` | Membuat media query dengan nama breakpoint, misalnya `sm` |

## Example

### Code Snippet 1: @tailwind

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

**Penjelasan**

Tiga baris ini biasanya ditulis di file CSS utama. `base` berisi gaya dasar, `components` berisi gaya komponen, dan `utilities` berisi class kecil seperti `font-bold`. Ada juga `@tailwind screens` untuk mengatur letak varian responsif.

### Code Snippet 2: @apply

```css
.btn {
  @apply font-bold py-2 px-4 rounded;
}
```

**Penjelasan**

Class `btn` langsung punya tulisan tebal, jarak dalam, dan sudut membulat. Jadi kita tidak perlu menulis class yang sama berulang-ulang di HTML.

### Code Snippet 3: @apply dengan !important

```css
.tombol-penting {
  @apply bg-red-500 text-white !important;
}
```

**Penjelasan**

Secara bawaan, `@apply` membuang `!important` dari class yang dipakai. Kalau tetap dibutuhkan, tulis `!important` di akhir. Di Sass atau SCSS ditulis `#{!important}`.

### Code Snippet 4: @layer

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer components {
  .kartu {
    @apply p-4 rounded-lg shadow;
  }
}
```

**Penjelasan**

`.kartu` dimasukkan ke kelompok `components`. Tailwind menempatkannya bersama gaya komponen lain, sehingga masih bisa ditimpa oleh class utility. Gaya di dalam `@layer` juga ikut diperiksa saat CSS yang tidak terpakai dibuang (purge).

### Code Snippet 5: @screen

```css
.judul {
  @apply text-lg;
}

@screen sm {
  .judul {
    @apply text-2xl;
  }
}
```

**Penjelasan**

Di layar kecil judul berukuran `lg`. Mulai lebar 640px (`sm`), ukurannya menjadi `2xl`. Kita tidak perlu menghafal angka 640px.

## Security and Privacy

- Directive hanya mengatur tampilan, bukan untuk melindungi data.
- File CSS bisa dibaca siapa saja yang membuka halaman, jadi jangan menulis informasi rahasia di komentar CSS.

## Technical Summary

- Directive harus diproses oleh Tailwind. Browser tidak memahaminya secara langsung.
- Urutan hasil `@apply` mengikuti urutan CSS buatan Tailwind, bukan urutan penulisan class.
- Beberapa alat, misalnya `postcss-nesting`, tidak mengenali `@screen`. Gantinya `@media screen(sm)`.

## Specifications

| Item | Keterangan |
|---|---|
| Framework | Tailwind CSS v2 |
| Ditulis di | File CSS |
| Diproses oleh | Tailwind (lewat proses build) |

## Compatibility

| Versi | Keterangan |
|---|---|
| Tailwind v2 | Materi ini ditulis untuk versi ini |
| Tailwind v3 dan v4 | Ada perubahan, misalnya v4 memakai `@import "tailwindcss";` sebagai ganti `@tailwind`. Cek dokumentasi versinya |

## Reference

- Tailwind CSS. (n.d.). *Functions & directives* (Version 2). https://v2.tailwindcss.com/docs/functions-and-directives
