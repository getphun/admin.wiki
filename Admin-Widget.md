Adalah fitur widget yang akan ditambahkan di halaman depan admin. Masing-masing widget didaftarkan di konfigurasi aplikasi pada level `admin->widget` yang berisi nama widget, `handler`, `position`, ukuran, dan permission. Contoh di bawah adalah contoh sederhana cara mendaftarkan widget baru:

```php
// ./etc/config.php

return [
    'name' => 'Phun',
    ...
    'admin' => [
        'widget' => [
            'all-posts' => [
                'width' => 'col-md-2',
                'position' => 'top',
                'perms' => 'read_post',
                'handler' => 'Core\\Widget\\Home::allPosts'
            ]
        ]
    ]
];
```

Dengan struktur di atas, maka widget dengan nama `all-posts` akan ditambahkan di halaman depan admin jika user memiliki permissions `read_post` dengan lebar `col-md-2`. Widget ini ditambahkan pada bagian lokasi `top` widget.

Widget tersebut digenerase dengan memanggil class `Core\Wiget\Home` dengan static method `allPosts`.

## Position

Ada 5 tempat widget yang disediakan oleh admin home. Posisi tersebut adalah sebagai berikut:

```
+------------------------------------------------------------+
|                         top(.row)                          |
+------------------------------------------------------------+

+-----------------------+--------------------+---------------+
|      middle-left      |    middle-center   | middle-right  |
|      (col-md-5)       |     (col-md-4)     |  (col-md-3)   |
+------------------------------------------------------------+

+------------------------------------------------------------+
|                         bottom(.row)                       |
+------------------------------------------------------------+
```

Tidak ada ketentuan widget yang mana yang akan ditampilkan lebih dulu, oleh karena itu sebaiknya pastikan widget tersebut tidak merusak keberadaan widget lain.

## Handler

Adalah class yang memiliki static method yang akan dipanggil ketika admin akan menggenerasi widget untuk home. Class ini *boleh* dan tidak harus extends dari `AdminWidget`. Disarankan extends dari class ini untuk mempermudah generasi beberapa widget standar.

Contoh di bawah adalah contoh sederhana pembuatan handler widget:

```php
<?php
/**
 * Comment
 */

namespace Core\Widget;

class Home extends \AdminWidget
{
    static function allPosts(){
        return self::wNumber('1.000', 'All Posts');
    }

    static function myPosts(){
        $html = '<div class="bg-primary">';
        $html.= 'Widget content';
        $html.= '</div>';

        return $html;
    }
}
```

![Checkbox](https://github.com/getphun/admin/raw/master/_doc/widget-general.png)