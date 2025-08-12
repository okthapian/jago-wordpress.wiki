Panduan lengkap untuk menguasai WordPress mulai dari dasar hingga tingkat lanjut.
Di sini kamu akan belajar langkah demi langkah, dari instalasi, kustomisasi, hingga teknik optimasi tanpa plugin.
Cocok untuk pemula maupun yang ingin memperdalam skill menjadi jago WordPress.

## Persiapan Awal

Sebelum menginstal WordPress, pastikan kamu sudah menyiapkan beberapa kebutuhan berikut:
* Code Editor – Disarankan menggunakan Visual Studio Code untuk mengedit file WordPress.
* Web Server Lokal – Gunakan Laragon agar bisa menjalankan WordPress di komputer tanpa koneksi internet.
* Browser Modern – Chrome, Firefox, atau Edge untuk menguji website.
* Akses Internet – Untuk mengunduh WordPress dan resource pendukung.
* Sedikit Waktu & Kopi ☕ – Belajar sambil santai biar fokus.

## Instalasi Wordpress
1. Download wordpress terlebih dahulu di situs resmi Wordpress [Download WordPress](https://wordpress.org/latest.zip)
2. Extract ke dalam folder project anda, dalam hal ini saya meletakkanya di laragon/www/jago-wp
![Letak directory wp](https://raw.githubusercontent.com/okthapian/jago-wordpress/refs/heads/main/Screenshoot/directori-jago-wp.png)
3. setelah anda siap dengan program wp diatas, lalu anda di haruskan untuk menghubungkan Wordpress anda dengan database yang anda buat, dalam hal ini saya memakai mysql phpmyadmin, saya menamakan db saya dengan nama **db-jago-wp**
![buat db](https://raw.githubusercontent.com/okthapian/jago-wordpress/refs/heads/main/Screenshoot/create%20db%20jago%20wp.png)
4. Siapkan beberapa hal yang harus anda catat, diantaranya
* Nama Host : biasanya localhost
* Nama database: db-jago-wp [database yang kamu buat untuk penyimpanan data wp mu]
* Nama User: defaultnya biasanya root
* Password: password akun database anda (jika default biasanya kosong)
5. Buka VS Code atau editor lainnya, dan buat File baru bernama wp-config.php, isikan apa yang ada dalam wp-config-sample.php ke dalam wp-config.php, atau cara mudahnya, rename saja wp-config-sample.php menjadi wp-config.php. lihat gambar di bawah ini
![VS Code](https://raw.githubusercontent.com/okthapian/jago-wordpress/refs/heads/main/Screenshoot/buka%20project%20di%20VS%20code.png)
![Set Wp Config](https://raw.githubusercontent.com/okthapian/jago-wordpress/refs/heads/main/Screenshoot/set%20wp%20config.png)
6. Setelah wp-config sudah anda setting, maka selanjutnya adalah kunjungi directory anda di browser, pada poin 1 saya menaruh project saya di jago-wp, maka saya akan mengunjungi http://jago-wp.coom/wp-admin (saya pakai laragon dengan custom host) , jika anda pakai xampp atau tanpa setting host bisa juga kunjungi dengan http:localhost/jago-wp/wp-admin
![Laragon Host](https://raw.githubusercontent.com/okthapian/jago-wordpress/refs/heads/main/Screenshoot/Setting%20laragon%20host.png)
Jika wp config anda benar dan database sudah terhubung, maka akan muncul form seperti ini
![Mulai Install](https://raw.githubusercontent.com/okthapian/jago-wordpress/refs/heads/main/Screenshoot/install%20wp-%20set%20name%20and%20admin%20login.png)
7. Isi form sesuai apa yang diminta, lalu klik install wordpress, jika sukses maka lanjut ke form login, dan jika login anda sukses maka anda akan diarahkan di halaman dashboard. jika tampilan anda seperti ini , artinya instalasi berhasil, dan anda sukses login, halaman admin berhasil dibuat.
![Sukses](https://raw.githubusercontent.com/okthapian/jago-wordpress/refs/heads/main/Screenshoot/sukses%20install%20dan%20login.png)


## Sudahkan kamu siap membuat thema WP pertamamu tanpa Plugin??
Jangan ragu, ikuti saja tutorial ini. Simpel, praktis dan to the point, hehe, langsung saja :)