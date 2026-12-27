---
date: 2026-12-26T22:54:00+07:00
title: "MS Access Date and Other Functions"
group: 3C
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

### Code Snippet 1: 
**Menampilkan tanggal hari ini (Date)**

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

# Other Functions

## General
Other Functions adalah fungsi bawaan Microsoft Access untuk mengambil informasi pengguna atau komputer, dan untuk mengecek isi data sebelum diolah.

 ## Attribute

| No | Fungsi | Pengertian |
|---|---|---|
| 1 | CurrentUser | Menampilkan nama orang yang sedang memakai database |
| 2 | Environ | Mengambil informasi dari pengaturan komputer, misalnya nama akun Windows |
| 3 | IsDate | Mengecek apakah suatu data bisa dijadikan tanggal |
| 4 | IsNull | Mengecek apakah suatu data kosong |
| 5 | IsNumeric | Mengecek apakah suatu data berupa angka |

## Example

### Code Snippet 1
**Menampilkan nama pengguna database (CurrentUser)**

```sql
SELECT CurrentUser();
```

Hasil: Admin (jika database tidak diatur dengan akun khusus)

**Penjelasan**


Query ini digunakan untuk melihat nama orang yang sedang memakai database.

## Code Snippet 2
**Mengambil informasi komputer (Environ)**

```sql
SELECT Environ(1);
```

Hasil: teks berisi nama dan nilai variabel urutan pertama, isinya berbeda di tiap komputer
 
**Penjelasan**
 
Query ini digunakan untuk mengambil informasi dari pengaturan komputer. Angka `1` artinya mengambil yang urutan pertama. Kalau diblokir karena sandbox mode, jalankan `? Environ(1)` di Immediate Window (tekan Ctrl + G di editor VBA).
 
### Code Snippet 3
**Mengecek tanggal (IsDate)**
 
```sql
SELECT IsDate("August 25, 2017");
```
 
Hasil: -1 (benar)
 
**Penjelasan**
 
Query ini digunakan untuk mengecek apakah tulisan `August 25, 2017` bisa dianggap tanggal. Karena bisa, hasilnya `-1`, yang artinya benar.
 
### Code Snippet 4 
**Mengecek data kosong (IsNull)**
 
```sql
SELECT IsNull(null);
```
 
Hasil: -1 (benar)

MS Access Date and Other Functions
 · MD
---
date: 2026-12-27T19:36:00+07:00
title: "MS Access Date and Other Functions"
group: "MS Access Functions"
sorts: 1
terms: "programing"
owner: your name
description: "Penjelasan fungsi tanggal dan fungsi lainnya di Microsoft Access, dari Date sampai IsNumeric"
---
 
# Date Functions
 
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
 
### Code Snippet 1: Menampilkan tanggal hari ini (Date)
 
```sql
SELECT Date();
```
 
Hasil: 24/12/2026
 
**Penjelasan**
 
Query ini digunakan untuk menampilkan tanggal hari ini. Nah, di dalam kurung `Date()` tidak perlu diisi apa-apa, karena tanggalnya otomatis diambil dari komputer. Jadi kalau dijalankan besok, hasilnya juga ikut berubah.
 
### Code Snippet 2: Menambah 7 hari ke sebuah tanggal (DateAdd)
 
```sql
SELECT DateAdd("d", 7, #12/24/2026#);
```
 
Hasil: 31/12/2026
 
**Penjelasan**
 
Query ini digunakan untuk mencari tanggal 7 hari setelah 24 Desember 2026. Di sini `"d"` artinya yang ditambah adalah hari, `7` itu jumlah harinya, dan `#12/24/2026#` itu tanggal awalnya (urutannya bulan/hari/tahun).
 
### Code Snippet 3: Menghitung jarak dua tanggal (DateDiff)
 
```sql
SELECT DateDiff("d", #12/24/2026#, #12/31/2026#);
```
 
Hasil: 7
 
**Penjelasan**
 
Query ini digunakan untuk menghitung berapa hari dari 24 Desember sampai 31 Desember 2026. `"d"` artinya dihitung dalam hari. Tanggal awal ditulis duluan, baru tanggal akhir. Kalau urutannya dibalik, hasilnya jadi minus.
 
### Code Snippet 4: Mengambil bulan dari tanggal (Month)
 
```sql
SELECT Month(#12/24/2026#);
```
 
Hasil: 12
 
**Penjelasan**
 
Query ini digunakan untuk mengambil bulannya saja dari sebuah tanggal. Karena tanggalnya ada di bulan Desember, yang muncul adalah angka 12.
 
### Code Snippet 5: Mengambil tahun dari tanggal (Year)
 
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
 
- Tanggal yang ditulis langsung diapit tanda `#` dengan urutan bulan/hari/tahun, contohnya `#12/24/2026#`.
- Access menyimpan tanggal dan waktu sebagai angka. Bagian bulat untuk tanggal, bagian desimal untuk waktu.
- Nama hari, nama bulan, dan tampilan tanggal mengikuti pengaturan regional komputer.
 
## Specifications
 
| Item | Keterangan |
|---|---|
| Aplikasi | Microsoft Access |
| Versi | Access 2016, 2019, 2021, 2024, dan Microsoft 365 |
| Sistem operasi | Windows |
| Tempat dipakai | Query, form, report, dan VBA |
 
## Compatibility
 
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
 
# Other Functions
 
## General
 
Other Functions adalah fungsi bawaan Microsoft Access untuk mengambil informasi pengguna atau komputer, dan untuk mengecek isi data sebelum diolah.
 
## Attribute
 
| No | Fungsi | Pengertian |
|---|---|---|
| 1 | CurrentUser | Menampilkan nama orang yang sedang memakai database |
| 2 | Environ | Mengambil informasi dari pengaturan komputer, misalnya nama akun Windows |
| 3 | IsDate | Mengecek apakah suatu data bisa dijadikan tanggal |
| 4 | IsNull | Mengecek apakah suatu data kosong |
| 5 | IsNumeric | Mengecek apakah suatu data berupa angka |
 
## Example
 
### Code Snippet 1: Menampilkan nama pengguna database (CurrentUser)
 
```sql
SELECT CurrentUser();
```
 
Hasil: Admin (kalau database tidak diatur dengan akun khusus)
 
**Penjelasan**
 
Query ini digunakan untuk melihat nama orang yang sedang memakai database.
 
### Code Snippet 2: Mengambil informasi komputer (Environ)
 
```sql
SELECT Environ(1);
```
 
Hasil: teks berisi nama dan nilai variabel urutan pertama, isinya berbeda di tiap komputer
 
**Penjelasan**
 
Query ini digunakan untuk mengambil informasi dari pengaturan komputer. Angka `1` artinya mengambil yang urutan pertama. Kalau diblokir karena sandbox mode, jalankan `? Environ(1)` di Immediate Window (tekan Ctrl + G di editor VBA).
 
### Code Snippet 3: Mengecek tanggal (IsDate)
 
```sql
SELECT IsDate("August 25, 2017");
```
 
Hasil: -1 (benar)
 
**Penjelasan**
 
Query ini digunakan untuk mengecek apakah tulisan `August 25, 2017` bisa dianggap tanggal. Karena bisa, hasilnya `-1`, yang artinya benar.
 
### Code Snippet 4: Mengecek data kosong (IsNull)
 
```sql
SELECT IsNull(null);
```
 
Hasil: -1 (benar)
 
**Penjelasan**
 
Query ini digunakan untuk mengecek apakah datanya kosong. Karena yang dicek adalah `null` (tidak ada isinya), hasilnya `-1` atau benar.
 
### Code Snippet 5: Mengecek angka (IsNumeric)
 
```sql
SELECT IsNumeric("1030");
```
 
Hasil: -1 (benar)
 
**Penjelasan**
 
Query ini digunakan untuk mengecek apakah `1030` itu angka. Walaupun ditulis dalam tanda kutip, isinya tetap bisa dibaca sebagai angka, jadi hasilnya `-1` atau benar.
 
## Security and Privacy
 
- `Environ` diblokir di query saat sandbox mode aktif, karena termasuk fungsi yang dianggap tidak aman.
- `CurrentUser()` bukan nama akun Windows. Di file `.accdb` tidak ada keamanan tingkat pengguna, sehingga hasilnya biasanya `Admin` dan tidak cocok untuk mencatat siapa yang mengubah data.
- Informasi dari komputer, seperti nama akun, sebaiknya tidak ditampilkan kalau tidak diperlukan.


MS Access Date and Other Functions
 · MD
---
date: 2026-12-27T19:36:00+07:00
title: "MS Access Date and Other Functions"
group: "MS Access Functions"
sorts: 1
terms: "programing"
owner: your name
description: "Penjelasan fungsi tanggal dan fungsi lainnya di Microsoft Access, dari Date sampai IsNumeric"
---
 
# Date Functions
 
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
 
### Code Snippet 1: Menampilkan tanggal hari ini (Date)
 
```sql
SELECT Date();
```
 
Hasil: 24/12/2026
 
**Penjelasan**
 
Query ini digunakan untuk menampilkan tanggal hari ini. Nah, di dalam kurung `Date()` tidak perlu diisi apa-apa, karena tanggalnya otomatis diambil dari komputer. Jadi kalau dijalankan besok, hasilnya juga ikut berubah.
 
### Code Snippet 2: Menambah 7 hari ke sebuah tanggal (DateAdd)
 
```sql
SELECT DateAdd("d", 7, #12/24/2026#);
```
 
Hasil: 31/12/2026
 
**Penjelasan**
 
Query ini digunakan untuk mencari tanggal 7 hari setelah 24 Desember 2026. Di sini `"d"` artinya yang ditambah adalah hari, `7` itu jumlah harinya, dan `#12/24/2026#` itu tanggal awalnya (urutannya bulan/hari/tahun).
 
### Code Snippet 3: Menghitung jarak dua tanggal (DateDiff)
 
```sql
SELECT DateDiff("d", #12/24/2026#, #12/31/2026#);
```
 
Hasil: 7
 
**Penjelasan**
 
Query ini digunakan untuk menghitung berapa hari dari 24 Desember sampai 31 Desember 2026. `"d"` artinya dihitung dalam hari. Tanggal awal ditulis duluan, baru tanggal akhir. Kalau urutannya dibalik, hasilnya jadi minus.
 
### Code Snippet 4: Mengambil bulan dari tanggal (Month)
 
```sql
SELECT Month(#12/24/2026#);
```
 
Hasil: 12
 
**Penjelasan**
 
Query ini digunakan untuk mengambil bulannya saja dari sebuah tanggal. Karena tanggalnya ada di bulan Desember, yang muncul adalah angka 12.
 
### Code Snippet 5: Mengambil tahun dari tanggal (Year)
 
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
 
- Tanggal yang ditulis langsung diapit tanda `#` dengan urutan bulan/hari/tahun, contohnya `#12/24/2026#`.
- Access menyimpan tanggal dan waktu sebagai angka. Bagian bulat untuk tanggal, bagian desimal untuk waktu.
- Nama hari, nama bulan, dan tampilan tanggal mengikuti pengaturan regional komputer.
 
## Specifications
 
| Item | Keterangan |
|---|---|
| Aplikasi | Microsoft Access |
| Versi | Access 2016, 2019, 2021, 2024, dan Microsoft 365 |
| Sistem operasi | Windows |
| Tempat dipakai | Query, form, report, dan VBA |
 
## Compatibility
 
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
 
# Other Functions
 
## General
 
Other Functions adalah fungsi bawaan Microsoft Access untuk mengambil informasi pengguna atau komputer, dan untuk mengecek isi data sebelum diolah.
 
## Attribute
 
| No | Fungsi | Pengertian |
|---|---|---|
| 1 | CurrentUser | Menampilkan nama orang yang sedang memakai database |
| 2 | Environ | Mengambil informasi dari pengaturan komputer, misalnya nama akun Windows |
| 3 | IsDate | Mengecek apakah suatu data bisa dijadikan tanggal |
| 4 | IsNull | Mengecek apakah suatu data kosong |
| 5 | IsNumeric | Mengecek apakah suatu data berupa angka |
 
## Example
 
### Code Snippet 1: Menampilkan nama pengguna database (CurrentUser)
 
```sql
SELECT CurrentUser();
```
 
Hasil: Admin (kalau database tidak diatur dengan akun khusus)
 
**Penjelasan**
 
Query ini digunakan untuk melihat nama orang yang sedang memakai database.
 
### Code Snippet 2: Mengambil informasi komputer (Environ)
 
```sql
SELECT Environ(1);
```
 
Hasil: teks berisi nama dan nilai variabel urutan pertama, isinya berbeda di tiap komputer
 
**Penjelasan**
 
Query ini digunakan untuk mengambil informasi dari pengaturan komputer. Angka `1` artinya mengambil yang urutan pertama. Kalau diblokir karena sandbox mode, jalankan `? Environ(1)` di Immediate Window (tekan Ctrl + G di editor VBA).
 
### Code Snippet 3: Mengecek tanggal (IsDate)
 
```sql
SELECT IsDate("August 25, 2017");
```
 
Hasil: -1 (benar)
 
**Penjelasan**
 
Query ini digunakan untuk mengecek apakah tulisan `August 25, 2017` bisa dianggap tanggal. Karena bisa, hasilnya `-1`, yang artinya benar.
 
### Code Snippet 4: Mengecek data kosong (IsNull)
 
```sql
SELECT IsNull(null);
```
 
Hasil: -1 (benar)
 
**Penjelasan**
 
Query ini digunakan untuk mengecek apakah datanya kosong. Karena yang dicek adalah `null` (tidak ada isinya), hasilnya `-1` atau benar.
 
### Code Snippet 5: Mengecek angka (IsNumeric)
 
```sql
SELECT IsNumeric("1030");
```
 
Hasil: -1 (benar)
 
**Penjelasan**
 
Query ini digunakan untuk mengecek apakah `1030` itu angka. Walaupun ditulis dalam tanda kutip, isinya tetap bisa dibaca sebagai angka, jadi hasilnya `-1` atau benar.
 
## Security and Privacy
 
- `Environ` diblokir di query saat sandbox mode aktif, karena termasuk fungsi yang dianggap tidak aman.
- `CurrentUser()` bukan nama akun Windows. Di file `.accdb` tidak ada keamanan tingkat pengguna, sehingga hasilnya biasanya `Admin` dan tidak cocok untuk mencatat siapa yang mengubah data.
- Informasi dari komputer, seperti nama akun, sebaiknya tidak ditampilkan kalau tidak diperlukan.
 
## Technical Summary
 
- `IsDate`, `IsNull`, dan `IsNumeric` menghasilkan benar (`-1`) atau salah (`0`).
- `IsNumeric` menghasilkan salah untuk data tanggal.
- `IsNull` hanya mengecek `Null`. Teks kosong (`""`) tidak dianggap `Null`.
 
## Specifications
 
| Item | Keterangan |
|---|---|
| Aplikasi | Microsoft Access |
| Versi | Access 2016, 2019, 2021, 2024, dan Microsoft 365 |
| Sistem operasi | Windows |
| Tempat dipakai | Query, form, report, dan VBA (`Environ` terbatas di query) |
 
## Compatibility
 
| MS Access | MySQL | SQL Server |
|---|---|---|
| `CurrentUser()` | `CURRENT_USER()` | `CURRENT_USER` |
| `Environ()` | Tidak ada padanan langsung | Tidak ada padanan langsung |
| `IsDate()` | Tidak ada padanan langsung | `ISDATE()` |
| `IsNull()` | `ISNULL()` atau `IS NULL` | `IS NULL` |
| `IsNumeric()` | Tidak ada padanan langsung | `ISNUMERIC()` |

  
## Reference
 
- Microsoft. (n.d.). *Environ function*. Microsoft Support. https://support.microsoft.com/en-us/access/environ-function
- Microsoft. (n.d.). *Functions and properties in Access blocked by sandbox mode*. Microsoft Support. https://support.microsoft.com/en-us/access/functions-and-properties-in-access-blocked-by-sandbox-mode
- Microsoft. (n.d.). *IsNumeric function*. Microsoft Support. https://support.microsoft.com/en-us/access/isnumeric-function
- Microsoft. (n.d.). *What happened to user-level security?*. Microsoft Support. https://support.microsoft.com/en-us/access/what-happened-to-user-level-security
- W3Schools. (n.d.). *MS Access functions*. https://www.w3schools.com/sql/sql_ref_msaccess.asp
