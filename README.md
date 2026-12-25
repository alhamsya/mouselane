<h1><img src="docs/brand/MouseLane.svg" width="340" alt="MouseLane"></h1>

**Satu mouse untuk dua Mac di jaringan lokal yang sama.** Pindahkan kursor lewat tepi layar seperti saat memakai monitor tambahan. Setiap Mac menjalankan aplikasi dan menampilkan desktopnya sendiri. MouseLane hanya mengirim gerakan, klik, dan scroll.

**Status proyek** · Spesifikasi dan aset visual sudah tersedia. Aplikasi belum bisa diinstal dan latensi belum diukur.

## Cara pakai yang direncanakan

1. Pasang aplikasi yang sama di kedua Mac.
2. Pilih **Bagikan mouse** di Mac A dan **Terima mouse** di Mac B.
3. Di A, pilih B dan atur letaknya di **kiri**, **kanan**, **atas**, atau **bawah**. Cocokkan kode di kedua layar.
4. Gerakkan kursor melewati tepi yang berhadapan untuk berpindah atau kembali. Tidak perlu menekan tombol atau berhenti di tepi.

![Mac B dapat ditempatkan di kiri, kanan, atas, atau bawah Mac A](docs/brand/Placement.svg)

## Seberapa responsif?

Pada jaringan lokal yang stabil, kami menargetkan selisih latensi maksimal **8,3 ms pada p95** dan **16,7 ms pada p99** dibanding mouse yang dipasang langsung di Mac tujuan. Pengujian juga mencakup jeda terburuk selama 10 menit gerak terus-menerus serta waktu menyeberang di keempat sisi. Hasil uji dua Mac akan menentukan apakah target tercapai.

## Dokumen

- [Spesifikasi produk dan teknis](docs/superpowers/specs/2026-12-25-mouselane-macos.md) memuat cara kerja, privasi, skenario kegagalan, dan target performa.
- [Rencana implementasi](docs/superpowers/plans/2026-12-25-mouselane-macos.md) membagi pekerjaan menjadi delapan tahap, dari simulasi kursor hingga pengujian pada dua Mac.
- [Logo dan ikon](docs/brand/README.md) mencakup logo vektor, ikon aplikasi macOS, dan dua status menu bar.
