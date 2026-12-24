# GameINA

GameINA adalah website portal game Indonesia yang dibuat dengan CodeIgniter 3. Isinya daftar game browser per kategori, akun untuk pengguna (pemain) dan publisher, serta halaman admin. Website ini dibuat pada tahun 2020 sebagai project sekolah.

![gameina-preview](https://user-images.githubusercontent.com/46257169/172173142-bdc793c1-b6c3-49eb-865b-a51cab78dad3.png)

## Status

Desember 2026: disimpan online sebagai referensi, tidak dikembangkan secara aktif, dan mungkin dikerjakan ulang nanti. Tidak ada halaman demo. Sebagian besar game yang di-embed sudah tidak bisa dimuat, lihat [Keterbatasan](#keterbatasan).

## Fitur Tersedia

- Halaman beranda dengan login dan pendaftaran untuk pengguna
- Halaman game gratis, dengan kategori FPS, balapan, misteri, edukasi, olahraga, petualangan, arcade, aksi, dan multiplayer
- Login dan pendaftaran terpisah untuk publisher, dengan form untuk mengirim game
- Halaman admin untuk melihat, mengedit, dan menghapus data pengguna, publisher, game di toko, dan game gratis, serta untuk melihat dan menghapus riwayat pembelian
- Contoh halaman toko dengan simulasi langkah pembayaran

Tampilannya hanya tersedia dalam bahasa Indonesia. Teksnya ditulis langsung di file-file dalam folder `application/views`, jadi kalau mau menerjemahkan website ini, kamu perlu mengedit file-file tersebut.

## Dibuat Dengan

- CodeIgniter 3.1.11, sudah ada di dalam repo, jadi tidak perlu Composer
- PHP 7. Kode session-nya diubah untuk PHP 8 pada tahun 2022
- MySQL atau MariaDB (file database-nya diekspor dari MariaDB 10.4 dan PHP 7.4)
- Bootstrap 4 (4.1 sampai 4.4, tergantung halamannya), jQuery 3, SweetAlert2 9, dan DataTables 1.10.20, sebagian besar dimuat dari CDN
- Template Stisla 2.3.0 dan Metronic untuk halaman dashboard, login, dan toko

## Cara Menjalankan di Komputer Sendiri

Kamu butuh Apache dengan `mod_rewrite`, PHP, dan MySQL atau MariaDB. Semuanya sudah ada di XAMPP. Kamu juga butuh koneksi internet untuk file dari CDN.

1. Clone repo ini ke folder web server kamu, dengan nama folder `gameina`. Ukuran filenya sekitar 175 MB. Folder web server-nya adalah `C:\xampp\htdocs` di Windows, `/Applications/XAMPP/htdocs` di macOS, dan `/opt/lampp/htdocs` di Linux.

   ```bash
   git clone --depth 1 https://github.com/syauqi/gameina.git
   cd gameina
   ```

2. Jalankan Apache dan MySQL. Buat database kosong dengan nama `gameina`, lalu import `database/gameina.sql`. Kamu bisa melakukan keduanya di phpMyAdmin, atau di terminal (jangan pakai PowerShell):

   ```bash
   mysql -u root -e "CREATE DATABASE gameina"
   mysql -u root gameina < database/gameina.sql
   ```

3. Cek pengaturan database. Bawaannya adalah user `root` dengan password kosong, sama seperti di XAMPP. Kalau punyamu berbeda, ubah di `application/config/database.php`, `koneksi.php`, dan `application/views/admin/koneksi.php`. Di Linux dan macOS, web server juga perlu izin tulis ke `assets/img`, `assets/games_picture`, dan `assets/profile_picture` supaya kamu bisa mengupload gambar.

4. Khusus di Linux, ubah nama beberapa file. Linux membedakan huruf besar dan huruf kecil, sedangkan CodeIgniter mengharuskan nama file controller dan model diawali huruf besar. Tanpa langkah ini, akan muncul error 404. Jalankan perintah ini di bash dari folder project:

   ```bash
   for f in application/controllers/{admin,gamedata,games,publisher,store}.php application/models/m_*.php; do
     name=$(basename "$f")
     mv "$f" "$(dirname "$f")/${name^}"
   done
   cd assets/games
   mv Battle_Golf.html battle_golf.html
   mv Free_Falling.html free_falling.html
   mv Monkey_Kick.html monkey_kick.html
   mv Red_Code.html red_code.html
   ```

5. Buka website-nya:

   | Halaman | Alamat |
   | --- | --- |
   | Beranda dan login pengguna | `http://localhost/gameina/` |
   | Pendaftaran pengguna | `http://localhost/gameina/welcome/registration` |
   | Login dan pendaftaran publisher | `http://localhost/gameina/welcome/publisher` |
   | Login admin | `http://localhost/gameina/welcome/admin` |

### Akun

Pengguna dan publisher bisa daftar sendiri di website. Tidak perlu verifikasi email.

Akun contoh, termasuk admin, ada di `database/gameina.sql`. Password-nya harus diganti. Database menyimpan password dalam bentuk hash, jadi buat hash baru dulu (ganti `your-new-password` dengan password pilihanmu):

```bash
php -r "echo password_hash('your-new-password', PASSWORD_DEFAULT), PHP_EOL;"
```

Setelah itu, buka tabel `admin` di phpMyAdmin, paste hasilnya ke kolom `password`, lalu login dengan email dari baris tersebut. Lakukan hal yang sama untuk tabel `user` dan `publisher`, atau hapus saja baris contohnya.

## Keterbatasan

- **Belum aman untuk dipasang di internet apa adanya.** Di beberapa bagian aplikasi belum ada pengecekan akses, dan versi framework-nya dari tahun 2019. Pakai di komputer sendiri untuk belajar.
- Game gratisnya di-embed dari website lain. Per Desember 2026, 20 dari 21 game di database mengarah ke alamat Miniclip atau Wanted 5 Games yang sudah tidak bisa dimuat.
- Tokonya hanya contoh. Game yang dikirim publisher hanya muncul di daftar admin, tidak di halaman toko. Tombol bayar menyimpan satu data contoh yang selalu sama, dan tidak ada pembayaran yang terjadi.
- Link top-up ada di menu, tapi halamannya tidak pernah dibuat. Beberapa link menu lain juga tidak mengarah ke mana-mana.
- Form admin untuk game gratis tidak menyimpan file HTML game yang diupload. Kamu harus menyalin filenya ke `assets/games` dan mengisi `link_game` di tabel `playgames` sendiri.
- PHP 8.2 ke atas akan menampilkan pesan deprecation, karena versi CodeIgniter ini lebih lama daripada versi PHP tersebut.

## Kredit

- [CodeIgniter 3](https://codeigniter.com/userguide3/) oleh British Columbia Institute of Technology
- Template admin [Stisla](https://github.com/stisla/stisla) oleh Muhamad Nauval Azhar
- Template [Metronic](https://keenthemes.com/metronic) oleh Keenthemes
- Game yang di-embed berasal dari Miniclip, Wanted 5 Games, dan GameFlare. Nama game, karakter, dan gambarnya adalah milik pemiliknya masing-masing.
- [MeizalunaWulandari](https://github.com/MeizalunaWulandari), yang menjelaskan perbaikan nama file di issue #3

Kalau project ini membantu kamu, kamu bisa mendukung saya di Trakteer:

<a href="https://trakteer.id/syaufy" target="_blank"><img src="https://cdn.trakteer.id/images/embed/trbtn-red-5.png" height="40" alt="Trakteer Saya"></a>

## Lisensi

Lisensi MIT berlaku untuk kode yang saya tulis sendiri, copyright © 2022 Syauqizaidan Khairan Khalaf. File `license.txt` adalah lisensi framework CodeIgniter. Tema, gambar, game, dan library yang disertakan tetap mengikuti lisensinya masing-masing.
