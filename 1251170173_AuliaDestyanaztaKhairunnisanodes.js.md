---
date: 2026-12-28T02:11:00+07:00
title: "Node.js Server, Agent, and Request"
group: 3C
sorts: 1
terms: "programing"
owner: Aulia Destyanazta Khairunnisa
description: "Server (http, https, net, tls), Agent (http, https), dan Request (http) di Node.js"
---

# Server

## General

Server adalah program yang menunggu permintaan lalu menjawabnya. Di Node.js ada empat jenis server, dari modul `http`, `https`, `net`, dan `tls`.

## Attribute

### Method (dipakai semua jenis server)

| Nama | Pengertian |
|---|---|
| `listen()` | Menyalakan server di port tertentu |
| `close()` | Berhenti menerima koneksi baru |
| `address()` | Memberi tahu alamat dan port server |
| `getConnections()` | Menghitung koneksi yang sedang tersambung |

### Event

| Nama | Pengertian |
|---|---|
| `listening` | Server sudah siap |
| `connection` | Ada koneksi baru |
| `error` | Terjadi kesalahan |
| `close` | Server ditutup |

### Jenis server

| Nama | Pengertian |
|---|---|
| `http.Server` | Server web biasa |
| `https.Server` | Server web dengan enkripsi |
| `net.Server` | Server TCP |
| `tls.Server` | Server TCP dengan enkripsi |

## Example

### Code Snippet 1: http.Server

```javascript
const http = require('http');

const server = http.createServer((req, res) => {
  res.end('Halo dari HTTP');
});

server.listen(8080, () => console.log('Server jalan di port 8080'));
```

Hasil:

```text
Server jalan di port 8080
```

**Penjelasan**

Server ini menjawab setiap permintaan dengan teks `Halo dari HTTP`. `listen(8080)` artinya server menunggu di port 8080.

Buka `http://localhost:8080` di browser. Yang muncul: `Halo dari HTTP`.

### Code Snippet 2: https.Server

```javascript
const https = require('https');
const fs = require('fs');

const options = {
  key: fs.readFileSync('key.pem'),
  cert: fs.readFileSync('cert.pem')
};

const server = https.createServer(options, (req, res) => {
  res.end('Halo dari HTTPS');
});

server.listen(3443, () => console.log('Server jalan di port 3443'));
```

Buat dulu kunci dan sertifikatnya di folder yang sama:

```bash
openssl req -x509 -newkey rsa:2048 -nodes -keyout key.pem -out cert.pem -days 365 -subj "/CN=localhost"
```

Hasil:

```text
Server jalan di port 3443
```

**Penjelasan**

Mirip HTTP, tapi datanya dienkripsi. Karena itu butuh file kunci (`key.pem`) dan sertifikat (`cert.pem`).

Buka `https://localhost:3443` di browser. Yang muncul: `Halo dari HTTPS`. Browser akan memberi peringatan karena sertifikatnya buatan sendiri.

### Code Snippet 3: net.Server

```javascript
const net = require('net');

const server = net.createServer((socket) => {
  socket.end('Halo dari TCP\n');
});

server.listen(8888, () => console.log('Server jalan di port 8888'));
```

Hasil:

```text
Server jalan di port 8888
```

**Penjelasan**

Ini server TCP, yaitu koneksi dasar tanpa aturan HTTP. Begitu ada yang tersambung, server mengirim pesan lalu menutup koneksinya.

Jalankan di terminal lain: `node -e "require('net').connect(8888).pipe(process.stdout)"`. Yang muncul: `Halo dari TCP`.

### Code Snippet 4: tls.Server

```javascript
const tls = require('tls');
const fs = require('fs');

const options = {
  key: fs.readFileSync('key.pem'),
  cert: fs.readFileSync('cert.pem')
};

const server = tls.createServer(options, (socket) => {
  socket.end('Halo dari TLS\n');
});

server.listen(8443, () => console.log('Server jalan di port 8443'));
```

Hasil:

```text
Server jalan di port 8443
```

**Penjelasan**

TLS itu seperti TCP (`net`), tapi datanya dienkripsi. `rejectUnauthorized:false` hanya untuk latihan, karena sertifikatnya buatan sendiri.

Jalankan di terminal lain: `node -e "require('tls').connect({port:8443,rejectUnauthorized:false}).pipe(process.stdout)"`. Yang muncul: `Halo dari TLS`.

### Code Snippet 5: Mengecek dan menutup server

```javascript
const http = require('http');

const server = http.createServer();

server.listen(8080, () => {
  console.log(server.listening);
  server.close(() => console.log('Server ditutup'));
});
```

Hasil:

```text
true
Server ditutup
```

**Penjelasan**

`listening` bernilai `true` kalau server sedang menunggu koneksi. `close()` menghentikan server supaya tidak menerima koneksi baru.

## Security and Privacy

- Pakai `https` atau `tls` kalau datanya rahasia.
- Jangan bagikan file `key.pem`.
- Sertifikat buatan sendiri hanya untuk latihan.

## Technical Summary

- Server dibuat dengan `createServer()` dari masing-masing modul.
- Satu port hanya bisa dipakai satu server. Kalau sudah terpakai, muncul error `EADDRINUSE`.
- Tekan `Ctrl + C` untuk menghentikan server.

## Specifications

| Item | Keterangan |
|---|---|
| Bahasa | JavaScript (Node.js) |
| Cara menjalankan | `node nama_file.js` |

## Compatibility

| Modul | Protokol | Enkripsi |
|---|---|---|
| `http` | HTTP | Tidak |
| `https` | HTTP di atas TLS | Ya |
| `net` | TCP | Tidak |
| `tls` | TLS di atas TCP | Ya |

## Reference

- W3Schools. (n.d.). *Node.js Server reference*. https://www.w3schools.com/nodejs/ref_server.asp

---

# Agent

## General

Agent adalah pengatur koneksi untuk request yang dikirim program. Agent bisa memakai lagi koneksi yang sudah ada, jadi tidak perlu membuat koneksi baru terus.

- **http.Agent**: untuk request HTTP.
- **https.Agent**: untuk request HTTPS.

## Attribute

### Property

| Nama | Pengertian |
|---|---|
| `maxSockets` | Batas koneksi ke satu tujuan |
| `maxTotalSockets` | Batas koneksi ke semua tujuan |
| `maxFreeSockets` | Batas koneksi menganggur yang disimpan |
| `sockets` | Koneksi yang sedang dipakai |
| `freeSockets` | Koneksi menganggur yang siap dipakai lagi |
| `requests` | Request yang masih antre |

### Method

| Nama | Pengertian |
|---|---|
| `createConnection()` | Membuat koneksi |
| `keepSocketAlive()` | Menyimpan koneksi supaya tetap hidup |
| `reuseSocket()` | Memakai lagi koneksi yang disimpan |
| `getName()` | Memberi nama unik untuk kelompok koneksi |
| `destroy()` | Menutup koneksi milik agent |

## Example

### Code Snippet 1: http.globalAgent (agent bawaan)

```javascript
const http = require('http');
const https = require('https');

console.log(http.globalAgent.protocol);
console.log(https.globalAgent.protocol);
```

Hasil:

```text
http:
https:
```

**Penjelasan**

`globalAgent` adalah agent bawaan yang dipakai kalau kita tidak membuat sendiri. Versi `http` dan `https` terpisah.

### Code Snippet 2: Membuat http.Agent sendiri

```javascript
const http = require('http');

const agent = new http.Agent({ keepAlive: true, maxSockets: 5 });

console.log(agent.maxSockets);
agent.destroy();
```

Hasil:

```text
5
```

**Penjelasan**

`keepAlive: true` artinya koneksi disimpan untuk dipakai lagi. `maxSockets` membatasi jumlah koneksi ke satu tujuan.

### Code Snippet 3: Memakai agent saat mengirim request

```javascript
const http = require('http');

const server = http.createServer((req, res) => res.end('OK'));

server.listen(0, () => {
  const port = server.address().port;
  const agent = new http.Agent({ keepAlive: true });

  http.get({ port, agent }, (res) => {
    res.on('data', (d) => console.log(d.toString()));
    res.on('end', () => {
      agent.destroy();
      server.close();
    });
  });
});
```

Hasil:

```text
OK
```

**Penjelasan**

Request dikirim lewat agent buatan kita. Setelah selesai, `agent.destroy()` menutup koneksinya.

### Code Snippet 4: Request tanpa agent bersama (agent: false)

```javascript
const http = require('http');

const server = http.createServer((req, res) => res.end('OK'));

server.listen(0, () => {
  const port = server.address().port;
  http.get({ port, agent: false }, (res) => {
    console.log(res.statusCode);
    res.resume();
    res.on('end', () => server.close());
  });
});
```

Hasil:

```text
200
```

**Penjelasan**

`agent: false` artinya request ini memakai koneksi sendiri, tidak berbagi dengan request lain.

### Code Snippet 5: Membuat https.Agent

```javascript
const https = require('https');

const agent = new https.Agent({ keepAlive: true, rejectUnauthorized: true });

console.log(agent.protocol);
console.log(agent.options.rejectUnauthorized);
agent.destroy();
```

Hasil:

```text
https:
true
```

**Penjelasan**

`https.Agent` sama seperti `http.Agent`, tapi bisa diberi pengaturan keamanan TLS. `rejectUnauthorized: true` artinya sertifikat yang tidak sah ditolak.

## Security and Privacy

- Biarkan `rejectUnauthorized` bernilai `true` supaya sertifikat palsu ditolak.
- Simpan file kunci dan sertifikat di tempat yang aman.

## Technical Summary

- `property` seperti `sockets` dan `requests` cukup dibaca, jangan diubah langsung.
- Panggil `destroy()` kalau agent sudah tidak dipakai.

## Specifications

| Item | Keterangan |
|---|---|
| Bahasa | JavaScript (Node.js) |
| Cara menjalankan | `node nama_file.js` |

## Compatibility

| Agent | Dipakai untuk | Pengaturan TLS |
|---|---|---|
| `http.Agent` | Request HTTP | Tidak ada |
| `https.Agent` | Request HTTPS | Ada |

## Reference

- W3Schools. (n.d.). *Node.js Agent reference*. https://www.w3schools.com/nodejs/ref_agent.asp

---

# Request

## General

Request adalah permintaan yang dikirim ke server. Di modul `http`, request yang kita kirim berupa objek `http.ClientRequest`, dibuat lewat `http.request()` atau `http.get()`. Request yang diterima server berupa `http.IncomingMessage`.

## Attribute

### Property

| Nama | Pengertian |
|---|---|
| `method` | Jenis request, misalnya GET atau POST |
| `path` | Alamat halaman yang diminta |
| `host` | Nama server tujuan |
| `socket` | Koneksi yang dipakai |

### Method

| Nama | Pengertian |
|---|---|
| `write()` | Mengirim isi data |
| `end()` | Menyelesaikan pengiriman request |
| `setHeader()` | Menambah header |
| `getHeader()` | Membaca header |
| `removeHeader()` | Menghapus header |
| `setTimeout()` | Membatasi waktu tunggu |
| `destroy()` | Membatalkan request |

### Event

| Nama | Pengertian |
|---|---|
| `response` | Jawaban dari server sudah datang |
| `timeout` | Waktu tunggu habis |
| `error` | Terjadi kesalahan |
| `close` | Request selesai ditutup |

## Example

### Code Snippet 1: Mengirim request dengan http.request()

```javascript
const http = require('http');

const server = http.createServer((req, res) => res.end('Halo'));

server.listen(0, () => {
  const port = server.address().port;
  const request = http.request({ port, method: 'GET' }, (res) => {
    res.on('data', (d) => console.log(d.toString()));
    res.on('end', () => server.close());
  });
  request.end();
});
```

Hasil:

```text
Halo
```

**Penjelasan**

`http.request()` menyiapkan permintaan. Permintaan baru benar-benar selesai dikirim setelah `end()` dipanggil.

### Code Snippet 2: Cara singkat dengan http.get()

```javascript
const http = require('http');

const server = http.createServer((req, res) => res.end('Halo'));

server.listen(0, () => {
  const port = server.address().port;
  http.get({ port }, (res) => {
    console.log(res.statusCode);
    res.resume();
    res.on('end', () => server.close());
  });
});
```

Hasil:

```text
200
```

**Penjelasan**

`http.get()` khusus untuk `GET` dan otomatis memanggil `end()`. Kode `200` artinya berhasil.

### Code Snippet 3: Mengirim data dengan POST

```javascript
const http = require('http');

const server = http.createServer((req, res) => {
  let data = '';
  req.on('data', (d) => (data += d));
  req.on('end', () => res.end('Diterima: ' + data));
});

server.listen(0, () => {
  const port = server.address().port;
  const request = http.request({ port, method: 'POST' }, (res) => {
    res.on('data', (d) => console.log(d.toString()));
    res.on('end', () => server.close());
  });
  request.write('nama=Andi');
  request.end();
});
```

Hasil:

```text
Diterima: nama=Andi
```

**Penjelasan**

`write()` mengirim isi data, lalu `end()` menutup permintaan. Server membaca datanya sedikit demi sedikit.

### Code Snippet 4: Mengatur dan membaca header

```javascript
const http = require('http');

const server = http.createServer((req, res) => res.end(req.method + ' ' + req.headers['x-nama']));

server.listen(0, () => {
  const port = server.address().port;
  const request = http.request({ port, path: '/' }, (res) => {
    res.on('data', (d) => console.log(d.toString()));
    res.on('end', () => server.close());
  });
  request.setHeader('X-Nama', 'Andi');
  request.end();
});
```

Hasil:

```text
GET Andi
```

**Penjelasan**

`setHeader()` menambahkan informasi ke permintaan. Di server, nama header dibaca dengan huruf kecil.

### Code Snippet 5: Membatasi waktu tunggu

```javascript
const http = require('http');

const server = http.createServer(() => {});

server.listen(0, () => {
  const port = server.address().port;
  const request = http.get({ port });
  request.setTimeout(1000, () => {
    console.log('Waktu habis');
    request.destroy();
    server.close();
  });
  request.on('error', () => {});
});
```

Hasil:

```text
Waktu habis
```

**Penjelasan**

Server di contoh ini sengaja tidak menjawab. Setelah 1 detik, request dibatalkan dengan `destroy()`.

## Security and Privacy

- Jangan kirim password atau data pribadi lewat `http`, pakai `https`.
- Periksa data yang diterima server sebelum dipakai.
- Beri batas waktu supaya program tidak menunggu terus.

## Technical Summary

- Request dengan `http.request()` harus ditutup dengan `end()`.
- `listen(0)` di contoh artinya port dipilih otomatis.

## Specifications

| Item | Keterangan |
|---|---|
| Bahasa | JavaScript (Node.js) |
| Cara menjalankan | `node nama_file.js` |

## Compatibility

| Cara | Method HTTP | Perlu `end()` |
|---|---|---|
| `http.request()` | Semua | Ya |
| `http.get()` | GET | Tidak |

## Reference

- W3Schools. (n.d.). *Node.js Request reference*. https://www.w3schools.com/nodejs/ref_request.asp
