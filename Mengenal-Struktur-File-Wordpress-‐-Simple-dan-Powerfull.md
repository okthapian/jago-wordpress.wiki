# Mengenal Struktur File WordPress – Simple dan Powerful

WordPress terkenal sebagai CMS (Content Management System) yang **mudah digunakan**, tapi di balik tampilannya yang ramah pengguna, ia memiliki struktur file yang rapi dan fleksibel.  
Memahami susunannya akan membantu kamu mengelola, memodifikasi, dan mengoptimalkan situs dengan lebih efisien.

---

## 1. Folder Utama WordPress
Setelah instalasi WordPress, kamu akan menemukan tiga folder utama di **root directory**:

| Folder        | Fungsi Utama |
| ------------- | ------------ |
| **wp-admin**  | Berisi file untuk mengatur area admin (dashboard). |
| **wp-content**| Tempat semua konten kustom kamu, seperti tema, plugin, dan media. |
| **wp-includes** | Berisi file inti (core) dan fungsi dasar WordPress. |

> **Tips:** Hindari mengutak-atik `wp-admin` dan `wp-includes` secara langsung, karena setiap update WordPress akan menimpa perubahan.

---

## 2. File Penting di Root
Selain folder, ada beberapa file penting di level root:

| File           | Fungsi |
| -------------- | ------ |
| `index.php`    | Pintu masuk utama WordPress. |
| `wp-config.php`| File konfigurasi utama, termasuk pengaturan database. |
| `.htaccess`    | File server Apache untuk pengaturan URL (permalink) dan keamanan. |
| `license.txt`  | Lisensi WordPress (GPL). |
| `readme.html`  | Informasi singkat tentang versi WordPress. |

---

## 3. Fokus di wp-content
Bagian yang paling sering kamu utak-atik adalah **wp-content**:

| Subfolder     | Fungsi |
| ------------- | ------ |
| **themes/**   | Tempat tema (template) situs kamu. |
| **plugins/**  | Tempat semua plugin yang menambah fitur. |
| **uploads/**  | Menyimpan gambar, video, dan file media lainnya. |

---

## 4. Alur Kerja Sederhana
1. **Pengunjung** membuka URL situs.
2. **index.php** memanggil file inti WordPress.
3. File inti memuat **tema** dari `wp-content/themes/`.
4. Tema memanggil **plugin** jika ada.
5. Konten diambil dari **database** sesuai permintaan.

---

## 5. Kenapa Disebut Powerful?
- **Fleksibel** → Bisa dipakai untuk blog, toko online, atau portal berita.
- **Ekosistem Besar** → Ribuan tema & plugin siap pakai.
- **Open Source** → Bisa dimodifikasi bebas.
- **Struktur Modular** → Aman di-update tanpa merusak konten.

---

## 6. Best Practice
- **Jangan ubah file inti** (`wp-admin`, `wp-includes`).
- Simpan semua kustomisasi di **tema anak (child theme)**.
- Rutin backup **wp-content** dan database.
- Gunakan plugin seperlunya untuk menjaga performa.

---

Dengan memahami struktur file WordPress, kamu akan lebih percaya diri dalam mengelola situs dan menghindari kesalahan yang bisa bikin pusing.  
WordPress memang **simple**, tapi kemampuannya **powerful** jika kamu tahu cara memanfaatkannya.
