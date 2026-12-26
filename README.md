# 🎲 Ular Tangga Pasutri

Game ular tangga digital untuk 2 pemain (**Suami & Istri**) yang dimainkan bergantian di 1 HP. Dibuat dalam satu file tunggal (`index.html`) menggunakan HTML, CSS, dan JavaScript vanilla — tanpa framework, tanpa backend, dan tanpa login.

🌐 **Demo Live:** https://ular-tangga-pasutri.netlify.app

## Fitur Utama
- **Desain Mobile-First** (360–430px, rapi di tablet/laptop) dengan font Poppins dan papan 10×10 berkelok (*boustrophedon*).
- **7 Tangga Emas & 8 Ular SVG** di atas papan serta 31 kotak tantangan bertanda `❤️` (terisi) dan `🤍` (kosong).
- **Animasi Dadu & Bidak** langkah demi langkah, pantulan aturan *Harus pas di 100*, dan opsi *Dadu 6 dapat lempar lagi*.
- **Jendela Tantangan + Timer Hitung Mundur** otomatis membaca durasi teks (jam/menit/detik, termasuk gabungan seperti `"1 menit 30 detik"`), lengkap dengan bunyi bip 3× (Web Audio) dan getar saat waktu habis.
- **Menu Atur (`⚙︎ Atur`)**: edit nama pemain, aturan, isi tantangan dengan contoh/default, serta **Salin & Tempel Cadangan** berformat `UTP1:` (UTF-8 Base64 JSON).
- **Penyimpanan Lokal (`localStorage`)**: progres dan tantangan tersimpan otomatis di perangkat; tombol *Main Baru* hanya mengulang posisi bidak.

## Cara Menjalankan
Cukup buka `index.html` langsung di browser HP atau komputer, atau deploy folder ini ke layanan hosting statis seperti Netlify / GitHub Pages.
