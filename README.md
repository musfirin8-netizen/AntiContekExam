Changelog

v4.38

Format kode ujian berubah (format 4). Perbarui aplikasi siswa dan admin, lalu buat ulang semua kode ujian di aplikasi Admin. Kode lama ditolak aplikasi baru.

Aplikasi Siswa

Baru

• Batas maksimal pelanggaran. Jika melebihi batas: soal ditutup, rekap otomatis terkirim ke guru, dan aplikasi terkunci (hanya PIN pengawas yang membuka).
• Kode ujian yang dipakai saat melanggar terkunci permanen di HP itu dan tidak bisa diimpor lagi.
• Batas waktu kedaluwarsa kode ujian. Kode kedaluwarsa tidak bisa diimpor atau dipakai mulai ujian (memakai jam server saat online).
• Scan QR kode ujian dengan kamera (perlu izin kamera). Layar scan portrait; QR hanya bisa dibaca aplikasi siswa.
• Status ujian menampilkan jumlah dan batas pelanggaran (contoh 2 / 3), sisa kesempatan, dan tanggal kedaluwarsa kode.
• Kolom Kelas / Jurusan berupa pilihan (X, XI, XII untuk TKR 1-3 dan RPL 1-3).
• Ikon pada tombol Mulai Ujian, Impor Kode Ujian, dan Scan QR.
• Nomor versi dan credit developer di layar loading dan halaman login.
• Tampilan popup pembaruan baru (latar biru).

Perbaikan

• Rekap dikirim ulang otomatis tanpa batas dan aplikasi tetap terkunci sampai rekap berhasil terkirim.
• Rekap masuk antrean sejak awal pengiriman, sehingga tetap terkirim saat aplikasi dibuka lagi jika sempat tertutup sebelum berhasil.

Aplikasi Admin

Baru

• Kolom "Masa berlaku kode (jam)" di tab Ujian; tanggal kedaluwarsa tampil di hasil kode.
• Kolom "Maksimal pelanggaran" di tab Ujian (0 = tanpa batas, maksimal 99).
• Tombol "Tampilkan QR" untuk kode ujian (QR terenkripsi, khusus aplikasi siswa).
• Auto backup kunci privat ke penyimpanan internal dengan izin akses, dan dipulihkan otomatis jika aplikasi dipasang ulang.
• Nomor versi dan credit developer di layar loading dan halaman login.
• Tampilan popup pembaruan baru (latar gelap, teks emas).

Perbaikan

• Layar QR didaftarkan di manifest sehingga tidak crash saat dibuka.

v4.37

• Perbaikan aplikasi tertutup sendiri saat impor kode ujian di Android 12 ke bawah.

v4.36

• Layar loading, popup pembaruan dari GitHub, dan kode ujian ikut versi aplikasi.
• Admin: panel bertab (Ujian, Keamanan, Pembaruan) dan daftar rilis per kategori.
• Kode ujian sekali pakai (terhapus saat login), tampilan tablet dan Android TV, serta ikon aplikasi baru.<img width="1080" height="2400" alt="1000028786" src="https://github.com/user-attachments/assets/aa4584aa-34d9-459b-90bc-5152e9cb89e2" />
<img width="1080" height="2400" alt="1000028788" src="https://github.com/user-attachments/assets/d262591d-50a6-4bd7-aeab-dbe79ec2429b" />
