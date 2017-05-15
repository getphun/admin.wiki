Modul `admin` datang dengan berbagai form field type yang siap digunakan. Konfigurasi form menggunakan struktur konfigurasi modul `form`. Beberapa type form field yang dikenal modul ini adalah:

## checkbox

Membuat form dengan type checkbox. Satu-satunya form-validation rule yang dikenal oleh type ini adalah `required`.

```php
// ./etc/config.php
...
'form-name' => [
    'featured' => [
        'type'    => 'checkbox',
        'label'   => 'Featured',
        'rules'   => [
            'required' => true
        ]
    ]
]
...
```

```php
// ./theme/admin/home/index.phtml

<?= $this->form->field('featured'); ?>
```
![Checkbox](https://github.com/getphun/admin/raw/master/_doc/form-checkbox.png)