# Muse Hub

Punya beberapa akun Muse dan capek pindah browser terus? Muse Hub menyimpan tiap akun di ruangnya sendiri. Login sekali, sesinya tetap terpisah dari akun lain. Kamu tinggal klik akun yang mau dipakai.

Repo ini tempat rilis publiknya. Kode sumber Muse Hub tidak dipublikasikan di sini.

Muse Hub adalah aplikasi pihak ketiga buatan Gege Vision. Aplikasi ini tidak berafiliasi dengan Meta dan tidak didukung oleh Meta. Muse adalah layanan milik Meta.

## Unduh

Windows portable versi 3.6.0 ada di halaman Releases repo ini. Berkasnya bernama `MuseHub-Windows-v3.6.0-portable.exe`. Belum ada installer, jadi kamu menjalankan exe-nya langsung tanpa proses pasang.

SHA-256 berkas itu:

`4dcf433df97dbcb8c4d0ceb41fcf2e1e3d9d5b9e25242a8ef8fd0936bca0fe70`

APK Android versi 3.6.0 juga ada di halaman Releases repo ini. Berkasnya bernama `MuseHub-Android-v3.6.0.apk`. Pasang langsung dari berkas itu; aplikasi ini belum terbit di Play Store.

SHA-256 berkas APK itu:

`7ad4d8a37ff2d23ee268b36ae3234122077836524906317cf0a14df9954b8c9c`

Catatan tanda tangan, kami tulis terang: mulai versi 3.6.0 APK ditandatangani kunci rilis resmi Gege Vision, bukan lagi kunci debug. Aplikasi ini belum terbit di Play Store, jadi pasangnya langsung dari berkas APK. Pengguna APK lama wajib uninstall dulu sekali sebelum memasang versi ini, lalu login dan memasukkan lisensi lagi; Android menolak instal timpa beda tanda tangan. Sesudah sekali pindah, pembaruan berikutnya instal timpa biasa.

Versi Electron juga belum ikut. Versi itu masih di 3.4.7 dan belum punya approval melayang, proxy per akun, dan Mode Pantau seperti versi Windows. Kami menahannya sampai paritasnya menyusul.

## Yang bisa dipakai sekarang

Ruang Akun menampung chat, tab browser, Space, dan extension untuk akun yang sedang dibuka. Tab browsernya masih satu sesi dengan akun itu, jadi kamu tidak perlu login ulang di tempat lain.

Mode Pantau menampilkan dua kartu besar atau empat kartu sedang. Akun yang sedang tidur tidak dimuat dulu. Klik Bangunkan kalau mau memakainya. Yang jalan hanya akun yang kamu buka, jadi beban mesin lebih ringan saat banyak akun terdaftar.

Approval izin muncul sebagai jendela melayang di luar jendela utama. Kartu izin asli sudah pernah tampil di sana dan bisa ditolak dari jendela itu. Riwayat approvalnya tersimpan, dan ikon tray tetap ada saat jendela utama ditutup.

Extension dipasang per akun. Extension Muse resmi terbukti mengendalikan tab yang kamu izinkan lewat strip "Let Muse control this tab" dalam tugas nyata di Windows. Tanpa izin itu, extension tidak menyentuh tab mana pun.

Pindah Sesi memindahkan akun yang sudah login antara Windows dan Android lewat berkas sesi terenkripsi kata sandi di menu Sesi, jadi kamu tidak login satu-satu lagi di perangkat kedua. Berkas sesi itu setara kunci akun: jaga kata sandinya, hapus berkasnya sesudah dipindah.

## Free dan Pro

Free menampung 5 akun. Pro menampung 15 akun.

Beli Pro di Lynk: [Muse Hub Pro 15 akun](https://lynk.id/gegevision/q3xqwm0d7pl6). Kunci lisensi dikirim manual ke email checkout sesudah pembayaran terkonfirmasi.

Lisensi Pro dicek saat aplikasi dibuka, berkala sesudahnya, saat aktivasi, dan saat halaman Paket Pro dibuka. Lisensi yang dicabut akan menurunkan aplikasi kembali ke Free. Kalau jaringan mati, status terakhir dipertahankan selama masa tenggang.

## Proxy dan VPN

Tiap akun bisa punya jalur proxy sendiri. Ada cek negara, dan pengaturannya fail-closed: kalau proxy yang dipilih gagal, akun ditolak dibuka. Kami sudah menguji penolakan itu dengan proxy yang sengaja dibuat gagal.

Yang belum kami buktikan adalah proxy sungguhan yang mengubah IP publik kamu. Katalog VPN gratis di aplikasi mengarah ke pemasangan resmi Proton dan Windscribe. Proton terbukti menyala dan mengganti IP tab akun pada pengujian kami. Login extension Windscribe masih bisa berhenti di captcha penyedia; itu di luar kendali aplikasi. Loginnya tetap urusan akunmu sendiri, dan extension VPN hanya mengubah IP tab browser akun itu, bukan seluruh PC.

WireGuard sudah terbundel di versi Windows dan handshake loopback-nya terbukti jalan. Config WireGuard sungguhan dari penyedia VPN belum kami uji ujung ke ujung. Kalau kamu punya config sendiri, anggap fitur ini masih perlu dicoba di jaringanmu.

## Catatan sebelum unduh

Muse Hub membantu mengelola akun Muse milikmu sendiri. Login tetap kamu lakukan sendiri di dalam aplikasi. Kata sandi akun Muse tidak kami minta dan tidak kami simpan.

Kalau ada fitur yang di mesinmu berperilaku beda dari tulisan di halaman ini, laporkan versi aplikasi dan langkah persisnya. Laporan seperti itu lebih berguna daripada bintang lima tanpa cerita.

## Changelog

Lihat [CHANGELOG.md](CHANGELOG.md).
