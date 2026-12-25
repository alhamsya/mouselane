# MouseLane untuk macOS

**Draf spesifikasi v0.3 · 26 Desember 2026 · Belum diimplementasikan**

Satu mouse dan satu keyboard mengendalikan dua Mac. Ketika kursor melewati tepi layar, keyboard langsung mengikuti kursor. Masing-masing Mac tetap menjalankan aplikasi dan menggambar layarnya sendiri.

## Keputusan yang perlu ditinjau

| Kebutuhan pengguna | Usulan untuk versi pertama |
| --- | --- |
| Satu aplikasi, mudah dipasang | Satu `MouseLane.app` dari satu DMG. Salin ke Applications di masing-masing Mac. Pengguna memilih peran saat membuka aplikasi. |
| Sangat ringan | Aplikasi menu bar berbasis Swift dan AppKit, tanpa layanan latar terpisah, runtime tambahan, atau server eksternal. Ukur CPU, memori, dan ukuran rilis per Mac. |
| Hanya untuk Mac | Usulan awal macOS 13 atau lebih baru, Apple silicon dan Intel dalam satu aplikasi Universal. |
| Kedua Mac ada di jaringan yang sama | Temukan pasangan otomatis melalui Bonjour lewat Wi-Fi atau Ethernet. Tidak perlu IP manual, internet, atau akun. |
| Posisi seperti pengaturan Displays | Letakkan B di kiri, kanan, atas, atau bawah A. Kursor melintasi tepi yang berhadapan secara otomatis dan dapat langsung kembali. |
| Keyboard mengikuti kursor | Pindahkan tujuan mouse dan keyboard bersamaan. Ketikan dan pintasan langsung berlaku di aplikasi aktif pada Mac tujuan. |
| Latensi serendah mungkin | Teruskan input tanpa waktu tunggu tambahan. Ukur gerak, klik, dan ketikan secara terpisah terhadap perangkat yang dipasang langsung di Mac tujuan. |

Empat posisi dan perpindahan otomatis kedua perangkat adalah kebutuhan versi pertama. Batas versi macOS, pilihan teknologi, dan ambang performa merupakan usulan. Belum ada hasil pengukuran. Kualitas jaringan, sistem operasi, perangkat input, dan layar ikut memengaruhi jeda.

## Pemakaian sehari-hari

**Mac A** memiliki mouse dan keyboard yang dibagikan. Keyboard bawaan MacBook A maupun keyboard eksternal bisa digunakan. **Mac B** menerima input dari A selama kursor bersama berada di B. Peran bisa ditukar dengan mengakhiri sesi dan memilih peran lagi.

1. Di B, pilih **Terima mouse dan keyboard**. Di A, pilih **Bagikan mouse dan keyboard**. Aplikasi menjelaskan izin yang dibutuhkan oleh tiap peran.
2. Di A, pilih nama B. Di pengaturan **Posisi Mac B**, letakkan B di **Kiri**, **Kanan**, **Atas**, atau **Bawah** A. Mulai dari kanan jika belum ada pilihan tersimpan.
3. Konfirmasi di kedua layar menyebutkan nama pasangan, arah kendali, serta akses ke mouse dan keyboard. Tekan **Kode cocok** pada masing-masing Mac hanya jika enam angkanya sama dan akses tersebut diinginkan. Jika berbeda, pilih **Tolak**. Tiap sesi menggunakan kode baru.
4. Gerakkan kursor melewati tepi yang dipilih. Jika B di atas, keluar lewat tepi atas A untuk langsung mengetik di B. Lewati tepi bawah B untuk kembali mengetik di A.
5. Pilih **Putuskan** dari menu bar atau tekan **Control–Option–G** pada salah satu Mac untuk mengakhiri sesi. Mouse dan keyboard A kembali bisa dipakai secara lokal.

Jika B tidak muncul setelah 10 detik, tampilkan cara memeriksa peran B, izin jaringan lokal, dan apakah jaringan tamu mengisolasi perangkat. Tetap tampilkan **Coba lagi** dan **Batal**. Dua Mac pada nama Wi-Fi yang sama belum tentu dapat saling menjangkau.

## Posisi dan perpindahan

![Empat posisi Mac B terhadap Mac A](../../brand/Placement.svg)

Di pratinjau, A tetap di tengah. Pengguna dapat menyeret gambar B ke salah satu dari empat sisi atau memilih sisi memakai kontrol berlabel yang dapat diakses dari keyboard. Pratinjau mengikuti pilihan dan memperlihatkan tepi yang tersambung. Jendela, desktop, dan proses setiap Mac tetap terpisah.

| Posisi B | Keluar dari A | Masuk ke B | Koordinat yang dipertahankan |
| --- | --- | --- | --- |
| Kiri | Kiri | Kanan | Proporsi tinggi (y) |
| Kanan | Kanan | Kiri | Proporsi tinggi (y) |
| Atas | Atas | Bawah | Proporsi lebar (x) |
| Bawah | Bawah | Atas | Proporsi lebar (x) |

Rute balik menggunakan aturan yang sama dengan arah berlawanan. Gunakan satuan point dan koordinat Core Graphics dengan asal di kiri atas layar utama. Saat kursor masih di A, posisi bisa diganti dari menu tanpa memasangkan ulang. Saat kursor di B, kembali dulu ke A agar perubahan sisi tidak memutus drag.

## Keyboard mengikuti kursor

Mouse dan keyboard selalu punya satu tujuan. Menyeberang tidak mengaktifkan jendela di bawah kursor. Jika dokumen sudah aktif di B, pengguna bisa langsung mengetik dan menekan ⌘S di sana. Untuk memilih jendela lain, klik seperti biasa. Kembali ke A melanjutkan pekerjaan di aplikasi aktif A.

| Saat pengguna melakukan ini | Perilaku yang diharapkan |
| --- | --- |
| Mengetik segera setelah melintasi tepi | Tombol pertama masuk tepat sekali ke Mac tujuan, tanpa klik atau konfirmasi tambahan. |
| Menahan Shift, Command, Option, Control, tombol biasa, atau tombol mouse saat mencapai batas | Kursor dan keyboard tetap pada Mac semula sampai semua tombol dilepas. Lanjutkan gerakan keluar untuk menyeberang. Melepas tombol saja tidak memindahkan kursor. |
| Mengetik sambil menggerakkan mouse di B | Urutan tekan, pengulangan, lepas, dan klik dipertahankan. Shift-klik di B hanya memengaruhi B. |
| Menyalin dan menempel dengan ⌘C dan ⌘V di B | Keduanya memakai clipboard B. Isi clipboard tidak ikut menyeberang. |
| Menekan Control–Option–G | Mac tempat pintasan ditekan mengakhiri sesi secara lokal. Aplikasi di B tidak menjalankan pintasan itu. |

Gunakan tata letak keyboard dan sumber input yang aktif di Mac tujuan. Tombol fisik yang sama bisa menghasilkan karakter berbeda bila tata letak A dan B berbeda. Untuk versi pertama, uji huruf, angka, tanda baca, navigasi, tombol yang ditahan, serta pintasan aplikasi. Tombol media, kontrol kecerahan, Touch ID, dan pintasan khusus yang ditangani macOS tidak dijanjikan ikut berpindah.

## Batas versi pertama

- Satu pengirim dan satu penerima per sesi, dengan satu layar aktif per Mac sebagai konfigurasi uji utama. Jika ada beberapa layar, tepi bersama antarlayar lokal tetap milik macOS. Nonaktifkan perpindahan pada sisi yang terhalang dan jelaskan alasannya. Gunakan layar utama pada masing-masing Mac.
- Dukung gerak, klik kiri, kanan, tengah, klik ganda, drag di dalam satu Mac, serta scroll vertikal dan horizontal. Kursor dan klik trackpad biasa mengikuti jalur yang sama jika macOS menerbitkannya sebagai peristiwa mouse.
- Tidak ada berbagi clipboard, file, audio, rekaman layar, gestur multisentuh, atau akses lewat internet. Layar masuk, layar terkunci, dan input yang dilindungi macOS berada di luar cakupan.
- Tidak ada koneksi otomatis setelah aplikasi dimulai ulang, layar terkunci, atau jaringan putus. Simpan hanya pilihan sisi. Setiap sesi memerlukan persetujuan baru.

## Perilaku yang bisa diuji

| ID | Kejadian | Hasil yang diharapkan |
| --- | --- | --- |
| G1 | Aplikasi dibuka atau pengguna belum memilih peran | Menu bar tersedia. Jaringan tetap diam. Mouse dan keyboard tetap lokal. |
| G2 | B siap menerima dan A mencari | A menampilkan B. Pilihan diidentifikasi dengan endpoint Bonjour, sehingga nama kembar tidak membuat aplikasi memilih otomatis. B menolak koneksi kedua selama sesi berlangsung. |
| G3 | Hanya satu Mac menyetujui, kode ditolak, atau waktu habis | Tidak ada input yang diteruskan. Penolakan atau 90 detik tanpa kedua persetujuan menutup sesi dan membuang kunci. |
| G4 | Gerakan pertama yang melintasi tepi aktif | Proses perpindahan pada kejadian itu juga, tanpa timer, pintasan, klik, atau dorongan tambahan. Pertahankan tujuan saat ini jika gerakan berhenti tepat di batas, sejajar tepi, mengarah ke dalam, atau ada tombol mouse atau keyboard ditekan. Sisakan 24 pt di kedua ujung tepi untuk sudut aktif macOS. |
| G5 | Peralihan antarukuran layar | Ikuti sumbu pada tabel posisi. Gunakan sisa gerak yang melewati tepi untuk posisi masuk, minimal 1 pt ke dalam. Batasi ke layar tujuan dan abaikan gerak sintetis dari penempatan ulang agar kursor tidak berbalik sendiri. |
| G6 | B sedang dikendalikan | Satu tindakan hanya berdampak pada B. Pertahankan jumlah klik, tombol yang sedang ditekan, arah dan satuan scroll. Saat drag, tunggu tombol dilepas sebelum bisa melintasi tepi. |
| G7 | Izin ditolak, pintasan tidak tersedia, atau pemasangan filter input gagal | Tampilkan langkah pemulihan. Pertahankan kontrol lokal. Jangan memulai sesi yang tidak punya jalur keluar. |
| G8 | Putus koneksi, salah satu aplikasi ditutup, sesi dikunci, Mac tertidur, izin dicabut, atau susunan layar berubah | Akhiri sesi segera saat terdeteksi. Kembalikan kursor A dan lepaskan semua tombol virtual milik sesi di B, termasuk saat drag atau pengulangan tombol. Buang peristiwa tertunda. |
| G9 | Koneksi macet tanpa pemberitahuan | Masing-masing Mac memulihkan kontrolnya sendiri paling lambat 2,5 detik setelah respons terakhir. Tidak perlu menerima pesan penutup dari pasangannya. |
| G10 | Ketikan pertama setelah masuk ke B atau kembali ke A | Mouse dan keyboard berpindah bersamaan pada keempat sisi. Hanya aplikasi aktif pada Mac tujuan yang menerima ketikan. Selama kursor di A, tidak ada pesan keyboard yang dikirim. |
| G11 | Pintasan, pengulangan tombol, atau perpindahan saat tombol ditahan | Selesaikan pasangan tekan dan lepas pada Mac yang sama. Jangan gandakan pengulangan. Control–Option–G tetap lokal dan melepaskan semua tombol virtual. |
| G12 | Input dilindungi, izin hilang, atau pesan input di luar kendali B | Tolak penerusan, hentikan sesi saat perlindungan atau kegagalan terdeteksi, lalu pulihkan kedua perangkat. Jangan teruskan input setelah sesi selesai atau simpan riwayat ketikan. |

```mermaid
stateDiagram-v2
    [*] --> Lokal
    Lokal --> Pencarian: Pilih peran
    Pencarian --> Verifikasi: Pilih pasangan
    Verifikasi --> Siap: Kedua Mac setuju
    Siap --> KendaliB: Lewati tepi A
    KendaliB --> Siap: Kembali lewat tepi B
    Pencarian --> Lokal: Batal
    Verifikasi --> Lokal: Tolak atau kedaluwarsa
    Siap --> Lokal: Putus atau gangguan
    KendaliB --> Lokal: Putus atau gangguan
```

**Siap** berarti koneksi sudah aktif dan kedua perangkat masih di A. **KendaliB** adalah satu-satunya keadaan yang mengizinkan input dari A diterapkan di B. Saat kembali dari B ke A, pengguna bisa berpindah lagi tanpa mencocokkan kode selama sesi yang sama.

## Desain teknis yang diusulkan

**Aplikasi.** Swift, AppKit, dan sebuah `NSStatusItem`. Menu menampilkan Mac yang aktif, **Posisi Mac B**, **Putuskan**, dan **Keluar**. Gunakan [ikon MouseLane](../../brand/README.md) sesuai status koneksi. Jendela kecil menampilkan satu keputusan per tahap. Gunakan bahasa Indonesia, kontrol dan tipografi sistem, serta tampilan terang atau gelap yang mengikuti macOS. Tampilkan peran dan status dengan teks agar tetap jelas tanpa membedakan warna. Hindari animasi berulang dan pembaruan antarmuka untuk setiap gerakan mouse.

**Izin.** Jelaskan fungsi Accessibility sebelum pengguna mengizinkannya. Minta akses jaringan lokal setelah pengguna memilih peran. Deklarasikan `NSLocalNetworkUsageDescription` dan `NSBonjourServices`. Periksa kebutuhan [Input Monitoring](https://support.apple.com/id-id/guide/mac-help/mchl4cedafb6/mac) di pengirim dan jelaskan akses ke mouse serta keyboard sebelum memintanya. Hormati [Secure Event Input](https://developer.apple.com/library/archive/technotes/tn2150/_index.html) di kedua Mac. Jangan mencoba melewatinya atau menganggap semua kolom sandi dapat dikenali. Jangan meminta izin perekaman layar. Lihat [panduan izin jaringan Apple](https://developer.apple.com/documentation/technotes/tn3179-understanding-local-network-privacy) dan [dokumentasi CGEvent](https://developer.apple.com/documentation/coregraphics/cgevent).

**Penemuan.** Penerima mengumumkan layanan `_mouselane._tcp` pada domain `local.`. Pengirim memakai `NWBrowser`. Batasi `NWListener` ke tautan lokal dengan [acceptLocalOnly](https://developer.apple.com/documentation/network/nwparameters/acceptlocalonly). Tutup pencarian saat pasangan dipilih. Berhenti mengumumkan perangkat ketika sesi dimulai. Gunakan nama perangkat untuk pemilihan dan kode untuk memverifikasi pasangan.

**Sesi.** Pakai satu koneksi TCP persisten melalui Network.framework. Aktifkan [`noDelay`](https://developer.apple.com/documentation/network/nwprotocoltcp/options/nodelay) untuk menonaktifkan algoritme Nagle. TCP tetap bisa menunda data ketika paket hilang. Bandingkan perilaku ini pada LAN stabil dan Wi-Fi padat sebelum memutuskan perlu tidaknya jalur gerak terpisah.

**Jalur input.** Siapkan koneksi, kunci, dimensi layar, dan pemetaan koordinat sebelum kursor menyeberang. Tangani kejadian mouse dan keyboard tanpa menunggu utas antarmuka. Kirim setiap tombol dan gerakan pertama segera tanpa menunggu timer, gambar berikutnya, atau konfirmasi jaringan per kejadian. Jangan jalankan operasi jaringan yang memblokir, penulisan log, atau pemindaian layar di callback input. Saat B menerima beberapa posisi sekaligus, terapkan posisi terakhir dari setiap rangkaian gerak berurutan sebelum memproses klik, tombol keyboard, atau scroll berikutnya. Jangan putar ulang posisi lama satu per satu.

**Persetujuan dan privasi.** Prototipe akan memakai [CryptoKit](https://developer.apple.com/documentation/cryptokit/sharedsecret) dengan pasangan kunci X25519 baru per sesi. Kedua pihak lebih dulu bertukar komitmen SHA-256 yang mengikat versi protokol berbagi mouse dan keyboard, peran, dan kunci publik, kemudian membuka dan memverifikasinya. Gunakan HKDF-SHA256 dengan konteks sesi untuk memisahkan kunci per arah dan kode pembanding. Bandingkan enam angka yang diturunkan secara lokal pada masing-masing perangkat. Jangan memakai kode sebagai kunci enkripsi atau mengirimkannya sebagai persetujuan.

Enkripsi dan autentikasi setiap pesan setelah pertukaran kunci, termasuk persetujuan, dengan AES-GCM. Tiap arah memakai penghitung urutannya sendiri sebagai nonce unik per kunci. Tolak versi yang tak dikenali, pesan rusak, pengulangan pesan, dan input sebelum kedua pihak setuju. Batasi sesi ke satu pasangan dan hapus kunci dari status aplikasi saat berhenti. Jangan simpan riwayat input, kode, atau kunci ke berkas log. Tinjau protokol sebelum mengaktifkan kendali nyata. Keberadaan enkripsi saja tidak membuktikan keamanan pemasangan.

**Peristiwa mouse.** Setelah kedua pihak setuju, proses kejadian melalui [filter CGEvent](https://developer.apple.com/documentation/coregraphics/cgeventtapoptions/defaulttap) di A. Di B, terapkan kejadian tersebut dengan [CGEvent.post](https://developer.apple.com/documentation/coregraphics/cgevent/post%28tap%3A%29). Pengirim menghitung koordinat absolut di layar B dalam satuan point. Saat B aktif, sembunyikan kursor A dan pastikan A tidak ikut menerima klik. Tampilkan kembali saat A mengambil alih, termasuk jika macOS menonaktifkan filter.

**Keyboard.** Kirim [kode tombol virtual](https://developer.apple.com/documentation/coregraphics/cgkeycode), status tekan atau lepas, modifier, dan [penanda pengulangan](https://developer.apple.com/documentation/coregraphics/cgeventfield/keyboardeventautorepeat) hanya dalam keadaan **KendaliB**. Jangan membaca teks aplikasi atau clipboard. Saat di A, teruskan kejadian secara lokal. Pertahankan hanya status sementara tombol yang masih ditekan untuk mencegah perpindahan di tengah pintasan. Hindari mencatat kode tombol, isi pesan, dan urutan ketikan dalam log atau diagnostik.

Gunakan satu urutan pesan untuk kedua perangkat. Tempatkan `enter` sebelum input pertama di B, lalu `leave` setelah input terakhir. Tolak pesan yang salah arah atau di luar rentang itu. Lepaskan tombol virtual milik sesi saat berhenti dan buang sisa antrean tanpa memutar ulang input di A. Keyboard fisik B tetap milik B.

**Aliran data.** Untuk prototipe, gunakan rekaman terenkripsi 32 byte di atas TCP, di luar header jaringan. Empat bilangan 32 bit dalam urutan byte jaringan membawa jenis pesan dan tiga nilai. Tag autentikasi berukuran 16 byte. Penerima mengumpulkan potongan data hingga satu rekaman lengkap dan memproses beberapa rekaman yang datang bersamaan.

| Pesan | Data | Aturan |
| --- | --- | --- |
| `approve` | Dimensi layar dan peran | Tepat satu per pihak. Validasi sebelum membuka jalur input. |
| `enter`, `move`, `leave` | Posisi absolut jika relevan | Selama satu pengiriman berjalan, gantikan hanya rentetan `move` berturut-turut dengan posisi terbaru. |
| `down`, `up` | Tombol dan jumlah klik | Terapkan di posisi terakhir. Dilarang mengurutkan ulang atau menggabungkannya. |
| `keyDown`, `keyUp`, `modifier` | Kode tombol, status modifier, dan penanda pengulangan atau tekan | Teruskan sesuai urutan. Jangan gabungkan tombol, gerak di kedua sisi suatu tombol, atau pengulangan. |
| `lines`, `pixels` | Delta vertikal dan horizontal bertanda | Pertahankan satuan dan arah. |
| `ping`, `pong` | Nomor permintaan | Kirim tiap 500 ms selama sesi aktif. Hanya balasan yang cocok memperbarui waktu respons terakhir. |

Batasi antrean aplikasi ke 64 pesan tertunda. Bila penuh setelah penggabungan gerak, akhiri sesi secara aman. Hentikan juga sesi jika tidak ada balasan sah selama 2 detik. Matikan timer saat tidak tersambung. Jalur pemulihan harus aman dipanggil berkali-kali.

## Anggaran performa dan pembuktian

Semua nilai berikut adalah **target awal per Mac**. Ukur pada build Release dengan jendela pengaturan tertutup. Catat model Mac, macOS, refresh rate, jenis mouse dan keyboard, frekuensi pelaporan, jaringan, dan versi build. Laporkan masing-masing Mac secara terpisah.

| ID | Metrik | Target dan cara ukur |
| --- | --- | --- |
| P1 | Ukuran terpasang | `MouseLane.app` Universal ≤ 10 MiB tanpa simbol debug. Ukur ukuran bundle setelah ditandatangani. |
| P2 | Memori | Physical footprint ≤ 50 MiB setelah 5 menit terhubung tanpa aktivitas. Catat juga puncak selama pemakaian. |
| P3 | CPU | Rata-rata ≤ 0,5% dari satu inti saat terhubung tanpa gerak selama 5 menit dan ≤ 5% saat bergerak 60 detik pada 125 Hz. Ulangi pada 1.000 Hz sebagai uji beban. |
| P4 | Tambahan jeda yang terlihat | Dibanding perangkat lokal, selisih p95 ≤ 1/120 detik (≈ 8,3 ms) dan selisih p99 ≤ 1/60 detik (≈ 16,7 ms). Nilai gerak, klik, dan ketikan secara terpisah. |
| P5 | Ketepatan | Selama 100 kali perpindahan bolak-balik per sisi serta masing-masing 1.000 pasang tekan/lepas untuk mouse dan keyboard, tidak ada klik atau ketikan hilang, rangkap, salah tujuan, atau tombol tertahan. |
| P6 | Pemulihan | Ulangi pemutusan saat drag dan saat menahan modifier, masing-masing 10 kali. Kedua Mac pulih tanpa bantuan dalam ≤ 2,5 detik pada setiap percobaan. |
| P7 | Gerak tersendat | Selama 10 menit gerak kontinu di B, proporsi frame tanpa perubahan posisi boleh naik paling banyak 0,1 poin persentase dibanding mouse lokal. Tidak boleh ada jeda lebih dari 3 interval refresh layar B, yaitu 50 ms pada 60 Hz atau 25 ms pada 120 Hz. |
| P8 | Menyeberang layar | Untuk tiap sisi dan arah, p95 sela perpindahan ≤ satu interval refresh layar yang lebih lambat ditambah 1/120 detik. Targetnya 25 ms jika layar yang lebih lambat berjalan pada 60 Hz. |

### Pengukuran pada dua Mac

Uji Ethernet dan Wi-Fi stabil secara terpisah. Untuk pengujian acuan, gunakan p95 RTT jaringan ≤ 5 ms. Lakukan juga uji saat Wi-Fi padat dan laporkan hasilnya dalam kelompok tersendiri. RTT mengukur waktu pulang-pergi jaringan. Angka itu tidak mencakup pembacaan mouse dan penyegaran layar.

1. **Gerak, klik, dan ketikan (P4).** Rekam perangkat input dan layar B bersama dengan kamera eksternal minimal 240 fps. Gunakan layar, mouse, keyboard, refresh rate, dan laju pelaporan yang sama. Ukur awal gerak fisik hingga perubahan posisi pertama. Untuk klik dan ketikan uji, gunakan indikator visual yang identik di B dan ukur dari penekanan fisik hingga indikator berubah.
2. **Sebaran hasil.** Ambil minimal 1.000 sampel tiap jenis tindakan untuk setiap kondisi menggunakan data uji tanpa informasi pribadi, termasuk pembanding langsung di B. Hitung p50, p95, p99, dan maksimum. Kurangi p95 langsung dari p95 melalui A, lalu ulangi untuk p99. Selisih ini membandingkan dua distribusi. Gerakan individual bisa memiliki jeda lebih besar. Bandingkan nilai sebelum pembulatan. Pada 240 fps, satu frame pengukuran sekitar 4,17 ms. Ulangi dengan kamera yang lebih cepat jika hasil dekat batas.
3. **Gerak kontinu (P7).** Gerakkan mouse dengan lintasan berulang di dalam layar, cukup cepat untuk menghasilkan perubahan posisi setiap refresh. Gunakan laju refresh tetap. Hitung berapa kali posisi kursor tidak berubah dari satu refresh layar ke refresh berikutnya selama mouse terus bergerak. Bagi dengan jumlah interval refresh layar yang diamati. Gunakan frame layar, bukan frame kamera. Bandingkan dengan percobaan lokal pada lintasan dan laju yang sama. Laporkan juga jeda terburuk. Dengan dua ukuran ini, jeda pendek yang sering berulang ikut terdeteksi.
4. **Tepi layar (P8).** Rekam kedua layar sekaligus. Hitung dari perubahan posisi terakhir di layar asal sampai perubahan pertama di tujuan. Pakai 100 perjalanan bolak-balik per sisi dari P5. Laporkan p95 dan maksimum secara terpisah untuk perjalanan pergi dan kembali. Ulangi setelah mouse diam selama 60 detik dan catat jeda gerakan pertama secara terpisah.

Jika salah satu target acuan gagal, catat titik lambat dan ulangi pengujian setelah diperbaiki. Jangan menghapus sampel terburuk atau mencampur hasil antarkoneksi. Uji satu Mac atau simulasi saja belum cukup untuk menyatakan P4–P8 terpenuhi.

## Kriteria rilis

Versi pertama siap dibagikan jika G1–G12 dan P1–P8 terverifikasi, persetujuan dan pemulihan ditinjau, serta pemasangan dari DMG diuji pada dua Mac. Jalankan uji tanpa internet dan tanpa alat pengembang terpasang di Mac penerima. Catat secara terpisah model atau versi macOS yang belum diuji.

Paket lokal untuk pengembangan diberi label **uji internal**. Distribusi langsung yang mudah dibuka pengguna direncanakan memakai Developer ID Application, Hardened Runtime, dan notarisasi Apple. Ikuti [panduan distribusi Apple](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution/). Sertifikat dan akses notarisasi perlu tersedia pada tahap rilis. Pengguna tidak diminta mematikan Gatekeeper.
