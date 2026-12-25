# MouseLane untuk macOS · Rencana implementasi

> Kerjakan sesuai urutan dan tandai langkah yang sudah dibuktikan. Untuk pengerjaan dengan Superpowers, gunakan `superpowers:executing-plans` atau `superpowers:subagent-driven-development`.

**Tujuan**

Dua Mac di jaringan lokal berbagi satu mouse dan satu keyboard melalui satu aplikasi yang sama, dengan tambahan jeda yang terukur dan jalur pemulihan lokal.

**Arsitektur**

Pisahkan logika perpindahan, sesi, dan pengiriman dari akses ke mouse dan keyboard fisik. Uji dua ujung koneksi dengan perangkat input simulasi terlebih dahulu. AppKit kemudian menghubungkan komponen itu ke menu bar, izin sistem, dan Core Graphics dalam satu proses per Mac.

**Teknologi**

Swift, Swift Package Manager, AppKit, Core Graphics, Network.framework, CryptoKit, dan XCTest.

**Acuan**

[Spesifikasi v0.3 dan kriteria G1–G12 serta P1–P8](../specs/2026-12-25-mouselane-macos.md). [Logo dan ikon](../../brand/README.md) sudah tersedia. Integrasi dengan aplikasi dan pengujian di dua Mac masih direncanakan.

## Batasan bersama

- Usulan awal macOS 13 atau lebih baru, Apple silicon dan Intel dalam satu aplikasi Universal.
- Satu `MouseLane.app` dari satu DMG. Tanpa server eksternal, runtime tambahan, atau layanan latar terpisah.
- Mouse dan keyboard memiliki satu tujuan. Teruskan input hanya di jaringan lokal saat kursor ada di B dan kedua Mac menyetujuinya. Jangan simpan ketikan atau bagikan gambar, suara, clipboard, atau file.
- Gunakan bahasa Indonesia, kontrol dan tipografi sistem, serta tampilan terang atau gelap yang mengikuti macOS.
- Setiap sesi memerlukan persetujuan baru. Simpan hanya pilihan sisi.
- Pertahankan kontrol lokal saat terjadi kesalahan. Jangan pasang filter atau teruskan input sebelum kedua Mac menyetujui sesi.
- Perpindahan harus otomatis pada keempat sisi, tanpa tombol, waktu tunggu, atau dorongan ekstra. Siapkan jalur input sebelum perpindahan pertama. Saat ada tombol yang masih ditekan, pertahankan tujuan sampai tombol dilepas dan kursor bergerak keluar.
- Target P1–P8 dinilai memakai build Release. Ukur p95 dan p99, jeda maksimum, dan waktu perpindahan. Jangan menyimpulkan kelancaran di dua Mac dari uji loopback.

## Fokus tinjauan

| Risiko | Perilaku yang harus dibuktikan | Tahap |
| --- | --- | --- |
| Perbedaan skala Retina dan ukuran layar | Titik masuk mengikuti proporsi tinggi atau lebar sesuai sisi dan tidak langsung memantul | 1 |
| Gerak sesekali terhenti atau sering tersendat sebentar | Ukur jeda terburuk dan frekuensi frame yang terlewat, termasuk saat beban jaringan naik | 5, 8 |
| Pengguna langsung mengetik setelah berpindah | Hanya Mac yang dituju menerima tombol pertama, termasuk saat kembali ke A | 1, 4, 6, 8 |
| Tombol ditahan dan koneksi putus | Lepaskan semua tombol virtual tepat sekali dan buang input tertunda | 3, 6, 8 |
| Gerakan menumpuk di sekitar klik | Klik tetap di posisi saat tombol ditekan, setiap tombol dilepas tepat sekali | 2, 6 |
| Persetujuan atau data dari sesi lama tiba terlambat | Pesan dibuang dan sesi baru tetap terkunci | 3, 4 |
| Dua Mac memakai nama yang sama | Pemilihan berdasarkan endpoint, tetap memerlukan pencocokan kode | 4 |
| Koneksi hilang ketika ada drag | Kedua Mac pulih sendiri, termasuk bila pesan penutup tidak sampai | 3, 6, 8 |

## Urutan dan struktur berkas

| Tahap | Hasil yang bisa dievaluasi | Kriteria |
| --- | --- | --- |
| 1–2 | Simulasi perpindahan dan antrean input tanpa akses sistem | G4–G6, G10–G11 |
| 3–4 | Dua ujung koneksi bertukar pesan uji yang telah disetujui | G2–G3, G8–G9 |
| 5–6 | Versi internal dengan menu bar, mouse, dan keyboard nyata | G1–G12 |
| 7–8 | Paket Universal dan laporan pengujian dua Mac | P1–P8 |

Di bawah ini, `Core/` merujuk ke `Sources/MouseLaneCore/`, `App/` ke `Sources/MouseLane/`, dan `Tests/` ke `Tests/MouseLaneCoreTests/`. Satu target pustaka lokal berisi logika yang dapat diuji, satu target aplikasi menghasilkan executable. Target uji tidak disertakan dalam DMG.

---

## Task 1. Perpindahan tanpa perangkat fisik

**Berkas baru** · `Package.swift`, `Core/PointerRoute.swift`, `Tests/PointerRouteTests.swift`.

**Kontrak** · `PointerRoute(local: CGRect, remote: CGSize, side: Side, adjacentDisplays: [CGRect])` menerima `step(_ sample: MouseSample) -> RouteAction`. Gunakan koordinat global di A dan koordinat relatif terhadap layar utama di B. `RouteAction` membedakan input lokal, masuk, bergerak, dan kembali.

- [ ] Buat target pustaka dan tes `testFirstCrossingOnEachSide` dengan layar A 1441 × 901 pt dan B 1921 × 1081 pt. Mulai di tengah tepi yang dipilih dan gerakkan 1 pt keluar. Harapkan `.enter` pada sampel pertama dengan posisi di B sesuai tabel.

| `Side` | Tepi keluar di A | Titik masuk di B (x, y) | Tepi untuk kembali |
| --- | --- | --- | --- |
| `.left` | kiri | (1919, 540) | kanan |
| `.right` | kanan | (1, 540) | kiri |
| `.above` | atas | (960, 1079) | bawah |
| `.below` | bawah | (960, 1) | atas |

- [ ] Jalankan `swift test --filter PointerRouteTests`. Pastikan kegagalan pertama menunjukkan bahwa logika perpindahan belum ada.
- [ ] Petakan koordinat sejajar tepi dengan `round(posisi / (panjangAsal - 1) × (panjangTujuan - 1))` setelah mengurangi asal layar. Gunakan y dan tinggi untuk kiri/kanan, x dan lebar untuk atas/bawah. Teruskan sisa gerakan melintasi tepi, minimal 1 pt. Saat kembali, tukar layar dan balik arah.
- [ ] Uji keempat arah balik, gerak cepat yang melompati tepi, asal layar negatif, skala 1× ke 2×, dimensi tidak valid, area 24 pt di kedua ujung, tepi terhalang, dan drag. Gerak sejajar, berhenti tepat di batas, atau peristiwa sintetis tidak boleh memindahkan kontrol. Pastikan `XCTAssertEqual(route.owner, .local)` setelah kembali.
- [ ] Uji `testHeldKeyBlocksBothDirections`. Selama tombol mouse, keyboard, atau modifier ditahan, `step` menjaga tujuan saat ini. Setelah pelepasan, gerak keluar berikutnya memindahkan keduanya bersama.
- [ ] Jalankan kembali tes. Semua skenario G4–G5 harus lulus.
- [ ] Commit `feat: model pointer handoff between two displays`.

## Task 2. Urutan input dan batas antrean

**Berkas baru** · `Core/InputFrame.swift`, `Core/Outbox.swift`, `Tests/FrameTests.swift`.

**Kontrak** · `InputFrame.encode() -> Data` dan `InputFrame.init(decoding: Data) throws` menangani empat nilai Int32. `Outbox.offer(_ frame: InputFrame) throws` dan `pop() -> InputFrame?` mengelola pesan sebelum enkripsi.

- [ ] Tulis `testFrameRoundTrip` dengan `XCTAssertEqual(frame.encode().count, 16)` dan `XCTAssertEqual(try InputFrame(decoding: frame.encode()), frame)` untuk setiap jenis pesan, termasuk scroll negatif.
- [ ] Tulis `testMoveClickMove`. Masukkan gerak 1, gerak 2, tekan, gerak 3, gerak 4, lepas. Harapkan urutan gerak 2, tekan, gerak 4, lepas.
- [ ] Tulis `testKeyboardBoundaries`. Pertahankan `enter`, gerak terakhir, Shift, tekan, pengulangan, lepas, akhir Shift, gerak terakhir, dan `leave` dalam urutan itu.
- [ ] Jalankan `swift test --filter FrameTests` dan konfirmasi perilaku belum tersedia.
- [ ] Tentukan ID pesan tetap, urutan byte jaringan, dan batas nilai setiap kolom. Tolak jenis tak dikenal dan panjang yang salah. Gabungkan hanya gerak absolut berurutan sebelum nomor pesan dialokasikan.
- [ ] Uji 10.000 gerakan berurutan menyisakan satu posisi. Setelah 64 pesan yang tidak bisa digabung, pastikan `XCTAssertThrowsError(try queue.offer(nextClick))`. Kesalahan memicu pemulihan, tanpa membuang hanya satu sisi klik.
- [ ] Jalankan `swift test --filter FrameTests` sampai semua lulus.
- [ ] Commit `feat: bound mouse traffic while preserving button order`.

## Task 3. Persetujuan, enkripsi, dan batas waktu

**Berkas baru** · `Core/Pairing.swift`, `Core/Session.swift`, `Tests/SessionTests.swift`.

**Kontrak** · `Pairing(role: Role)` menghasilkan komitmen dan kunci publik. `finish(peerKey: Data, commitment: Data) throws -> Channel` menghasilkan kode, `seal(_ frame: InputFrame) throws -> Data`, dan `open(_ data: Data) throws -> InputFrame`. `Session.handle(_ event: SessionEvent, now: Duration) -> [Effect]` menentukan tindakan yang diizinkan. Gunakan jam monoton yang bisa diganti dengan jam simulasi selama pengujian.

- [ ] Buat dua pasangan uji. Periksa `XCTAssertEqual(a.code, b.code)`, `XCTAssertEqual(a.code.count, 6)`, dan `XCTAssertEqual(record.count, 32)`. Uji penolakan komitmen salah, data berubah, pengulangan, arah terbalik, dan pesan sesi lama.
- [ ] Jalankan `swift test --filter SessionTests` dan pastikan jalur persetujuan belum tersedia.
- [ ] Implementasikan pertukaran dan autentikasi dari spesifikasi dengan CryptoKit. Bedakan peran serta arah dalam konteks derivasi. Urutan protokol harus memaksa kedua komitmen diterima sebelum kunci dibuka. Putuskan koneksi pada kesalahan validasi.
- [ ] Tambahkan `testConsentRequiredOnBothSides`. Pastikan `XCTAssertFalse(session.allowsInput)` setelah satu persetujuan, setelah penolakan, dan pada detik ke-90 bila belum lengkap. Dua persetujuan harus berasal dari peran berbeda di sesi yang sama. Uji juga persetujuan ganda dari satu peran.
- [ ] Tolak data keyboard sebelum persetujuan, di luar kendali B, dan dari peran yang salah. Uji waktu dengan jam simulasi. Setiap 500 ms kirim ping. Abaikan balasan duplikat. Setelah 2 detik tanpa balasan yang cocok, hasilkan satu efek pemulihan. Ulangi pembatalan dan pastikan tidak ada efek kedua.
- [ ] Jalankan `swift test --filter SessionTests`. Tinjau cakupan autentikasi, masa hidup kunci, dan pemisahan sesi sebelum menghubungkan input nyata.
- [ ] Commit `feat: gate encrypted sessions on consent from both Macs`.

## Task 4. Penemuan Mac dan pengiriman di LAN

**Berkas baru** · `Core/Discovery.swift`, `Core/PeerLink.swift`, `Tests/PeerLinkTests.swift`.

**Kontrak** · `Discovery.start(_ role: Role)` dan `stop()` mengelola Bonjour. `PeerLink.start(_ connection: NWConnection)`, `send(_ frame: InputFrame) throws`, dan `cancel()` menghubungkan satu koneksi ke satu sesi. Callback hanya berlaku untuk identitas sesi yang membuatnya.

- [ ] Tulis `testSameNameDifferentEndpoints` dengan `XCTAssertEqual(peers.count, 2)` untuk dua endpoint bernama sama. Uji hilangnya satu endpoint dan penolakan koneksi kedua selama berpasangan.
- [ ] Uji pembaca rekaman terenkripsi dengan potongan 7, 25, dan 64 byte. Setelah ketiganya, `XCTAssertEqual(records.count, 3)`. Koneksi tutup di tengah rekaman harus berakhir bersih.
- [ ] Jalankan `swift test --filter PeerLinkTests` dan pastikan tes gagal karena jalur data belum tersedia.
- [ ] Gunakan `NWBrowser` dan `NWListener` untuk `_mouselane._tcp` di `local.`, `acceptLocalOnly` pada penerima, dan TCP `noDelay` di kedua ujung. Hentikan iklan ketika tersambung. Proses pembacaan, enkripsi, dan perubahan sesi secara berurutan di luar thread antarmuka.
- [ ] Kirim segera bila jalur kosong. Izinkan satu operasi kirim aktif. Kirim pesan berikutnya ketika operasi lokal selesai tanpa menunggu balasan pasangan. Batalkan saat antrean meluap atau koneksi gagal. Dalam `testStaleCallback`, ganti sesi, lalu kirim callback lama dan periksa `XCTAssertFalse(newSession.allowsInput)`.
- [ ] Uji `testFirstMoveDoesNotWaitForTimer` dengan jam simulasi yang tidak berjalan. Panggilan kirim pertama harus terjadi langsung. Tahan penyelesaian operasi, kirim 1.000 posisi, lalu lepaskan. Harapkan hanya posisi pertama dan terakhir. Di penerima, autentikasi setiap rekaman sebelum menggabungkan posisi berturut-turut dalam satu pembacaan. Ulangi tes urutan gerak, klik, dan ketikan dari tahap 2.
- [ ] Jalankan dua endpoint loopback dalam `testApprovedLoopback`. Tolak input sebelum persetujuan dalam satu sesi. Buka sesi baru, setujui di kedua ujung, lalu kirim masing-masing 1.000 pasang tekan/lepas untuk mouse dan keyboard secara bertahap dan periksa urutannya. Catat RTT diagnostik serta panjang antrean maksimum tanpa merekam isi input pengguna.
- [ ] Jalankan `swift test --filter PeerLinkTests` dan verifikasi penutupan kedua endpoint tanpa timer tersisa.
- [ ] Commit `feat: discover a local Mac and carry authenticated events`.

## Task 5. Menu bar dan izin macOS

**Berkas baru** · `App/MouseLaneApp.swift`, `App/SetupWindow.swift`, `App/Permissions.swift`, `Core/SetupState.swift`, `Resources/Info.plist`, `Tests/SetupStateTests.swift`. Tambahkan target aplikasi di `Package.swift`.

**Kontrak** · `SetupState.apply(_ action: SetupAction) -> [SetupEffect]` mengubah pilihan peran, izin, penemuan, dan persetujuan menjadi tindakan. `Permissions.check(_ role: Role) -> PermissionState` memeriksa izin tanpa membuka dialog otomatis.

- [ ] Buat `testIdleByDefault`, `testDeniedAccess`, dan `testNoPeerAfterTenSeconds`. Pastikan awalnya `XCTAssertFalse(state.isSharing)`, izin ditolak tetap lokal, dan pencarian kosong memunculkan **Coba lagi** serta **Batal** pada detik ke-10.
- [ ] Jalankan `swift test --filter SetupStateTests` untuk melihat kegagalan awal.
- [ ] Buat jendela pemilihan peran, daftar Mac, serta konfirmasi kode. Pilih **Bagikan mouse dan keyboard** atau **Terima mouse dan keyboard**. Di kedua layar, sebutkan pasangan dan akses kedua perangkat sebelum persetujuan. Di **Posisi Mac B**, tampilkan A di tengah dan B yang dapat digeser ke empat sisi. Sediakan juga pilihan berlabel **Kiri**, **Kanan**, **Atas**, dan **Bawah**. Simpan sisi dan gunakan kanan sebagai nilai awal. Uji semua pilihan lewat drag dan keyboard, termasuk saat membuka ulang aplikasi.
- [ ] Uji `testChangeSideWhileLocal`. Saat kursor di A, terapkan sisi baru tanpa koneksi ulang. Saat di B, minta pengguna kembali ke A dahulu. Pastikan sisi sebelumnya tidak lagi meneruskan input.
- [ ] Tampilkan Mac tujuan untuk mouse dan keyboard, **Posisi Mac B**, **Putuskan**, dan **Keluar** di menu bar. Gunakan `LSUIElement`, `NSLocalNetworkUsageDescription`, dan `NSBonjourServices` di plist. Muat kedua ikon dari `Resources/MenuBar/` sekali sebagai template 18 pt. Uji `ConnectedTemplate` hanya muncul setelah persetujuan lengkap, `DisconnectedTemplate` kembali setelah pemulihan, dan perpindahan kursor tidak memperbarui ikon.
- [ ] Periksa Accessibility dan izin jaringan sesuai peran. Tawarkan cara membuka pengaturan terkait jika akses ditolak. Uji kebutuhan Input Monitoring sebelum meminta izin tambahan. Gunakan perangkat input simulasi sampai tahap 6.
- [ ] Uji dua Mac lebih awal dengan input simulasi selama 60 detik pada 125 Hz, lalu 1.000 Hz. Catat p50, p95, p99, dan maksimum untuk RTT, waktu antre, serta pemrosesan tiap ujung. Gunakan jam monoton lokal per proses dan penghitung agregat. Jangan kurangi stempel waktu mentah dari dua Mac. Perbaiki penumpukan pesan sebelum mengaktifkan mouse dan keyboard fisik.
- [ ] Jalankan `swift test --filter SetupStateTests`, `plutil -lint Resources/Info.plist`, dan `swift build`. Periksa tombol, fokus keyboard, mode terang dan gelap, teks nama panjang, dan pembatalan di setiap tahap.
- [ ] Commit `feat: add the menu bar setup and permission flow`.

## Task 6. Kendali nyata dan pemulihan lokal

**Berkas baru** · `Core/InputControl.swift`, `App/InputTap.swift`, `App/InputOutput.swift`, `App/EmergencyStop.swift`, `Tests/InputControlTests.swift`. Hubungkan ke `App/MouseLaneApp.swift`.

**Kontrak** · `InputControl.capture(_ sample: InputSample) -> InputDecision` menggunakan rute dari tahap 1. `apply(_ frame: InputFrame) throws` memvalidasi kejadian masuk di B. `stop(reason: StopReason)` memulihkan input lokal tanpa menunggu jaringan.

- [ ] Dengan pencatat aksi simulasi, uji klik kiri, kanan, tengah, klik ganda, drag, dan scroll dua sumbu dalam satuan baris dan piksel. Pastikan `XCTAssertEqual(localClicks, 0)` saat B sedang menerima input.
- [ ] Tulis `testKeyboardFollowsPointer`. Uji ketikan pertama setelah melewati empat sisi, perulangan, Command–S, Shift-klik, modifier kiri dan kanan, serta kembali ke A. Harapkan satu tujuan, tanpa transmisi keyboard selama di A.
- [ ] Jalankan `swift test --filter InputControlTests` untuk mengonfirmasi jalur kontrol belum tersedia.
- [ ] Daftarkan **Control–Option–G** secara lokal di kedua Mac saat sesi akan diaktifkan. Bila gagal, batalkan. Aktifkan filter mouse dan keyboard di A hanya setelah kedua pihak setuju. Pertahankan kode tombol virtual, modifier, dan pengulangan saat di B. Tangani pintasan darurat sebelum penerusan. Hindari I/O sinkron di callback. Selama kendali B, sembunyikan kursor A dan cegah aplikasi lokal menerima input yang sama.
- [ ] Gunakan posisi absolut terakhir di B sebelum klik. Catat tombol virtual yang ditekan, terapkan drag sesuai tombol, dan abaikan input di luar status kendali yang sah. Tampilkan kembali kursor di A ketika melewati sisi balik. Pertahankan koneksi selama kedua Mac masih menyetujui sesi.
- [ ] Kaitkan putus koneksi, penghentian aplikasi, tidur, kunci layar, pencabutan izin, perubahan layar, input yang dilindungi, dan filter yang dinonaktifkan ke pemulihan yang sama. Lepaskan tombol virtual, tampilkan kursor A, hentikan filter dan timer, lalu buang antrean dan kunci.
- [ ] Uji setiap penyebab tersebut di tengah drag dan saat menahan tombol keyboard. Untuk satu tombol aktif, cek pelepasan tunggal. Setelah dua panggilan `stop`, periksa `XCTAssertEqual(releases, 1)`, `XCTAssertTrue(cursorVisible)`, dan `XCTAssertTrue(pending.isEmpty)`. Uji pintasan gagal didaftarkan sebelum sesi.
- [ ] Jalankan `swift test` dan `swift build -c release`. Kedua perintah harus berhasil sebelum uji mouse dan keyboard fisik.
- [ ] Commit `feat: route mouse input with fail-safe local recovery`.

## Task 7. Pengemasan satu aplikasi

**Berkas baru** · `Scripts/package.sh`, `Scripts/check-package.sh`, `docs/installation.md`. Perbarui `README.md` dan `Resources/Info.plist`.

**Kontrak** · `Scripts/package.sh internal` menghasilkan `dist/MouseLane.app` dan `dist/MouseLane-internal.dmg`. Mode `release` menghasilkan `dist/MouseLane.dmg` dengan identitas distribusi. Paket berisi satu aplikasi dan tautan Applications.

- [ ] Buat pemeriksaan paket. Pada direktori kosong, `Scripts/check-package.sh internal` harus keluar dengan kode gagal dan menjelaskan berkas yang hilang.
- [ ] Bangun Release untuk arm64 dan x86_64 dengan target macOS 13. Gabungkan executable, salin plist, lalu siapkan bundle untuk ditandatangani. Pisahkan hasil uji internal dari distribusi.
- [ ] Sebelum penandatanganan, salin `Resources/MouseLane.icns` dan keempat PNG dari `Resources/MenuBar/` ke `Contents/Resources/`. Setel `CFBundleIconFile` ke `MouseLane.icns`. Periksa sepuluh ukuran dengan `iconutil` dan pastikan ikon aplikasi serta kedua status menu terbaca pada kedua tema. Jangan kemas gambar dalam `docs/brand/`.
- [ ] Tanda tangani bundle dan buat DMG setelah seluruh aset disalin.
- [ ] Jalankan `Scripts/package.sh internal` dan `Scripts/check-package.sh internal`. Verifikasi `lipo -archs dist/MouseLane.app/Contents/MacOS/MouseLane` memuat kedua arsitektur, `codesign --verify --strict dist/MouseLane.app` berhasil, dan `hdiutil verify dist/MouseLane-internal.dmg` berhasil.
- [ ] Ukur bundle terpasang dengan `du -sk dist/MouseLane.app`. Target P1 maksimal 10.240 KiB. Ulangi pada paket distribusi akhir. Uji salin ke Applications dan buka pada dua Mac tanpa perintah Terminal oleh pengguna.
- [ ] Dokumentasikan pemasangan, izin, pemilihan peran, kode, posisi, pemulihan, serta penghapusan aplikasi. Tandai kemampuan yang belum lulus pengujian.
- [ ] Commit `build: package a universal MouseLane app for both Macs`.

## Task 8. Pembuktian pada dua Mac dan kesiapan distribusi

**Berkas baru** · `docs/testing/two-mac.md`, `docs/testing/results-v0.3.md`. Perbarui `README.md` dan skrip pengemasan dengan pemeriksaan distribusi.

**Kontrak** · Catat versi build, konfigurasi kedua Mac, skenario, jumlah sampel, nilai aktual, target, hasil, dan tautan ke bukti yang aman dibagikan. Gunakan **belum diuji** untuk kolom tanpa pengukuran.

- [ ] Tulis matriks G1–G12 dan P1–P8 sebelum uji. Awalnya seluruh baris berstatus belum diuji. Jalankan `swift test -c release` dan pastikan semua tes lulus.
- [ ] Uji pemasangan dan penemuan tanpa internet, nama perangkat kembar, jaringan tamu terisolasi, izin ditolak dan dicabut, kode ditolak, serta peran ditukar. Ulangi pada keempat sisi dengan dua skala layar berbeda. Periksa apakah Dock, menu bar, dan sudut aktif mengganggu perpindahan di atas dan bawah.
- [ ] Ukur P2 dan P3 pada tiap Mac. Gunakan `vmmap -summary <pid>` untuk physical footprint dan Instruments untuk rata-rata CPU selama 5 menit diam serta 60 detik bergerak pada 125 Hz. Catat uji beban 1.000 Hz secara terpisah.
- [ ] Ukur P4 dengan kamera minimal 240 fps. Gunakan sedikitnya 1.000 sampel gerak dan 1.000 sampel klik, serta 1.000 sampel ketikan per kondisi. Laporkan p50, p95, p99, dan maksimum secara terpisah untuk perangkat langsung, Ethernet, Wi-Fi stabil, dan Wi-Fi padat. Pada jaringan acuan, selisih terhadap mouse lokal harus ≤ 1/120 detik untuk p95 dan ≤ 1/60 detik untuk p99. Uji ulang bila tingkat ketelitian kamera tidak mencukupi.
- [ ] Jalankan P5 dengan 100 perjalanan bolak-balik per sisi dan 1.000 pasang tekan/lepas per perangkat. Uji ketikan pertama setelah menyeberang, pintasan lokal dan jarak jauh, serta tata letak berbeda. Pastikan tidak ada riwayat ketikan di log. Putuskan jaringan masing-masing 10 kali saat drag dan saat menahan modifier untuk P6. Catat waktu pulih terburuk pada masing-masing Mac. Uji juga tidur, kunci layar, konflik pintasan, dan perubahan konfigurasi monitor.
- [ ] Uji P7 selama 10 menit gerak kontinu per kondisi. Catat jeda maksimum dan proporsi frame layar B tanpa perubahan posisi. Gagal pada jaringan acuan jika ada jeda lebih dari 3 interval refresh atau proporsi naik lebih dari 0,1 poin persentase terhadap mouse lokal. Ulangi saat ada beban jaringan dan periksa apakah ada gerakan usang atau klik tertunda setelah sesi ditutup.
- [ ] Ukur P8 dari rekaman kedua layar selama P5. Pisahkan 4 sisi × 2 arah. Laporkan p95 dan maksimum. Gagal bila p95 dari kelompok mana pun melebihi satu interval refresh layar yang lebih lambat ditambah 1/120 detik. Periksa juga perpindahan pertama setelah 60 detik tanpa gerakan.
- [ ] Untuk distribusi langsung, siapkan Developer ID Application, Hardened Runtime, notarisasi, dan tiket yang dilekatkan ke DMG. Mode `release` harus berhenti jika identitas distribusi tidak tersedia. Simpan kredensial di luar repo.
- [ ] Jalankan `Scripts/package.sh release`, `Scripts/check-package.sh release`, `xcrun stapler validate dist/MouseLane.dmg`, dan `spctl --assess --type execute --verbose /Applications/MouseLane.app` pada salinan dari DMG. Ulangi uji peluncuran pada Mac kedua. Jangan menandai rilis publik siap sebelum seluruh kriteria terpenuhi.
- [ ] Commit `test: document two-Mac acceptance results and distribution checks`.

## Titik keputusan

Setelah tahap 4, periksa keamanan sesi. Setelah tahap 5, tinjau hasil jaringan di dua Mac sebelum mengaktifkan kendali nyata. Jika ada lonjakan latensi, ukur waktu antre, waktu aplikasi, dan RTT secara terpisah. Bila pengiriman ulang TCP terbukti menahan gerak, bandingkan dengan prototipe datagram terautentikasi khusus posisi. Pertahankan jalur terurut untuk tombol mouse, keyboard, dan scroll. Uji urutan posisi terhadap klik saat paket terlambat, hilang, atau tiba tidak berurutan.

Sesudah tahap 8, laporkan kondisi jaringan yang memenuhi seluruh target beserta keterbatasannya. Jika P4, P7, atau P8 gagal pada kondisi acuan, perbaiki dan ukur ulang sebelum rilis. Setiap perubahan transport harus lulus kembali uji persetujuan, ketepatan klik dan ketikan, dan pemulihan.
