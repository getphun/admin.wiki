Adalah helper yang menyediakan kalkulasi pagination. Helper ini terload otomatis dan terdaftar secara global.

## calculate_pagination()

Adalah satu-satunya fungsi yang dibawa oleh helper pagination.

```php
/**
 * @param integer $page Adalah halaman sekarang, dimulai dari 1.
 * @param integer $rpp Adalah total item per halaman.
 * @param integer $total Adalah total semua item.
 * @param integer $pts Adalah total pagination link yang akan ditampilkan. Default 10.
 * @param array $conds Adalah tambahan query string pada link. Default [].
 * @param string $prev_label adalah label yang akan digunakan untuk tombol prev. Default &#171;.
 * @param string $next_label adalah label yang akan digunakan untuk tombol next. Default &#187;.
 * @return array label-link pair
 */

$pages = calculate_pagination(1, 12, 20);
deb($pages);
// Array
// (
//     [&#171;] => #
//     [1] => #
//     [2] => ?page=2
//     [&#187;] => ?page=2
// )
```