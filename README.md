🛍️ Telegram Digital Store Bot

Telegram Digital Store adalah bot toko digital berbasis Node.js yang dirancang untuk membantu pengelolaan penjualan produk digital melalui Telegram secara praktis dan terstruktur.

Bot ini dilengkapi sistem katalog produk, pemesanan, pembayaran QRIS, pemeriksaan bukti pembayaran menggunakan OCR, persetujuan owner, hingga pengiriman produk secara otomatis.

✨ Features

- 🛒 Digital Product Catalog — Menampilkan daftar produk beserta harga dan deskripsinya.
- 📦 Product Management — Menambah, mengedit, menghapus, dan mengelola produk.
- 💳 QRIS Payment — Menampilkan QRIS untuk proses pembayaran.
- 🔍 OCR Payment Screening — Membaca nominal transaksi dari screenshot menggunakan Tesseract.js.
- 👑 Owner Panel — Panel khusus untuk mengelola toko dan pesanan.
- ✅ Payment Approval — Sistem persetujuan atau penolakan pembayaran oleh owner.
- 🚀 Automatic Delivery — Mengirimkan produk setelah pembayaran disetujui.
- 📁 Multi-Content Delivery — Mendukung teks, foto, video, audio, dokumen, GIF, sticker, dan konten lainnya.
- 🔄 Resend Product — Mengirim ulang produk apabila diperlukan.
- ⭐ Automatic Testimonial — Mengirim informasi pembelian ke channel testimoni.
- ⏳ Order Timeout — Sistem batas waktu pembayaran.
- 🗃️ JSON Database — Penyimpanan data produk dan pesanan.

🛠️ Technologies

- Node.js
- Telegram Bot API
- node-telegram-bot-api
- Tesseract.js
- JSON Database

📂 Project Structure

Telegram-PDigital/
├── index.js
├── config.js
├── package.json
├── database/
├── lib/
├── media/
├── plugins/
│   └── digital_store.js
└── product_files/

⚙️ Installation

Clone repository:

git clone YOUR_REPOSITORY_URL

Masuk ke folder:

cd Telegram-PDigital

Install dependencies:

npm install

Atur konfigurasi bot pada "config.js", kemudian jalankan:

npm start

💳 Payment System

Sistem pembayaran menggunakan QRIS dengan pemeriksaan bukti transaksi berbasis OCR.

Payment Flow:

1. Customer memilih produk.
2. Bot membuat pesanan.
3. Bot menampilkan QRIS.
4. Customer mengirim bukti pembayaran.
5. Sistem OCR melakukan pemeriksaan awal.
6. Owner memverifikasi transaksi.
7. Produk dikirim setelah pembayaran disetujui.

«Note: OCR hanya membantu membaca informasi pembayaran dan bukan pengganti verifikasi transaksi melalui mutasi rekening atau penyedia pembayaran.»

🔐 Security

- Owner authorization berdasarkan Telegram ID.
- Pembatasan akses fitur administrasi.
- Pemeriksaan status pesanan.
- Pengelolaan sesi pemesanan.
- Validasi nominal pembayaran.

⚠️ Disclaimer

Project ini dibuat untuk membantu pengelolaan toko produk digital melalui Telegram.

Pastikan seluruh transaksi diverifikasi dengan benar sebelum produk dikirimkan. Developer tidak bertanggung jawab atas penyalahgunaan atau kerugian akibat konfigurasi yang tidak tepat.

📄 License

For educational and development purposes.

---

Telegram Digital Store Bot — Simple, Practical, and Automated.
