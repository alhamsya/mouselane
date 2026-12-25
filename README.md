# MouseLane

Satu mouse untuk dua Mac di jaringan lokal yang sama. MouseLane dirancang agar kursor bisa melintasi tepi layar tanpa mengirim gambar layar, audio, atau ketikan.

**Status proyek** · Tahap perancangan. Belum ada aplikasi yang bisa diinstal.

## Dokumen

- [Spesifikasi produk dan teknis](docs/superpowers/specs/2026-12-25-mouselane-macos.md) mencakup cara kerja, privasi, skenario kegagalan, serta target performa.
- [Rencana implementasi](docs/superpowers/plans/2026-12-25-mouselane-macos.md) membagi pekerjaan menjadi delapan tahap, dari simulasi kursor hingga pengujian pada dua Mac.

## Cara pakai yang direncanakan

1. Pasang aplikasi yang sama di kedua Mac.
2. Pilih **Bagikan mouse** di Mac dengan mouse, lalu **Terima mouse** di Mac kedua.
3. Pilih Mac tujuan, tentukan letaknya di kiri atau kanan, lalu cocokkan kode di kedua layar.
4. Dorong kursor melewati tepi layar untuk berpindah. Arahkan kursor ke sisi sebaliknya untuk kembali.

Prioritas pertama adalah perpindahan yang terasa responsif dan aman. Ukuran aplikasi, beban CPU, memori, dan latensi akan diukur pada dua Mac fisik.
