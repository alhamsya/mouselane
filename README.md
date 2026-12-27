<h1><img src="docs/brand/MouseLane.svg" width="340" alt="MouseLane"></h1>

**Satu mouse dan satu keyboard untuk dua Mac.** Geser kursor melewati tepi layar dan langsung ketik di Mac sebelah. Masing-masing Mac menjalankan aplikasinya sendiri tanpa streaming layar.

## [Unduh MouseLane 0.4.20 untuk macOS](https://github.com/alhamsya/mouselane/releases/download/v0.4.20/MouseLane-v0.4.20-universal.dmg)

macOS 13 atau lebih baru · DMG Universal untuk Apple silicon dan Intel · Antarmuka berbahasa Inggris

[Panduan instalasi](docs/installation.md) · [Catatan rilis](https://github.com/alhamsya/mouselane/releases/tag/v0.4.20) · [Checksum SHA-256](https://github.com/alhamsya/mouselane/releases/download/v0.4.20/MouseLane-v0.4.20-universal.dmg.sha256)

> [!IMPORTANT]
> MouseLane 0.4.20 memakai tanda tangan lokal dan belum dinotarisasi Apple. macOS dapat memblokir pembukaan pertama. Baca [panduan keamanan dan verifikasi](docs/installation.md#verifikasi-unduhan) sebelum memberi izin kendali. Pengujian pada dua Mac fisik belum selesai.

## Yang baru di 0.4.20

- Pilih **Check Connection…** dari menu bar untuk [memeriksa sambungan](docs/installation.md#memeriksa-sambungan). Saat sesi aktif, MouseLane menunggu balasan baru dan menampilkan nama Mac pasangan, jalur yang terdeteksi, serta waktu bolak-balik pesan.
- Di Mac A, [pilih jalur](docs/installation.md#saat-kabel-dan-wi-fi-sama-sama-terhubung) **Automatic**, **Cable**, atau **Wi-Fi** sebelum memilih Mac B. Mode otomatis mengutamakan kabel saat penerima yang sama terdeteksi lewat kedua jalur.
- Saat jaringan sibuk, MouseLane meneruskan posisi kursor terbaru yang tertunda lewat UDP jika tersedia. Klik, gulir, dan ketikan tetap dikirim berurutan melalui TCP.

Untuk memeriksa versi, pilih **MouseLane → About MouseLane** di sebelah logo Apple. [Periksa salinan yang terbuka](docs/installation.md#memeriksa-versi) atau [lihat cara membaca log](docs/installation.md#memeriksa-latensi).

## Mulai menggunakan MouseLane

1. Hubungkan kedua Mac ke jaringan lokal yang sama. Buka DMG di masing-masing Mac, lalu seret **MouseLane** ke **Applications**.
2. Di Mac B, pilih **Receive Mouse and Keyboard**. Di Mac A yang terhubung ke mouse dan keyboard, pilih **Share Mouse and Keyboard**.
3. Di Mac A, pilih **Left**, **Right**, **Above**, atau **Below** di bagian **Mac B Position**. Pilih nama Mac B, cocokkan kode enam angka di kedua layar, lalu pilih **Codes Match** di kedua Mac jika kodenya sama.
4. Geser kursor melewati bagian tengah tepi layar yang dipilih. Keyboard mengikuti kursor. Geser kembali untuk melanjutkan pekerjaan di Mac A.

**Tekan Control–Option–G untuk langsung memutus sesi.** Jika kursor tertahan di tepi, lepaskan tombol mouse dan keyboard terlebih dahulu.

![Mac B dapat ditempatkan di kiri, kanan, atas, atau bawah Mac A](docs/brand/Placement.svg)

## Beberapa monitor di Mac A

Untuk susunan **Mac A → Monitor 1 → Monitor 2 → Mac B**, pilih **Right** dan **Automatic · Monitor 2**. Kursor tetap bergerak normal di ketiga layar Mac A. Saat melewati tepi kanan Monitor 2, kursor dan keyboard berpindah ke Mac B.

Seret kotak hijau **Mac B** ke tepi luar layar mana pun untuk mengubah posisinya. [Lihat cara mengatur beberapa monitor](docs/installation.md#jika-mac-a-punya-beberapa-monitor).

## Pengaturan dan privasi

Klik ikon Dock untuk membuka pengaturan. Ikon menu bar menampilkan status koneksi dan pilihan **Launch at Login**. Saat login, aplikasi tetap menunggu persetujuan baru dari kedua Mac.

MouseLane mengenkripsi input selama sesi dan tidak menyimpan riwayat ketikan. Clipboard dan jendela tetap terpisah. Hanya sambungkan Mac yang kamu percaya. Jika memakai Tailscale, kedua Mac tetap membutuhkan akses ke jaringan lokal yang sama.

## Bantuan

Baca [cara menyambungkan kedua Mac dan mengatasi masalah](docs/installation.md). Untuk melaporkan kendala, [buka issue](https://github.com/alhamsya/mouselane/issues/new) dan sertakan versi macOS, jenis Mac, serta langkah untuk mengulangi masalah. Hindari membagikan kode pemasangan, nama perangkat, alamat IP, dan isi ketikan.

Repo ini berisi panduan, [spesifikasi awal](docs/superpowers/specs/2026-12-25-mouselane-macos.md), [rencana awal](docs/superpowers/plans/2026-12-25-mouselane-macos.md), dan [aset visual](docs/brand/README.md). Arsip otomatis **Source code** dari GitHub berisi berkas repo publik tersebut. Untuk memasang aplikasi, pilih berkas **.dmg**.
