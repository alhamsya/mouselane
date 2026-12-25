# MouseLane untuk macOS · Rencana implementasi

> Kerjakan sesuai urutan dan tandai langkah yang sudah dibuktikan. Untuk pengerjaan dengan Superpowers, gunakan `superpowers:executing-plans` atau `superpowers:subagent-driven-development`.

**Tujuan**

Dua Mac di jaringan lokal berbagi satu mouse melalui satu aplikasi yang sama, dengan tambahan jeda yang terukur dan jalur pemulihan lokal.

**Arsitektur**

Pisahkan logika perpindahan, sesi, dan pengiriman dari akses ke mouse fisik. Uji dua ujung koneksi dengan perangkat input simulasi terlebih dahulu. AppKit kemudian menghubungkan komponen itu ke menu bar, izin sistem, dan Core Graphics dalam satu proses per Mac.

**Teknologi**

Swift, Swift Package Manager, AppKit, Core Graphics, Network.framework, CryptoKit, dan XCTest.

**Acuan**

[Spesifikasi v0.1 dan kriteria G1–G9 serta P1–P6](../specs/2026-12-25-mouselane-macos.md). Seluruh langkah di bawah masih berupa rencana.

## Batasan bersama

- Usulan awal macOS 13 atau lebih baru, Apple silicon dan Intel dalam satu aplikasi Universal.
- Satu `MouseLane.app` dari satu DMG. Tanpa server eksternal, runtime tambahan, atau layanan latar terpisah.
- Hanya mouse pada jaringan lokal. Tidak ada transmisi gambar, suara, ketikan, clipboard, atau file.
- Gunakan bahasa Indonesia, kontrol dan tipografi sistem, serta tampilan terang atau gelap yang mengikuti macOS.
- Setiap sesi memerlukan persetujuan baru. Simpan hanya pilihan sisi.
- Pertahankan kontrol lokal saat terjadi kesalahan. Jangan pasang filter atau teruskan input sebelum kedua Mac menyetujui sesi.
- Target P1–P6 dinilai memakai build Release. Jangan menyimpulkan kelancaran di dua Mac dari uji loopback.

## Fokus tinjauan

| Risiko | Perilaku yang harus dibuktikan | Tahap |
| --- | --- | --- |
| Perbedaan skala Retina dan tinggi layar | Titik masuk setara secara vertikal dan tidak langsung memantul | 1 |
| Gerakan menumpuk di sekitar klik | Klik tetap di posisi saat tombol ditekan, setiap tombol dilepas tepat sekali | 2, 6 |
| Persetujuan atau data dari sesi lama tiba terlambat | Pesan dibuang dan sesi baru tetap terkunci | 3, 4 |
| Dua Mac memakai nama yang sama | Pemilihan berdasarkan endpoint, tetap memerlukan pencocokan kode | 4 |
| Koneksi hilang ketika ada drag | Kedua Mac pulih sendiri, termasuk bila pesan penutup tidak sampai | 3, 6, 8 |

## Urutan dan struktur berkas

| Tahap | Hasil yang bisa dievaluasi | Kriteria |
| --- | --- | --- |
| 1–2 | Simulasi perpindahan dan antrean mouse tanpa akses sistem | G4–G6 |
| 3–4 | Dua ujung koneksi bertukar pesan uji yang telah disetujui | G2–G3, G8–G9 |
| 5–6 | Versi internal dengan menu bar dan mouse nyata | G1–G9 |
| 7–8 | Paket Universal dan laporan pengujian dua Mac | P1–P6 |

Di bawah ini, `Core/` merujuk ke `Sources/MouseLaneCore/`, `App/` ke `Sources/MouseLane/`, dan `Tests/` ke `Tests/MouseLaneCoreTests/`. Satu target pustaka lokal berisi logika yang dapat diuji, satu target aplikasi menghasilkan executable. Target uji tidak disertakan dalam DMG.

---

## 1. Perpindahan tanpa perangkat fisik

**Berkas baru** · `Package.swift`, `Core/PointerRoute.swift`, `Tests/PointerRouteTests.swift`.

**Kontrak** · `PointerRoute(local: CGRect, remote: CGSize, side: Side, adjacentDisplays: [CGRect])` menerima `step(_ sample: MouseSample) -> RouteAction`. Gunakan koordinat global di A dan koordinat relatif terhadap layar utama di B. `RouteAction` membedakan input lokal, masuk, bergerak, dan kembali.

- [ ] Buat target pustaka dan tes `testCrossingRight` dengan layar A 1440 × 901 pt dan B 1920 × 1081 pt. Pada y = 450, dorongan 7 pt masih lokal. Tambahan 1 pt menghasilkan `XCTAssertEqual(action, .enter(CGPoint(x: 12, y: 540)))`.
- [ ] Jalankan `swift test --filter PointerRouteTests`. Pastikan kegagalan pertama menunjukkan bahwa logika perpindahan belum ada.
- [ ] Terapkan perpindahan kiri dan kanan dengan rumus `round(yLokal / (tinggiA - 1) × (tinggiB - 1))` setelah mengurangi asal layar. Gunakan rumus kebalikan saat kembali. Tolak dimensi tidak valid dan jepit posisi ke batas layar.
- [ ] Tambahkan tes untuk layar berkoordinat negatif, skala 1× ke 2×, area 24 pt di sudut, tepi yang terhalang layar lain, drag, dan pembatalan dorongan ketika menjauh dari tepi. Pastikan `XCTAssertEqual(route.owner, .local)` setelah kembali.
- [ ] Jalankan kembali tes. Semua skenario G4–G5 harus lulus.
- [ ] Commit `feat: model pointer handoff between two displays`.

## 2. Urutan klik dan batas antrean

**Berkas baru** · `Core/MouseFrame.swift`, `Core/Outbox.swift`, `Tests/FrameTests.swift`.

**Kontrak** · `MouseFrame.encode() -> Data` dan `MouseFrame.init(decoding: Data) throws` menangani empat nilai Int32. `Outbox.offer(_ frame: MouseFrame) throws` dan `pop() -> MouseFrame?` mengelola pesan sebelum enkripsi.

- [ ] Tulis `testFrameRoundTrip` dengan `XCTAssertEqual(frame.encode().count, 16)` dan `XCTAssertEqual(try MouseFrame(decoding: frame.encode()), frame)` untuk setiap jenis pesan, termasuk scroll negatif.
- [ ] Tulis `testMoveClickMove`. Masukkan gerak 1, gerak 2, tekan, gerak 3, gerak 4, lepas. Harapkan urutan gerak 2, tekan, gerak 4, lepas.
- [ ] Jalankan `swift test --filter FrameTests` dan konfirmasi kedua perilaku belum tersedia.
- [ ] Tentukan ID pesan tetap, urutan byte jaringan, dan batas nilai setiap kolom. Tolak jenis tak dikenal dan panjang yang salah. Gabungkan hanya gerak absolut berurutan sebelum nomor pesan dialokasikan.
- [ ] Uji 10.000 gerakan berurutan menyisakan satu posisi. Setelah 64 pesan yang tidak bisa digabung, pastikan `XCTAssertThrowsError(try queue.offer(nextClick))`. Kesalahan memicu pemulihan, tanpa membuang hanya satu sisi klik.
- [ ] Jalankan `swift test --filter FrameTests` sampai semua lulus.
- [ ] Commit `feat: bound mouse traffic while preserving button order`.

## 3. Persetujuan, enkripsi, dan batas waktu

**Berkas baru** · `Core/Pairing.swift`, `Core/Session.swift`, `Tests/SessionTests.swift`.

**Kontrak** · `Pairing(role: Role)` menghasilkan komitmen dan kunci publik. `finish(peerKey: Data, commitment: Data) throws -> Channel` menghasilkan kode, `seal(_ frame: MouseFrame) throws -> Data`, dan `open(_ data: Data) throws -> MouseFrame`. `Session.handle(_ event: SessionEvent, now: Duration) -> [Effect]` menentukan tindakan yang diizinkan. Gunakan jam monoton yang bisa diganti dengan jam simulasi selama pengujian.

- [ ] Buat dua pasangan uji. Periksa `XCTAssertEqual(a.code, b.code)`, `XCTAssertEqual(a.code.count, 6)`, dan `XCTAssertEqual(record.count, 32)`. Uji penolakan komitmen salah, data berubah, pengulangan, arah terbalik, dan pesan sesi lama.
- [ ] Jalankan `swift test --filter SessionTests` dan pastikan jalur persetujuan belum tersedia.
- [ ] Implementasikan pertukaran dan autentikasi dari spesifikasi dengan CryptoKit. Bedakan peran serta arah dalam konteks derivasi. Urutan protokol harus memaksa kedua komitmen diterima sebelum kunci dibuka. Putuskan koneksi pada kesalahan validasi.
- [ ] Tambahkan `testConsentRequiredOnBothSides`. Pastikan `XCTAssertFalse(session.allowsInput)` setelah satu persetujuan, setelah penolakan, dan pada detik ke-90 bila belum lengkap. Dua persetujuan harus berasal dari peran berbeda di sesi yang sama. Uji juga persetujuan ganda dari satu peran.
- [ ] Uji waktu dengan jam simulasi. Setiap 500 ms kirim ping. Abaikan balasan duplikat. Setelah 2 detik tanpa balasan yang cocok, hasilkan satu efek pemulihan. Ulangi pembatalan dan pastikan tidak ada efek kedua.
- [ ] Jalankan `swift test --filter SessionTests`. Tinjau cakupan autentikasi, masa hidup kunci, dan pemisahan sesi sebelum menghubungkan input nyata.
- [ ] Commit `feat: gate encrypted sessions on consent from both Macs`.

## 4. Penemuan Mac dan pengiriman di LAN

**Berkas baru** · `Core/Discovery.swift`, `Core/PeerLink.swift`, `Tests/PeerLinkTests.swift`.

**Kontrak** · `Discovery.start(_ role: Role)` dan `stop()` mengelola Bonjour. `PeerLink.start(_ connection: NWConnection)`, `send(_ frame: MouseFrame) throws`, dan `cancel()` menghubungkan satu koneksi ke satu sesi. Callback hanya berlaku untuk identitas sesi yang membuatnya.

- [ ] Tulis `testSameNameDifferentEndpoints` dengan `XCTAssertEqual(peers.count, 2)` untuk dua endpoint bernama sama. Uji hilangnya satu endpoint dan penolakan koneksi kedua selama berpasangan.
- [ ] Uji pembaca rekaman terenkripsi dengan potongan 7, 25, dan 64 byte. Setelah ketiganya, `XCTAssertEqual(records.count, 3)`. Koneksi tutup di tengah rekaman harus berakhir bersih.
- [ ] Jalankan `swift test --filter PeerLinkTests` dan pastikan tes gagal karena jalur data belum tersedia.
- [ ] Gunakan `NWBrowser` dan `NWListener` untuk `_mouselane._tcp` di `local.`, `acceptLocalOnly` pada penerima, dan TCP `noDelay` di kedua ujung. Hentikan iklan ketika tersambung. Proses pembacaan, enkripsi, dan perubahan sesi secara berurutan di luar thread antarmuka.
- [ ] Izinkan satu operasi kirim aktif. Ambil pesan berikutnya saat operasi selesai. Batalkan saat antrean penuh atau koneksi gagal. Dalam `testStaleCallback`, ganti sesi, lalu kirim callback lama dan periksa `XCTAssertFalse(newSession.allowsInput)`.
- [ ] Jalankan dua endpoint loopback dalam `testApprovedLoopback`. Tolak input sebelum persetujuan dalam satu sesi. Buka sesi baru, setujui di kedua ujung, lalu kirim 1.000 pasang tekan/lepas secara bertahap dan periksa urutannya. Catat RTT diagnostik serta panjang antrean maksimum tanpa merekam isi input pengguna.
- [ ] Jalankan `swift test --filter PeerLinkTests` dan verifikasi penutupan kedua endpoint tanpa timer tersisa.
- [ ] Commit `feat: discover a local Mac and carry authenticated events`.

## 5. Menu bar dan izin macOS

**Berkas baru** · `App/MouseLaneApp.swift`, `App/SetupWindow.swift`, `App/Permissions.swift`, `Core/SetupState.swift`, `Resources/Info.plist`, `Tests/SetupStateTests.swift`. Tambahkan target aplikasi di `Package.swift`.

**Kontrak** · `SetupState.apply(_ action: SetupAction) -> [SetupEffect]` mengubah pilihan peran, izin, penemuan, dan persetujuan menjadi tindakan. `Permissions.check(_ role: Role) -> PermissionState` memeriksa izin tanpa membuka dialog otomatis.

- [ ] Buat `testIdleByDefault`, `testDeniedAccess`, dan `testNoPeerAfterTenSeconds`. Pastikan awalnya `XCTAssertFalse(state.isSharing)`, izin ditolak tetap lokal, dan pencarian kosong memunculkan **Coba lagi** serta **Batal** pada detik ke-10.
- [ ] Jalankan `swift test --filter SetupStateTests` untuk melihat kegagalan awal.
- [ ] Buat jendela pemilihan peran, daftar Mac, posisi kiri atau kanan, serta konfirmasi kode. Tampilkan status sesi, **Putuskan**, dan **Keluar** di menu bar. Gunakan `LSUIElement`, `NSLocalNetworkUsageDescription`, dan `NSBonjourServices` di plist.
- [ ] Periksa Accessibility dan izin jaringan sesuai peran. Tawarkan cara membuka pengaturan terkait jika akses ditolak. Uji kebutuhan Input Monitoring sebelum meminta izin tambahan. Gunakan perangkat input simulasi sampai tahap 6.
- [ ] Uji dua Mac lebih awal dengan input simulasi dan koneksi LAN nyata. Catat p95 RTT, panjang antrean, dan waktu proses saat gerakan dikirim pada 125 Hz selama 60 detik. Jika antrean terus tumbuh, perbaiki jalur pengiriman sebelum mengaktifkan mouse fisik.
- [ ] Jalankan `swift test --filter SetupStateTests`, `plutil -lint Resources/Info.plist`, dan `swift build`. Periksa tombol, fokus keyboard, mode terang dan gelap, teks nama panjang, dan pembatalan di setiap tahap.
- [ ] Commit `feat: add the menu bar setup and permission flow`.

## 6. Kendali nyata dan pemulihan lokal

**Berkas baru** · `Core/MouseControl.swift`, `App/MouseTap.swift`, `App/MouseOutput.swift`, `App/EmergencyStop.swift`, `Tests/MouseControlTests.swift`. Hubungkan ke `App/MouseLaneApp.swift`.

**Kontrak** · `MouseControl.capture(_ sample: MouseSample) -> RouteAction` menggunakan rute dari tahap 1. `apply(_ frame: MouseFrame) throws` memvalidasi kejadian masuk di B. `stop(reason: StopReason)` memulihkan input lokal tanpa menunggu jaringan.

- [ ] Dengan pencatat aksi simulasi, uji klik kiri, kanan, tengah, klik ganda, drag, dan scroll dua sumbu dalam satuan baris dan piksel. Pastikan `XCTAssertEqual(localClicks, 0)` saat B sedang menerima input.
- [ ] Jalankan `swift test --filter MouseControlTests` untuk mengonfirmasi jalur kontrol belum tersedia.
- [ ] Daftarkan **Control–Option–G** secara lokal di kedua Mac saat sesi akan diaktifkan. Bila gagal, batalkan. Aktifkan filter mouse di A hanya setelah kedua pihak setuju. Jangan mengirim peristiwa keyboard. Hindari I/O sinkron di callback. Selama kendali B, sembunyikan kursor A dan cegah aplikasi lokal menerima input yang sama.
- [ ] Gunakan posisi absolut terakhir di B sebelum klik. Catat tombol virtual yang ditekan, terapkan drag sesuai tombol, dan abaikan input di luar status kendali yang sah. Tampilkan kembali kursor di A ketika melewati sisi balik. Pertahankan koneksi selama kedua Mac masih menyetujui sesi.
- [ ] Kaitkan putus koneksi, penghentian aplikasi, tidur, kunci layar, pencabutan izin, perubahan layar, dan filter yang dinonaktifkan ke pemulihan yang sama. Lepaskan tombol virtual, tampilkan kursor A, hentikan filter dan timer, lalu buang antrean dan kunci.
- [ ] Uji setiap penyebab tersebut di tengah drag. Setelah dua panggilan `stop`, periksa `XCTAssertEqual(releases, 1)`, `XCTAssertTrue(cursorVisible)`, dan `XCTAssertTrue(pending.isEmpty)`. Uji pintasan gagal didaftarkan sebelum sesi.
- [ ] Jalankan `swift test` dan `swift build -c release`. Kedua perintah harus berhasil sebelum uji mouse fisik.
- [ ] Commit `feat: route mouse input with fail-safe local recovery`.

## 7. Pengemasan satu aplikasi

**Berkas baru** · `Scripts/package.sh`, `Scripts/check-package.sh`, `docs/installation.md`. Perbarui `README.md` dan `Resources/Info.plist`.

**Kontrak** · `Scripts/package.sh internal` menghasilkan `dist/MouseLane.app` dan `dist/MouseLane-internal.dmg`. Mode `release` menghasilkan `dist/MouseLane.dmg` dengan identitas distribusi. Paket berisi satu aplikasi dan tautan Applications.

- [ ] Buat pemeriksaan paket. Pada direktori kosong, `Scripts/check-package.sh internal` harus keluar dengan kode gagal dan menjelaskan berkas yang hilang.
- [ ] Bangun Release untuk arm64 dan x86_64 dengan target macOS 13. Gabungkan executable, salin plist, lalu tanda tangani bundle sebelum membuat DMG. Pisahkan hasil uji internal dari distribusi.
- [ ] Jalankan `Scripts/package.sh internal` dan `Scripts/check-package.sh internal`. Verifikasi `lipo -archs dist/MouseLane.app/Contents/MacOS/MouseLane` memuat kedua arsitektur, `codesign --verify --strict dist/MouseLane.app` berhasil, dan `hdiutil verify dist/MouseLane-internal.dmg` berhasil.
- [ ] Ukur bundle terpasang dengan `du -sk dist/MouseLane.app`. Target P1 maksimal 10.240 KiB. Ulangi pada paket distribusi akhir. Uji salin ke Applications dan buka pada dua Mac tanpa perintah Terminal oleh pengguna.
- [ ] Dokumentasikan pemasangan, izin, pemilihan peran, kode, posisi, pemulihan, serta penghapusan aplikasi. Tandai kemampuan yang belum lulus pengujian.
- [ ] Commit `build: package a universal MouseLane app for both Macs`.

## 8. Pembuktian pada dua Mac dan kesiapan distribusi

**Berkas baru** · `docs/testing/two-mac.md`, `docs/testing/results-v0.1.md`. Perbarui `README.md` dan skrip pengemasan dengan pemeriksaan distribusi.

**Kontrak** · Catat versi build, konfigurasi kedua Mac, skenario, jumlah sampel, nilai aktual, target, hasil, dan tautan ke bukti yang aman dibagikan. Gunakan **belum diuji** untuk kolom tanpa pengukuran.

- [ ] Tulis matriks G1–G9 dan P1–P6 sebelum uji. Awalnya seluruh baris berstatus belum diuji. Jalankan `swift test -c release` dan pastikan semua tes lulus.
- [ ] Uji pemasangan dan penemuan tanpa internet, nama perangkat kembar, jaringan tamu terisolasi, izin ditolak dan dicabut, kode ditolak, serta peran ditukar. Ulangi pengendalian pada sisi kiri dan kanan, termasuk dua skala layar berbeda.
- [ ] Ukur P2 dan P3 pada tiap Mac. Gunakan `vmmap -summary <pid>` untuk physical footprint dan Instruments untuk rata-rata CPU selama 5 menit diam serta 60 detik bergerak pada 125 Hz. Catat uji beban 1.000 Hz secara terpisah.
- [ ] Ukur P4 sesuai metode kamera dalam spesifikasi. Catat p50, p95, dan maksimum untuk mouse langsung, Ethernet, dan Wi-Fi. Hitung tambahan p95 tiap jaringan. Jika melampaui 16,7 ms, ukur waktu tunggu di antrean, waktu aplikasi, dan RTT sebelum mengubah transport.
- [ ] Jalankan P5 dengan 100 kali perjalanan bolak-balik dan 1.000 pasang tekan/lepas. Putuskan jaringan 10 kali saat drag untuk P6. Catat waktu pulih terburuk pada masing-masing Mac. Uji juga tidur, kunci layar, konflik pintasan, dan perubahan konfigurasi monitor.
- [ ] Untuk distribusi langsung, siapkan Developer ID Application, Hardened Runtime, notarisasi, dan tiket yang dilekatkan ke DMG. Mode `release` harus berhenti jika identitas distribusi tidak tersedia. Simpan kredensial di luar repo.
- [ ] Jalankan `Scripts/package.sh release`, `Scripts/check-package.sh release`, `xcrun stapler validate dist/MouseLane.dmg`, dan `spctl --assess --type execute --verbose /Applications/MouseLane.app` pada salinan dari DMG. Ulangi uji peluncuran pada Mac kedua. Jangan menandai rilis publik siap sebelum seluruh kriteria terpenuhi.
- [ ] Commit `test: document two-Mac acceptance results and distribution checks`.

## Titik keputusan

Setelah tahap 4, periksa hasil pengiriman dan keamanan sesi sebelum mengaktifkan kendali sistem. Setelah tahap 8, laporkan kondisi jaringan yang memenuhi target dan keterbatasan yang terukur. Jika masalah utamanya adalah gerakan lama yang tertahan saat paket hilang, bandingkan prototipe pengiriman posisi terbaru melalui datagram dengan jalur TCP yang sama untuk klik. Pertahankan jalur paling sederhana yang memenuhi P4 tanpa menurunkan P5 dan P6.
