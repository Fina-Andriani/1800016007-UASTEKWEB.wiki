Pertama membuat project baru dengan nama arsip-penduduk  menggunakan command line(cmd)
 ![1](https://user-images.githubusercontent.com/62319630/88451106-67bf1a80-ce7e-11ea-8dec-457455d79795.JPG)

Selanjutnya Membuka browser dan arahkan ke alamat localhost:4200. Artinya sistem Angular membuat server portable yang dapat diakses pada alamat domain localhost dengan port 4200.
![2](https://user-images.githubusercontent.com/62319630/88451107-6988de00-ce7e-11ea-9830-65d355c83be7.JPG)
 
Kemudian, memasang template dengan menggunakan material desain , yaitu menggunakan perintah ng add @angular/material
Kemudian MD akan  memberikan pilihan untuk tema yang akan digunakan. MD memberikan 4 pilihan tema yang dapat kita pilih. Selain pilihan tema, MD juga menyediakan pilihan untuk memasukkan library untuk animasi.
![3](https://user-images.githubusercontent.com/62319630/88451108-6a217480-ce7e-11ea-8d43-26b4299e2f2d.JPG)

 ### **Membuat Material Design**
Lalu, menerapkan template aplikasi, Memasukkan modul komponen Material Desain kedalam modul app.module.ts
Buka file app.module.ts dan import modul maerial desain seperti pada kode program berikut:
![4](https://user-images.githubusercontent.com/62319630/88451109-6aba0b00-ce7e-11ea-9c6a-1c15b7f13db9.JPG)
![5](https://user-images.githubusercontent.com/62319630/88451110-6b52a180-ce7e-11ea-9df7-3d8f93da6956.JPG)

### # **MEMBUAT MODULE**
Selanjutnya membuat module dan komponen baru untuk halaman-halaman yang akan dibuat pada desain aplikasi 

perintahnya :

**ng g module penduduk**

**ng g c login**

**ng g c tambah-data**

**ng g c detail-penduduk**

**ng g c dialog-konfirmasi**

**ng g c api service**

***

Struktur File Keseluruhan

berikut ini adalah struktur file secara keseluruhan

![1](https://user-images.githubusercontent.com/62319630/88510905-23628480-d00e-11ea-8af5-c7653197ebff.JPG)

![2](https://user-images.githubusercontent.com/62319630/88510923-2a899280-d00e-11ea-984e-657fa87314b1.JPG)

**Membuat Form Login**

Kemudian buka file app.routing-module.ts dan sesuaikan kode menjadi seperti berikut:
Halaman akan diarahkan ke path login jika tidak ada path yang terdeteksi. Sementara itu, path login akan mengarah ke komponen LoginComponent. Sehingga secara default halaman yang terbuka adalah halaman login. Karena router ini dimasukkan dalam module AppModule maka itu artinya halaman login.component.html akan ditampilkan didalam <router-outlet> yang berada didalam app.component.ts.
Terdapat tambahan loadChildren yang berfungsi untuk menghubungkan sebuah path dengan modul lain yakniPendudukModule. Artinya, jika path /penduduk aktif maka modul PendudukModule juga akan aktif.

![1a](https://user-images.githubusercontent.com/62319630/88510965-3aa17200-d00e-11ea-9504-0ed490bddbdb.JPG)

Selanjutnya, membuka file login.component.ts dan sesuaikan kode menjadi seperti berikut:

![1d](https://user-images.githubusercontent.com/62319630/88538347-6b4ad100-d039-11ea-9577-ec455ca7290c.JPG)

berikutnya buka file login.component.html:

![1c](https://user-images.githubusercontent.com/62319630/88510987-44c37080-d00e-11ea-9962-b6e50b81f6f5.JPG)

Berikut Tampilan Form Login

![2](https://user-images.githubusercontent.com/62319630/88511703-7e48ab80-d00f-11ea-802f-4b1a499adaf1.JPG)

**### Membuat Desain UI**

Pengguna menekan tombol Tambah Data untuk membuat alamat baru kemudian sistem membuka dialog yang berisi formulir data penduduk.
Setiap daftar penduduk berisi 3 menu yaitu DETAIL, EDIT, dan DELETE. Menu detail akan membuka dialog detail penduduk. Menu Edit akan membuka dialog edit data. Menu delete akan membuka dialog konfirmasi penghapusan data.
Menambahkan tombol Buat Data yang diletakkan pada sisi kanan Toolbar pada file penduduk.component.html
Membuat desain card . Gambar pada matListAvatar mengarah pada folder src/assets. Oleh sebab itu Anda perlu menambahkan gambar dengan nama penduduk.png agar gambar tersebut muncul sebagai penduduk pada list yang dibuat.
Dan juga membuat button Detail, Edit dan Delete
Seperti struktur berikut ini

![3](https://user-images.githubusercontent.com/62319630/88538697-017ef700-d03a-11ea-9389-4353a4a4e962.JPG) 

![4](https://user-images.githubusercontent.com/62319630/88538613-dbf1ed80-d039-11ea-9369-54c0dcacd08e.JPG)

Selanjutnya, menambahkan CSS pada file app.component.css dengan kode berikut ini

![5](https://user-images.githubusercontent.com/62319630/88538620-de544780-d039-11ea-8958-e0ee719e94ee.JPG)

**### Membuat Dialog Penambahan Alamat**
Membuat desain HTML untuk menambahkan penduduk baru. Pada file tambah-data/tambah-data.component.html buatlah kode HTML berikut:

![6](https://user-images.githubusercontent.com/62319630/88538631-e3b19200-d039-11ea-87c0-dcb7178429cf.JPG)

kemudian, membuat fungsi buatData(), detailData(), editData(), dan konfirmasiHapus() pada penduduk.component.ts

![7](https://user-images.githubusercontent.com/62319630/88538637-e6ac8280-d039-11ea-80af-cb3b928f06c0.JPG)
![8](https://user-images.githubusercontent.com/62319630/88538644-e9a77300-d039-11ea-9031-c701dcf1cb3d.JPG)
![9](https://user-images.githubusercontent.com/62319630/88538653-edd39080-d039-11ea-9b50-1dfc30f14520.JPG)

Dialog detail penduduk digunakan untuk menampilkan data penduduk secara detail. Proses untuk membuat dialog detail penduduk ini sama seperti saat membuat dialog tambah alamat. Perbedaannya hanyalah pada kode HTML pada dialog yang dibuat. 
Tambahkan kode HTML berikut ini pada detail-penduduk.component.html:

![10](https://user-images.githubusercontent.com/62319630/88538660-f1671780-d039-11ea-91b3-531bfd9c5719.JPG)

******### Membuat Dialog Konfirmasi Hapus Data******
Konfirmasi diperlukan ketika pengguna akan menghapus data. Hal ini dilakukan untuk memastikan bahwa pengguna benar-benar akan menghapus data, bukan disebabkan karena ketidaksengajaan menekan tombol hapus data. Pada kasus ini kita akan membuat konfirmasi menggunaka MatDialog. 
menambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.

![11](https://user-images.githubusercontent.com/62319630/88538666-f3c97180-d039-11ea-8fc3-4943ecd56492.JPG)

Menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.

![12](https://user-images.githubusercontent.com/62319630/88538672-f62bcb80-d039-11ea-9223-526b47fc7f2c.JPG)


**### Membuat API menggunakan Codeigniter**
API (Application Programming Interface) ini digunakan untuk media komunikasi antara aplikasi Angular dengan database. Hal ini dilakukan karena Angular tidak dapat berkomunikasi secara langsung dengan SQL database yang ada pada server. API bertugas untuk mengambil, menyimpan, memperbarui, atau menghapus data dari database jika ada permintaan dari aplikasi angular untuk kemudian memberikan respon kepada aplikasi Angular tentang permintaan yang dikirim.

**### Instalasi Codeigniter**
Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api.

![32](https://user-images.githubusercontent.com/62319630/88544981-866f0e00-d044-11ea-9542-176ded2eb695.JPG)

Selanjutnya adalah membuat fungsi status(), baca(), simpan(), ubah(), hapus() pada api.service.ts. Perhatikan kode berikut:

![13](https://user-images.githubusercontent.com/62319630/88545907-d39faf80-d045-11ea-8ac1-c378b1521ad6.JPG)

**### Menampilkan Data Server**

Menyediakan Data pada API

Pertama, Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama data_penduduk.

![14](https://user-images.githubusercontent.com/62319630/88546861-2af24f80-d047-11ea-9972-64706aa64471.JPG)

Setelah itu, kita perlu menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada application/config/database.php dan isikan data_penduduk pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.

![15](https://user-images.githubusercontent.com/62319630/88548100-d223b680-d048-11ea-80ba-2f430e07fca6.JPG)

Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.

![16](https://user-images.githubusercontent.com/62319630/88548119-d94ac480-d048-11ea-8111-75fca6b2bad6.JPG)
![17](https://user-images.githubusercontent.com/62319630/88548122-dbad1e80-d048-11ea-9a52-5ae061c48846.JPG)
 
**### Menambahkan Data Baru**

Membuka file tambah-data.component.ts. Sesuaikan kode terhadap penambahan kode berikut:
![18](https://user-images.githubusercontent.com/62319630/88550735-36944500-d04c-11ea-97d6-fa5c3d492f4f.JPG)
![19](https://user-images.githubusercontent.com/62319630/88550742-3a27cc00-d04c-11ea-9358-cfc07f0bb8c0.JPG)
ApiService digunakan untuk mengakses service yang menghubungkan aplikasi Angular dengan API Codeigniter yang terapat pada server. MatDialogRef digunakan untuk menutup dialog setelah data berhasil disimpan oleh fungsi simpan(data).
Parameter data pada fungsi simpan() diperoleh dari trigger tombol yang terdapat pada tambah-data.component.html. Parameter data tersebut merupakan objek yang berisi data-data formulir yang diisi oleh pengguna.

**### Menampilkan Data**

Membuka file detail-penduduk.component.ts dan sesuaikan kode menjadi seperti berikut:
Object data : any merupakan variabel yang dapat dibaca pada komponen HTML.

![20](https://user-images.githubusercontent.com/62319630/88551299-e964a300-d04c-11ea-9d26-eeefc0d8db2c.JPG)

Tampilan Tambah Data Penduduk

![3](https://user-images.githubusercontent.com/62319630/88552112-e0c09c80-d04d-11ea-9568-450f15e8c134.JPG)

Tampilan Tombol Edit, Detail, Delete

![4](https://user-images.githubusercontent.com/62319630/88552219-08b00000-d04e-11ea-867b-4976871c6dbe.JPG)

Tampilan Detail Penduduk

![5](https://user-images.githubusercontent.com/62319630/88552133-eae29b00-d04d-11ea-88fd-31bff129d6b5.JPG)

Tampilan Edit Penduduk

![6](https://user-images.githubusercontent.com/62319630/88552151-f0d87c00-d04d-11ea-811d-41a9e95f0eb4.JPG)

Tampilan Hapus Penduduk

![7](https://user-images.githubusercontent.com/62319630/88552177-fb931100-d04d-11ea-8d94-1bfc6063a0bd.JPG)

Tampilan Data Penduduk

![1](https://user-images.githubusercontent.com/62319630/88552202-0352b580-d04e-11ea-8568-69c82e81c75b.JPG)


Cara Push ke Github

![21](https://user-images.githubusercontent.com/62319630/88655248-b2e46200-d0f8-11ea-95d1-d5829e2ab808.JPG)

![22](https://user-images.githubusercontent.com/62319630/88655267-b8da4300-d0f8-11ea-99c2-64e661d9a01d.JPG)

