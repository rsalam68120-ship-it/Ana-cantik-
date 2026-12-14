YANZ STORE — Prototype Website

Cara menjalankan:
1. Ekstrak folder/ZIP.
2. Buka index.html di browser, atau jalankan server lokal.
   Termux: pkg install python -y
   cd ke folder yanz_store
   python -m http.server 8080
   Buka http://localhost:8080

Fitur:
- 5 halaman dengan navigasi bergaya buku
- Dashboard, katalog game, keranjang/pesanan, bantuan, tentang
- 20 item katalog contoh, pencarian dan filter
- Keranjang tersimpan di localStorage
- Desain responsif hitam-emas

PENTING:
Seluruh SKU, nominal, dan harga adalah placeholder untuk demo UI, bukan harga jual atau produk resmi. Harga di bawah Rp2.000 tidak boleh dianggap harga top up yang valid. Sebelum menerima pesanan sungguhan, ganti katalog dengan data provider resmi dan tambahkan backend, database, autentikasi admin, validasi pesanan, payment gateway, serta pengamanan API key di server. Jangan simpan secret/API key di HTML atau JavaScript frontend.
