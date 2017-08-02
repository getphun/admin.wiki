Modul `admin` datang dengan berbagai form field type yang siap digunakan. Konfigurasi form menggunakan struktur konfigurasi modul `form`. Beberapa type form field yang dikenal modul ini adalah:

1. [checkbox](#checkbox)
1. [checkbox-multiple](#checkbox-multiple)
1. [checkbox-tree](#checkbox-tree)
1. [date](#date)
1. [file](#file)
1. [hidden](#hidden)
1. [location](#location)
1. [multiple-ajax](#multiple-ajax)
1. [multiple-file](#multiple-file)
1. [radio](#radio)
1. [radio-tree](#radio-tree)
1. [select](#select)
1. [select-ajax](#select-ajax)
1. [text](#text)
1. [textarea](#textarea)
1. [wysiwyg](#wysiwyg)

## checkbox

Membuat form dengan type checkbox. Satu-satunya form-validation rule yang dikenal oleh type ini adalah `required`.

```php
// ./etc/config.php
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
// ./theme/admin/home/index.phtml

<?= $this->form->field('featured'); ?>
```
![checkbox](https://github.com/getphun/admin/raw/master/_doc/form-checkbox.png)

## checkbox-multiple

Membuat form dengan multiple checkbox. Type ini cocok untuk pemilihan beberapa object sekaligus.

```php
// ./etc/config.php
...
'form-name' => [
    'tag' => [
        'type'    => 'checkbox-multiple',
        'label'   => 'Tags',
        'rules'   => []
    ]
]
...
```

```php
// ./theme/admin/home/index.phtml

$tags = [];
for($i=1; $i<10; $i++)
    $tags[$i] = 'Item #' . $i;

<?= $this->form->field('tag', $tags); ?>
```
![checkbox multiple](https://github.com/getphun/admin/raw/master/_doc/form-checkbox-multiple.png)

## checkbox-tree

Adalah form dengan koleksi checkbox dalam bentuk tree. Form ini memungkinkan pemilihan beberapa object yang memiliki parent sekaligus.

```php
// ./etc/config.php
...
'form-name' => [
    'category' => [
        'type'      => 'checkbox-tree',
        'label'     => 'Categories',
        'rules'     => []
    ]
]
...
```

```php
// ./theme/admin/home/index.phtml

<?php
// Gunakan options custom
$opts = [
    ['id' => 1,  'name' => 'Item #1',  'parent' => 0],
    ['id' => 5,  'name' => 'Item #5',  'parent' => 1],
    ['id' => 7,  'name' => 'Item #7',  'parent' => 5],
    ['id' => 14, 'name' => 'Item #14', 'parent' => 7],
    ['id' => 24, 'name' => 'Item #24', 'parent' => 7],
    ['id' => 9,  'name' => 'Item #9',  'parent' => 5],
    ['id' => 15, 'name' => 'Item #15', 'parent' => 9],
];
echo $this->form->field('category', $opts);
?>
```

![checkbox tree](https://github.com/getphun/admin/raw/master/_doc/form-checkbox-tree.png)

## date

Adalah type field yang menerima input date dengan format `Y-m-d`.

```php
// ./etc/config.php
...
'form-name' => [
    'birthday' => [
        'type'      => 'date',
        'label'     => 'Birthday',
        'rules'     => [
            'date'      => 'Y-m-d'
        ]
    ]
]
...
```

```php
// ./theme/admin/home/index.phtml

<?= $this->form->field('birthday'); ?>
```
![date](https://github.com/getphun/admin/raw/master/_doc/form-date.png)

### Varian datetime

Field dengan type `datetime` akan secara otomatis menerima opsi jam. Hasil dari
input ini adalah dalam format `Y-m-d H:i:s`.

```php
// ./etc/config.php
...
'form-name' => [
    'published' => [
        'type'      => 'datetime',
        'label'     => 'Published',
        'rules'     => [
            'date'      => 'Y-m-d'
        ]
    ]
]
...
```

```php
// ./theme/admin/home/index.phtml

<?= $this->form->field('published'); ?>
```

![datetime](https://github.com/getphun/admin/raw/master/_doc/form-datetime.png)

### Varian month

Field engan type `month` menerima input bulan dan tahun saja.

```php
// ./etc/config.php
...
'form-name' => [
    'month' => [
        'type'      => 'month',
        'label'     => 'Published',
        'rules'     => [
            'date'      => 'H:i:s'
        ]
    ]
]
...
```

```php
// ./theme/admin/home/index.phtml

<?= $this->form->field('month'); ?>
```

![month](https://github.com/getphun/admin/raw/master/_doc/form-month.png)

### Varian time

Field engan type `time` menerima input jam saja dalam format `H:i:s`.

```php
// ./etc/config.php
...
'form-name' => [
    'time' => [
        'type'      => 'time',
        'label'     => 'Published',
        'rules'     => [
            'date'      => 'H:i:s'
        ]
    ]
]
...
```

```php
// ./theme/admin/home/index.phtml

<?= $this->form->field('time'); ?>
```

![time](https://github.com/getphun/admin/raw/master/_doc/form-time.png)

## file

Adalah fiel type yang memungkinkan user memilih file yang pernah diupload atau
mengupload file baru.

```php
// ./etc/config.php
...
'form-name' => [
    'avatar' => [
        'type'      => 'file',
        'label'     => 'Avatar',
        'rules'     => [
            'file'      => 'image/*'
        ]
    ]
]
...
```

```php
// ./theme/admin/home/index.phtml

<?= $this->form->field('avatar'); ?>
```
![multiple ajax](https://github.com/getphun/admin/raw/master/_doc/form-file.png)

## hidden

Adalah standar input hidden. Seperti namanya, type ini akan menghasilkan input
type hidden sehingga tidak akan terlihat oleh user.

```php
// ./etc/config.php
...
'form-name' => [
    'protected' => [
        'type'      => 'hidden',
        'label'     => 'Protected',
        'rules'     => []
    ]
]
...
```

```php
// ./theme/admin/home/index.phtml

<?= $this->form->field('protected'); ?>
```

## location

Adalah field type untuk menambil atau menentukan koordinat suatu lokasi dengan
hasil `latitude,longitude` dimana `latitude` dan `longitude` bersifat `float`.

```php
// ./etc/config.php
...
'form-name' => [
    'location' => [
        'type'      => 'location',
        'label'     => 'Location',
        'rules'     => []
    ]
]
...
```

```php
// ./theme/admin/home/index.phtml

<?= $this->form->field('place'); ?>
```

![multiple ajax](https://github.com/getphun/admin/raw/master/_doc/form-location.png)

## multiple-ajax

Adalah field type yang mengambil beberapa object dari ajax dan menyimpannya dalam
satu array input. Type ini cocok untuk memilih beberapa object dalam satu field
dimana opsi untuk field tersebut terlalu banyak sehingga akan memberatkan jika 
harus menampilkan semua data sekaligus.

```php
// ./etc/config.php
...
'form-name' => [
    'contributer' => [
        'type'      => 'multiple-ajax',
        'label'     => 'Contributors',
        'source'    => 'adminUserFilter',
        'rules'     => []
    ]
]
...
```

```php
// ./theme/admin/home/index.phtml

<?= $this->form->field('contributer'); ?>
```
![multiple ajax](https://github.com/getphun/admin/raw/master/_doc/form-multiple-ajax.png)

## multiple-file

Adalah type field yang menerima banyak file dalam satu field. Field type ini cocok
untuk mengambil beberapa file gambar untuk mengisi kolom preview suatu produk.

```php
// ./etc/config.php
...
'form-name' => [
    'preview' => [
        'type'      => 'multiple-file',
        'label'     => 'Preview',
        'rules'     => [
            'file'      => 'image/*'
        ]
    ]
]
...
```

```php
// ./theme/admin/home/index.phtml

<?= $this->form->field('preview'); ?>
```
![multiple file](https://github.com/getphun/admin/raw/master/_doc/form-multiple-file.png)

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
![radio](https://github.com/getphun/admin/raw/master/_doc/form-radio.png)

## radio-tree

Adalah type form yang menyediakan opsi radio dengan bentuk tree. Masing-masing item
harus memiliki properti `id` untuk value, `name` untuk label, dan `parent` untuk
menentukan berada dibawah item siapa dia disimpan.

```php
// ./etc/config.php
...
'form-name' => [
    'parent' => [
        'type'      => 'radio-tree',
        'label'     => 'Parent',
        'rules'     => []
    ]
]
...
```

```php
// ./theme/admin/home/index.phtml

<?php
// Gunakan options custom
$opts = [
    ['id' => 1, 'name' => 'Item #1', 'parent' => 0],
    ['id' => 2, 'name' => 'Item #2', 'parent' => 0],
    ['id' => 9, 'name' => 'Item #9', 'parent' => 2],
    ['id' => 11, 'name' => 'Item #11', 'parent' => 9],
    ['id' => 12, 'name' => 'Item #12', 'parent' => 9],
    ['id' => 21, 'name' => 'Item #21', 'parent' => 9],
    ['id' => 22, 'name' => 'Item #22', 'parent' => 9],
];
echo $this->form->field('parent', $opts);
?>
```
![radio tree](https://github.com/getphun/admin/raw/master/_doc/form-radio-tree.png)

## select

Adalah type field untuk menggenerasi select. Properti `options` atau parameter ke dua dari fungsi `$this->form->field` harus terisi.

```php
// ./etc/config.php
...
'form-name' => [
    'status' => [
        'type'      => 'select',
        'label'     => 'Status',
        'options'   => [
            '1' => 'Deleted',
            '2' => 'Unverified',
            '3' => 'Verified',
            '4' => 'Official'
        ],
        'rules'     => []
    ]
]
...
```

```php
// ./theme/admin/home/index.phtml

<?= $this->form->field('status'); ?>

<?php
// Options dari parameter kedua
$opts = ['1' => 'Deleted', '2' => 'Unverified'];
echo $this->form->field('status', $opts);
?>
```
![select](https://github.com/getphun/admin/raw/master/_doc/form-select.png)

## select-ajax

Adalah tipe select field dimana sumber data diambil dari ajax. Tipe field ini cocok
untuk memilih object yang mungkin sangat banyak sehingga akan terlalu berat jika
harus menampilkan semuanya.

```php
// ./etc/config.php
...
'form-name' => [
    'user' => [
        'type'    => 'select-ajax',
        'label'   => 'User',
        'source'  => 'adminUserFilter',
        'rules'   => []
    ]
]
...
```

```php
// ./theme/admin/home/index.phtml

<?= $this->form->field('user'); ?>
```

![select ajax](https://github.com/getphun/admin/raw/master/_doc/form-select-ajax.png)

Properti `source` harus diisi dengan nilai nama router yang akan dipanggil ketika
mencari opsi select.

Data yang diharapkan pengembalian server adalah sebagai berikut:

```json
{
    "data": {
        "1": "Iqbal Fauzi"
    }
}
```

Dimana `1` adalah nilai yang akan dikirim berbarengan form, dan `Iqbal Fauzi` adalah
label yang ditampilkan ke user.

## text

Adalah standar form input. Opsi ini mengenal dan mengimplementasikan rule `required`, `regex`, `numeric`, `length`, dan `alnumdash`. Type ini memiliki beberapa varian seperti `email`, `color`, `url`, `number`, `password`, `search`, dan `tel`, yang artinya type-type tersebut bisa diset menjadi properti `type` di form field type.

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
![text](https://github.com/getphun/admin/raw/master/_doc/form-text.png)

### Slugify

Type text menerima atribut `data-slug="#other-field"` agar menjadikannya autofill dengan konten teks slug dari field lain. Menambahkan attribute `data-slug` pada type text akan membuat field ini mendengarkan nilai field lain dan mengisinya dengan konten slug dari nilai field lain pada setiap perubahan nilai field referensinya. Nilai atribut `data-slug` diisi dengan selector ke field input lain.

Data atribut bisa juga ditambahkan dari konfigurasi form:

```php
'form-name' => [
    'regional' => [
        'type'      => 'text',
        'label'     => 'Regional',
        'attrs'     => [
            'data-slug' => '#field-title'
        ],
        'rules'     => [
            'required' => true,
            ...
        ]
    ]
]
```

### Properti options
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

![text typeahead](https://github.com/getphun/admin/raw/master/_doc/form-text-typeahead.png)

Atau, jika nilai opsi tersebut sudah pernah didefinisikan di form lain, nilai `options` juga bisa mengarah ke form tersebut:

```php
// ./etc/config.php
...
'form-name' => [
    'regional' => [
        'type'      => 'text',
        'label'     => 'Regional',
        'options'   => 'user-address.regional',
        'rules'     => [
            'required' => true,
            ...
        ]
    ]
]
...
```

### Properti icon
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

![text icon](https://github.com/getphun/admin/raw/master/_doc/form-text-icon.png)

### Varian email

Ketika properti `type` diubah menjadi `email`, maka secara otomatis attribute type pada input diubah menjadi `email` dan properti `icon` diset secara otomatis oleh system.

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

![email](https://github.com/getphun/admin/raw/master/_doc/form-email.png)

## textarea

Adalah type field untuk menggenerasi textarea. Type ini mengenal dan mengimplementasikan form rule `length` dan `required`.

```php
// ./etc/config.php
...
'form-name' => [
    'about' => [
        'type'      => 'textarea',
        'label'     => 'About',
        'rules'     => []
    ]
]
...
```

```php
// ./theme/admin/home/index.phtml

<?= $this->form->field('about'); ?>
```
![textarea](https://github.com/getphun/admin/raw/master/_doc/form-textarea.png)

## wysiwyg

Adalah type field untuk menggenerasi tinymce.

```php
// ./etc/config.php
...
'form-name' => [
    'content' => [
        'type'      => 'wysiwyg',
        'label'     => 'Content',
        'rules'     => []
    ]
]
...
```

```php
// ./theme/admin/home/index.phtml

<?= $this->form->field('content'); ?>
```
![wysiwyg](https://github.com/getphun/admin/raw/master/_doc/form-wysiwyg.png)