# Arya — Streaming Musik & Pemutar Offline

Paket kode siap unggah untuk **GitHub Pages** sekaligus otomatis dikompilasi menjadi **APK Android** melalui **GitHub Actions**.

## Struktur File
- `index.html` — Kode utama aplikasi **Arya** (tampilan UI lengkap + mesin pemutar audio).
- `manifest.json` — Konfigurasi PWA agar bisa diinstal langsung ke layar utama HP.
- `package.json` & `capacitor.config.json` — Konfigurasi pembungkus aplikasi Android (Capacitor).
- `.github/workflows/build-apk.yml` — Otomatisasi server GitHub untuk membangun file `.apk` setiap kali ada pembaruan kode.

## Cara Menambahkan API Anda Nanti
Buka file `index.html`, lalu cari bagian **`ARYA_API_CONFIG`** di bagian atas tag `<script>`:

```javascript
const ARYA_API_CONFIG = {
  customServerUrl: "",       // <-- TEMPEL URL SERVER API ANDA DI SINI NANTI
  searchEndpoint: "/search", // <-- Endpoint pencarian: GET {customServerUrl}/search?q={query}
  streamEndpoint: "/stream", // <-- Endpoint stream audio: GET {customServerUrl}/stream?video_id={id}
  youtubeApiKey: "",         // <-- (Opsional) Tempel YouTube Data API v3 Key di sini
  enableBuiltInFallback: true
};
```
Selain lewat kode, Anda juga bisa menempelkan **URL Server API Kustom** atau **Kunci API YouTube Data v3** langsung dari menu **Pengaturan > Sumber Musik & API** di dalam aplikasi.

## Cara Upload ke GitHub
1. Buat repository baru di GitHub (misalnya `arya-music`, set ke **Public**).
2. Ekstrak file ZIP ini, lalu unggah seluruh isinya (termasuk folder `.github`) ke repository tersebut.
3. **Untuk Web (GitHub Pages):** Buka **Settings > Pages**, pilih branch `main` dan folder `/root`, lalu klik **Save**.
4. **Untuk File `.apk` Android:** Buka tab **Actions** di repository GitHub Anda, pilih workflow **Build Arya Music APK**, tunggu hingga selesai (±3 menit), lalu unduh **`Arya-Music-APK`** di bagian *Artifacts*.
