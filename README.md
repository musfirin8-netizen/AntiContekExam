# Changelog

## AntiContekExam v4.40
Tanggal: 14 Desember 2026

APLIKASI SISWA
- Versi dipertahankan pada v4.40 (versionCode 440).
- Menu Scan QR kini menyediakan pilihan scan menggunakan kamera atau impor QR dari galeri.
- Impor dari galeri memakai pemilih gambar Android; akses baca hanya untuk gambar yang dipilih.
- Perbaikan pengaturan tata letak menu untuk menghindari crash saat memilih 2, 3, atau 4 kolom.
- Footer diperlebar penuh ke sisi kiri dan kanan area tampilan.
- Motif batik footer dapat berubah acak: Kawung, Parang, atau Mega Mendung.

APLIKASI ADMIN
- Versi dipertahankan pada v4.40 (versionCode 440).
- 
## v4.39

Format kode ujian tidak berubah: kode yang dibuat dengan v4.38 tetap berlaku.

### Aplikasi Siswa
- Rekap nilai yang gagal terkirim karena jaringan: tombol "Coba Lagi Sekarang"; aplikasi tidak bisa ditutup sebelum rekap terkirim (juga di halaman login jika rekap masih tertunda).
- Rekap yang gagal terkirim (jaringan) menampilkan tombol "Coba Lagi", "Jaringan" (pintasan pengaturan WiFi/data tanpa keluar aplikasi), dan "Batal" (khusus pengawas dengan PIN; rekap tetap di antrean); pengulangan otomatis tetap berjalan dan aplikasi tidak bisa ditutup sebelum terkirim.
- Ujian bisa DILANJUTKAN setelah aplikasi keluar paksa (crash, dimatikan, HP mati): jawaban, urutan soal, pelanggaran, dan waktu tersimpan; melanjutkan memakai PIN pengawas.
- Menu profil (ikon orang di pojok kanan atas): nama, kelas, status ujian, versi, dan developer.
- Banner iklan kecil (Google AdMob) di halaman login; tidak tampil saat ujian berlangsung.
- Skrip alat/docx_ke_soal.py: opsi --satu-per-halaman untuk Google Form (tiap soal satu halaman).
- Header ujian baru: nama ujian dan pelanggaran di kiri, sisa waktu besar dan tombol Selesai putih di kanan.
- Tampilan soal berupa tab bernomor di atas soal (satu tab = satu soal; biru aktif, hijau sudah dijawab, putih belum).
- Soal bawaan aplikasi tampil satu soal per layar dan selalu tidak berurutan: urutan soal dan pilihan diacak berbeda untuk tiap peserta (dan dijamin berbeda dari urutan dokumen).

### Aplikasi Admin
- Pengacakan soal dan pilihan selalu aktif (kotak centang dikunci).
- Ambil soal dari link Google Form publik menjadi paket soal CBT (satu soal per tab, acak); kunci jawaban diisi admin.
- Impor soal dari file Word (.docx) langsung di HP (cari di penyimpanan internal dengan izin akses, atau pilih file): hasilnya paket soal (.acq) dan kode paket terisi otomatis, bisa dibagikan ke siswa.
- Tab Backup: backup dan restore kunci privat (izin akses penyimpanan, simpan ke lokasi lain, restore dari folder atau file lain).
- Menu profil (ikon orang di pojok kanan atas): versi, developer, repo, dan status cadangan kunci.

## v4.38

Format kode ujian berubah (format 4). Perbarui aplikasi siswa dan admin, lalu buat ulang semua kode ujian di aplikasi Admin. Kode lama ditolak aplikasi baru.

### Aplikasi Siswa
**Baru**
- Batas maksimal pelanggaran. Jika melebihi batas: soal ditutup, rekap otomatis terkirim ke guru, dan aplikasi terkunci (hanya PIN pengawas yang membuka).
- Kode ujian yang dipakai saat melanggar terkunci permanen di HP itu dan tidak bisa diimpor lagi.
- Batas waktu kedaluwarsa kode ujian. Kode kedaluwarsa tidak bisa diimpor atau dipakai mulai ujian (memakai jam server saat online).
- Scan QR kode ujian dengan kamera (perlu izin kamera). Layar scan portrait; QR hanya bisa dibaca aplikasi siswa.
- Status ujian menampilkan jumlah dan batas pelanggaran (contoh 2 / 3), sisa kesempatan, dan tanggal kedaluwarsa kode.
- Kolom Kelas / Jurusan berupa pilihan (X, XI, XII untuk TKR 1-3 dan RPL 1-3).
- Ikon pada tombol Mulai Ujian, Impor Kode Ujian, dan Scan QR.
- Nomor versi dan credit developer di layar loading dan halaman login.
- Tampilan popup pembaruan baru (latar biru).

**Perbaikan**
- Rekap dikirim ulang otomatis tanpa batas dan aplikasi tetap terkunci sampai rekap berhasil terkirim.
- Rekap masuk antrean sejak awal pengiriman, sehingga tetap terkirim saat aplikasi dibuka lagi jika sempat tertutup sebelum berhasil.

### Aplikasi Admin
**Baru**
- Kolom "Masa berlaku kode (jam)" di tab Ujian; tanggal kedaluwarsa tampil di hasil kode.
- Kolom "Maksimal pelanggaran" di tab Ujian (0 = tanpa batas, maksimal 99).
- Tombol "Tampilkan QR" untuk kode ujian (QR terenkripsi, khusus aplikasi siswa).
- Nomor versi dan credit developer di layar loading dan halaman login.
- Tampilan popup pembaruan baru (latar gelap, teks emas).

**Perbaikan**
- Layar QR didaftarkan di manifest sehingga tidak crash saat dibuka.

## v4.37
- Perbaikan aplikasi tertutup sendiri saat impor kode ujian di Android 12 ke bawah.

## v4.36
- Layar loading, popup pembaruan dari GitHub, dan kode ujian ikut versi aplikasi.
- Admin: panel bertab (Ujian, Keamanan, Pembaruan) dan daftar rilis per kategori.
- Kode ujian sekali pakai (terhapus saat login), tampilan tablet dan Android TV, serta ikon aplikasi baru.
<img width="2034" height="1020" alt="1000030763" src="https://github.com/user-attachments/assets/5c0e93c3-ba39-430f-9806-fe43875ae3b1" />
<img width="2034" height="1020" alt="1000028912" src="https://github.com/user-attachments/assets/8d000b53-46b4-4105-9692-c4d420a1ca68" />
<img width="2034" height="960" alt="1000029218" src="https://github.com/user-attachments/assets/0bd53c17-cd03-4b21-b9cc-97d3b8809d7d" />
<img width="2034" height="960" alt="1000030576" src="https://github.com/user-attachments/assets/e02eb10a-18ef-4bfd-9b29-e4aabaf040bf" />
