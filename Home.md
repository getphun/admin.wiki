Modul ini memungkinkan suatu aplikasi memiliki halaman admin. Modul admin berjalan di gate `admin`, sehingga aplikasi perlu mendaftarkan satu gate baru dengan nama `admin`.

```php
// ./etc/config.php

return [
    'name' => 'Phun',
    ...
    'gates' => [
        'admin' => [
            'path' => '/admin'
        ]
    ]
];
```

Pembatasan akses masing-masing user ditentukan oleh perms yang mereka miliki. Semua data permission disimpan di tabel `user_perms`, sementara data permissions yang masing-masing user miliki disimpan di tabel `user_perms_chain`. Khusus untuk user dengan id 1 akan secara otomatis memiliki semua permissins yang terdaftar.

1. [User Permissios] [.](User-Permissions)
1. [Admin Widget] [.](Admin-Widget)
1. [Admin Menu] [.](Admin-Menu)
1. [Tipe Field Form] [.](Type-Form-Field)
1. [Kontroler] [.](Admin-Controller)
1. [Template] [.](Admin-Template)