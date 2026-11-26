
# API Destinasi Wisata Sulawesi Tengah

API ini merupakan REST API untuk mengelola data destinasi wisata di Sulawesi Tengah. API menyediakan fitur melihat, menambahkan, mengubah, dan menghapus data destinasi, serta informasi wilayah dan cuaca.

## Teknologi yang Digunakan

- Node.js
- JavaScript
- GraphQL
- Open-Meteo API

## Persyaratan

Pastikan perangkat sudah memiliki:
- Node.js
- npm
- Git

## Cara Menjalankan API

1. Clone repository:

   ```bash
   git clone https://github.com/seizethedayie/api-wisata-sulteng
   ```

2. Masuk ke folder proyek:

   ```bash
   cd praktikum-6-api
   ```

3. Instal dependensi:

   ```bash
   npm install
   ```

4. Buat file `.env` pada folder utama proyek dan isi konfigurasi yang diperlukan.

5. Siapkan file `data/users.json` dan `data/api-keys.json` sesuai format autentikasi aplikasi.

6. Jalankan server:

   ```bash
   node --env-file=.env server.js
   ```

Server berjalan pada:

`http://localhost:3000`

## Versi API

API mendukung dua versi:

- **v1**: Diakses melalui `/v1`.
- **v2**: Diakses melalui `/v2`.

Versi API juga dapat ditentukan menggunakan header `x-api-version` dengan nilai `1` atau `2` pada alamat tanpa awalan versi.

Contoh:

```http
GET /v1/destinations
GET /v2/destinations
GET /destinations
x-api-version: 2
```

## Fitur Utama

- Menampilkan daftar destinasi wisata.
- Menampilkan detail destinasi.
- Menambahkan destinasi.
- Mengubah data destinasi.
- Menghapus destinasi.
- Memfilter destinasi berdasarkan kategori dan wilayah.
- Menampilkan data wilayah.
- Menampilkan informasi cuaca melalui GraphQL.

## GraphQL

Endpoint GraphQL:

`POST http://localhost:3000/graphql`

Contoh query:

```graphql
{
  region(id: "1") {
    name
    weather {
      temperature
      windSpeedKmh
      humidity
      time
    }
  }
}
```

## Masa Berlaku API v1

Versi v1 memiliki batas masa penggunaan yang ditentukan melalui header `Sunset`. Pengguna disarankan beralih ke versi v2 sebelum tanggal penghentian layanan versi v1.

## Catatan

File `.env`, `data/users.json`, dan `data/api-keys.json` tidak disertakan dalam repository karena berisi konfigurasi dan data autentikasi. Pengguna harus membuat file tersebut sendiri sebelum menjalankan aplikasi.
