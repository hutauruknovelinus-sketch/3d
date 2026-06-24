CARA PAKAI AR GELAS 3D
=======================

Isi folder ini:
- index.html
- model/gelas_dari_video.glb

Langkah paling gampang:
1. Extract ZIP ini.
2. Upload folder hasil extract ke Netlify / GitHub Pages / Vercel.
3. Buka link HTTPS dari HP.
4. Tekan tombol "Lihat Gelas di AR".
5. Arahkan kamera ke meja/lantai, lalu gelas 3D akan muncul.

PENTING:
- Jangan buka index.html langsung dari file:/// karena kamera/AR sering tidak aktif.
- Untuk membuat QR/barcode yang benar, upload dulu ke Netlify lalu kirim link HTTPS-nya.
  Contoh link: https://nama-project.netlify.app
- Setelah ada link itu, QR bisa dibuat dan saat discan akan membuka halaman AR ini.

Catatan model:
Gelas transparan susah dibuat photogrammetry otomatis karena kaca memantulkan cahaya.
Model ini dibuat sebagai bentuk 3D sederhana yang mengikuti bentuk gelas pada video.
