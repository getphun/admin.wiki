Pembatasan akses masing-masing user ditentukan oleh perms yang mereka miliki. Semua data permission disimpan di tabel `user_perms`, sementara data permissions yang masing-masing user miliki disimpan di tabel `user_perms_chain`. Khusus untuk user dengan id 1 akan secara otomatis memiliki semua permissins yang terdaftar.

Modul admin menambah satu service dengan nama `can_i` yang bisa diakses dari kontroler dengan perintah `$this->can_i->{perms}`.

Untuk mengecek jika user yang sedang login memiliki akses `read_admin`, silahkan ekseskusi perintah `$this->can_i->read_admin`.