# Memasang MouseLane di dua Mac

[Unduh MouseLane 0.4.8 Beta 1](https://github.com/alhamsya/mouselane/releases/download/v0.4.8-beta.1/MouseLane-v0.4.8-beta.1-universal.dmg) · [Semua rilis](https://github.com/alhamsya/mouselane/releases)

Gunakan dua Mac dengan macOS 13 atau lebih baru, terhubung melalui Wi-Fi atau Ethernet di jaringan lokal yang sama. Satu berkas DMG mendukung Apple silicon dan Intel. Pengujian otomatis dilakukan di Apple silicon. Performa jaringan, izin pada tiap versi macOS, serta kendali fisik pada dua Mac masih perlu diuji.

## Verifikasi unduhan

Paket ini memakai tanda tangan lokal ad hoc. Identitas pengembang belum diverifikasi melalui Developer ID dan paket belum dinotarisasi Apple. Karena aplikasi dapat meneruskan ketikan serta mengendalikan Mac lain, gunakan hanya jika kamu mempercayai sumber dan perangkat pasangannya.

1. Unduh [DMG](https://github.com/alhamsya/mouselane/releases/download/v0.4.8-beta.1/MouseLane-v0.4.8-beta.1-universal.dmg) dan [berkas SHA-256](https://github.com/alhamsya/mouselane/releases/download/v0.4.8-beta.1/MouseLane-v0.4.8-beta.1-universal.dmg.sha256) dari akun **alhamsya** di GitHub. Simpan di folder Unduhan dengan nama asli.
2. Untuk memeriksa kesesuaian berkas, buka Terminal dan jalankan perintah berikut.

   ```sh
   cd ~/Downloads && shasum -a 256 -c MouseLane-v0.4.8-beta.1-universal.dmg.sha256
   ```

3. Hasil yang sesuai berakhir dengan **OK**. Jika pemeriksaan gagal, hentikan pemasangan. Nilai SHA-256 memeriksa kecocokan berkas dengan rilis, tanpa menjamin keamanan aplikasi.

## Memasang dan membuka

1. Jika kamu memperbarui MouseLane, putuskan sesi dan keluar dari aplikasi terlebih dahulu. Unduh DMG di kedua Mac atau salin berkas yang sudah diperiksa melalui AirDrop atau USB.
2. Di masing-masing Mac, buka **MouseLane-v0.4.8-beta.1-universal.dmg** lalu seret **MouseLane** ke **Applications**. Keluarkan disk penginstal dan buka salinan dari **Applications**.
3. Jika macOS tidak dapat memverifikasi pengembang, baca [panduan keamanan Apple](https://support.apple.com/id-id/102445). Hanya jika kamu yakin dengan sumbernya dan memahami risikonya, gunakan **Pengaturan Sistem → Privasi & Keamanan → Tetap Buka** untuk MouseLane bila tersedia. Jangan menonaktifkan Gatekeeper. Jika macOS menyatakan aplikasi rusak atau berbahaya, hentikan pemasangan.
4. Siapkan trackpad atau mouse lokal di kedua Mac dan mulai dengan dokumen kosong. Tekan **Control–Option–G** untuk langsung memutus sesi.

## Menyambungkan

1. Pilih **Terima mouse dan keyboard** di Mac B. Pilih **Bagikan mouse dan keyboard** di Mac A yang terhubung ke mouse dan keyboard.
2. Izinkan **Aksesibilitas** agar MouseLane bisa mengatur kendali. Di A, izinkan **Pengawasan Input** jika diminta. Kembali dan pilih **Periksa lagi**. Izinkan **Jaringan Lokal** untuk mencari pasangan. MouseLane tidak memerlukan izin merekam layar. Lihat [panduan Apple tentang pengawasan input](https://support.apple.com/id-id/guide/mac-help/mchl4cedafb6/mac).
3. Di A, seret gambar B ke sisi yang sesuai atau pilih salah satu dari empat sisi. Pilih nama B. Jika belum muncul, cek koneksi, izin jaringan, dan apakah Wi-Fi tamu mengisolasi perangkat. Pilih **Coba lagi**.
4. Periksa nama pasangan lalu cocokkan sendiri kode enam angka di kedua layar. Kedua Mac bertukar nama tampilan secara terenkripsi untuk konfirmasi. Nama yang sama belum membuktikan identitas pasangan. Hanya pilih **Kode cocok** jika kedua kode sama dan kamu setuju berbagi mouse serta keyboard. Pilih **Tolak** jika ragu.
5. Setelah terhubung, buka dokumen uji di kedua Mac. Gerakkan kursor A melewati bagian tengah tepi yang dipilih. Keyboard mengikuti kursor. Pastikan dokumen di B sedang aktif sebelum mengetik. Lewati tepi yang berhadapan untuk kembali. Penempatan jendela dan clipboard tetap terpisah.

## Membuka pengaturan

Klik ikon **MouseLane** di Dock atau pilih **Buka MouseLane…** dari ikon kursor di menu bar. Saat MouseLane aktif, **⌘,** membuka pengaturan dan **⌘W** menutup jendela. Menutup jendela saat sesi sudah terhubung mempertahankan sambungan. Gunakan **Putuskan** untuk mengakhiri sesi atau **⌘Q** untuk keluar dari aplikasi.

## Buka saat masuk

Pilihan ini berlaku untuk masing-masing akun macOS di masing-masing Mac. Saat pertama kali dipasang, MouseLane tidak mendaftarkan diri untuk dibuka otomatis.

1. Buka salinan MouseLane dari **Applications**, klik ikon kursor di menu bar, lalu pilih **Buka saat masuk**. Tanda centang berarti macOS telah mengaktifkannya.
2. Jika muncul **Izinkan di Item Masuk…**, klik pilihan itu untuk membuka Pengaturan Sistem, lalu izinkan MouseLane. Buka kembali menu MouseLane untuk melihat status terbaru.
3. Saat masuk kembali ke akun macOS, MouseLane menunggu di Dock dan menu bar. Klik ikon Dock atau pilih **Buka MouseLane…** untuk memulai sesi. Kedua Mac tetap perlu memilih peran, mencocokkan kode, dan menyetujui sesi.
4. Untuk menonaktifkan, klik kembali **Buka saat masuk** atau hapus MouseLane dari Item Masuk di Pengaturan Sistem.

MouseLane memakai [fitur item masuk macOS](https://developer.apple.com/documentation/servicemanagement/smappservice/mainapp) untuk membuka aplikasi yang sama. Tidak ada program pendamping.

## Jika kedua Mac menggunakan Tailscale

Biarkan Tailscale aktif jika kedua Mac saling terjangkau di Wi-Fi atau Ethernet setempat. MouseLane mencari layanan `_mouselane._tcp.local.` lewat [Bonjour](https://support.apple.com/en-us/101889) dan membatasi penerima ke [jaringan lokal](https://developer.apple.com/documentation/network/nwparameters/acceptlocalonly). Menjadi anggota tailnet yang sama saja belum cukup. MouseLane tidak menyediakan koneksi manual ke IP Tailscale atau peralihan otomatis ke relai saat Wi-Fi terputus.

Jika Mac B tidak muncul di A, periksa langkah berikut.

1. Pastikan Mac B sudah memilih **Terima mouse dan keyboard**, kedua Mac memiliki izin **Jaringan Lokal**, dan Wi-Fi tamu tidak mengisolasi perangkat.
2. Di setiap Mac yang memakai **Exit Node**, periksa **Allow Local Network Access** di menu Tailscale. Akses LAN secara bawaan dibatasi saat memakai exit node. Aktifkan opsi ini hanya di jaringan tepercaya dan jika diizinkan. Ikuti [panduan Tailscale untuk macOS](https://tailscale.com/docs/features/exit-nodes/use?tab=macos). Jika tidak memakai exit node, lewati langkah ini.
3. Pilih **Coba lagi** di Mac A. Jika sesi terputus saat jalur jaringan berubah, cocokkan kode baru di kedua Mac. Jangan mengubah kebijakan VPN organisasi untuk mengatasi masalah koneksi.

Saat koneksi gagal, aplikasi menghentikan sesi. Jika koneksi terdiam tanpa melaporkan kegagalan, MouseLane menghentikan sesi setelah sekitar dua detik tanpa balasan pemeriksaan koneksi. Penerima mencoba melepaskan tombol virtual yang masih tertahan. Untuk langsung menghentikan kendali, tekan **Control–Option–G**.

## Saat bekerja

- Ikon menu bar menunjukkan apakah sesi tersambung. Buka menu untuk melihat Mac tujuan atau mengubah **Posisi Mac B** saat kursor di A.
- Perpindahan ditahan selama ada tombol yang masih ditekan. Lepaskan tombol lalu gerakkan kursor melewati tepi. Sudut layar dan sisi yang dipakai monitor lokal tidak digunakan.
- Jika tata letak keyboard berbeda, karakter mengikuti pengaturan Mac tujuan. Input yang dilindungi macOS, layar login, tombol media, dan Touch ID berada di luar cakupan uji.
- Tekan **Control–Option–G** pada salah satu Mac atau pilih **Putuskan** di menu bar untuk mengakhiri sesi. Gunakan trackpad lokal bila perlu. Jika izin berubah, salah satu Mac tidur, atau koneksi hilang, sambungkan kembali setelah keduanya siap. Tidak ada persetujuan otomatis.
- Jika pintasan darurat tidak dapat didaftarkan, periksa konflik pintasan di Pengaturan Sistem sebelum mencoba lagi. Bila izin sudah diberikan tetapi belum terdeteksi, keluar dari MouseLane dan buka kembali salinan yang sama dari Applications.

## Menghapus aplikasi

Akhiri sesi. Nonaktifkan **Buka saat masuk** jika aktif. Pilih **Keluar dari MouseLane**, pindahkan aplikasi dari Applications ke Tong Sampah, lalu cabut akses di Pengaturan Sistem → Privasi & Keamanan pada kedua Mac. Pengaturan sisi layar tersimpan di Mac tersebut.
