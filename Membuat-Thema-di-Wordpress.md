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
Theme URI: https://contoh.com
Author: Nama Kamu
Author URI: https://contoh.com
Description: Tema WordPress buatan sendiri
Version: 1.0
License: GNU General Public License v2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html
Text Domain: tema-saya
*/
