<h1><img src="docs/brand/MouseLane.svg" width="340" alt="MouseLane"></h1>

**Satu mouse dan satu keyboard untuk dua Mac di jaringan lokal yang sama.** Geser kursor melewati tepi layar untuk berpindah ke Mac lain. Keyboard ikut berpindah secara otomatis. Setiap Mac menjalankan aplikasinya sendiri tanpa streaming layar.

**Status proyek** · Spesifikasi dan aset visual sudah tersedia. Aplikasi belum bisa diinstal dan latensi belum diukur.

## Cara pakai yang direncanakan

1. Pasang aplikasi yang sama di kedua Mac.
2. Pilih **Bagikan mouse dan keyboard** di Mac A dan **Terima mouse dan keyboard** di Mac B.
3. Di A, pilih B dan atur letaknya di **kiri**, **kanan**, **atas**, atau **bawah**. Cocokkan kode dan setujui berbagi kedua perangkat di masing-masing Mac.
4. Geser kursor ke B. Kamu bisa langsung mengetik atau menekan ⌘S di aplikasi yang sedang aktif di B. Geser kembali ke A untuk melanjutkan pekerjaan di A. Tidak perlu klik atau menekan pintasan untuk beralih.

Jika ada tombol yang masih ditekan, lepaskan dulu lalu gerakkan kursor melewati tepi. Dengan begitu, satu pintasan atau drag selesai di Mac tempatnya dimulai. **Control–Option–G** selalu disediakan untuk memutus sesi.

MouseLane akan mengenkripsi input selama sesi dan tidak menyimpan riwayat ketikan. Clipboard tetap terpisah di setiap Mac.

![Mac B dapat ditempatkan di kiri, kanan, atas, atau bawah Mac A](docs/brand/Placement.svg)

## Seberapa responsif?

Pada jaringan lokal yang stabil, kami menargetkan selisih latensi maksimal **8,3 ms pada p95** dan **16,7 ms pada p99** dibanding perangkat yang dipasang langsung di Mac tujuan. Gerakan, klik, dan ketikan akan diukur terpisah. Pengujian juga mencakup ketikan pertama setelah menyeberang di keempat sisi dan jeda terburuk selama 10 menit gerak terus-menerus. Hasil uji dua Mac akan menentukan apakah target tercapai.

## Dokumen

- [Spesifikasi produk dan teknis](docs/superpowers/specs/2026-12-25-mouselane-macos.md) memuat cara kerja, privasi, skenario kegagalan, dan target performa.
- [Rencana implementasi](docs/superpowers/plans/2026-12-25-mouselane-macos.md) membagi pekerjaan menjadi delapan tahap, dari simulasi kursor hingga pengujian pada dua Mac.
- [Logo dan ikon](docs/brand/README.md) mencakup logo vektor, ikon aplikasi macOS, dan dua status menu bar.
