# Sinar Harian — Katalog Digital UMKM

Mini project web studi kasus untuk **Mini Portofolio Digital Skill Fair 56.0 by Dibimbing**.

Proyek ini membantu UMKM **Sinar Harian** (kebutuhan harian, perawatan diri, parfum, dan perabot kecil rumah tangga) menggantikan kebiasaan mengirim foto produk satu per satu lewat WhatsApp. Pelanggan—mulai dari anak kos, pekerja kantoran, hingga ibu rumah tangga—dapat langsung mengecek daftar produk, harga Rupiah bulat, dan status stok sebelum menghubungi admin via WhatsApp.

## Struktur File

- `index.html` — Halaman pengantar studi kasus (ringkasan masalah UMKM, solusi, target pengguna, keputusan bisnis, dan tombol menuju `./katalog.html`). Menjadi halaman root agar domain tidak 404 saat di-deploy ke Vercel.
- `katalog.html` — Halaman katalog interaktif mandiri dalam satu file menggunakan React 18, ReactDOM, dan Babel Standalone via CDN (tanpa build step Vite/Node).
- `README.md` — Panduan menjalankan secara lokal, menguji 3 state utama, alur rekam video demo, serta langkah upload ke GitHub dan deploy ke Vercel.

## Cara Menjalankan Secara Lokal

> Gunakan server HTTP lokal (bukan membuka file langsung lewat `file://`) agar fetch API, Babel Standalone, dan navigasi path relatif berjalan bersih.

Pilih salah satu perintah di folder proyek:

```bash
# Opsi 1: Python 3
python3 -m http.server 8000

# Opsi 2: Node.js (npx)
npx serve .
```

Lalu buka browser dan akses:
- Landing page: `http://localhost:8000/index.html` (atau `http://localhost:8000/`)
- Katalog produk: `http://localhost:8000/katalog.html`

## Cara Menguji 3 State Wajib

### 1. Loading State (Skeleton Shimmer)
1. Buka `./katalog.html` lalu buka **Chrome DevTools** (`F12`) → tab **Network**.
2. Ubah throttling dari *No throttling* menjadi **Slow 3G** atau **Fast 3G**.
3. Muat ulang halaman (`Ctrl+R` / `Cmd+R`) untuk melihat grid kartu skeleton dengan animasi shimmer sebelum data produk muncul.
4. Kembalikan throttling ke **No throttling** setelah selesai.

### 2. Error State & Tombol "Coba Lagi"
1. Di **Chrome DevTools → Network**, pilih mode **Offline** (atau blokir URL `dummyjson.com` lewat tab Network → *Block request URL*).
2. Muat ulang halaman `./katalog.html`.
3. Pastikan muncul pesan ramah *"Katalog Gagal Dimuat"*, rincian kendala, dan tombol **Coba Lagi**.
4. Kembalikan jaringan ke **No throttling / Online**, lalu klik tombol **Coba Lagi** — katalog akan memuat ulang data dengan `AbortController` tanpa perlu refresh seluruh halaman.

### 3. Empty State (Hasil Kosong)
1. Pada kolom pencarian di `./katalog.html`, ketik kata acak yang tidak ada di daftar produk, misalnya `zzzz`.
2. Pastikan muncul pesan *"Produk Tidak Ditemukan"* yang menyebut kata kunci `zzzz` (serta kategori/filter aktif jika dipilih).
3. Klik tombol **Reset Pencarian & Filter** untuk mengembalikan seluruh daftar produk.

## Alur Rekam Demo Layar (30–60 Detik)

1. **00:00 – 00:08 (`index.html`)**: Tampilkan halaman pengantar studi kasus singkat, lalu klik tombol utama **Lihat Katalog Produk**.
2. **00:08 – 00:18 (Loading & Tampilan Awal)**: Perlihatkan loading skeleton singkat (pakai *Fast 3G* jika perlu) lalu katalog 24 produk tampil dengan kategori Bahasa Indonesia dan harga Rupiah bulat.
3. **00:18 – 00:33 (Pencarian, Filter & Sort)**: Klik chip kategori (mis. **Parfum** atau **Kecantikan**), ubah urutan ke **Termurah**, aktifkan toggle **Tersedia saja**, lalu ketik kata kunci di kolom pencarian dan klik `×`.
4. **00:33 – 00:45 (Empty & Error State)**: Ketik `zzzz` untuk menunjukkan Empty State lalu klik **Reset Pencarian & Filter**; (opsional) aktifkan Offline di DevTools sebentar untuk menunjukkan Error State lalu klik **Coba Lagi** saat online kembali.
5. **00:45 – 00:55 (Aksi WhatsApp & Responsif HP)**: Klik **Pesan via WhatsApp** (tunjukkan preview URL `wa.me` berisi nama, kategori, dan harga Rupiah yang ter-encode rapi) serta tunjukkan tampilan responsif mobile (~375px).

## Langkah Upload ke GitHub & Deploy ke Vercel

### Checklist Sebelum Upload
- Buka `katalog.html` dan ganti `CONFIG.nomorWA` dari `"6281234567890"` ke nomor WhatsApp publik toko (format `628...` tanpa tanda `+`).
- Pastikan tidak ada API key, token, atau data pribadi sensitif di seluruh file (`dummyjson.com` bersifat publik tanpa autentikasi).

### Upload ke GitHub
```bash
git init
git add index.html katalog.html README.md
git commit -m "feat: bangun studi kasus katalog UMKM Sinar Harian"
git branch -M main
git remote add origin https://github.com/USERNAME/sinar-harian-katalog.git
git push -u origin main
```

### Deploy ke Vercel (Static)
1. Masuk ke [Vercel](https://vercel.com) → klik **Add New... → Project**.
2. Import repositori GitHub yang baru dibuat.
3. Pada bagian **Configure Project**:
   - **Framework Preset**: `Other`
   - **Build Command**: kosongkan (*override* tidak diperlukan)
   - **Output Directory**: `.` (atau biarkan default root)
4. Klik **Deploy** dan uji tautan domain root (`/`) serta `/katalog.html`.
