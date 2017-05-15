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

## radio

Adalah type form yang menyediakan beberapa opsi dalam bentuk radio. Opsi ini membutuhkan properti `options` dari konfigurasi atau bisa juga dari `form->field` parameter.

```php
// ./etc/config.php
...
'form-name' => [
    'religion' => [
        'type'      => 'radio',
        'label'     => 'Religion',
        'options'   => [
            'islam'     => 'Islam',
            'kristen'   => 'Kristen', 
            'protestan' => 'Protestan',
            'hindu'     => 'Hindu',
            'budha'     => 'Budha'
        ],
        'rules'     => []
    ]
]
...
```

```php
// ./theme/admin/home/index.phtml

// Gunakan standar options
<?= $this->form->field('religion'); ?>

<?php
// Gunakan options custom
$opts = [
    'islam' => 'Islam',
    'kristem' => 'Kristen'
];
echo $this->form->field('religion', $opts);
?>
```
![Checkbox](https://github.com/getphun/admin/raw/master/_doc/form-radio.png)