Adalah helper yang menyediakan kalkulasi pagination. Helper ini terload otomatis dan terdaftar secara global.

## calculate_pagination($page, $rpp, $total[, $pts=10[, $conds=[][, $prev_label='&#171;'[, $next_label='&#187;']]]])

Adalah satu-satunya fungsi yang dibawa oleh helper pagination.

/**
 * @param integer $page Adalah halaman sekarang, dimulai dari 1.
 * @param integer $rpp Adalah total item per halaman.
 * @param integer $total Adalah total semua item.
 * @param integer $pts Adalah total pagination link yang akan ditampilkan.
 * @param array $conds Adalah tambahan query string pada link.
 * @param string $prev_label adalah label yang akan digunakan untuk tombol prev.
 * @param string $next_label adalah label yang akan digunakan untuk tombol next.
 * @return array label-link pair
 */