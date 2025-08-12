Tema WordPress adalah sekumpulan file yang mengatur **tampilan dan layout** sebuah situs.  
Dengan membuat tema sendiri, kamu bisa menyesuaikan desain sesuai kebutuhan, dari blog sederhana hingga website profesional.

---

## 1. Struktur Dasar Tema
Setiap tema minimal harus memiliki **dua file**:

| File            | Fungsi |
| --------------- | ------ |
| `style.css`     | Berisi informasi tema & styling. |
| `index.php`     | File utama untuk menampilkan halaman. |

**Contoh struktur awal:**

thema-jago-wp/

├── style.css

└── index.php


---

## 2. Membuat style.css
Buat file `style.css` di folder tema, lalu isi dengan:
```css
/*
Theme Name: Tema Jago WP
Theme URI: https://github.com/okthapian/jago-wordpress/
Author: okthapian
Author URI: https://github.com/okthapian/
Description: Tema WordPress buatan sendiri versi pertamaku
Version: 1.0
Text Domain: thema-jago-wp
*/
```

> Bagian ini wajib agar WordPress mengenali folder sebagai tema.


## 3. Membuat index.php

Buat file `index.php` dengan isi minimal versi PHP (dinamis) atau HTML (statik).

---

### Versi Test (HTML tanpa PHP)
```php
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Judul Situs Saya</title>
</head>
<body>
    <h1>Selamat Datang di Situs Saya</h1>
    <p>Ini adalah contoh tema WordPress sederhana berbasis HTML.</p>
</body>
</html>

```

## 4. Mengaktifkan Tema
1. Salin folder tema ke `wp-content/themes/`.
2. Buka **Dashboard WordPress** → **Appearance (Tampilan)** → **Themes**.
3. Pilih tema yang baru dibuat → **Activate**.

---

## 5. Menambahkan File Tambahan
Agar tema lebih rapi, biasanya dibuat file terpisah:

| File           | Fungsi |
| -------------- | ------ |
| `header.php`   | Bagian atas halaman (logo, menu, tag `<head>`). |
| `footer.php`   | Bagian bawah halaman (copyright, script). |
| `functions.php`| Tempat menambahkan fungsi & fitur tambahan. |
| `sidebar.php`  | Sidebar dengan widget atau menu tambahan. |
| `page.php`     | Template untuk halaman statis. |
| `single.php`   | Template untuk halaman posting tunggal. |

**Contoh struktur lebih lengkap:**

thema-jago-wp/

├── style.css

├── index.php

├── header.php

├── footer.php

├── functions.php

└── sidebar.php


---

## 6. Best Practice dalam Membuat Tema
- Gunakan **tema anak (child theme)** jika memodifikasi tema yang sudah ada.
- Ikuti standar **WordPress Theme Development**.
- Pastikan tema **responsive** (mobile-friendly).
- Gunakan `wp_enqueue_style()` dan `wp_enqueue_script()` untuk memanggil CSS/JS.
- Uji kompatibilitas di berbagai browser.

---

## 7. Sumber Belajar Tambahan
- [WordPress Theme Developer Handbook](https://developer.wordpress.org/themes/)
- [Theme Review Guidelines](https://make.wordpress.org/themes/handbook/review/)

