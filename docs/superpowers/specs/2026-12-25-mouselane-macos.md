# MouseLane untuk macOS

**Draf spesifikasi v0.2 · 25 Desember 2026 · Belum diimplementasikan**

Seseorang yang bekerja dengan dua Mac ingin memakai satu mouse tanpa berganti perangkat secara manual. Setiap Mac tetap menjalankan aplikasi dan menggambar layarnya sendiri. MouseLane hanya meneruskan tindakan mouse saat kursor berada di Mac kedua.

## Keputusan yang perlu ditinjau

| Kebutuhan pengguna | Usulan untuk versi pertama |
| --- | --- |
| Satu aplikasi, mudah dipasang | Satu `MouseLane.app` dari satu DMG. Salin ke Applications di masing-masing Mac. Pengguna memilih peran saat membuka aplikasi. |
| Sangat ringan | Aplikasi menu bar berbasis Swift dan AppKit, tanpa layanan latar terpisah, runtime tambahan, atau server eksternal. Ukur CPU, memori, dan ukuran rilis per Mac. |
| Hanya untuk Mac | Usulan awal macOS 13 atau lebih baru, Apple silicon dan Intel dalam satu aplikasi Universal. |
| Kedua Mac ada di jaringan yang sama | Temukan pasangan otomatis melalui Bonjour lewat Wi-Fi atau Ethernet. Tidak perlu IP manual, internet, atau akun. |
| Posisi seperti pengaturan Displays | Letakkan B di kiri, kanan, atas, atau bawah A. Kursor melintasi tepi yang berhadapan secara otomatis dan dapat langsung kembali. |
| Latensi serendah mungkin | Kirim gerak tanpa waktu tunggu tambahan. Ukur kelancaran gerak, klik, dan perpindahan tepi dengan pembanding mouse yang dipasang langsung di Mac tujuan. |

Empat posisi dan perpindahan otomatis adalah kebutuhan versi pertama. Batas versi macOS, pilihan teknologi, dan ambang performa merupakan usulan. Belum ada hasil pengukuran. Kualitas jaringan, sistem operasi, mouse, dan layar ikut memengaruhi jeda.

## Pemakaian sehari-hari

**Mac A** terhubung ke mouse fisik. **Mac B** akan menerima gerakan. Peran bisa ditukar dengan mengakhiri sesi dan memilih peran lagi.

1. Di B, pilih **Terima mouse**. Di A, pilih **Bagikan mouse**. Aplikasi menjelaskan izin yang dibutuhkan oleh tiap peran.
2. Di A, pilih nama B. Di pengaturan **Posisi Mac B**, letakkan B di **Kiri**, **Kanan**, **Atas**, atau **Bawah** A. Mulai dari kanan jika belum ada pilihan tersimpan.
3. Lihat kode enam angka di kedua layar. Tekan **Kode cocok** pada masing-masing Mac hanya jika angkanya sama. Jika berbeda, pilih **Tolak**. Tiap sesi baru menggunakan kode baru.
4. Gerakkan kursor melewati tepi yang dipilih. Misalnya jika B di atas, keluar lewat tepi atas A dan masuk lewat bawah B. Lewati tepi bawah B untuk kembali ke A.
5. Pilih **Putuskan** dari menu bar atau tekan **Control–Option–G** pada salah satu Mac untuk mengakhiri sesi. Kursor A kembali bisa dipakai secara lokal.

Jika B tidak muncul setelah 10 detik, tampilkan cara memeriksa peran B, izin jaringan lokal, dan apakah jaringan tamu mengisolasi perangkat. Tetap tampilkan **Coba lagi** dan **Batal**. Dua Mac pada nama Wi-Fi yang sama belum tentu dapat saling menjangkau.

## Posisi dan perpindahan

![Empat posisi Mac B terhadap Mac A](../../brand/Placement.svg)

Di pratinjau, A tetap di tengah. Pengguna dapat menyeret gambar B ke salah satu dari empat sisi atau memilih sisi memakai kontrol berlabel yang dapat diakses dari keyboard. Pratinjau mengikuti pilihan dan memperlihatkan tepi yang tersambung. Geser hanya kursor antarperangkat. Jendela, desktop, dan proses setiap Mac tetap terpisah.

| Posisi B | Keluar dari A | Masuk ke B | Koordinat yang dipertahankan |
| --- | --- | --- | --- |
| Kiri | Kiri | Kanan | Proporsi tinggi (y) |
| Kanan | Kanan | Kiri | Proporsi tinggi (y) |
| Atas | Atas | Bawah | Proporsi lebar (x) |
| Bawah | Bawah | Atas | Proporsi lebar (x) |

Rute balik menggunakan aturan yang sama dengan arah berlawanan. Gunakan satuan point dan koordinat Core Graphics dengan asal di kiri atas layar utama. Saat kursor masih di A, posisi bisa diganti dari menu tanpa memasangkan ulang. Saat kursor di B, kembali dulu ke A agar perubahan sisi tidak memutus drag.

## Batas versi pertama

- Satu pengirim dan satu penerima per sesi, dengan satu layar aktif per Mac sebagai konfigurasi uji utama. Jika ada beberapa layar, tepi bersama antarlayar lokal tetap milik macOS. Nonaktifkan perpindahan pada sisi yang terhalang dan jelaskan alasannya. Gunakan layar utama pada masing-masing Mac.
- Dukung gerak, klik kiri, kanan, tengah, klik ganda, drag di dalam satu Mac, serta scroll vertikal dan horizontal. Kursor dan klik trackpad biasa mengikuti jalur yang sama jika macOS menerbitkannya sebagai peristiwa mouse.
- Tidak ada berbagi keyboard, clipboard, file, audio, rekaman layar, gestur multisentuh, atau akses lewat internet. Pintasan darurat diproses lokal.
- Tidak ada koneksi otomatis setelah aplikasi dimulai ulang, layar terkunci, atau jaringan putus. Simpan hanya pilihan sisi. Setiap sesi memerlukan persetujuan baru.

## Perilaku yang bisa diuji

| ID | Kejadian | Hasil yang diharapkan |
| --- | --- | --- |
| G1 | Aplikasi dibuka atau pengguna belum memilih peran | Menu bar tersedia. Jaringan tetap diam dan mouse tetap berfungsi lokal. |
| G2 | B siap menerima dan A mencari | A menampilkan B. Pilihan diidentifikasi dengan endpoint Bonjour, sehingga nama kembar tidak membuat aplikasi memilih otomatis. B menolak koneksi kedua selama sesi berlangsung. |
| G3 | Hanya satu Mac menyetujui, kode ditolak, atau waktu habis | Tidak ada input yang diteruskan. Penolakan atau 90 detik tanpa kedua persetujuan menutup sesi dan membuang kunci. |
| G4 | Gerakan pertama yang melintasi tepi aktif | Proses perpindahan pada kejadian itu juga, tanpa timer, pintasan, klik, atau dorongan tambahan. Tetap lokal jika gerakan berhenti tepat di batas, sejajar tepi, mengarah ke dalam, atau ada tombol ditekan. Sisakan 24 pt di kedua ujung tepi untuk sudut aktif macOS. |
| G5 | Peralihan antarukuran layar | Ikuti sumbu pada tabel posisi. Gunakan sisa gerak yang melewati tepi untuk posisi masuk, minimal 1 pt ke dalam. Batasi ke layar tujuan dan abaikan gerak sintetis dari penempatan ulang agar kursor tidak berbalik sendiri. |
| G6 | B sedang dikendalikan | Satu tindakan hanya berdampak pada B. Pertahankan jumlah klik, tombol yang sedang ditekan, arah dan satuan scroll. Saat drag, tunggu tombol dilepas sebelum bisa melintasi tepi. |
| G7 | Izin ditolak, pintasan tidak tersedia, atau pemasangan filter input gagal | Tampilkan langkah pemulihan. Pertahankan kontrol lokal. Jangan memulai sesi yang tidak punya jalur keluar. |
| G8 | Putus koneksi, salah satu aplikasi ditutup, sesi dikunci, Mac tertidur, izin dicabut, atau susunan layar berubah | Akhiri sesi segera saat terdeteksi. Kembalikan kursor A dan lepaskan tombol virtual di B, termasuk ketika sedang drag. Buang peristiwa tertunda. |
| G9 | Koneksi macet tanpa pemberitahuan | Masing-masing Mac memulihkan kontrolnya sendiri paling lambat 2,5 detik setelah respons terakhir. Tidak perlu menerima pesan penutup dari pasangannya. |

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

**Siap** berarti koneksi sudah aktif dan kursor masih di A. Saat kembali dari B ke A, pengguna bisa berpindah lagi tanpa mencocokkan kode selama sesi yang sama.

## Desain teknis yang diusulkan

**Aplikasi.** Swift, AppKit, dan sebuah `NSStatusItem`. Menu menampilkan Mac yang aktif, **Posisi Mac B**, **Putuskan**, dan **Keluar**. Gunakan [ikon MouseLane](../../brand/README.md) sesuai status koneksi. Jendela kecil menampilkan satu keputusan per tahap. Gunakan bahasa Indonesia, kontrol dan tipografi sistem, serta tampilan terang atau gelap yang mengikuti macOS. Tampilkan peran dan status dengan teks agar tetap jelas tanpa membedakan warna. Hindari animasi berulang dan pembaruan antarmuka untuk setiap gerakan mouse.

**Izin.** Jelaskan fungsi Accessibility sebelum pengguna mengizinkannya. Minta akses jaringan lokal setelah pengguna memilih peran. Deklarasikan `NSLocalNetworkUsageDescription` dan `NSBonjourServices`. Uji apakah konfigurasi pengirim membutuhkan Input Monitoring pada setiap versi macOS yang didukung. Jangan meminta izin perekaman layar. Lihat [panduan izin jaringan Apple](https://developer.apple.com/documentation/technotes/tn3179-understanding-local-network-privacy) dan [dokumentasi CGEvent](https://developer.apple.com/documentation/coregraphics/cgevent).

**Penemuan.** Penerima mengumumkan layanan `_mouselane._tcp` pada domain `local.`. Pengirim memakai `NWBrowser`. Batasi `NWListener` ke tautan lokal dengan [acceptLocalOnly](https://developer.apple.com/documentation/network/nwparameters/acceptlocalonly). Tutup pencarian saat pasangan dipilih. Berhenti mengumumkan perangkat ketika sesi dimulai. Gunakan nama perangkat untuk pemilihan dan kode untuk memverifikasi pasangan.

**Sesi.** Pakai satu koneksi TCP persisten melalui Network.framework. Aktifkan [`noDelay`](https://developer.apple.com/documentation/network/nwprotocoltcp/options/nodelay) untuk menonaktifkan algoritme Nagle. TCP tetap bisa menunda data ketika paket hilang. Bandingkan perilaku ini pada LAN stabil dan Wi-Fi padat sebelum memutuskan perlu tidaknya jalur gerak terpisah.

**Jalur input.** Siapkan koneksi, kunci, dimensi layar, dan pemetaan koordinat sebelum kursor menyeberang. Tangani kejadian mouse tanpa menunggu utas antarmuka. Kirim gerakan pertama segera tanpa menunggu timer, gambar berikutnya, atau konfirmasi jaringan per gerakan. Jangan jalankan operasi jaringan yang memblokir, penulisan log, atau pemindaian layar di callback mouse. Saat B menerima beberapa posisi sekaligus, terapkan posisi terakhir dari setiap rangkaian gerak berurutan sebelum memproses klik atau scroll berikutnya. Jangan putar ulang posisi lama satu per satu.

**Persetujuan dan privasi.** Prototipe akan memakai [CryptoKit](https://developer.apple.com/documentation/cryptokit/sharedsecret) dengan pasangan kunci X25519 baru per sesi. Kedua pihak lebih dulu bertukar komitmen SHA-256 yang mengikat versi, peran, dan kunci publik, kemudian membuka dan memverifikasinya. Gunakan HKDF-SHA256 dengan konteks sesi untuk memisahkan kunci per arah dan kode pembanding. Bandingkan enam angka yang diturunkan secara lokal pada masing-masing perangkat. Jangan memakai kode sebagai kunci enkripsi atau mengirimkannya sebagai persetujuan.

Enkripsi dan autentikasi setiap pesan setelah pertukaran kunci, termasuk persetujuan, dengan AES-GCM. Tiap arah memakai penghitung urutannya sendiri sebagai nonce unik per kunci. Tolak versi yang tak dikenali, pesan rusak, pengulangan pesan, dan input sebelum kedua pihak setuju. Batasi sesi ke satu pasangan dan hapus kunci dari status aplikasi saat berhenti. Jangan simpan riwayat input, kode, atau kunci ke berkas log. Tinjau protokol sebelum mengaktifkan kendali nyata. Keberadaan enkripsi saja tidak membuktikan keamanan pemasangan.

**Peristiwa mouse.** Tangkap hanya kejadian mouse dengan [filter CGEvent](https://developer.apple.com/documentation/coregraphics/cgeventtapoptions/defaulttap) di A. Di B, terapkan kejadian tersebut dengan [CGEvent.post](https://developer.apple.com/documentation/coregraphics/cgevent/post%28tap%3A%29). Pengirim menghitung koordinat absolut di layar B dalam satuan point. Saat B aktif, sembunyikan kursor A dan pastikan A tidak ikut menerima klik. Tampilkan kembali saat A mengambil alih, termasuk jika macOS menonaktifkan filter.

**Aliran data.** Untuk prototipe, gunakan rekaman terenkripsi 32 byte di atas TCP, di luar header jaringan. Empat bilangan 32 bit dalam urutan byte jaringan membawa jenis pesan dan tiga nilai. Tag autentikasi berukuran 16 byte. Penerima mengumpulkan potongan data hingga satu rekaman lengkap dan memproses beberapa rekaman yang datang bersamaan.

| Pesan | Data | Aturan |
| --- | --- | --- |
| `approve` | Dimensi layar dan peran | Tepat satu per pihak. Validasi sebelum membuka jalur input. |
| `enter`, `move`, `leave` | Posisi absolut jika relevan | Selama satu pengiriman berjalan, gantikan hanya rentetan `move` berturut-turut dengan posisi terbaru. |
| `down`, `up` | Tombol dan jumlah klik | Terapkan di posisi terakhir. Dilarang mengurutkan ulang atau menggabungkannya. |
| `lines`, `pixels` | Delta vertikal dan horizontal bertanda | Pertahankan satuan dan arah. |
| `ping`, `pong` | Nomor permintaan | Kirim tiap 500 ms selama sesi aktif. Hanya balasan yang cocok memperbarui waktu respons terakhir. |

Batasi antrean aplikasi ke 64 pesan tertunda. Bila penuh setelah penggabungan gerak, akhiri sesi secara aman. Hentikan juga sesi jika tidak ada balasan sah selama 2 detik. Matikan timer saat tidak tersambung. Jalur pemulihan harus aman dipanggil berkali-kali.

## Anggaran performa dan pembuktian

Semua nilai berikut adalah **target awal per Mac**. Ukur pada build Release dengan jendela pengaturan tertutup. Catat model Mac, macOS, refresh rate, jenis mouse, frekuensi pelaporan, jaringan, dan versi build. Laporkan masing-masing Mac secara terpisah.

| ID | Metrik | Target dan cara ukur |
| --- | --- | --- |
| P1 | Ukuran terpasang | `MouseLane.app` Universal ≤ 10 MiB tanpa simbol debug. Ukur ukuran bundle setelah ditandatangani. |
| P2 | Memori | Physical footprint ≤ 50 MiB setelah 5 menit terhubung tanpa aktivitas. Catat juga puncak selama pemakaian. |
| P3 | CPU | Rata-rata ≤ 0,5% dari satu inti saat terhubung tanpa gerak selama 5 menit dan ≤ 5% saat bergerak 60 detik pada 125 Hz. Ulangi pada 1.000 Hz sebagai uji beban. |
| P4 | Tambahan jeda yang terlihat | Dibanding mouse lokal, selisih p95 ≤ 1/120 detik (≈ 8,3 ms) dan selisih p99 ≤ 1/60 detik (≈ 16,7 ms). Nilai gerak dan klik secara terpisah. |
| P5 | Ketepatan | Selama 100 kali perpindahan bolak-balik per sisi dan 1.000 pasang tekan/lepas, tidak ada klik hilang, rangkap, salah tujuan, atau tombol tertahan. |
| P6 | Pemulihan | Ulangi pemutusan saat drag 10 kali. Kedua Mac pulih tanpa bantuan dalam ≤ 2,5 detik pada setiap percobaan. |
| P7 | Gerak tersendat | Selama 10 menit gerak kontinu di B, proporsi frame tanpa perubahan posisi boleh naik paling banyak 0,1 poin persentase dibanding mouse lokal. Tidak boleh ada jeda lebih dari 3 interval refresh layar B, yaitu 50 ms pada 60 Hz atau 25 ms pada 120 Hz. |
| P8 | Menyeberang layar | Untuk tiap sisi dan arah, p95 sela perpindahan ≤ satu interval refresh layar yang lebih lambat ditambah 1/120 detik. Targetnya 25 ms jika layar yang lebih lambat berjalan pada 60 Hz. |

### Pengukuran pada dua Mac

Uji Ethernet dan Wi-Fi stabil secara terpisah. Untuk pengujian acuan, gunakan p95 RTT jaringan ≤ 5 ms. Lakukan juga uji saat Wi-Fi padat dan laporkan hasilnya dalam kelompok tersendiri. RTT mengukur waktu pulang-pergi jaringan. Angka itu tidak mencakup pembacaan mouse dan penyegaran layar.

1. **Gerak dan klik (P4).** Rekam mouse dan layar B bersama dengan kamera eksternal minimal 240 fps. Gunakan layar, mouse, refresh rate, dan laju pelaporan yang sama. Ukur awal gerak fisik hingga perubahan posisi pertama. Untuk klik, gunakan indikator visual yang identik di B dan ukur dari penekanan fisik hingga indikator berubah.
2. **Sebaran hasil.** Ambil minimal 1.000 sampel tiap jenis tindakan untuk setiap kondisi, termasuk pembanding langsung di B. Hitung p50, p95, p99, dan maksimum. Kurangi p95 langsung dari p95 melalui A, lalu ulangi untuk p99. Selisih ini membandingkan dua distribusi. Gerakan individual bisa memiliki jeda lebih besar. Bandingkan nilai sebelum pembulatan. Pada 240 fps, satu frame pengukuran sekitar 4,17 ms. Ulangi dengan kamera yang lebih cepat jika hasil dekat batas.
3. **Gerak kontinu (P7).** Gerakkan mouse dengan lintasan berulang di dalam layar, cukup cepat untuk menghasilkan perubahan posisi setiap refresh. Gunakan laju refresh tetap. Hitung berapa kali posisi kursor tidak berubah dari satu refresh layar ke refresh berikutnya selama mouse terus bergerak. Bagi dengan jumlah interval refresh layar yang diamati. Gunakan frame layar, bukan frame kamera. Bandingkan dengan percobaan lokal pada lintasan dan laju yang sama. Laporkan juga jeda terburuk. Dengan dua ukuran ini, jeda pendek yang sering berulang ikut terdeteksi.
4. **Tepi layar (P8).** Rekam kedua layar sekaligus. Hitung dari perubahan posisi terakhir di layar asal sampai perubahan pertama di tujuan. Pakai 100 perjalanan bolak-balik per sisi dari P5. Laporkan p95 dan maksimum secara terpisah untuk perjalanan pergi dan kembali. Ulangi setelah mouse diam selama 60 detik dan catat jeda gerakan pertama secara terpisah.

Jika salah satu target acuan gagal, catat titik lambat dan ulangi pengujian setelah diperbaiki. Jangan menghapus sampel terburuk atau mencampur hasil antarkoneksi. Uji satu Mac atau simulasi saja belum cukup untuk menyatakan P4–P8 terpenuhi.

## Kriteria rilis

Versi pertama siap dibagikan jika G1–G9 dan P1–P8 terverifikasi, persetujuan dan pemulihan ditinjau, serta pemasangan dari DMG diuji pada dua Mac. Jalankan uji tanpa internet dan tanpa alat pengembang terpasang di Mac penerima. Catat secara terpisah model atau versi macOS yang belum diuji.

Paket lokal untuk pengembangan diberi label **uji internal**. Distribusi langsung yang mudah dibuka pengguna direncanakan memakai Developer ID Application, Hardened Runtime, dan notarisasi Apple. Ikuti [panduan distribusi Apple](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution/). Sertifikat dan akses notarisasi perlu tersedia pada tahap rilis. Pengguna tidak diminta mematikan Gatekeeper.
