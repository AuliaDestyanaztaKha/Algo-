---
date: 2026-12-28T08:21:00+07:00
title: "CSS Responsive (Bagian 1)"
group: 3C
sorts: 1
terms: "programing"
owner: Aulia Destyanazta Khairunnisa
description: "RWD Intro, RWD Viewport, RWD Grid View, dan RWD Media Queries"
---

# RWD Intro

## General

RWD (Responsive Web Design) adalah cara membuat halaman web supaya tetap bagus dan enak dipakai di komputer, tablet, maupun HP. Caranya cukup memakai HTML dan CSS, dengan mengubah ukuran, menyembunyikan, atau memindahkan isi halaman.

## Attribute

| Nama | Pengertian |
|---|---|
| `width` | Mengatur lebar elemen |
| `max-width` | Batas lebar paling besar |
| `height: auto` | Tinggi mengikuti lebar |
| `vw` | Satuan yang mengikuti lebar layar |
| `display: flex` | Menyusun elemen secara fleksibel |

## Example

### Code Snippet 1: Lebar memakai persen

```css
.kotak {
  width: 80%;
}
```

**Penjelasan**

Lebar kotak selalu 80% dari wadahnya, jadi ikut mengecil di layar kecil.

### Code Snippet 2: Gambar responsif

```css
img {
  max-width: 100%;
  height: auto;
}
```

**Penjelasan**

Gambar mengecil kalau layarnya sempit, tapi tidak melebar melebihi ukuran aslinya.

### Code Snippet 3: Ukuran teks mengikuti layar

```html
<h1 style="font-size: 8vw">Halo</h1>
```

**Penjelasan**

`8vw` artinya 8% dari lebar layar. Makin lebar layarnya, makin besar tulisannya.

### Code Snippet 4: Membatasi lebar halaman

```css
.wadah {
  max-width: 900px;
  margin: auto;
}
```

**Penjelasan**

Halaman paling lebar 900px dan berada di tengah.

### Code Snippet 5: Kotak yang bisa turun baris

```css
.baris {
  display: flex;
  flex-wrap: wrap;
}
.baris > div {
  flex: 1 1 200px;
}
```

**Penjelasan**

Kotak berjejer ke samping. Kalau tempatnya tidak cukup, kotak turun ke baris berikutnya.

## Security and Privacy

- Jangan menganggap isi yang disembunyikan dengan CSS itu aman. Isinya tetap bisa dilihat di kode halaman.

## Technical Summary

- RWD bukan program dan tidak wajib memakai JavaScript.
- Isi penting sebaiknya tetap ada di layar kecil.

## Specifications

| Item | Keterangan |
|---|---|
| Teknologi | HTML dan CSS |
| Cara mencoba | Simpan sebagai file `.html`, lalu buka di browser |

## Compatibility

| Browser | Dukungan |
|---|---|
| Chrome, Edge, Firefox, Safari versi modern | Didukung |
| Internet Explorer lama | Sebagian atau tidak didukung |

## Reference

- W3Schools. (n.d.). *RWD Intro*. https://www.w3schools.com/css/css_rwd_intro.asp

---

# RWD Viewport

## General

Viewport adalah bagian halaman web yang terlihat di layar. Ukurannya berbeda-beda, di HP jauh lebih kecil daripada di komputer. Kita mengaturnya dengan tag `meta` di dalam `<head>`.

## Attribute

| Nama | Pengertian |
|---|---|
| `name="viewport"` | Menandai bahwa tag `meta` ini untuk viewport |
| `width=device-width` | Lebar halaman mengikuti lebar layar perangkat |
| `initial-scale=1.0` | Perbesaran awal saat halaman dibuka |

## Example

### Code Snippet 1: Tag viewport dasar

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

**Penjelasan**

Ini baris yang sebaiknya ada di setiap halaman web.

### Code Snippet 2: Meletakkan di dalam head

```html
<!DOCTYPE html>
<html>
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
<body>
  <p>Halo</p>
</body>
</html>
```

**Penjelasan**

Tag viewport ditulis di bagian `<head>`, bukan di `<body>`.

### Code Snippet 3: Gambar tidak keluar layar

```html
<img src="foto.jpg" alt="Foto" style="max-width: 100%; height: auto;">
```

**Penjelasan**

Pengguna tidak perlu menggeser ke samping untuk melihat seluruh gambar. Siapkan file `foto.jpg` di folder yang sama.

### Code Snippet 4: Hindari lebar tetap

```css
/* kurang baik */
.kotak { width: 1000px; }

/* lebih baik */
.kotak { width: 100%; }
```

**Penjelasan**

Lebar 1000px tidak muat di layar HP, sedangkan 100% selalu muat.

### Code Snippet 5: Tinggi mengikuti layar

```css
.sampul {
  height: 100vh;
}
```

**Penjelasan**

`100vh` artinya setinggi viewport. Cocok untuk bagian sampul halaman.

## Security and Privacy

- Jangan mematikan fitur zoom, karena sebagian orang perlu memperbesar tulisan.

## Technical Summary

- Tanpa tag viewport, browser HP biasanya menampilkan halaman seperti di komputer, sehingga terlihat kecil.

## Specifications

| Item | Keterangan |
|---|---|
| Teknologi | HTML dan CSS |
| Cara mencoba | Simpan sebagai file `.html`, lalu buka di browser |

## Compatibility

| Browser | Dukungan |
|---|---|
| Chrome, Edge, Firefox, Safari versi modern | Didukung |
| Internet Explorer lama | Sebagian atau tidak didukung |

## Reference

- W3Schools. (n.d.). *RWD Viewport*. https://www.w3schools.com/css/css_rwd_viewport.asp

---

# RWD Grid View

## General

Grid view artinya halaman dibagi menjadi baris dan kolom, supaya isinya mudah diatur. Grid yang responsif biasanya punya 6 atau 12 kolom, yang melebar dan menyempit mengikuti ukuran browser.

## Attribute

| Nama | Pengertian |
|---|---|
| `box-sizing: border-box` | Padding dan border ikut dihitung dalam lebar elemen |
| `display: grid` | Menjadikan elemen sebagai grid |
| `grid-template-columns` | Mengatur jumlah dan lebar kolom |
| `grid-template-areas` | Memberi nama susunan area |
| `grid-area` | Menentukan elemen menempati area mana |
| `gap` | Jarak antar kotak |

## Example

### Code Snippet 1: Mengatur box-sizing

```css
* {
  box-sizing: border-box;
}
```

**Penjelasan**

Berlaku untuk semua elemen, supaya hitungan lebarnya tidak meleset.

### Code Snippet 2: Grid 3 kolom

```css
.grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
}
```

**Penjelasan**

`1fr` artinya satu bagian ruang. Jadi ketiga kolom sama lebar.

### Code Snippet 3: Grid 12 kolom

```css
.grid {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
}
.menu { grid-column: span 3; }
.isi  { grid-column: span 9; }
```

**Penjelasan**

Menu memakai 3 dari 12 kolom, isi memakai 9 kolom.

### Code Snippet 4: Jarak antar kotak

```css
.grid {
  display: grid;
  gap: 10px;
}
```

**Penjelasan**

Memberi jarak 10px antar kotak.

### Code Snippet 5: Susunan memakai nama area

```css
.grid {
  display: grid;
  grid-template-areas:
    'header header'
    'menu   main';
}
.header { grid-area: header; }
.menu   { grid-area: menu; }
.main   { grid-area: main; }
```

**Penjelasan**

Header memenuhi baris atas, sedangkan menu dan isi berdampingan di bawahnya.

## Security and Privacy

- Menyusun ulang tampilan dengan grid tidak menghapus data. Data rahasia jangan ditaruh di halaman.

## Technical Summary

- Urutan tampilan bisa diubah lewat CSS tanpa mengubah HTML.

## Specifications

| Item | Keterangan |
|---|---|
| Teknologi | HTML dan CSS |
| Cara mencoba | Simpan sebagai file `.html`, lalu buka di browser |

## Compatibility

| Browser | Dukungan |
|---|---|
| Chrome, Edge, Firefox, Safari versi modern | Didukung |
| Internet Explorer lama | Sebagian atau tidak didukung |

## Reference

- W3Schools. (n.d.). *RWD Grid View*. https://www.w3schools.com/css/css_rwd_grid.asp

---

# RWD Media Queries

## General

Media query adalah aturan CSS yang hanya berlaku kalau syaratnya terpenuhi, misalnya lebar layar tertentu. Ditulis dengan `@media`. Lebar tempat tampilan berubah disebut breakpoint.

## Attribute

| Nama | Pengertian |
|---|---|
| `@media` | Memulai media query |
| `screen` | Berlaku untuk tampilan di layar |
| `max-width` | Berlaku kalau lebar layar maksimal sekian |
| `min-width` | Berlaku kalau lebar layar minimal sekian |
| `orientation` | Posisi layar: `portrait` atau `landscape` |

## Example

### Code Snippet 1: Warna berubah di layar kecil

```css
@media only screen and (max-width: 600px) {
  body { background-color: lightblue; }
}
```

**Penjelasan**

Latar jadi biru muda kalau lebar layar 600px atau kurang.

### Code Snippet 2: Breakpoint 600px

```css
.kotak { width: 100%; }

@media only screen and (min-width: 600px) {
  .kotak { width: 50%; }
}
```

**Penjelasan**

Di HP kotak selebar layar. Mulai 600px, lebarnya jadi setengah.

### Code Snippet 3: Dua breakpoint

```css
.grid { display: grid; grid-template-columns: 1fr; }

@media only screen and (min-width: 600px) {
  .grid { grid-template-columns: 1fr 1fr; }
}
@media only screen and (min-width: 768px) {
  .grid { grid-template-columns: 1fr 1fr 1fr; }
}
```

**Penjelasan**

1 kolom di HP, 2 kolom mulai 600px, dan 3 kolom mulai 768px.

### Code Snippet 4: Posisi layar

```css
@media only screen and (orientation: landscape) {
  body { background-color: lightyellow; }
}
```

**Penjelasan**

Latar berubah kalau lebar layar lebih besar daripada tingginya.

### Code Snippet 5: Menyembunyikan elemen

```css
@media only screen and (max-width: 600px) {
  .iklan { display: none; }
}
```

**Penjelasan**

Elemen dengan class `iklan` tidak tampil di layar kecil.

## Security and Privacy

- `display: none` hanya menyembunyikan tampilan. Isinya tetap terkirim ke perangkat pengguna.

## Technical Summary

- Pendekatan *mobile first* artinya gaya untuk HP ditulis dulu, lalu ditambah aturan `min-width` untuk layar lebih besar.
- Jumlah breakpoint boleh disesuaikan dengan kebutuhan.

## Specifications

| Item | Keterangan |
|---|---|
| Teknologi | HTML dan CSS |
| Cara mencoba | Simpan sebagai file `.html`, lalu buka di browser |

## Compatibility

| Browser | Dukungan |
|---|---|
| Chrome, Edge, Firefox, Safari versi modern | Didukung |
| Internet Explorer lama | Sebagian atau tidak didukung |

## Reference

- W3Schools. (n.d.). *RWD Media Queries*. https://www.w3schools.com/css/css_rwd_mediaqueries.asp
