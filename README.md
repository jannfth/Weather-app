<div align="center">

# 🌤️ Weather App

![Platform](https://shields.io)
![Framework](https://shields.io)
![Status](https://shields.io)

*Dokumentasi pengembangan aplikasi mobile informasi prakiraan cuaca real-time yang dibangun menggunakan **Expo (React Native)**.*

</div>

---

## 💻 Tentang Repositori

Repositori ini berisi kode sumber (source code) aplikasi mobile **Weather App** yang dikembangkan menggunakan framework Expo. Aplikasi ini dirancang untuk menampilkan informasi kondisi cuaca terkini, suhu udara, kelembapan, kecepatan angin, serta prakiraan cuaca harian di berbagai lokasi secara cepat dan informatif.

## 📂 Isi Repositori

Seluruh struktur proyek tersimpan di dalam repositori ini:

* 📱 **Kode Sumber (`src/` / `app/`)** — Halaman utama, komponen kartu cuaca, fitur pencarian kota, navigasi (file-based routing), dan integrasi API cuaca.
* ⚙️ **Konfigurasi Proyek (`package.json`, `app.json`)** — Daftar pustaka (dependencies) serta pengaturan build aplikasi Expo.
* 📸 **Dokumentasi Tampilan** — Tempat menyimpan screenshot hasil pengujian antarmuka aplikasi saat dijalankan di emulator maupun perangkat smartphone.

## 📋 Prasyarat Pembuatan & Menjalankan

Sebelum menjalankan atau mengembangkan proyek ini di komputer lokal, pastikan kamu telah menyiapkan beberapa hal berikut:

* **Node.js (Versi LTS):** Diperlukan untuk menjalankan perintah `npm` dan lingkungan pengembangan JavaScript.
* **API Key Cuaca:** Kunci akses (misalnya dari OpenWeatherMap atau WeatherAPI) untuk mengambil data prakiraan cuaca secara real-time.
* **Perangkat Pengujian:** Aplikasi **Expo Go** yang diunduh ke HP Android/iOS melalui Play Store/App Store, atau menggunakan Android Studio / iOS Simulator di komputer.
* **Koneksi Internet:** Diperlukan untuk mengunduh dependensi proyek, menjalankan bundler Expo, dan memuat data dari API cuaca.

## 📸 Galeri Pengujian

> 💡 *Tips: Ganti nama file gambar di bawah ini sesuai dengan nama file screenshot yang kamu upload ke repositori agar gambarnya langsung muncul di halaman depan GitHub!*

| Halaman Utama (Cuaca Terkini) | Pencarian Kota / Prakiraan |
| :---: | :---: |
| ![Screenshot Cuaca 1](screenshot-1.png) | ![Screenshot Cuaca 2](screenshot-2.png) |

## 🚀 Cara Menjalankan Aplikasi

1. **Clone repositori ini ke komputer lokal:**
   ```bash
   git clone https://github.com<NAMA-REPO-WEATHER-APP>.git
   cd <NAMA-REPO-WEATHER-APP>
   ```

2. **Install semua dependencies yang dibutuhkan:**
   ```bash
   npm install
   ```

3. **Konfigurasi API Key (jika diperlukan):**
   * Buat file `.env` di folder utama proyek, lalu masukkan API Key cuaca kamu (sesuaikan nama variabelnya dengan kode proyekmu).

4. **Jalankan server pengembangan Expo:**
   ```bash
   npx expo start
   ```

5. **Buka aplikasi di perangkat:**
   * Scan **QR Code** yang muncul di terminal menggunakan aplikasi **Expo Go** (Android) atau kamera bawaan (iOS).
   * Atau tekan `a` di terminal untuk membuka di Android Emulator.

## 📁 Struktur Folder Proyek

Berikut adalah rancangan struktur direktori utama yang digunakan dalam proyek ini:

```text
Weather-App/
├── src/ atau app/       # Kode utama tampilan, layanan API, dan routing halaman
├── assets/              # Aset ikon cuaca, gambar latar, dan font aplikasi
├── package.json         # Daftar dependencies dan script npm
├── app.json             # Konfigurasi aplikasi Expo
└── README.md            # Dokumentasi repositori
```
