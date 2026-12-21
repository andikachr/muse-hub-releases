# Muse Hub

Punya beberapa akun Muse dan capek pindah browser terus? Muse Hub menyimpan tiap akun di ruangnya sendiri. Login sekali, sesinya tetap terpisah dari akun lain. Kamu tinggal klik akun yang mau dipakai.

Repo ini tempat rilis publiknya. Kode sumber Muse Hub tidak dipublikasikan di sini.

Muse Hub adalah aplikasi pihak ketiga buatan Gege Vision. Aplikasi ini tidak berafiliasi dengan Meta dan tidak didukung oleh Meta. Muse adalah layanan milik Meta.

## Unduh

Windows portable versi 3.4.10 ada di halaman Releases repo ini. Berkasnya bernama `MuseHub-Windows-v3.4.10-portable.exe`. Belum ada installer, jadi kamu menjalankan exe-nya langsung tanpa proses pasang.

SHA-256 berkas itu:

`095548664b5c11c611a16ad190fc5fa41492f4b85a7ff89028e7b99b4d937632`

APK Android versi 3.4.8 juga ada di halaman Releases repo ini. Berkasnya bernama `MuseHub-Android-v3.4.8.apk`. Pasang langsung dari berkas itu; aplikasi ini belum terbit di Play Store.

SHA-256 berkas APK itu:

`b255a926ee43742c20729dde3ee2eae256d53b6e549783319450dcad69263079`

Catatan tanda tangan, kami tulis terang: APK ini ditandatangani kunci debug proyek, bukan kunci rilis Play Store. Artinya Android bisa memasangnya langsung, tapi kalau nanti kami pindah ke kunci rilis resmi, kamu mungkin perlu mencopot versi ini dulu sebelum memasang versi berkunci resmi.

Versi Electron juga belum ikut. Versi itu masih di 3.4.7 dan belum punya approval melayang, proxy per akun, dan Mode Pantau seperti versi Windows. Kami menahannya sampai paritasnya menyusul.

## Yang bisa dipakai sekarang

Ruang Akun menampung chat, tab browser, Space, dan extension untuk akun yang sedang dibuka. Tab browsernya masih satu sesi dengan akun itu, jadi kamu tidak perlu login ulang di tempat lain.

Mode Pantau menampilkan dua kartu besar atau empat kartu sedang. Akun yang sedang tidur tidak dimuat dulu. Klik Bangunkan kalau mau memakainya. Yang jalan hanya akun yang kamu buka, jadi beban mesin lebih ringan saat banyak akun terdaftar.

Approval izin muncul sebagai jendela melayang di luar jendela utama. Kartu izin asli sudah pernah tampil di sana dan bisa ditolak dari jendela itu. Riwayat approvalnya tersimpan, dan ikon tray tetap ada saat jendela utama ditutup.

Extension dipasang per akun. Panel Muse from Meta sudah sampai layar Start chatting pada pengujian kami. Itu bukti panelnya terbuka dan login. Kami belum membuktikan Muse mengendalikan tab lewat extension itu dalam tugas nyata, jadi bagian ini kami tulis apa adanya.

## Free dan Pro

Free menampung 5 akun. Pro menampung 15 akun.

Beli Pro di Lynk: [Muse Hub Pro 15 akun](https://lynk.id/gegevision/q3xqwm0d7pl6). Kunci lisensi dikirim manual ke email checkout sesudah pembayaran terkonfirmasi.

Lisensi Pro dicek saat aplikasi dibuka, berkala sesudahnya, saat aktivasi, dan saat halaman Paket Pro dibuka. Lisensi yang dicabut akan menurunkan aplikasi kembali ke Free. Kalau jaringan mati, status terakhir dipertahankan selama masa tenggang.

## Proxy dan VPN

Tiap akun bisa punya jalur proxy sendiri. Ada cek negara, dan pengaturannya fail-closed: kalau proxy yang dipilih gagal, akun ditolak dibuka. Kami sudah menguji penolakan itu dengan proxy yang sengaja dibuat gagal.

Yang belum kami buktikan adalah proxy sungguhan yang mengubah IP publik kamu. Begitu juga login Proton dan Windscribe dengan akun pengguna sendiri. Katalog VPN gratis di aplikasi mengarah ke pemasangan resmi kedua layanan itu. Loginnya tetap urusan akunmu sendiri.

WireGuard sudah terbundel di versi Windows dan handshake loopback-nya terbukti jalan. Config WireGuard sungguhan dari penyedia VPN belum kami uji ujung ke ujung. Kalau kamu punya config sendiri, anggap fitur ini masih perlu dicoba di jaringanmu.

## Catatan sebelum unduh

Muse Hub membantu mengelola akun Muse milikmu sendiri. Login tetap kamu lakukan sendiri di dalam aplikasi. Kata sandi akun Muse tidak kami minta dan tidak kami simpan.

Kalau ada fitur yang di mesinmu berperilaku beda dari tulisan di halaman ini, laporkan versi aplikasi dan langkah persisnya. Laporan seperti itu lebih berguna daripada bintang lima tanpa cerita.

## Changelog

Lihat [CHANGELOG.md](CHANGELOG.md).
