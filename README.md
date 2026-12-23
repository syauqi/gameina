# GameINA

GameINA is an Indonesian game portal built with CodeIgniter 3. It lists browser games by category and has accounts for players and publishers, plus an admin area. It was made in 2020 as a school project.

![gameina-preview](https://user-images.githubusercontent.com/46257169/172173142-bdc793c1-b6c3-49eb-865b-a51cab78dad3.png)

## Status

December 2026: kept online as a reference, not actively developed, and may be reworked later. There is no live demo. Most of the embedded games no longer load, see [Known limits](#known-limits).

## What it does

- Landing page with login and sign-up for players
- Free games page, with categories for FPS, racing, mystery, education, sports, adventure, arcade, action and multiplayer
- Separate login and sign-up for publishers, with a form to submit a game
- Admin area to view, edit and delete players, publishers, store games and free games, and to view and delete purchase records
- Sample store pages with a mock payment step

The interface is in Indonesian only. The text sits directly in the files under `application/views`, so translating the site means editing those files.

## Built with

- CodeIgniter 3.1.11, included in the repo, so Composer is not needed
- PHP 7. The session code was changed for PHP 8 in 2022
- MySQL or MariaDB (the database file was exported from MariaDB 10.4 and PHP 7.4)
- Bootstrap 4 (4.1 to 4.4, depending on the page), jQuery 3, SweetAlert2 9 and DataTables 1.10.20, mostly loaded from CDNs
- Stisla 2.3.0 and Metronic templates for the dashboard, login and store pages

## Run it locally

You need Apache with `mod_rewrite`, PHP, and MySQL or MariaDB. XAMPP includes all of them. You also need an internet connection for the CDN files.

1. Clone the repo into your web server folder. The files take about 175 MB. The folder is `C:\xampp\htdocs` on Windows, `/Applications/XAMPP/htdocs` on macOS and `/opt/lampp/htdocs` on Linux.

   ```bash
   git clone --depth 1 https://github.com/syauqi/gameina.git
   cd gameina
   ```

2. Start Apache and MySQL. Create an empty database called `gameina`, then import `database/gameina.sql`. You can do both in phpMyAdmin, or in a terminal (not PowerShell):

   ```bash
   mysql -u root -e "CREATE DATABASE gameina"
   mysql -u root gameina < database/gameina.sql
   ```

3. Check the database settings. The default is user `root` with an empty password, as in XAMPP. If yours is different, change it in `application/config/database.php`, `koneksi.php` and `application/views/admin/koneksi.php`. On Linux and macOS, the web server also needs write access to `assets/img`, `assets/games_picture` and `assets/profile_picture` before you can upload images.

4. On Linux only, rename some files. Linux treats upper and lower case as different, and CodeIgniter expects controller and model files to start with a capital letter. Without this step you get 404 errors. Run this in bash from the project folder:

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

5. Open the site:

   | Page | Address |
   | --- | --- |
   | Home and player login | `http://localhost/gameina/` |
   | Player sign-up | `http://localhost/gameina/welcome/registration` |
   | Publisher login and sign-up | `http://localhost/gameina/welcome/publisher` |
   | Admin login | `http://localhost/gameina/welcome/admin` |

### Accounts

Players and publishers can sign up on the site. No email check is needed.

The sample accounts, including the admin, are in `database/gameina.sql`. Their passwords must be changed. The database stores passwords as hashes, so make a new hash first:

```bash
php -r "echo password_hash('your-new-password', PASSWORD_DEFAULT), PHP_EOL;"
```

Then open the `admin` table in phpMyAdmin, paste the result into the `password` column, and log in with the email from that row. Do the same for the `user` and `publisher` tables, or delete the sample rows.

## Known limits

- **Not safe to put online as it is.** Access checks are missing in parts of the app, and the framework version is from 2019. Use it on your own computer for learning.
- The free games are embeds from other sites. In December 2026, 20 of the 21 games in the database point to Miniclip or Wanted 5 Games addresses that no longer load.
- The store is a mock-up. Games that a publisher submits appear only in the admin list, not on the store pages. The pay button saves one fixed sample record, and no payment is made.
- Top-up links are in the menu, but the pages were never built. Some other menu links also lead nowhere.
- The admin form for free games does not save the uploaded HTML game file. You have to copy the file into `assets/games` and set `link_game` in the `playgames` table yourself.
- PHP 8.2 and newer will show deprecation messages, because this CodeIgniter version is older than those PHP versions.

## Credits

- [CodeIgniter 3](https://codeigniter.com/userguide3/) by the British Columbia Institute of Technology
- [Stisla](https://github.com/stisla/stisla) admin template by Muhamad Nauval Azhar
- [Metronic](https://keenthemes.com/metronic) template by Keenthemes
- Embedded games by Miniclip, Wanted 5 Games and GameFlare. Game names, characters and images belong to their owners.
- [MeizalunaWulandari](https://github.com/MeizalunaWulandari), who explained the file name fix in issue #3

If this project helped you, you can support me on Trakteer:

<a href="https://trakteer.id/syaufy" target="_blank"><img src="https://cdn.trakteer.id/images/embed/trbtn-red-5.png" height="40" alt="Trakteer Saya"></a>

## License

The MIT licence covers the owner's own code, copyright © 2022 Syauqizaidan Khairan Khalaf. The file `license.txt` is the licence of the CodeIgniter framework. Bundled themes, images, games and libraries keep their own licences.

## Ringkasan (Bahasa Indonesia)

GameINA adalah portal game berbahasa Indonesia yang dibuat dengan CodeIgniter 3 pada tahun 2020 sebagai proyek sekolah. Ada daftar game browser per kategori, akun pemain dan publisher, serta halaman admin.

**Status (Desember 2026):** tetap online sebagai referensi, tidak dikembangkan secara aktif, dan mungkin dikerjakan ulang nanti. Sebagian besar game sudah tidak bisa dimuat. Fitur toko hanya contoh dan top-up belum pernah dibuat. Jangan dipasang di internet apa adanya, karena belum aman.

**Cara menjalankan:**

1. Clone repo ini ke folder `htdocs` XAMPP, dengan nama folder `gameina`.
2. Jalankan Apache dan MySQL, buat database `gameina`, lalu import `database/gameina.sql`.
3. Jika user atau password MySQL berbeda, ubah di tiga file pada langkah 3 di atas.
4. Khusus Linux, ubah nama file controller, model dan empat file game seperti pada langkah 4 di atas. Jika tidak, akan muncul error 404.
5. Buka `http://localhost/gameina/`.

Pemain dan publisher bisa daftar sendiri. Akun contoh ada di file SQL dan password-nya harus diganti. Cara menggantinya ada di bagian Accounts.
