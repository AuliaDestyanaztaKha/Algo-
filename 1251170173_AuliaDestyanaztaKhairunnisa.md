---
date: 2026-12-26T22:54:00+07:00
title: "MS Access Date and Other Functions"
group: 
sorts: 1
terms: "programing"
owner: Aulia Destyanazta Khairunnisa
description: Penjelasan fungsi tanggal dan fungsi lainnya di Microsoft Access, dari Date sampai IsNumeric
---

## General
Fungsi tanggal adalah fungsi bawaan Microsoft Access untuk mengolah tanggal dan waktu. Dengan fungsi ini kita bisa menampilkan tanggal hari ini, menghitung jarak dua tanggal, atau mengambil bagian tertentu seperti bulan dan tahun. Contoh datanya bisa tanggal ulang tahun atau tanggal pemesanan customer.

## Attribute
| No | Fungsi | Pengertian |
|---|---|---|
| 1 | Date | Menampilkan tanggal hari ini sesuai jam di komputer |
| 2 | DateAdd | Menambah waktu ke suatu tanggal, misalnya 7 hari lagi itu tanggal berapa |
| 3 | DateDiff | Menghitung jarak antara dua tanggal, misalnya berapa hari lagi sampai ujian |
| 4 | DatePart | Mengambil satu bagian dari tanggal, misalnya bulannya atau tahunnya saja, dalam bentuk angka |
| 5 | DateSerial | Menyusun angka tahun, bulan, dan hari menjadi satu tanggal |
| 6 | DateValue | Mengubah tulisan menjadi tanggal yang bisa dihitung |
| 7 | Day | Mengambil angka harinya saja dari sebuah tanggal |
| 8 | Format | Mengatur gaya tampilan tanggal, misalnya 23-12-2026 |
| 9 | Hour | Mengambil angka jamnya saja |
| 10 | Minute | Mengambil angka menitnya saja |
| 11 | Month | Mengambil angka bulannya saja dari sebuah tanggal |
| 12 | MonthName | Mengubah angka bulan menjadi nama bulan, misalnya 12 menjadi Desember |
| 13 | Now | Menampilkan tanggal dan jam saat ini sekaligus |
| 14 | Second | Mengambil angka detiknya saja |
| 15 | Time | Menampilkan jam saat ini sesuai jam di komputer |
| 16 | TimeSerial | Menyusun angka jam, menit, dan detik menjadi satu waktu |
| 17 | TimeValue | Mengubah tulisan menjadi waktu |
| 18 | Weekday | Memberi tahu sebuah tanggal jatuh di hari ke berapa dalam seminggu, dalam bentuk angka |
| 19 | WeekdayName | Mengubah nomor hari menjadi nama hari |
| 20 | Year | Mengambil angka tahunnya saja dari sebuah tanggal |

Kode interval untuk `DateAdd`, `DateDiff`, dan `DatePart`:

 
| Kode | Arti | Kode | Arti |
|---|---|---|---|
| `yyyy` | Tahun | `h` | Jam |
| `m` | Bulan | `n` | Menit |
| `d` | Hari | `s` | Detik |

## Example

###  code snipet 1
**Menampilkan tanggal Hari ini (Date)**

```sql
SELECT Date();
```

Hasil: 24/12/2026

**Penjelasan**

Query ini digunakan untuk menampilkan tanggal hari ini. Nah, di dalam kurung `Date()` tidak perlu diisi, karena tanggalnya otomatis diambil dari komputer. Jadi kalau dijalankan besok, hasilnya juga ikut berubah.

###  code snipet 2
**Menambah 7 hari ke sebuah tanggal (DateAdd)**

```sql 
SELECT DataAdd("d", 7, #12/24/2026#);
```

Hasil: 31/12/2026

**Penjelasan**

Query ini digunakan untuk mencari tanggal 7 hari setelah 24 Desember 2026. Di sini `"d"` artinya yang ditambah adalah hari, `7` itu jumlah harinya, dan `#12/24/2026#` itu tanggal awalnya (urutannya bulan/hari/tahun).

###  code snipet 3
**Menghitung jarak dua tanggal (DateDiff)**

```sql
SELECT DateDiff("d", #12/24/2026#, #12/31/2026#);
```

Hasil: 7

**Penjelasan**

Query ini digunakan untuk menghitung berapa hari dari 24 Desember sampai 31 Desember 2026. `"d"` artinya dihitung dalam hari. Tanggal awal ditulis duluan, baru tanggal akhir. Kalau urutannya dibalik, hasilnya jadi minus.

###  code snipet 4
**Mengambil bulan dari tanggal (Month)**

```sql
SELECT Month(#12/24/2026#);
```

Hasil: 12

**Penjelasan**

Query ini digunakan untuk mengambil bulannya saja dari sebuah tanggal. Karena tanggalnya ada di bulan Desember, yang muncul adalah angka 12.

###  code snipet 5
**Mengambil tahun dari tanggal (Year)**

```sql
SELECT Year(#12/24/2026#);
```

Hasil: 2026

**Penjelasan**

Query ini digunakan untuk mengambil tahunnya saja. Jadi hari dan bulannya diabaikan, yang muncul cuma 2026.

## Security and Privacy

- Tanggal lahir termasuk data pribadi, jadi tampilkan hanya kepada orang yang memang perlu.
- `Date()`, `Time()`, dan `Now()` mengikuti jam komputer. Kalau jam komputer salah atau diubah, data yang tercatat ikut salah.

## Technical Summary

- Tanggal yang ditulis langsung dengan tanda `#` urutan bulan/hari/tahun, contohnya `#12/24/2026#`.
- Access menyimpan tanggal dan waktu sebagai angka. Bagian bulat untuk tanggal dan desimal untuk waktu.
- Nama hari, nama bulan, dan tampilan tanggal mengikuti pengaturan regional komputer.

## Spesifications

| Item | Keterangan |
|---|---|
| Aplikasi | Microsoft Access |
| Versi | Access 2016, 2019, 2021, 2024, dan Microsoft 365 |
| Sistem operasi | Windows |
| Tempat dipakai | Query, form, report, dan VBA |

## Compability

| MS Access | MySQL | SQL Server |
|---|---|---|
| `Date()` | `CURDATE()` | `CAST(GETDATE() AS date)` |
| `Now()` | `NOW()` | `GETDATE()` |
| `DateAdd()` | `DATE_ADD()` | `DATEADD()` |
| `DateDiff()` | `DATEDIFF()` (hanya hari) | `DATEDIFF()` |
| `DatePart()` | `EXTRACT()` | `DATEPART()` |
| `DateSerial()` | `MAKEDATE()` (cara pakai berbeda) | `DATEFROMPARTS()` |
| `Format()` | `DATE_FORMAT()` | `FORMAT()` |

## Reference

- Microsoft. (n.d.). *Choose the right date function*. Microsoft Support. https://support.microsoft.com/en-us/access/choose-the-right-date-function
- W3Schools. (n.d.). *MS Access functions*. https://www.w3schools.com/sql/sql_ref_msaccess.asp

---



