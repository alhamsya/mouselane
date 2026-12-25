# Identitas visual MouseLane

<img src="MouseLane.svg" width="380" alt="Logo MouseLane">

Dua jalur hijau toska mewakili dua Mac. Keduanya bertemu pada satu kursor putih. Nama MouseLane digambar sebagai kurva vektor agar tampil konsisten tanpa perlu memasang font.

| Aset | Berkas | Pemakaian |
| --- | --- | --- |
| Logo utama | [SVG](MouseLane.svg) | README dan dokumentasi. Warna tulisan menyesuaikan tema terang atau gelap. |
| Ikon persegi | [PNG transparan](MouseLane.png) | Sumber ikon macOS dan pratinjau beresolusi tinggi. |
| Ikon macOS | [MouseLane.icns](../../Resources/MouseLane.icns) | Ikon Finder, aplikasi, dan paket distribusi. |
| Menu bar terhubung | [SVG](ConnectedTemplate.svg) · [1×](../../Resources/MenuBar/ConnectedTemplate.png) · [2×](../../Resources/MenuBar/ConnectedTemplate@2x.png) | Kursor penuh dengan dua jalur bersambung. Gunakan setelah kedua Mac menyetujui sesi. |
| Menu bar terputus | [SVG](DisconnectedTemplate.svg) · [1×](../../Resources/MenuBar/DisconnectedTemplate.png) · [2×](../../Resources/MenuBar/DisconnectedTemplate@2x.png) | Kursor bergaris luar dengan dua jalur terputus. Gunakan juga saat memilih pasangan. |
| Posisi Mac | [SVG](Placement.svg) | Petunjuk memilih tepi perpindahan. |

## Ukuran dan integrasi

<img src="MouseLane.png" width="128" alt="Ikon MouseLane"> <img src="MouseLane.png" width="64" alt=""> <img src="MouseLane.png" width="32" alt=""> <img src="MouseLane.png" width="16" alt="">

- Ikon aplikasi mencakup 16, 32, 128, 256, dan 512 pt pada skala 1× dan 2×. Simpan `MouseLane.icns` di `Contents/Resources/` dengan `CFBundleIconFile` bernilai `MouseLane.icns`. Lihat [format iconset Apple](https://developer.apple.com/library/archive/documentation/Xcode/Reference/xcode_ref-Asset_Catalog_Format/IconSetType.html).
- Salin keempat PNG menu bar ke `Contents/Resources/`. Muat gambar sesuai nama dasar pada 18 pt, lalu gunakan [`NSImage.isTemplate`](https://developer.apple.com/documentation/appkit/nsimage/istemplate) agar macOS mengatur warnanya. Tambahkan teks status untuk VoiceOver dan menu.
- Muat kedua gambar sekali saat aplikasi dibuka. Ubah ikon hanya ketika status koneksi berubah. Gerak kursor tidak memicu penggambaran ulang menu bar.
- Sertakan hanya ICNS dan PNG menu bar dalam aplikasi. Sumber grafis, logo README, dan diagram tetap di dokumentasi.

## Pemeriksaan aset

Gunakan `iconutil --convert iconset --output /tmp/MouseLane.iconset Resources/MouseLane.icns` dari akar repo untuk memeriksa sepuluh representasi ikon di macOS. Resolusi kedua pasangan PNG menu bar harus 18 × 18 dan 36 × 36 piksel dengan latar transparan. Uji keterbacaan status pada tema terang dan gelap serta layar Retina dan non-Retina.
