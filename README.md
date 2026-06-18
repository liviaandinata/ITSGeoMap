# WebGIS ITS — Peta Kampus Interaktif

Peta kampus interaktif Institut Teknologi Sepuluh Nopember berbasis **Leaflet.js** dan **GeoJSON**.

## 🗂️ Struktur Proyek

```
webgis-its/
│
├── index.html              ← Aplikasi utama (Leaflet + UI)
│
├── data/
│   └── gedung.geojson      ← Data spasial gedung (hasil digitasi QGIS)
│
└── assets/
    └── foto/               ← Foto depan tiap gedung
        ├── rektorat.jpg
        ├── sipil.jpg
        ├── elektro.jpg
        └── ... (nama file sesuai properti "foto" di GeoJSON)
```

## 🚀 Cara Deploy ke GitHub Pages

1. **Upload semua file** ke repository GitHub
2. Masuk ke **Settings → Pages**
3. Source: `Deploy from a branch` → pilih `main` → folder `/root`
4. Klik **Save** → tunggu beberapa menit
5. Akses di: `https://<username>.github.io/<repo-name>/`

## ✏️ Cara Tambah / Edit Gedung

### 1. Digitasi di QGIS
- Buka QGIS → tambah layer baru (Polygon)
- Tambah kolom atribut sesuai struktur di bawah
- Digitasi poligon gedung menggunakan citra satelit sebagai referensi
- Export → **Layer → Save As → GeoJSON**
- Simpan sebagai `data/gedung.geojson` (ganti file lama)

### 2. Struktur Atribut GeoJSON

| Field | Tipe | Keterangan |
|---|---|---|
| `id` | String | Kode unik gedung, contoh: `G001` |
| `nama_gedung` | String | Nama lengkap gedung |
| `fakultas` | String | Nama fakultas (harus sesuai daftar warna) |
| `prodi` | String | Daftar program studi, pisahkan dengan koma |
| `fungsi` | String | Fungsi utama gedung |
| `lantai` | Integer | Jumlah lantai |
| `tahun_berdiri` | Integer | Tahun gedung berdiri |
| `koordinat` | String | Format: `"-7.XXXX, 112.XXXX"` |
| `foto` | String | Path foto, contoh: `assets/foto/rektorat.jpg` |
| `keterangan` | String | Deskripsi singkat gedung |

### 3. Daftar Nama Fakultas (harus persis sama untuk warna)

- `Pusat`
- `Fakultas Teknik Sipil, Perencanaan, dan Kebumian`
- `Fakultas Teknologi Elektro dan Informatika Cerdas`
- `Fakultas Teknologi Industri`
- `Fakultas Arsitektur Desain dan Perencanaan`
- `Fakultas Teknologi Kelautan`

> Tambah fakultas baru? Edit variabel `FAKULTAS_COLOR` di bagian `<script>` dalam `index.html`.

### 4. Tambah Foto Gedung
- Foto disimpan di folder `assets/foto/`
- Format: JPG/PNG, ukuran ideal **800×500px**
- Nama file harus sesuai dengan nilai field `foto` di GeoJSON
- Jika foto tidak ditemukan, akan tampil **placeholder otomatis**

## 🛠️ Fitur

- [x] Toggle basemap OSM ↔ Satellite (Esri)
- [x] Sidebar daftar semua gedung
- [x] Filter gedung berdasarkan fakultas
- [x] Search gedung (nama, fakultas, prodi, fungsi)
- [x] Fullscreen mode
- [x] Popup informatif (foto, prodi, fakultas, koordinat, dll)
- [x] Tooltip nama gedung saat hover
- [x] Salin koordinat ke clipboard
- [x] Buka lokasi di Google Maps
- [x] Warna poligon berbeda per fakultas
- [x] Legenda warna fakultas

## 📦 Dependensi (CDN, tidak perlu install)

- [Leaflet 1.9.4](https://leafletjs.com/)
- [Leaflet Fullscreen](https://github.com/Leaflet/Leaflet.fullscreen)
- [Google Fonts — Plus Jakarta Sans + Syne](https://fonts.google.com/)

---
Dibuat untuk ITS Sukolilo, Surabaya.
