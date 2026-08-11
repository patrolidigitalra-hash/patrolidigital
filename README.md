# Patroli Digital

Aplikasi web untuk patroli keamanan (satpam) dengan checkpoint QR + verifikasi GPS,
laporan kejadian, dan dashboard monitoring admin.

## Cara menjalankan

Aplikasi ini murni HTML/CSS/JS (tanpa build step), tapi **butuh dijalankan lewat local
server** (bukan dibuka langsung sebagai `file://`) supaya kamera untuk scan QR dan
Geolocation API bisa berfungsi di browser.

Paling gampang pakai Python (sudah terpasang di kebanyakan komputer):

```bash
cd patroli-digital
python3 -m http.server 8000
    # atau
    php -S localhost:8000
```

  Contoh langkah lengkap deploy ke GitHub (asumsi sudah ada repo remote):

  ```bash
  cd patroli-digital
  git init
  git add .
  git commit -m "Initial commit — patroli-digital"
  git branch -M main
  git remote add origin https://github.com/USERNAME/REPO.git
  git push -u origin main
  ```

  Setelah push, buka GitHub → Settings → Pages, pilih branch `main` dan folder `/ (root)` lalu simpan. Situs akan tersedia di `https://USERNAME.github.io/REPO/` dalam beberapa menit.

Lalu buka `http://localhost:8000` di browser.

Jika ingin menggunakan backend PHP untuk API, jalankan server PHP dari folder proyek:

```bash
cd patroli-digital
php -S localhost:8000
```

Lalu buka `http://localhost:8000` di browser.

Alternatif lain: extension "Live Server" di VS Code, atau `npx serve`.

> Untuk akses kamera dari HP di jaringan yang sama, browser biasanya mewajibkan HTTPS
> kecuali lewat `localhost`. Untuk demo di HP, gunakan tunnel seperti `ngrok` atau
> deploy ke hosting statis (Netlify, Vercel, GitHub Pages — semuanya otomatis HTTPS).

## Akun demo

| Username | Password    | Role    |
|----------|-------------|---------|
| admin    | admin123    | Admin   |
| budi     | patroli123  | Petugas |
| sari     | patroli123  | Petugas |

## Fitur

**Petugas**
- Daftar titik checkpoint + tombol "Scan Checkpoint Ini" (kamera QR, ada fallback input kode manual)
- Saat checkpoint discan, GPS diambil otomatis dan dicocokkan dengan radius checkpoint (default 60 m)
- Catatan & foto opsional saat check-in
- Riwayat patroli pribadi
- Form lapor kejadian (tingkat, deskripsi, foto, lokasi otomatis) + riwayat laporan

**Admin**
- Dashboard ringkasan (jumlah checkpoint, kunjungan hari ini, petugas aktif, insiden terbuka)
- Peta monitoring (Leaflet/OpenStreetMap) menampilkan checkpoint & lokasi kunjungan terakhir tiap petugas
- Kelola checkpoint: tambah/ubah/hapus, pilih lokasi lewat klik peta, generate & unduh kode QR per checkpoint
- Kelola petugas: tambah/ubah/hapus akun petugas
- Log patroli lengkap semua petugas
- Laporan kejadian: lihat detail & ubah status (Baru / Diproses / Selesai)

## Catatan teknis

- **Penyimpanan data**: memakai `localStorage` browser (mode demo, tanpa backend). Semua
  data (checkpoint, log patroli, laporan, akun petugas) tersimpan di browser masing-masing
  perangkat. Untuk multi-perangkat/produksi sungguhan, ganti isi `js/db.js` dengan
  pemanggilan API ke backend (REST/GraphQL) — struktur fungsinya sudah dipisah per
  entitas (`Checkpoints`, `Patrols`, `Incidents`, `Petugas`, `Auth`) supaya mudah diganti.
- **Library eksternal** (via CDN): `html5-qrcode` (scan QR), `qrcode` (generate QR),
  `leaflet` (peta).
- Tombol **"Reset Data Demo"** di dashboard admin mengembalikan data ke kondisi awal.
- Kata sandi disimpan polos di `localStorage` karena ini prototipe demo — jangan dipakai
  apa adanya di produksi. Tambahkan hashing & autentikasi sungguhan di backend saat
  mengembangkan lebih lanjut.
