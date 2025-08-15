`WP_Query` tidak selalu harus dipakai dengan `while` dan `the_post()`.  
Kalau hanya butuh data mentah, kita bisa langsung ambil dari `$query->posts`.
ini lebih efisien dan secara performa lebih cepat

---

## 🔹 Contoh Query Sederhana

Ambil 5 Post Terbaru
```php
<?php
$args = [
    'post_type'      => 'post', // tipe post
    'posts_per_page' => 5,      // jumlah post
    'orderby'        => 'date',
    'order'          => 'DESC'
];

$query = new WP_Query($args);

foreach ($query->posts as $post) {
    echo '<h2>' . $post->post_title . '</h2>';
    echo '<p>' . wp_trim_words($post->post_content, 20) . '</p>';
}
?>

```

Ambil semua kategori
```
<?php
$categories = get_terms([
    'taxonomy'   => 'category',
    'hide_empty' => false
]);

foreach ($categories as $cat) {
    echo '<p>' . $cat->term_id . ' — ' . $cat->name . '</p>';
}
?>
```

##  Kelebihan Cara Ini
- ✅ Lebih singkat (tanpa `while` dan `the_post()`).
- ✅ Data berupa objek `WP_Post` yang bisa langsung diakses.
- ✅ Cocok untuk query ringan atau kebutuhan custom.

---

## Properti yang Sering Dipakai
- `$post->ID` — ID post  
- `$post->post_title` — Judul post  
- `$post->post_content` — Isi post  
- `$post->post_excerpt` — Ringkasan post  
- `$post->post_date` — Tanggal post  

---

📖 **Referensi:** [WP_Query – Developer Handbook](https://developer.wordpress.org/reference/classes/wp_query/)

