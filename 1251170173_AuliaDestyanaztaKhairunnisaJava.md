---
date: 2026-12-27T22:55:00+07:00
title: "Java Optional"
group: 3C
sorts: 1
terms: "programing"
owner: Aulia Destyanazta Khairunnisa
description: "Cara memakai Optional di Java untuk menangani nilai yang mungkin kosong"
---

## General

Optional itu seperti kotak yang bisa ada isinya atau kosong. Dipakai supaya kita tidak lupa menangani data yang tidak ada, sehingga terhindar dari error `NullPointerException`.

Contohnya, saat mencari data di `HashMap` dengan kunci yang tidak ada, hasilnya `null`. Kalau `null` itu langsung dipakai, program bisa error.

## Attribute

| No | Method | Pengertian |
|---|---|---|
| 1 | `empty()` | Membuat Optional kosong |
| 2 | `of()` | Membuat Optional berisi nilai. Nilainya tidak boleh `null` |
| 3 | `ofNullable()` | Membuat Optional dari nilai yang boleh `null`. Kalau `null`, hasilnya kosong |
| 4 | `isPresent()` | Mengecek apakah ada isinya |
| 5 | `ifPresent()` | Menjalankan perintah hanya kalau ada isinya |
| 6 | `get()` | Mengambil isinya. Error kalau kosong |
| 7 | `orElse()` | Mengambil isinya, atau nilai cadangan kalau kosong |
| 8 | `orElseGet()` | Sama seperti `orElse()`, tapi nilai cadangannya dibuat lewat lambda |
| 9 | `orElseThrow()` | Mengambil isinya, atau melempar error kalau kosong |
| 10 | `filter()` | Mempertahankan isi hanya kalau cocok dengan syarat |
| 11 | `map()` | Mengubah isi menjadi nilai baru |
| 12 | `flatMap()` | Seperti `map()`, untuk fungsi yang hasilnya sudah berupa Optional |

## Example

### Code Snippet 1
**Membuat Optional dan mengecek isinya**

```java
import java.util.Optional;

public class Main {
  public static void main(String[] args) {
    Optional<String> nama = Optional.of("Liam");
    Optional<String> kosong = Optional.empty();

    System.out.println(nama.isPresent());
    System.out.println(kosong.isPresent());
  }
}
```

Hasil:

```text
true
false
```

**Penjelasan**

`nama` berisi `Liam`, jadi hasilnya `true`. `kosong` tidak ada isinya, jadi hasilnya `false`.

### Code Snippet 2
**Memberi nilai cadangan dengan orElse()**

```java
import java.util.Optional;

public class Main {
  public static void main(String[] args) {
    String input = null;
    Optional<String> nama = Optional.ofNullable(input);

    System.out.println(nama.orElse("Tamu"));
  }
}
```

Hasil:

```text
Tamu
```

**Penjelasan**

`ofNullable()` dipakai karena datanya bisa saja `null`. Karena kosong, yang ditampilkan adalah nilai cadangannya, yaitu `Tamu`.

### Code Snippet 3
**Menjalankan perintah kalau ada isinya dengan ifPresent()**

```java
import java.util.Optional;

public class Main {
  public static void main(String[] args) {
    Optional<String> nama = Optional.of("Liam");

    nama.ifPresent(n -> System.out.println("Halo " + n));
  }
}
```

Hasil:

```text
Halo Liam
```

**Penjelasan**

Perintah di dalam `ifPresent()` hanya jalan kalau Optional ada isinya. Kalau kosong, tidak terjadi apa-apa.

### Code Snippet 4
**Mencari ibu kota**

```java
import java.util.Optional;

public class Main {
  static Optional<String> cariIbuKota(String negara) {
    if (negara.equals("Indonesia")) {
      return Optional.of("Jakarta");
    }
    return Optional.empty();
  }

  public static void main(String[] args) {
    System.out.println(cariIbuKota("Indonesia").orElse("Tidak ditemukan"));
    System.out.println(cariIbuKota("Spanyol").orElse("Tidak ditemukan"));
  }
}
```

Hasil:

```text
Jakarta
Tidak ditemukan
```

**Penjelasan**

Method `cariIbuKota` mengembalikan Optional, bukan `null`. Jadi yang memanggil harus menyiapkan jawaban kalau datanya tidak ada.

### Code Snippet 5
**Mengubah dan menyaring isi dengan map() dan filter()**

```java
import java.util.Optional;

public class Main {
  public static void main(String[] args) {
    Optional<String> nama = Optional.of("Liam");

    System.out.println(nama.map(String::toUpperCase).orElse("-"));
    System.out.println(nama.filter(n -> n.startsWith("A")).orElse("-"));
  }
}
```

Hasil:

```text
LIAM
-
```

**Penjelasan**

`map()` mengubah isinya menjadi huruf besar. `filter()` hanya mempertahankan isi yang cocok dengan syarat. `Liam` tidak diawali `A`, jadi yang muncul `-`.

## Security and Privacy

- Optional bukan fitur keamanan. Data pribadi di dalamnya tetap bisa dibaca oleh program.
- Data dari pengguna tetap harus dicek kebenarannya, tidak cukup hanya dicek kosong atau tidak.

## Technical Summary

- Optional perlu `import java.util.Optional;`.
- Tipe isinya ditulis di dalam `<>`, misalnya `Optional<String>`.
- Hindari `get()` tanpa mengecek isinya. Lebih aman memakai `orElse()` atau `orElseThrow()`.

## Specifications

| Item | Keterangan |
|---|---|
| Bahasa | Java |
| Package | `java.util` |
| Class | `Optional<T>` |

## Compatibility

| Versi Java | Dukungan |
|---|---|
| Java 7 ke bawah | Belum ada Optional |
| Java 8 ke atas | Semua method di tabel Attribute tersedia (`orElseThrow()` tanpa isi kurung baru ada di Java 10) |

## Reference

- W3Schools. (n.d.). *Java Optional*. https://www.w3schools.com/java/java_optional.asp
- W3Schools. (n.d.). *Java Optional reference*. https://www.w3schools.com/java/java_ref_optional.asp
