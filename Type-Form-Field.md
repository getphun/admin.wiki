Modul `admin` datang dengan berbagai form field type yang siap digunakan. Konfigurasi form menggunakan struktur konfigurasi modul `form`. Beberapa type form field yang dikenal modul ini adalah:

## checkbox

Membuat form dengan type checkbox.

```php
...
'form-name' => [
    'featured' => [
        'type'    => 'checkbox',
        'label'   => 'Featured',
        'rules'   => []
    ]
]
...
```

```php
// view
<?= $this->form->field('featured'); ?>
```