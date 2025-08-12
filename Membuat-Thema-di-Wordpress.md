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

mytheme/

├── style.css

└── index.php


---

## 2. Membuat style.css
Buat file `style.css` di folder tema, lalu isi dengan:
```css
/*
Theme Name: Tema Saya
Theme URI: https://github.com/okthapian/jago-wordpress/
Author: okthapian
Author URI: https://github.com/okthapian/
Description: Tema WordPress buatan sendiri versi pertamaku
Version: 1.0
Text Domain: tema-saya
*/
```

> Bagian ini wajib agar WordPress mengenali folder sebagai tema.