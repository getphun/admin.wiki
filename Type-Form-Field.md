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

## email

Adalah form field khusus untuk menerima email. Type email inherit dari type `text` dengan penambahan properti `icon` secara otomatis dan dengan input type di set menjadi `email`.

```php
// ./etc/config.php
...
'form-name' => [
    'email' => [
        'type'      => 'email',
        'label'     => 'Email',
        'rules'     => []
    ]
]
...
```

```php
// ./theme/admin/home/index.phtml

<?= $this->form->field('email'); ?>
```
![Checkbox](https://github.com/getphun/admin/raw/master/_doc/form-email.png)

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

## text

Adalah standar input. Opsi ini mengenal dan mengimplementasikan rules `required`, `regex`, `numeric`, `length`, dan `alnumdash`.

```php
// ./etc/config.php
...
'form-name' => [
    'regional' => [
        'type'      => 'text',
        'label'     => 'Regional',
        'rules'     => [
            'required' => true,
            ...
        ]
    ]
]
...
```

```php
// ./theme/admin/home/index.phtml

<?= $this->form->field('regional'); ?>
```
![Checkbox](https://github.com/getphun/admin/raw/master/_doc/form-text.png)

Pada kondisi tertentu, jika nilai yang di-input user mungkin bagian dari data yang diketahui, akan lebih baik jika menambahkan properti `options` yang nantinya digunakan oleh input sebagai `typeahead`.

```php
// ./etc/config.php
...
'form-name' => [
    'regional' => [
        'type'      => 'text',
        'label'     => 'Regional',
        'options'   => ['Jakarta Barat', 'Jakarta Timur', 'Jakarta Utara'],
        'rules'     => [
            'required' => true,
            ...
        ]
    ]
]
...
```

Nilai option juga bisa dikirim melalui property kedua `$this->form->field` dengan mengirim array options yang ingin diset. Contohnya `$this->form->field('regional', ['Jakarta Utara', 'Jakarta Timur']);`.

![Checkbox](https://github.com/getphun/admin/raw/master/_doc/form-text-typeahead.png)

Form type `text` juga mendukung penambahan icon di bagian depan input dengan menambahkan properti `icon`. Isikan nilai icon dengan nama font awesome tanpa prefix `fa fa-`.

```php
// ./etc/config.php
...
'form-name' => [
    'regional' => [
        'type'      => 'text',
        'label'     => 'Regional',
        'rules'     => [],
        'icon'      => 'bath' // http://fontawesome.io/icon/bath/
    ]
]
...
```

![Checkbox](https://github.com/getphun/admin/raw/master/_doc/form-text-icon.png)