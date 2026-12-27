# Memasang MouseLane di dua Mac

[Unduh MouseLane 0.4.20](https://github.com/alhamsya/mouselane/releases/download/v0.4.20/MouseLane-v0.4.20-universal.dmg) · [Semua rilis](https://github.com/alhamsya/mouselane/releases)

Gunakan dua Mac dengan macOS 13 atau lebih baru, terhubung melalui Wi-Fi atau Ethernet di jaringan lokal yang sama. Pasang DMG Universal yang sama di kedua Mac. Paket ini mendukung Apple silicon (`arm64`) dan Intel (`x86_64`). Antarmuka MouseLane berbahasa Inggris. Nama pengaturan dan dialog sistem mengikuti bahasa macOS. Pengujian otomatis mencakup versi Apple silicon dan versi Intel melalui Rosetta di Mac dengan Apple silicon. Performa jaringan, izin pada tiap versi macOS, serta kendali fisik pada dua Mac masih perlu diuji.

Untuk mencoba **Check Connection…** pada sesi yang sudah berjalan dengan versi lama, perbarui satu Mac dulu lalu sambungkan kembali. Tombol tersedia di Mac yang sudah menggunakan 0.4.20. Pasang versi yang sama di kedua Mac untuk mendapatkan semua fitur di kedua sisi.

## Verifikasi unduhan

Paket ini memakai tanda tangan lokal ad hoc. Identitas pengembang belum diverifikasi melalui Developer ID dan paket belum dinotarisasi Apple. Karena aplikasi dapat meneruskan ketikan serta mengendalikan Mac lain, gunakan hanya jika kamu mempercayai sumber dan perangkat pasangannya.

1. Unduh [DMG](https://github.com/alhamsya/mouselane/releases/download/v0.4.20/MouseLane-v0.4.20-universal.dmg) dan [berkas SHA-256](https://github.com/alhamsya/mouselane/releases/download/v0.4.20/MouseLane-v0.4.20-universal.dmg.sha256) dari akun **alhamsya** di GitHub. Simpan di folder Unduhan dengan nama asli.
2. Untuk memeriksa kesesuaian berkas, buka Terminal dan jalankan perintah berikut.

   ```sh
   cd ~/Downloads && shasum -a 256 -c MouseLane-v0.4.20-universal.dmg.sha256
   ```

3. Hasil yang sesuai berakhir dengan **OK**. Jika pemeriksaan gagal, hentikan pemasangan. Nilai SHA-256 memeriksa kecocokan berkas dengan rilis, tanpa menjamin keamanan aplikasi.

## Memasang dan membuka

1. Jika kamu memperbarui MouseLane, pilih **Disconnect** lalu **Quit MouseLane**. Pilihan posisi Mac B yang tersimpan tetap berlaku. Unduh DMG di kedua Mac atau salin berkas yang sudah diperiksa melalui AirDrop atau USB.
2. Di masing-masing Mac, buka **MouseLane-v0.4.20-universal.dmg** lalu seret **MouseLane** ke **Applications**. Keluarkan disk penginstal dan buka salinan dari **Applications**. Pastikan versi **0.4.20** muncul di judul jendela pada kedua Mac. Kamu juga bisa memilih **About MouseLane** dari menu aplikasi atau ikon menu bar.
3. Jika macOS tidak dapat memverifikasi pengembang, baca [panduan keamanan Apple](https://support.apple.com/id-id/102445). Hanya jika kamu yakin dengan sumbernya dan memahami risikonya, gunakan **System Settings → Privacy & Security → Open Anyway** untuk MouseLane bila tersedia. Jangan menonaktifkan Gatekeeper. Jika macOS menyatakan aplikasi rusak atau berbahaya, hentikan pemasangan.
4. Siapkan trackpad atau mouse lokal di kedua Mac dan mulai dengan dokumen kosong. Tekan **Control–Option–G** untuk langsung memutus sesi.

## Memeriksa versi

Buka **Finder → Applications → MouseLane**. Periksa apakah judul jendela menampilkan versi **0.4.20**. Saat jendela aktif, klik **MouseLane** di sebelah logo Apple lalu pilih **About MouseLane**. Pilihan yang sama juga tersedia dari ikon MouseLane di menu bar.

Jika judul hanya bertuliskan **MouseLane** dan menu About tidak ada, kamu mungkin membuka salinan lama. Pilih **Quit MouseLane** atau tekan **⌘Q**, keluarkan disk penginstal, lalu buka kembali MouseLane langsung dari **Applications**. Di Finder, pilih aplikasi dan tekan **⌘I** untuk memeriksa versi berkas sebelum membukanya.

## Menyambungkan

1. Pilih **Receive Mouse and Keyboard** di Mac B. Pilih **Share Mouse and Keyboard** di Mac A yang terhubung ke mouse dan keyboard.
2. Izinkan **Accessibility** agar MouseLane bisa mengatur kendali. Di A, izinkan **Input Monitoring** jika diminta. Kembali ke MouseLane untuk memeriksa ulang izin secara otomatis. Pilih **Check Again** jika layar izin masih terbuka. Jika izin sudah aktif, [periksa salinan aplikasi](#jika-izin-sudah-aktif). Izinkan **Local Network** untuk mencari pasangan. MouseLane tidak memerlukan izin merekam layar. Lihat [panduan Apple tentang pengawasan input](https://support.apple.com/id-id/guide/mac-help/mchl4cedafb6/mac).
3. Di Mac A, atur **Mac B Position** dengan menyeret gambar B atau memilih **Left**, **Right**, **Above**, atau **Below**. Di bagian **Connection**, [pilih jalur](#saat-kabel-dan-wi-fi-sama-sama-terhubung) lalu pilih nama B. Jika belum muncul, cek koneksi, izin jaringan, dan apakah Wi-Fi tamu mengisolasi perangkat. Pilih **Try Again**.
4. Periksa nama pasangan lalu cocokkan sendiri kode enam angka di kedua layar. Kedua Mac bertukar nama tampilan secara terenkripsi untuk konfirmasi. Nama yang sama belum membuktikan identitas pasangan. Hanya pilih **Codes Match** jika kedua kode sama dan kamu setuju berbagi mouse serta keyboard. Pilih **Decline** jika ragu.
5. Setelah terhubung, buka dokumen uji di kedua Mac. Gerakkan kursor A melewati bagian tengah tepi yang dipilih. Keyboard mengikuti kursor. Pastikan dokumen di B sedang aktif sebelum mengetik. Lewati tepi yang berhadapan untuk kembali. Penempatan jendela dan clipboard tetap terpisah.

## Jika izin sudah aktif

Jika sakelar **Accessibility** atau **Input Monitoring** sudah aktif tetapi MouseLane masih meminta izin yang sama, periksa aplikasi yang sedang berjalan di Mac tersebut.

1. Jika layar izin menampilkan **Show This Copy in Finder**, klik tombol itu untuk melihat lokasi aplikasi. Pilih **Quit MouseLane**. Pastikan versi 0.4.20 ada di **Applications**, keluarkan disk penginstal, lalu buka aplikasi dari **Applications**.
2. Pilih peran Mac itu lagi dan kembali ke MouseLane setelah memeriksa izin. Jika masih tertahan, klik **Check Again**.
3. Jika MouseLane masih meminta izin yang sama, tutup aplikasi. Di **System Settings → Privacy & Security**, buka bagian izin yang diminta. Jika tersedia, gunakan tombol **−** untuk menghapus entri MouseLane lama dan **+** untuk menambahkan kembali MouseLane yang sudah kamu verifikasi dari **Applications**. Aktifkan izin itu sendiri, lalu buka kembali MouseLane.

## Jika Mac A punya beberapa monitor

MouseLane membaca susunan layar dari macOS. Di **Mac B Position**, **Mac A** menandai layar bawaan saat aktif. MouseLane menomori monitor eksternal dari kiri ke kanan, lalu dari atas ke bawah jika posisi kirinya sama. Garis putih menandai layar utama. Layar yang dicerminkan hanya dihitung sekali.

![Mac A, Monitor 1, Monitor 2, dan Mac B berjajar dari kiri ke kanan](brand/Displays.png)

- Untuk susunan **Mac A → Monitor 1 → Monitor 2 → Mac B**, pilih **Right** dan **Automatic · Monitor 2**. Geser kursor melewati bagian tengah tepi kanan Monitor 2 untuk masuk ke B. Lewati tepi kiri B untuk kembali ke Monitor 2.
- Untuk memindahkan B, seret kotak hijau **Mac B** ke tepi luar yang diinginkan. Lepaskan saat tepi tujuan disorot. Kamu juga bisa memilih **Above** lalu **Monitor 1** untuk menempatkan B di atas Monitor 1.
- Jika muncul pesan **Another display uses this edge**, [periksa versi yang terbuka](#memeriksa-versi). Jika pencarian Mac B habis waktu, pastikan B sudah memilih **Receive Mouse and Keyboard**, lalu klik **Try Again** di A.
- Jika tiga layar lokal berjajar, ada delapan posisi untuk B. Pilih sisi paling kiri atau kanan, atau sisi atas atau bawah salah satu layar. Jika kamu melepas B di batas antara dua layar lokal, B kembali ke posisi semula.
- Untuk mengubah posisi saat sesi berlangsung, kembalikan kursor ke Mac A dan pilih **Mac B Position…** dari menu bar. Jika monitor dicabut, dipasang, atau ditata ulang di macOS selama sesi, sambungkan kembali dan periksa peta.

Saat kendali berpindah ke B, MouseLane meminta macOS menahan dan menyembunyikan kursor A. Saat kembali ke A, kursor B disembunyikan sampai ada gerakan berikutnya. Trackpad lokal B tetap dapat digunakan. Jika kedua kursor masih bergerak bersama, tekan **Control–Option–G**, pastikan kedua Mac menjalankan v0.4.20, dan catat sisi serta monitor yang digunakan. Jangan mengetik informasi sensitif saat menguji.

## Membuka pengaturan

Klik ikon **MouseLane** di Dock atau pilih **Open MouseLane…** dari ikon kursor di menu bar. Saat MouseLane aktif, **⌘,** membuka pengaturan dan **⌘W** menutup jendela. Menutup jendela saat sesi sudah terhubung mempertahankan sambungan. Gunakan **Disconnect** untuk mengakhiri sesi atau **⌘Q** untuk keluar dari aplikasi.

## Buka saat masuk (Launch at Login)

Pilihan ini berlaku untuk masing-masing akun macOS di masing-masing Mac. Saat pertama kali dipasang, MouseLane tidak mendaftarkan diri untuk dibuka otomatis.

1. Buka salinan MouseLane dari **Applications**, klik ikon kursor di menu bar, lalu pilih **Launch at Login**. Tanda centang berarti macOS telah mengaktifkannya.
2. Jika muncul **Allow in Login Items…**, klik pilihan itu untuk membuka Pengaturan Sistem, lalu izinkan MouseLane. Buka kembali menu MouseLane untuk melihat status terbaru.
3. Saat masuk kembali ke akun macOS, MouseLane menunggu di Dock dan menu bar. Klik ikon Dock atau pilih **Open MouseLane…** untuk memulai sesi. Kedua Mac tetap perlu memilih peran, mencocokkan kode, dan menyetujui sesi.
4. Untuk menonaktifkan, klik kembali **Launch at Login** atau hapus MouseLane dari Item Masuk di Pengaturan Sistem.

MouseLane memakai [fitur item masuk macOS](https://developer.apple.com/documentation/servicemanagement/smappservice/mainapp) untuk membuka aplikasi yang sama. Tidak ada program pendamping.

## Saat kabel dan Wi-Fi sama-sama terhubung

Di Mac A, pilih **Share Mouse and Keyboard**. Di bagian **Connection**, pilih salah satu mode sebelum memilih nama Mac B.

- **Automatic** mengutamakan kabel saat penerima yang sama ditemukan lewat kabel dan Wi-Fi.
- **Cable** membatasi pencarian dan koneksi ke jaringan yang dikenali macOS sebagai Ethernet. Kabel harus menyediakan sambungan jaringan antara kedua Mac. Kabel pengisi daya saja tidak cukup.
- **Wi-Fi** membatasi pencarian dan koneksi ke Wi-Fi.

MouseLane menyimpan pilihan ini. Jika Mac B tidak ditemukan, periksa jalur yang dipilih atau coba **Automatic**. Untuk mengganti mode di tengah sesi, pilih **Disconnect** dan sambungkan ulang.

## Memeriksa sambungan

Klik ikon MouseLane di menu bar. Baris pertama menunjukkan status sesi. Pilih **Check Connection…** untuk memeriksa lagi. Tombol ini juga tersedia di jendela awal dan saat berbagi.

- **No Mac connected** berarti belum ada sesi aktif. Dari layar awal, pemeriksaan mencari penerima MouseLane selama maksimal tiga detik melalui mode yang tersimpan. Jika Mac B terdeteksi, pilih **Share Mouse and Keyboard** di Mac A untuk memulai penyandingan.
- **Waiting for Mac A** berarti Mac B siap menerima permintaan. Saat **Pairing in progress** atau **Waiting for approval** muncul, cocokkan kode di kedua layar sebelum menyetujui koneksi.
- **Connected to** diikuti nama Mac pasangan. Saat sesi aktif, pemeriksaan menunggu balasan baru dan menampilkan **Cable** atau **Wi-Fi** jika jalurnya diketahui. Angka **ms round trip** mengukur perjalanan pesan pergi dan pulang. Waktu hingga gerakan kursor tampak di layar belum termasuk.
- Jika muncul **No reply**, pastikan kedua Mac masih aktif dan periksa jaringan. Pilih **Check Again**. Jika sesi sudah berakhir, sambungkan kembali.

Pilih **Done** untuk menutup hasil pemeriksaan. Sesi yang aktif tetap berjalan. Untuk menyelidiki jeda, [periksa log latensi](#memeriksa-latensi) di masing-masing Mac.

## Jika kedua Mac menggunakan Tailscale

Biarkan Tailscale aktif jika kedua Mac saling terjangkau di Wi-Fi atau Ethernet setempat. MouseLane mencari layanan `_mouselane._tcp.local.` lewat [Bonjour](https://support.apple.com/en-us/101889) dan membatasi penerima ke [jaringan lokal](https://developer.apple.com/documentation/network/nwparameters/acceptlocalonly). Menjadi anggota tailnet yang sama saja belum cukup. MouseLane tidak menyediakan koneksi manual ke IP Tailscale atau peralihan otomatis ke relai saat Wi-Fi terputus.

Jika Mac B tidak muncul di A, periksa langkah berikut.

1. Pastikan Mac B sudah memilih **Receive Mouse and Keyboard**, kedua Mac memiliki izin **Local Network**, dan Wi-Fi tamu tidak mengisolasi perangkat.
2. Di setiap Mac yang memakai **Exit Node**, periksa **Allow Local Network Access** di menu Tailscale. Akses LAN secara bawaan dibatasi saat memakai exit node. Aktifkan opsi ini hanya di jaringan tepercaya dan jika diizinkan. Ikuti [panduan Tailscale untuk macOS](https://tailscale.com/docs/features/exit-nodes/use?tab=macos). Jika tidak memakai exit node, lewati langkah ini.
3. Pilih **Try Again** di Mac A. Jika sesi terputus saat jalur jaringan berubah, cocokkan kode baru di kedua Mac. Jangan mengubah kebijakan VPN organisasi untuk mengatasi masalah koneksi.

Saat koneksi gagal, aplikasi menghentikan sesi. Jika koneksi terdiam tanpa melaporkan kegagalan, MouseLane menghentikan sesi setelah sekitar dua detik tanpa balasan pemeriksaan koneksi. Penerima mencoba melepaskan tombol virtual yang masih tertahan. Untuk langsung menghentikan kendali, tekan **Control–Option–G**.

## Saat bekerja

- Ikon menu bar menunjukkan apakah sesi tersambung. Buka menu untuk melihat Mac tujuan atau mengubah **Mac B Position…** saat kursor di A.
- Perpindahan ditahan selama ada tombol yang masih ditekan. Lepaskan tombol lalu gerakkan kursor melewati tepi. Sudut layar dan sisi yang dipakai monitor lokal tidak digunakan.
- MouseLane meneruskan tombol kiri, kanan, dan tengah. Tombol samping bekerja di Mac A dan diabaikan saat kursor berada di Mac B.
- Jika tata letak keyboard berbeda, karakter mengikuti pengaturan Mac tujuan. Input yang dilindungi macOS, layar login, tombol media, dan Touch ID berada di luar cakupan uji.
- Tekan **Control–Option–G** pada salah satu Mac atau pilih **Disconnect** di menu bar untuk mengakhiri sesi. Gunakan trackpad lokal bila perlu. Jika izin berubah, salah satu Mac tidur, atau koneksi hilang, sambungkan kembali setelah keduanya siap. Tidak ada persetujuan otomatis.
- Jika pintasan darurat tidak dapat didaftarkan, periksa konflik pintasan di Pengaturan Sistem sebelum mencoba lagi. Jika izin sudah diberikan tetapi belum terdeteksi, [periksa salinan aplikasi](#jika-izin-sudah-aktif).

## Memeriksa latensi

1. Gunakan MouseLane 0.4.20 di kedua Mac untuk mendapatkan catatan dari kedua sisi. Setelah koneksi disetujui dan siap digunakan, masing-masing Mac menyimpan ringkasan setiap lima detik.
2. Saat terasa jeda, catat waktunya dan pilih **MouseLane → Show Latency Log in Finder** di masing-masing Mac. Saat sesi aktif, pilihan ini juga menyimpan pengukuran terbaru. File berada di `~/Library/Logs/MouseLane/latency.jsonl` pada Mac tersebut.
3. Bandingkan catatan dengan waktu `utc` yang berdekatan. Mac A mencatat umur input saat diterima (`eventAge`) dan waktu tunggu pengiriman (`relayWait`). Mac B mencatat lama penyerahan input ke macOS (`post`). Kedua Mac mencatat waktu bolak-balik pesan (`heartbeat`) dan statistik TCP jika tersedia.

Untuk memeriksa pengiriman posisi lewat UDP, bandingkan dua catatan berurutan selama kursor bergerak di Mac B. Di bagian `motionUDP`, kenaikan `queuedSent` pada A menunjukkan upaya mengirim posisi yang masih mengantre. Kenaikan `queuedEarly` pada B berarti posisi tersebut sudah dipakai sebelum data TCP menyusul. Angka nol wajar saat antrean lancar. Penghitung ini berlaku sejak awal sesi. Klik, gulir dan ketikan tetap melalui TCP.

Waktu bolak-balik mencakup perjalanan pergi dan pulang. Untuk mengetahui waktu sampai kursor terlihat di layar Mac B, masih diperlukan pengamatan layar. Lonjakan pada satu angka saja belum cukup untuk menentukan penyebab jeda.

### Privasi dan penyimpanan

Log tetap terpisah di masing-masing Mac. MouseLane tidak mengunggah log. Statistik ini tidak menyimpan isi ketikan, kode tombol, posisi kursor, nama perangkat, alamat jaringan atau kode persetujuan.

Setiap Mac menghapus catatan berumur 24 jam dari file aktif dan `latency.previous.jsonl`, termasuk saat sesi sudah berakhir. Jika Mac tidur atau aplikasi ditutup, pembersihan dilanjutkan saat Mac bangun atau aplikasi dibuka kembali. Batas ukuran 1 MiB per file dengan satu cadangan dapat membuat catatan lama terhapus lebih awal. Salinan yang kamu simpan di tempat lain tetap ada.

## Menghapus aplikasi

Akhiri sesi. Nonaktifkan **Launch at Login** jika aktif. Pilih **Quit MouseLane**, pindahkan aplikasi dari Applications ke Tong Sampah, lalu cabut akses di Pengaturan Sistem → Privasi & Keamanan pada kedua Mac. Pengaturan sisi layar tersimpan di Mac tersebut. Jika ingin menghapus log saat mencopot aplikasi, hapus juga `latency.jsonl` dan `latency.previous.jsonl` dari `~/Library/Logs/MouseLane/` pada masing-masing Mac.
