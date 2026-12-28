---
date: 2026-12-28T08:41:00+07:00
title: "MariaDB System Variables"
group: 3C
sorts: 1
terms: "programing"
owner: Aulia Destyanazta Khairunnisa
description: "Referensi variabel sistem (system variables) di MariaDB Server"
---

## General

System variables adalah pengaturan server MariaDB. Lewat variabel ini kita bisa mengatur perilaku server, membatasi pemakaian sumber daya, dan mengatur performa.

Berbeda dengan status variables, yang dipakai untuk memantau kondisi server.

## Attribute

### Cakupan dan sifat

| Istilah | Pengertian |
|---|---|
| `GLOBAL` | Nilai untuk server. Koneksi baru memakai nilai ini |
| `SESSION` | Nilai untuk koneksi yang sedang dipakai saja |
| `Dynamic` | Bisa diubah saat server berjalan |

### Contoh variabel

| Variabel | Pengertian | Cakupan | Dynamic | Nilai bawaan |
|---|---|---|---|---|
| `autocommit` | Perubahan data langsung disimpan | Global, Session | Ya | `1` |
| `max_connections` | Jumlah koneksi klien paling banyak | Global | Ya | `151` |
| `wait_timeout` | Lama koneksi menganggur sebelum diputus (detik) | Global, Session | Ya | `28800` |
| `sql_mode` | Aturan cara server membaca dan menjalankan SQL | Global, Session | Ya | `STRICT_TRANS_TABLES, ERROR_FOR_DIVISION_BY_ZERO, NO_AUTO_CREATE_USER, NO_ENGINE_SUBSTITUTION` |
| `default_storage_engine` | Mesin penyimpanan untuk tabel baru | Global, Session | Ya | `InnoDB` |
| `character_set_server` | Set karakter bawaan server | Global, Session | Ya | `utf8mb4` (11.6 ke atas), `latin1` (11.5 ke bawah) |
| `time_zone` | Zona waktu | Global, Session | Ya | `SYSTEM` |
| `slow_query_log` | Mencatat query yang lambat (nama baru: `log_slow_query`) | Global, Session | Ya | `0` |
| `long_query_time` | Batas waktu query dianggap lambat (nama baru: `log_slow_query_time`) | Global, Session | Ya | `10` detik |

## Example

### Code Snippet 1: Melihat semua variabel

```sql
SHOW VARIABLES;
```

**Penjelasan**

Menampilkan daftar semua system variables beserta nilainya.

### Code Snippet 2: Mencari variabel tertentu

```sql
SHOW VARIABLES LIKE '%timeout%';
```

**Penjelasan**

Hanya menampilkan variabel yang namanya mengandung kata `timeout`. Tanda `%` artinya bebas diisi huruf apa saja.

### Code Snippet 3: Melihat satu nilai

```sql
SELECT @@global.max_connections, @@session.autocommit;
```

**Penjelasan**

`@@` dipakai untuk membaca nilai variabel. Bisa ditambah `global.` atau `session.`.

### Code Snippet 4: Mengubah nilai

```sql
SET SESSION wait_timeout = 600;
SET GLOBAL max_connections = 200;
```

**Penjelasan**

Baris pertama hanya berlaku untuk koneksi kita. Baris kedua berlaku untuk server, dan butuh hak akses khusus. Perubahan lewat `SET` hilang setelah server dinyalakan ulang.

### Code Snippet 5: Membaca dari information_schema

```sql
SELECT VARIABLE_NAME, GLOBAL_VALUE, DEFAULT_VALUE
FROM information_schema.SYSTEM_VARIABLES
WHERE VARIABLE_NAME = 'MAX_CONNECTIONS';
```

**Penjelasan**

Cara ini bisa membandingkan nilai sekarang dengan nilai bawaannya.

## Security and Privacy

- Berikan hak mengubah variabel `GLOBAL` hanya kepada admin.
- Catatan query lambat bisa memuat data dari query, jadi batasi siapa yang boleh membacanya.
- Catat nilai lama sebelum mengubah, supaya bisa dikembalikan.

## Technical Summary

- Variabel bisa diatur lewat perintah saat menjalankan server, file `my.cnf`, atau perintah `SET`.
- `SET` hanya bisa mengubah variabel yang Dynamic.
- Supaya perubahan menetap, tulis di `my.cnf`:

```ini
[mariadb]
max_connections = 200
```

- Ukuran angka boleh memakai akhiran seperti `K`, `M`, atau `G`, dengan kelipatan 1024.

## Specifications

| Item | Keterangan |
|---|---|
| Perangkat lunak | MariaDB Server |
| Klien | `mariadb` |
| File pengaturan | `my.cnf` |

## Compatibility

| Hal | Keterangan |
|---|---|
| `log_slow_query` | Sebelum MariaDB 10.11.0 bernama `slow_query_log` |
| `character_set_server` | Nilai bawaan berubah mulai MariaDB 11.6.0 |

## Reference

- MariaDB. (n.d.). *Server system variables*. https://mariadb.com/docs/server/ha-and-performance/optimization-and-tuning/system-variables/server-system-variables
- MariaDB. (n.d.). *SHOW VARIABLES*. https://mariadb.com/docs/server/reference/sql-statements/administrative-sql-statements/show/show-variables
- MariaDB. (n.d.). *SET*. https://mariadb.com/docs/server/reference/sql-statements/administrative-sql-statements/set-commands/set
- MariaDB. (n.d.). *Information Schema SYSTEM_VARIABLES table*. https://mariadb.com/docs/server/reference/system-tables/information-schema/information-schema-tables/information-schema-system_variables-table
