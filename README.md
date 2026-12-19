# Katalog Material Konstruksi & Furniture

## Cara Menambah Foto Produk
1. Upload foto produk ke folder `images/` (disarankan format `.jpg` atau `.webp`, ukuran < 300 KB, rasio 4:3 atau persegi).
2. Buka `products.json`, lalu isi kolom `"image"` pada produk terkait:
   ```json
   "image": "images/triplek-15mm.jpg"
   ```
   *(Bisa juga pakai URL gambar langsung `https://...` jika foto disimpan di tempat lain.)*
3. Commit & push ke GitHub — baik halaman katalog ini maupun Homepage `findestimate.github.io` akan otomatis menampilkan foto terbaru.
