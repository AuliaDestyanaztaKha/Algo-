---
date: 2026-12-27T20:34:00+07:00
title: "Dart Files"
group: 3C
sorts: 1
terms: "programing"
owner: Aulia Destyanazta Khairunnisa
description: "Cara membuat, membaca, menambah, dan menghapus file di bahasa Dart"
---

## General

Dart bisa bekerja dengan file memakai class `File` dari library `dart:io`. Dengan class ini kita bisa menulis file, membacanya, menambah isinya, mengecek apakah filenya ada, dan menghapusnya.

Membuat objek `File('catatan.txt')` belum membuat file di komputer. Objek itu baru menuju ke lokasi filenya. File baru dibuat saat kita menulis sesuatu ke dalamnya.

## Attribute

| No | Method | Pengertian |
|---|---|---|
| 1 | `writeAsStringSync()` | Menulis teks ke file. Isi lama diganti |
| 2 | `readAsStringSync()` | Membaca seluruh isi file sebagai satu teks |
| 3 | `readAsLinesSync()` | Membaca isi file per baris, hasilnya berupa List |
| 4 | `existsSync()` | Mengecek apakah file ada, hasilnya `true` atau `false` |
| 5 | `deleteSync()` | Menghapus file |
| 6 | `FileMode.append` | Pilihan supaya teks ditambahkan di akhir file, bukan mengganti isi lama |

Method yang namanya berakhiran `Sync` membuat program menunggu sampai prosesnya selesai. Versi tanpa `Sync`, misalnya `readAsString()`, dipakai bersama `await`.

## Example

### Code Snippet 1
**Menulis dan membaca file**

```dart
import 'dart:io';

void main() {
  var file = File('catatan.txt');
  file.writeAsStringSync('Halo, ini catatanku');
  print(file.readAsStringSync());
}
```

Hasil:

```text
Halo, ini catatanku
```

**Penjelasan**

Program ini menulis teks ke file `catatan.txt`, lalu membacanya lagi dan menampilkannya. Kalau filenya belum ada, otomatis dibuat.

### Code Snippet 2
**Mengecek dan menghapus file**

```dart
import 'dart:io';

void main() {
  var file = File('sementara.txt');
  file.writeAsStringSync('data');
  print(file.existsSync());
  file.deleteSync();
  print(file.existsSync());
}
```

Hasil:

```text
true
false
```

**Penjelasan**

Setelah ditulis, filenya ada, jadi hasilnya `true`. Setelah dihapus dengan `deleteSync()`, hasilnya `false`.

### Code Snippet 3
**Menambah isi file dan membaca per baris**

```dart
import 'dart:io';

void main() {
  var file = File('belanja.txt');
  file.writeAsStringSync('Beras\n');
  file.writeAsStringSync('Telur\n', mode: FileMode.append);
  for (var baris in file.readAsLinesSync()) {
    print(baris);
  }
}
```

Hasil:

```text
Beras
Telur
```

**Penjelasan**

`Telur` ditambahkan di bawah `Beras` karena memakai `FileMode.append`. Tanpa itu, `Beras` akan tertimpa. `\n` artinya pindah baris.

### Code Snippet 4
**Membaca file secara async**

```dart
import 'dart:io';

Future<void> main() async {
  var file = File('pesan.txt');
  await file.writeAsString('Selamat belajar Dart');
  var isi = await file.readAsString();
  print(isi);
}
```

Hasil:

```text
Selamat belajar Dart
```

**Penjelasan**

`await` artinya tunggu sampai proses file selesai, baru lanjut ke baris berikutnya. Cara ini cocok untuk file besar, karena program tidak terblokir saat menunggu.

### Code Snippet 5
**Mengatasi error**

```dart
import 'dart:io';

void main() {
  try {
    print(File('tidak_ada.txt').readAsStringSync());
  } on FileSystemException {
    print('File tidak bisa dibaca');
  }
}
```

Hasil:

```text
File tidak bisa dibaca
```

**Penjelasan**

Membaca file yang tidak ada akan menimbulkan `FileSystemException`. Dengan `try` dan `on`, program tidak berhenti mendadak, tapi menampilkan pesan.

## Security and Privacy

- Jangan menyimpan password atau data pribadi sebagai teks biasa di file.
- Periksa dulu nama atau lokasi file yang diketik pengguna, supaya program tidak membuka atau menghapus file yang salah.
- `deleteSync()` langsung menghapus file, jadi pastikan lokasinya benar.

## Technical Summary

- Semua contoh memakai `import 'dart:io';`.
- `writeAsStringSync()` mengganti isi lama, kecuali memakai `FileMode.append`.
- File dengan lokasi relatif, seperti `catatan.txt`, dicari di folder tempat program dijalankan.

## Specifications

| Item | Keterangan |
|---|---|
| Bahasa | Dart |
| Library | `dart:io` |
| Class utama | `File` |
| Cara menjalankan | `dart run nama_file.dart` |

## Compatibility

| Lingkungan | Bisa memakai `File`? |
|---|---|
| Dart command line | Bisa |
| Dart server | Bisa |
| Flutter Android dan iOS | Bisa, di folder yang diizinkan aplikasi |
| Flutter desktop | Bisa |
| Web (browser) | Tidak bisa |

## Reference

- W3Schools. (n.d.). *Dart files*. https://www.w3schools.com/dart/dart_files.php
