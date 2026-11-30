# UangRitase V39 — Premium UI Refinement
Redesign tampilan (HP, tablet, PC; mode terang & gelap). Logika JS, ID elemen, Firebase, rules, data: TIDAK diubah.
## File baru
- v39.css : lapisan desain tunggal (token terang/gelap + komponen), dimuat setelah app.css & kas.css.
## File diubah
- index.html : top bar (logo, status, waktu, tema, pasang), sidebar PC, dashboard (3 statistik + 3 akses cepat), pencarian di baris judul Harga Ritase, pintasan Breakdown (tanggal aktif), dock bawah HP/tablet, skrip navigasi kecil (ES5).
- sw.js : VERSION v39-dashboard-modern, v39.css masuk daftar cache offline.
- manifest.json : warna tema #0b1526.
## Tidak diubah
app.js, kas.js, ur.js, app.css, kas.css, vendor/*, firebase-rules-*.json
## Dihapus dari tampilan (dekoratif saja)
ticker berjalan, peta rute animasi, grid latar, logo AQUA/VIT di tombol Google Sheet, kartu "LIVE UPDATE".

## Penyempurnaan (Premium UI Refinement)
- Header 54px: logo 34px, status koneksi kecil, tombol tema polos, tombol pasang tetap berfungsi.
- Statistik, tombol aksi, kartu ritase dipadatkan; kontrol admin tampil sebagai tombol administratif.
- Dock HP 56px dengan indikator aktif berupa garis kecil, memakai safe area, ruang bawah konten otomatis.
- Mode gelap: permukaan navy bertingkat, garis pembatas lebih redup. Mode terang: bayangan nyaris datar, kartu tidak mengambang.
