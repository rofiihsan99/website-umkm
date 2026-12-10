# Kopi Nusa

Website profil dan katalog statis untuk **Kopi Nusa**, UMKM kopi asal Pekalongan. Dibuat menggunakan HTML, CSS, JavaScript, dan Bootstrap 5.3.8.

- **Repo:** https://github.com/rofiihsan99/website-umkm/
- **Demo / Live:** https://rofiihsan99.github.io/website-umkm/

## Fitur

- **5 Halaman:** Beranda (`index.html`), Tentang Kami (`tentang.html`), Produk (`produk.html`), Galeri (`galeri.html`), dan Kontak (`kontak.html`).
- **Katalog Produk (`data/products.json`):** Memuat daftar produk via `fetch()` dengan filter kategori, status stok, dan harga promo.
- **Tema & Jam Lokal:** Pilihan light/dark mode yang tersimpan di `localStorage` serta jam waktu Indonesia (WIB, WITA, WIT).
- **Form Kontak & Newsletter:** Validasi input, preview pesan, dan penyimpanan data lokal di `localStorage`.
- **Keranjang Ringkas & WhatsApp:** Ringkasan pesanan dan tautan order ke WhatsApp di halaman Beranda.

## Struktur Folder

- `assets/` — gambar produk, ilustrasi SVG, dan audio sapaan
- `css/style.css` — gaya tampilan utama
- `data/products.json` — data katalog produk
- `js/` — skrip aplikasi, katalog, form, dan newsletter
- `*.html` — halaman utama website

## Menjalankan di Lokal

Karena katalog memakai `fetch()` untuk membaca `data/products.json`, jalankan lewat server lokal (jangan buka langsung via `file://`):

```bash
python3 -m http.server 8080
```

Lalu buka `http://localhost:8080/` di browser, atau gunakan ekstensi **Live Server** di VS Code.
