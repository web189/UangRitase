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

## Revisi PC (hamburger + dasbor lebar)
- Tombol hamburger di top bar membuka drawer menu (tertutup secara bawaan; tutup dengan klik di luar, Esc, atau memilih menu). Dasbor memakai lebar penuh (maks 1560px, 1680px di layar besar).
- Drawer berisi Beranda, Harga Ritase, Data Referensi, Breakdown Online, Rekap & Riwayat, Google Sheet, Pasang Aplikasi, Mode Admin.
- Dasbor PC (>=1280px): judul + tombol aksi + kontrol admin dalam satu baris; kartu statistik dengan batang proporsi AQUA/VIT.
- Breakdown Online: status, tab, dan tombol operasional dalam satu baris; kolom ringkasan 400px dan bisa digulir sendiri sehingga "Fisik uang" dan "Selisih" selalu terjangkau di layar pendek.
- Latar dengan dua sorot warna statis dan garis aksen tipis di top bar (dimatikan pada mode lite).

## Revisi: tombol "Salin teks" -> "Unduh file Excel" (Breakdown Online)
- Tombol (id `ksCopy`) kini berlabel "Unduh file Excel" dengan ikon file; fungsi `copyReport` diganti `downloadExcel`.
- File .xlsx dibuat langsung di browser (tanpa pustaka, tetap jalan offline, aman Chrome 109/Windows 7): Kas-Ritase-<tanggal>.xlsx.
- Isi: judul + periode, tabel No | Tanggal | Nama | No PO | Jumlah (Rp), baris selang-seling, header biru, border, format ribuan, baris beku + filter, TOTAL (rumus SUM), lalu ringkasan Uang diterima / Total diserahkan / Sisa uang / Fisik / Selisih (rumus). Siap cetak A4.
- File berubah: kas.js, sw.js (VERSION v39-excel-export).

## V40 — "Hari ini", pencarian cepat, polesan
- Kartu "Hari ini" di puncak: Sisa uang, progres, jumlah baris, lencana Cocok/Kurang/Lebih, hitung mundur kunci (kuning <3 jam, merah <30 mnt). Hanya membaca elemen Breakdown yang sudah ada (tanpa query Firebase baru).
- Pintasan Breakdown ganda dihapus dari tampilan (banner & tombol biru); tombol Pasang Aplikasi / Google Sheet jadi outline.
- Dock HP bersembunyi saat menggulir turun, muncul saat naik.
- Mode terang: latar lebih biru-abu, kartu berbayang tipis.
- Kerangka memuat (shimmer) untuk angka statistik & kartu Hari ini.
- Ctrl+K / tombol "Cari cepat" (PC): perintah cepat + pencarian rute. Chip "Terakhir dicari" (disimpan di HP, maks 5).
- PC: kartu Hari ini + 3 statistik sebaris.
- Berubah: index.html, v39.css, sw.js (v40-hari-ini). app.js, kas.js, Firebase tidak disentuh.
- Belum: bintang favorit per rute (tabel dirender app.js), panel detail samping, grafik tren 7 hari.

## V40.1
- Ikon Unduh file Excel: tabel + panah unduh (hijau Excel), label satu baris.
- Kartu Harga Ritase: petunjuk "Ketuk untuk buka" (berganti "Ketuk untuk tutup" saat terbuka) + panah di pojok kanan atas, juga di HP.
- Berubah: kas.js, v39.css, sw.js (v40-1-ketuk).
