Semua admin menu didaftarkan di konfigurasi aplikasi. Ada dua bagian menu di admin ini, di sidebar kiri dan diatas. Sidebar kiri menyimpan parent manu, sementara di atas menyimpan daftar sub-menu.

Contoh di bawah adalah cara pendaftaran parent dan submenu di konfigurasi aplikasi:

```php
// ./etc/config.php

return [
    'name' => 'Phun',
    ...
    'admin' => [
        'menu' => [
            'post' => [
                'label' => 'Post',
                'icon'  => 'newspaper-o',
                'order' => 10,
                'perms' => 'read_post',
                'target'=> 'adminPost',
                'submenu' => [
                    'post-category' => [
                        'label' => 'Category',
                        'order' => 2,
                        'target' => 'adminPostCategory',
                        'perms' => 'read_post_category',
                        'separator' => true
                    ]
                ]
            ]
        ]
    ]
];
```

Properti `icon` menyimpan icon yang akan digunakan untuk parent manu. Hanya parent menu yang memiliki properti ini.

Properti `order` digunakan untuk mengurutkan tampilan menu.

Properti `perms` digunakan untuk filter menu yang akan ditampilkan untuk user yang sedang login. Jika user tidak memiliki perms untuk mengakses parent menu, tapi memiliki perms untuk mengakses submenu, maka parent manu akan tetap ditampilkan dengan link ke submenu.

Properti `target` adalah nama router yang akan digunakan ketika user meng-klik menu tersebut.

Properti `submenu` menyimpan semua data sub-menu.

Properti `separator` adalah opsi untuk menambahkan separator sebelum menu tersebut.