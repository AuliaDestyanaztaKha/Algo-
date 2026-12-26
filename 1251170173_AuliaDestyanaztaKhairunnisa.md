---
date: 2026-12-26T22:54:00+07:00
title: "title"
group: 
sorts: 1
terms: "programing"
owner: Aulia Destyanazta Khairunnisa
description: Penjelasan fungsi tanggal dan waktu di Microsoft Access, dari Date sampai Year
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

''' sql 
SELECT DataAdd("d", 7, #12/24/2026#);
'''

Hasil: 31/12/2026

**Penjelasan**

Query ini digunakan untuk mencari tanggal 7 hari setelah 24 Desember 2026. Di sini `"d"` artinya yang ditambah adalah hari, `7` itu jumlah harinya, dan `#12/24/2026#` itu tanggal awalnya (urutannya bulan/hari/tahun).
###  code snipet 3

###  code snipet 4

###  code snipet 5

## Security and Privacy

Contain of information about security and privacy

## Technical Summary
Contain of information about tecnical things


## Spesifications

Contain of information about technology spesification

## Compability

Contain of compability of subject to another technology, using table for this kind of informtion.

## Reference

list of reference for documentation compilation, Use APA Style of citation
- ref 1
- ref 2



