# MouseLane untuk macOS

**Draf spesifikasi v0.1 · 25 Desember 2026 · Belum diimplementasikan**

Seseorang yang bekerja dengan dua Mac ingin memakai satu mouse tanpa berganti perangkat secara manual. Setiap Mac tetap menjalankan aplikasi dan menggambar layarnya sendiri. MouseLane hanya meneruskan tindakan mouse saat kursor berada di Mac kedua.

## Keputusan yang perlu ditinjau

| Kebutuhan pengguna | Usulan untuk versi pertama |
| --- | --- |
| Satu aplikasi, mudah dipasang | Satu `MouseLane.app` dari satu DMG. Salin ke Applications di masing-masing Mac. Pengguna memilih peran saat membuka aplikasi. |
| Sangat ringan | Aplikasi menu bar berbasis Swift dan AppKit, tanpa layanan latar terpisah, runtime tambahan, atau server eksternal. Ukur CPU, memori, dan ukuran rilis per Mac. |
| Hanya untuk Mac | Usulan awal macOS 13 atau lebih baru, Apple silicon dan Intel dalam satu aplikasi Universal. |
| Kedua Mac ada di jaringan yang sama | Temukan pasangan otomatis melalui Bonjour lewat Wi-Fi atau Ethernet. Tidak perlu IP manual, internet, atau akun. |
| Perpindahan terasa langsung | Kirim posisi, tombol, dan scroll. Gambar layar tetap lokal. Bandingkan dengan mouse yang dihubungkan langsung ke Mac tujuan. |

Batas versi macOS, arah perpindahan, pilihan teknologi, dan semua angka di bawah merupakan usulan untuk ditinjau. Belum ada hasil pengukuran.

## Pemakaian sehari-hari

**Mac A** terhubung ke mouse fisik. **Mac B** akan menerima gerakan. Peran bisa ditukar dengan mengakhiri sesi dan memilih peran lagi.

1. Di B, pilih **Terima mouse**. Di A, pilih **Bagikan mouse**. Aplikasi menjelaskan izin yang dibutuhkan oleh tiap peran.
2. Di A, pilih nama B dari daftar dan pilih **Kiri** atau **Kanan** sesuai posisi fisiknya. Posisi awal yang diusulkan adalah kanan.
3. Lihat kode enam angka di kedua layar. Tekan **Kode cocok** pada masing-masing Mac hanya jika angkanya sama. Jika berbeda, pilih **Tolak**. Tiap sesi baru menggunakan kode baru.
4. Dorong kursor ke tepi yang dipilih. Kursor muncul pada ketinggian setara di B. Untuk kembali ke A, dorong kursor ke arah berlawanan melalui tepi yang sama.
5. Pilih **Putuskan** dari menu bar atau tekan **Control–Option–G** pada salah satu Mac untuk mengakhiri sesi. Kursor A kembali bisa dipakai secara lokal.

Jika B tidak muncul setelah 10 detik, tampilkan cara memeriksa peran B, izin jaringan lokal, dan apakah jaringan tamu mengisolasi perangkat. Tetap tampilkan **Coba lagi** dan **Batal**. Dua Mac pada nama Wi-Fi yang sama belum tentu dapat saling menjangkau.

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
| G4 | Kursor sampai di sisi yang dipilih | Perlu dorongan keluar 8 pt lagi. Abaikan 24 pt teratas dan terbawah untuk menjaga sudut layar. Sentuhan singkat, gerakan sejajar tepi, dan drag lokal tidak memindahkan kontrol. |
| G5 | Peralihan terjadi antara dua resolusi berbeda | Pertahankan proporsi vertikal. Tempatkan kursor 12 pt dari tepi masuk. Batasi semua koordinat ke area layar tujuan. Aturan yang sama berlaku saat kembali. |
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

**Aplikasi.** Swift, AppKit, dan sebuah `NSStatusItem`. Menu menampilkan Mac yang aktif, aksi **Putuskan**, dan **Keluar**. Jendela kecil menampilkan satu keputusan per tahap. Gunakan bahasa Indonesia, kontrol dan tipografi sistem, serta tampilan terang atau gelap yang mengikuti macOS. Tampilkan peran dan status dengan teks agar tetap jelas tanpa membedakan warna. Hindari animasi berulang dan pembaruan antarmuka untuk setiap gerakan mouse.

**Izin.** Jelaskan fungsi Accessibility sebelum pengguna mengizinkannya. Minta akses jaringan lokal setelah pengguna memilih peran. Deklarasikan `NSLocalNetworkUsageDescription` dan `NSBonjourServices`. Uji apakah konfigurasi pengirim membutuhkan Input Monitoring pada setiap versi macOS yang didukung. Jangan meminta izin perekaman layar. Lihat [panduan izin jaringan Apple](https://developer.apple.com/documentation/technotes/tn3179-understanding-local-network-privacy) dan [dokumentasi CGEvent](https://developer.apple.com/documentation/coregraphics/cgevent).

**Penemuan.** Penerima mengumumkan layanan `_mouselane._tcp` pada domain `local.`. Pengirim memakai `NWBrowser`. Batasi `NWListener` ke tautan lokal dengan [acceptLocalOnly](https://developer.apple.com/documentation/network/nwparameters/acceptlocalonly). Tutup pencarian saat pasangan dipilih. Berhenti mengumumkan perangkat ketika sesi dimulai. Gunakan nama perangkat untuk pemilihan dan kode untuk memverifikasi pasangan.

**Sesi.** Gunakan satu koneksi TCP melalui Network.framework dengan `noDelay` untuk mempertahankan urutan klik tanpa menunggu penggabungan paket kecil. Uji dampak pengiriman ulang saat Wi-Fi buruk sebelum mempertimbangkan transport kedua. Jangan melakukan operasi jaringan yang memblokir di dalam callback mouse.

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
| P4 | Tambahan jeda yang terlihat | Selisih p95 terhadap mouse lokal ≤ 16,7 ms, kira-kira satu frame layar 60 Hz. Uji terpisah lewat Ethernet dan Wi-Fi stabil dengan p95 RTT jaringan ≤ 5 ms. |
| P5 | Ketepatan | Selama 100 kali perpindahan bolak-balik dan 1.000 pasang tekan/lepas, tidak ada klik hilang, rangkap, salah tujuan, atau tombol tertahan. |
| P6 | Pemulihan | Ulangi pemutusan saat drag 10 kali. Kedua Mac pulih tanpa bantuan dalam ≤ 2,5 detik pada setiap percobaan. |

**Mengukur P4.** Persentil ke-95 (p95) berarti 95% sampel memiliki jeda sebesar nilai itu atau lebih kecil. Rekam mouse dan layar B sekaligus dengan kamera eksternal minimal 240 fps. Ukur dari awal gerakan fisik sampai kursor pertama kali berubah di B. Bandingkan minimal 100 gerakan langsung di B dengan 100 gerakan melalui A untuk tiap jaringan, memakai mouse, laju laporan, dan layar B yang sama. Hitung p50, p95, dan nilai terburuk tiap kelompok. Gunakan p95 melalui A dikurangi p95 lokal untuk menilai P4. Ukur jeda perpindahan tepi secara terpisah agar tidak tercampur dengan gerakan biasa.

RTT adalah waktu pulang-pergi jaringan. Angka ini membantu diagnosis, tetapi tidak mencakup waktu input dan penyegaran layar. Pada Wi-Fi padat, laporkan hasil apa adanya dan periksa apakah klik lama masih dijalankan setelah sesi berakhir. Uji satu Mac atau simulasi saja belum cukup untuk menyatakan P4–P6 terpenuhi.

## Kriteria rilis

Versi pertama siap dibagikan jika G1–G9 dan P1–P6 terverifikasi, persetujuan dan pemulihan ditinjau, serta pemasangan dari DMG diuji pada dua Mac. Jalankan uji tanpa internet dan tanpa alat pengembang terpasang di Mac penerima. Catat secara terpisah model atau versi macOS yang belum diuji.

Paket lokal untuk pengembangan diberi label **uji internal**. Distribusi langsung yang mudah dibuka pengguna direncanakan memakai Developer ID Application, Hardened Runtime, dan notarisasi Apple. Ikuti [panduan distribusi Apple](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution/). Sertifikat dan akses notarisasi perlu tersedia pada tahap rilis. Pengguna tidak diminta mematikan Gatekeeper.
