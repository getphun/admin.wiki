Adalah helper yang menggenerasi chart bedasarkan konfigurasi yang diberika. Untuk membentuk suatu chart pada suatu halaman, tambahan tag `script` dengan type `application/chart` dan tambahan atribut `data-size` untuk menentukan ukuran
chart.

Atribute `data-size` digunakan hanya untuk menentukan ukuran tinggi chart. Lebar chart mengambil ukuran dari parent nya. Nilai yang diterima atribut ini adalah `wide` untuk ukuran chart 16/9 dan nilai selain itu untuk membentuk ukuran chart kotak.

Tag ini hanya bisa di-render jika ditampilkan di halaman admin.

Contoh di bawah adalah contoh sederhana membuat sebuah pie chart:

```html
<script type="application/chart" data-size="square">
{
    "type": "pie",
    "data": {
        "datasets": [
            {
                "data": [70,86,7,97,70],
                "backgroundColor": [
                    "rgb(255,99,132)",
                    "rgb(255,159,64)",
                    "rgb(255,205,86)",
                    "rgb(75,192,192)",
                    "rgb(54,162,235)"
                ],
                "label": "Dataset 1"
            }
        ],
        "labels": [
            "Red",
            "Orange",
            "Yellow",
            "Green",
            "Blue"
        ]
    },
    "options": {
        "responsive": true
    }
}
</script>
```

Contoh di atas akan menghasilkan chart seperti di bawah:

![Checkbox](https://github.com/getphun/admin/raw/master/_doc/chart-generator.png)

Perlu diketahui bahwa isi dari script ini harus valid JSON. Sebaiknya gunakan fungsi `json_encode` milik PHP untuk menggenerasinya. Dokumentasi lengkap tentang konfigurasi chart bisa dilihat di dokumentasi [Chart.js](http://www.chartjs.org/docs/latest/).