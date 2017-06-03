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

1. [User Permissios](User-Permissions)
1. [Admin Widget](Admin-Widget)
1. [Admin Menu](Admin-Menu)
1. [Tipe Field Form](Type-Form-Field)
1. [Kontroler] [.](Admin-Controller)
1. [Template] [.](Admin-Template)
1. Helper
    1. [Pagination](Helper-Pagination)
    1. [HTML](Helper-HTML)
    1. [Chart](Helper-Chart)