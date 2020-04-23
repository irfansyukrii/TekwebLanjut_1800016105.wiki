
sebelumnya catatan ini bersumber atau bereferensi dari dosen saya dengan link http://labs.ruang-ekspresi.id/materi/codestory-buku-alamat-angular-codeigniter/#18

**Sebelum masuk tutorial atau langkah-langkah pengerjaannya saya akan terlebih dahulu melihatkan atau menunjukkan hasil dari projek saya**

### 1. Tambah Alamat

![](https://user-images.githubusercontent.com/62322848/79896920-2e1be500-8433-11ea-907e-c12c8f50f5f2.png)

hasilnya

![](https://user-images.githubusercontent.com/62322848/79896934-307e3f00-8433-11ea-9a37-4746952b0734.png)

### 2. Edit Alamat

![](https://user-images.githubusercontent.com/62322848/79896940-32480280-8433-11ea-9287-8d4f88c3e1df.png)

### 3. Detail Alamat

![](https://user-images.githubusercontent.com/62322848/79896953-370cb680-8433-11ea-89d4-ec01f811ea25.png)

### 4. Hapus Alamat

![](https://user-images.githubusercontent.com/62322848/79896961-3aa03d80-8433-11ea-8ad2-1fc54e7ad5f8.png)

hasilnya

![](https://user-images.githubusercontent.com/62322848/79896913-2bb98b00-8433-11ea-86aa-dbe62ad65d83.png)

***
oke lets do it

# 1. Pengantar

![](https://user-images.githubusercontent.com/62322848/79898515-94a20280-8435-11ea-99a5-636b1ed056da.PNG)


Aplikasi yang akan kita buat adalah aplikasi buku alamat yang memenuhi fungsional dasar CRUD (Create, Read, Update, Delete) data.

Skema Aplikasi
Skema aplikasi yang akan kita buat adalah seperti ditunjukkan pada gambar berikut ini:


![](https://user-images.githubusercontent.com/62322848/79898518-953a9900-8435-11ea-8f1c-de903c10921d.PNG)

Aplikasi Buku Tamu tersimpan dalam perangkat lokal dan dijalankan melalui aplikasi browser yang tersedia (Chrome, Mozila, Safari). Aplikasi tersebut akan berkomunikasi dengan data yang tersedia pada server melalui aplikasi PHP.


# 2. Kebutuhan Sistem
Persyaratan utama sebelum melakukan instalasi Angular adalah NodeJS.

# 3. Instalasi Angular
Angular tersedia dalam berbagai macam Sistem Operasi (SO) diantaranya Linux, Windows, dan Mac. Panduan teknis untuk instalasi Angular dapat disimak melalui website resmi https://angular.io

# 4. Memulai Angular
Membuat project baru Angular dilakukan menggunakan command line (cmd) NodeJs jika menggunakan Windows atau aplikasi Terminal jika menggunakan Linux. Tulislah perintah berikut:

ng new buku-alamat

Perintah tersebut akan menghasilkan output Would you like to add Angular routing? (y/N). Ketik y untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman.

Selanjutnya akan muncul pertanyaan Which stylesheet format would you like to use?. Pilihlah CSS untuk membuat pengaturan style desain menggunakan CSS.

Tampilan proses pembuatan proyek baru adalah seperti gambar berikut ini:

![](https://user-images.githubusercontent.com/62322848/79896779-fa40bf80-8432-11ea-9f25-0692ebc6cd40.png)

Setelah terminal masuk kedalam folder aplikasi Angular tulislah perintah ng serve seperti pada gambar berikut:

![](https://user-images.githubusercontent.com/62322848/79896783-fb71ec80-8432-11ea-8539-43256db8f219.png)

Tanda proses ini berhasil adalah munculnya informasi Compiled successfully. Buka browser Anda dan arahkan ke alamat localhost:4200. Artinya sistem Angular membuat server portable yang dapat diakses pada alamat domain localhost dengan port 4200.

![](https://user-images.githubusercontent.com/62322848/79896790-fd3bb000-8432-11ea-98b6-59141359b492.png)

# 5. Memasang Template
Secara default Angular tidak menyedikan template yang memungkinkan bagi pengembang untuk membuat desain user interface dengan mudah. Angular hanya menyediakan arsitektur utama. Namun pengembang dapat menggabungkan sistem Angular dengan beberapa framework user interface seperti Material Desain, Bootstrap, Uikit, maupun Onsen.

Pada poject kali ini kita akan menggunakan Material Desain sebagai framework UI. Material Desain (MD) merupakan framework UI yang dibangun oleh Google untuk memudahkan pengembang membuat desain UI. Pengembang tidak perlu lagi membuat CSS untuk membuat aspek-aspek dasar UI seperti Button, Card, Navbar, Dialog, dll.

Material desain dapat diakses melalui http://material.angular.io. Untuk mengintegrasikan MD kedalam project Angular tulis perintah berikut ini:

![](https://user-images.githubusercontent.com/62322848/79896792-fe6cdd00-8432-11ea-828f-fe7401ebb838.png)


## Menerapkan Template dalam Aplikasi
Sekarang kita akan memasang beberapa komponen UI kedalam aplikasi dengan langkah berikut ini:

1. Memasukkan modul komponen Material Desain kedalam modul app.module.ts
Buka file app.module.ts dan import modul maerial desain seperti pada kode program berikut:

![](https://user-images.githubusercontent.com/62322848/79896464-9d450980-8432-11ea-9860-ea90dadcf3ca.png)

2. Memasukkan komponen desain pada app.component.html
Modul Toolbar sudah dimasukkan pada tahap pertama. Selanjutnya adalah memasukkan komponen MD kedalam file app.component.html. Hapus semua yang ada pada file tersebut dan ganti dengan komponen toolbar dibawah ini:

![](https://user-images.githubusercontent.com/62322848/79896470-9fa76380-8432-11ea-803b-27932202b61b.png)


# 6. Membuat Desain UI
Desain User Interface (UI) yang akan kita buat adalah seperti pada gambar berikut:

![](https://user-images.githubusercontent.com/62322848/79896946-3542f300-8433-11ea-9022-b7edffa87421.png)

Pembuatan desain UI seperti tampilan diatas adalah menggunakan komponen-komponen pada Material Desain. Pada kasus ini kita belum menggunakan skema otentikasi. Artinya, pengguna tidak memerlukan login terlebih dahulu untuk dapat menggunakan aplikasi.

Alur aktivitas yang akan kita buat adalah sebagai berikut:

1. Pengguna menekan tombol Tambah Alamat untuk membuat alamat baru kemudian sistem membuka dialog yang berisi formulir data alamat.
2. Setiap daftar alamat berisi 3 menu yaitu DETAIL, EDIT, dan DELETE. Menu detail akan membuka dialog detail alamat. Menu Edit akan membuka dialog edit data. Menu delete akan membuka dialog konfirmasi penghapusan data.


# 7. Membuat Toolbar
Modul komponen toolbar sudah dimasukkan pada tahap sebelum ini. Sekarang kita akan tambahkan tombol Buat Alamat yang diletakkan pada sisi kanan Toolbar. Untuk membuatnya ikuti langkah berikut:

1. Tambahkan CSS pada file app.component.css dengan kode berikut ini:


![](https://user-images.githubusercontent.com/62322848/80064073-6f121780-8561-11ea-921a-07616e6240b8.png)


2. Tambahkan modul komponen Button pada app.module.ts

![](https://user-images.githubusercontent.com/62322848/79896475-a0d89080-8432-11ea-88bc-ab730102dde9.png)

3. Tambahkan button pada app.component.html didalam Toolbar

![](https://user-images.githubusercontent.com/62322848/79896476-a1712700-8432-11ea-953d-c2b3c6c72289.png)

# 8. Membuat Card Daftar Alamat
Card daftar alamat digunakan untuk menampilkan data alamat. Komponen yang dugunakan adalah Card, List, Icon, dan Button.

1. Memasukkan komponen Card, List, dan Icon kedalam app.module.ts

![](https://user-images.githubusercontent.com/62322848/79896477-a2a25400-8432-11ea-92ed-962467c4d21a.png)

2. Membuat desain card pada app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets. Oleh sebab itu Anda perlu menambahkan gambar dengan nama avatar.png agar gambar tersebut muncul sebagai avatar pada list yang dibuat.

![](https://user-images.githubusercontent.com/62322848/79896480-a33aea80-8432-11ea-996f-c716b67b6968.png)

3. Menambahkan CSS pada app.component.css. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.

![](https://user-images.githubusercontent.com/62322848/79896484-a46c1780-8432-11ea-98f3-8344ee742f6b.png)

## Membuat List Menu
List menu merupakan komponen Material Desain untuk menampilkan daftar menu dalam tampilan popup yang muncul setelah sebuah tombol ditekan. Daftar menu yang akan kita tampilkan adalah DETAIL, EDIT, dan DELETE. Untuk lebih detail, lihat referensi pada https://material.angular.io/components/menu/examples.

![](https://user-images.githubusercontent.com/62322848/80064060-6cafbd80-8561-11ea-98b0-59571547eeba.png)


Desain yang akan dibuat adalah seperti pada gambar diatas. Tahap sebelumnya sudah memasukkan MatListModule kedalam app.module.ts. Maka untuk menambahkan menu pada list, kita tambahkan kode HTML pada file app.component.html yang sebelumnya sudah diberikan kode untuk menampilkan Card dan List. Tambahkan kode pada bagian berikut ini:

Pada app.module.ts

![](https://user-images.githubusercontent.com/62322848/79896489-a504ae00-8432-11ea-9535-d2fba8a76bd1.png)

Pada app.component.html

![](19.https://user-images.githubusercontent.com/62322848/79896492-a635db00-8432-11ea-810a-1613da1405b6.png)

# 9. Dialog Penambahan Alamat
Aplikasi ini menggunakan MatDialog untuk menambahkan data baru. Tampilan dialog yang akan kita buat adalah seperti pada gambar berikut:

![](https://user-images.githubusercontent.com/62322848/79896920-2e1be500-8433-11ea-907e-c12c8f50f5f2.png )

Untuk menambahkan dialog ikuti langkah berikut:

Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts

![](https://user-images.githubusercontent.com/62322848/79896496-a6ce7180-8432-11ea-85d4-59f223af89bb.png)

Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut.

![](https://user-images.githubusercontent.com/62322848/79896497-a7ff9e80-8432-11ea-8aa2-d47746cbc663.png)

Pastikan terminal sudah mengarah pada project Angular. Perintah diatas akan membuat beberapa file secara otomatis seperti tampak pada gambar berikut:

![](https://user-images.githubusercontent.com/62322848/79896497-a7ff9e80-8432-11ea-8aa2-d47746cbc663.png)


Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Kode baru tersebut adalah:

![](https://user-images.githubusercontent.com/62322848/79896498-a8983500-8432-11ea-969b-ed5a7647efe8.png)

Karena komponen baru tersebut akan ditampilkan sebagai Dialog maka kita perlu menambahkan komponen tersebut pada atribut EntryComponents yang ada pada app.module.ts.

![](https://user-images.githubusercontent.com/62322848/79896498-a8983500-8432-11ea-969b-ed5a7647efe8.png)

Membuat desain HTML untuk menambahkan alamat baru. Pada file tambah-alamat/tambah-alamat.component.html buatlah kode HTML berikut:

![](https://user-images.githubusercontent.com/62322848/79896515-ae8e1600-8432-11ea-9550-f2ffc1f61c30.png)

Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts.

![](https://user-images.githubusercontent.com/62322848/79896525-b0f07000-8432-11ea-9101-5872e4004ffb.png)

Perintah diatas memanggil halaman TambahAlamatComponent yang ditampilkan dalam dialog.

Menambahkan trigger pada tombol TAMBAH ALAMAT yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi buatAlamat() yang sudah dibuat pada proses sebelum ini. Tambahkan perintah (click)="tambahAlamat()" pada file app.component.html.

![](https://user-images.githubusercontent.com/62322848/79896528-b1890680-8432-11ea-84af-4cd7010bcc19.png)


Perintah (click)="tambahAlamat() adalah trigger untuk memanggil fungsi tambahAlamat() pada saat tombol TAMBAH ALAMAT ditekan.

# 10. Dialog Detail Alamat

![](https://user-images.githubusercontent.com/62322848/80064075-70434480-8561-11ea-91aa-0f775eace29c.png)

Dialog detail alamat digunakan untuk menampilkan data alamat secara detail. Proses untuk membuat dialog detail alamat ini sama seperti saat membuat dialog tambah alamat. Perbedaannya hanyalah pada kode HTML pada dialog yang dibuat. Ikuti langkah berikut:

Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal.

![](https://user-images.githubusercontent.com/62322848/79896533-b352ca00-8432-11ea-8332-1a222472708e.png)

Tambahkan kode HTML berikut ini pada detail-alamat.component.html:

![](https://user-images.githubusercontent.com/62322848/79896536-b483f700-8432-11ea-95f4-fe7fda8dd553.png)

Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts. (Lihat langkah serupa pada bagian sebelum ini). Tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.

![](https://user-images.githubusercontent.com/62322848/79896547-b6e65100-8432-11ea-98e9-184a4883cf82.png )
![](https://user-images.githubusercontent.com/62322848/79896557-b8b01480-8432-11ea-87f5-948900dc96da.png)

Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.

![](https://user-images.githubusercontent.com/62322848/79896564-bb126e80-8432-11ea-9b05-2aee1b78a39b.png)

## Membuat Dialog Konfirmasi Hapus Data

![](https://user-images.githubusercontent.com/62322848/79896961-3aa03d80-8433-11ea-8ad2-1fc54e7ad5f8.png )

Konfirmasi diperlukan ketika pengguna akan menghapus data. Hal ini dilakukan untuk memastikan bahwa pengguna benar-benar akan menghapus data, bukan disebabkan karena ketidaksengajaan menekan tombol hapus data. Pada kasus ini kita akan membuat konfirmasi menggunaka MatDialog. Ikuti langkah berikut ini.

Pertama, membuat komponen dialog-konfirmasi menggunakan perintah berikut ini. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular.

![](https://user-images.githubusercontent.com/62322848/79896567-bc439b80-8432-11ea-805e-3faef82a7d29.png)

Kedua, Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog.

![](https://user-images.githubusercontent.com/62322848/79896571-bd74c880-8432-11ea-84e7-a4a3ebc656e0.png)
![](https://user-images.githubusercontent.com/62322848/79896577-bf3e8c00-8432-11ea-9e7b-fdc4fab3ed73.png)

Ketiga, tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.

![](https://user-images.githubusercontent.com/62322848/79896584-c06fb900-8432-11ea-859a-3ccc2fe94277.png)

Keempat, menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.

![](https://user-images.githubusercontent.com/62322848/79896588-c1a0e600-8432-11ea-972a-619d7343ec27.png)

Kondisional if(result == 'true') pada tahap 4 adalah untuk mengeksekusi jika pengguna menyetujui konfirmasi penghapusan. Jika variabel result bernilai true maka hal itu berarti pengguna menyetujui penghapusan data. Buka console (Ctrl+Shift+i) pada browser untuk memastikan bahwa semua berjalan benar. Jika terdapat output Menghapus data saat tombol YA, Hapus! maka semua benar-benar sudah benar.



# 11. Membuat API menggunakan Codeigniter
Pada tahap ini saya asumsikan Anda sudah memiliki Apache web service. Jika aplikasi tersebut belum terpasang pada perangkat Anda maka Anda dapat menggunakan aplikasi XAMPP yang dapat membantu Anda membuat web service dengan mudah. Bacalah panduan https://www.niagahoster.co.id/blog/cara-instal-xampp/ jika membutuhkan.

API (Application Programming Interface) ini digunakan untuk media komunikasi antara aplikasi Angular dengan database. Hal ini dilakukan karena Angular tidak dapat berkomunikasi secara langsung dengan SQL database yang ada pada server. API bertugas untuk mengambil, menyimpan, memperbarui, atau menghapus data dari database jika ada permintaan dari aplikasi angular untuk kemudian memberikan respon kepada aplikasi Angular tentang permintaan yang dikirim. (Lihat skema aplikasi pada bagian awal)

## Instalasi Codeigniter
Framework PHP yang akan kita gunakan untuk membuat API adalah Codeigniter. Hal ini dipilih untuk memangkas beberapa proses yang harus dibangun jika menggunakan PHP yang dibangun dari awal. Ikuti langkah berikut untuk membuat API menggunakan Codeigniter.

Saya sarankan Anda menggunakan Codeigniter yang sudah dikonfirgurasi agar dapat digunakan untuk keperluan pembuatan API. Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api.

## Mengatur Koneksi HTTP Angular
Sekarang kita tinggalkan dulu aplikasi API Codeigniter. Kita akan membuat pengaturan pada aplikasi Angular agar terhubung dengan API Codeigniter. Ikuti langkah berikut untuk melakukan pengaturan koneksi HTTP pada angular.

Pertama, kita perlu untuk memasang modul HTTP pada app.module.ts seperti tampak pada kode berikut:

![](https://user-images.githubusercontent.com/62322848/79896598-c5cd0380-8432-11ea-8fdc-3d2360e51e35.png)

Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal.

![](https://user-images.githubusercontent.com/62322848/79896602-c796c700-8432-11ea-9f52-dcaa9c3e9495.png)

Perintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts. Tuliskan kode berikut ini pada file api.service.ts.

![](https://user-images.githubusercontent.com/62322848/79896603-c8c7f400-8432-11ea-9142-f64a67627bed.png)

Selanjutnya adalah membuat fungsi pada api.service.ts. Perhatikan kode berikut:

![](https://user-images.githubusercontent.com/62322848/79896607-c9608a80-8432-11ea-9ee1-8fe54001672d.png)

Setelah itu, memanggil data pada server melalui komponen app.component.ts. Tambahkan kode berikut ini pada file app.component.ts.

![](https://user-images.githubusercontent.com/62322848/79896613-c9f92100-8432-11ea-96fd-9b03049693e7.png)

Terdapat tiga bagian kode yang harus ditambahkan pada file app.component.ts. Kode this.getData() akan dieksekusi ketika halaman tersebut ditampilkan. Kode this.getData() akan mengeksekusi fungsi getData(). Fungsi tersebut memanggil this.api yang sudah dibuat pada tahap 4. Service yang dipanggil pada fungsi tersebut adalah fungsi status() yang memanggil data dari server http://localhost/rest-api/index.php/api/status.

Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network dan perhatikan gambar berikut:

![](44.https://user-images.githubusercontent.com/62322848/79896639-d1b8c580-8432-11ea-98f5-59dfe6b4dda6.png)

Gambar diatas menunukkan bahwa permintaan data dari aplikasi Angular sudah berjalan dengan baik dan memperoleh response dari server sesuai dengan yang diharapkan.


# 12. Menampilkan Data Server
Pada tahap ini kita akan menampilkan data yang bersumber dari server dan menampilkannya pada aplikasi angular. Ikuti langkah berikut.

## Menyediakan Data pada API
Kita kembali pada aplikasi API Codeigniter. Skenario pada penyediaan data ini adalah sebagai berikut:

Pertama, Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat.

![](45.https://user-images.githubusercontent.com/62322848/79896649-d41b1f80-8432-11ea-856d-e085f4893a43.png)

Buatlah data sample dengan mengeksekusi kode sql berikut ini:

![](https://user-images.githubusercontent.com/62322848/79896652-d54c4c80-8432-11ea-9b91-c88e6789a94c.png)

Setelah itu, kita perlu menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.

![](https://user-images.githubusercontent.com/62322848/79896660-d8473d00-8432-11ea-9ad1-80efc9e869b3.png)

Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.

![](https://user-images.githubusercontent.com/62322848/79896665-d9786a00-8432-11ea-8ae4-913a68214322.png)

Kode diatas merupakan contoh API yang siap kita gunakan. Nama fungsi setelah tanda underscore (_) adalah metode transmisi data via HTTP. Misalnya data_get() maka itu berarti fungsi tersebut dapat diakses melalui url http://localhost/rest-api/index.php/api/data dengan metode GET. Segmen api merupakan nama file pada controller (Api.php) dan segmen data adalah nama fungsi pada class Api. Pola yang sama berlaku untuk metode HTTP POST, PUT, dan DELETE.

## Menampilkan Data pada Aplikasi Angular
Pada tahap ini kita akan menampilkan data yang tersedia pada API pada daftar alamat yang sudah kita buat sebelumnya di aplikasi Angular. Ikuti langkah berikut:

Pertama, update file api.service.ts sehingga menjadi seperti kode berikut:

![](https://user-images.githubusercontent.com/62322848/79896667-daa99700-8432-11ea-938b-5bd6a6cd7b6c.png)

kedua, Update file app.component.ts.

![](https://user-images.githubusercontent.com/62322848/79896679-de3d1e00-8432-11ea-836a-9e97121acb9c.png )

Jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser.

![](https://user-images.githubusercontent.com/62322848/79896682-df6e4b00-8432-11ea-8f40-c4db7953e9c2.png)

Gambar di atas adalah respon data yang dihasilkan oleh fungsi getData(). Selanjutnya, kita akan tampilkan hasil tersebut pada User Interface daftar alamat yang sudah dibuat sebelumnya.

Ketiga, update file app.component.html sehingga seperti pada kode berikut:

![](https://user-images.githubusercontent.com/62322848/79896686-e006e180-8432-11ea-89b4-cc434fef502a.png)

Kode *ngFor="let item of dataAlamat" yang ada pada tag list-item akan melakukan perulangan sepanjang data dataAlamat yang merupakan hasil dari pembacaan data pada server. Coba lakukan penambahan data pada server, maka secara otomatis data akan tampil pada list yang sudah dibuat.

![](https://user-images.githubusercontent.com/62322848/79896691-e1d0a500-8432-11ea-9abd-114da319f7b3.png)

Gambar di atas merupakan contoh tampilan data yang berhasil diambil dari server.



# 13. Menambahkan Data Baru
Sekarang kita akan memanfaatkan desain UI dialog tambah data baru untuk menyimpan data ke database. Ikuti langkah berikut:

Pertama, buka kembali file api.service.ts dan sesuaikan kode sehingga menjadi seperti dibawah ini:

![](https://user-images.githubusercontent.com/62322848/79896695-e4cb9580-8432-11ea-80e0-d543c8edb91e.png)

Fungsi simpan(data) akan mengirimkan data ke server dengan metode POST. Data tersebut akan diterima oleh aplikasi API Codeigniter melalui fungsi data_post() pada Class Api.php.

Kedua, buka file tambah-alamat.component.ts. Sesuaikan kode terhadap penambahan kode berikut:

![](https://user-images.githubusercontent.com/62322848/79896701-e5fcc280-8432-11ea-8fbb-dcd81094a63a.png)

ApiService digunakan untuk mengakses service yang menghubungkan aplikasi Angular dengan API Codeigniter yang terapat pada server. MatDialogRef digunakan untuk menutup dialog setelah data berhasil disimpan oleh fungsi simpan(data).

Parameter data pada fungsi simpan() diperoleh dari trigger tombol yang terdapat pada tambah-alamat.component.html. Parameter data tersebut merupakan objek yang berisi data-data formulir yang diisi oleh pengguna.

Ketiga, buka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti berikut ini:

![](https://user-images.githubusercontent.com/62322848/79896707-e72def80-8432-11ea-99b0-85c68bac62a5.png)

Pada contoh ini, kita menggunakan [(ngModel)] untuk mengambil data input. Ada cara lain yakni menggunakan FormBuilder tapi hal itu akan kita gunakan untuk mengelola data dalam bentuk file (akan dibahas dalam cookbook lainnya).

Trigger penyimpanan diletakkan pada tombol pada saat di klik yakni dengan menjalankan fungsi simpan(data).

Keempat, tambahkan modul Form pada app.module.ts. Buka file tersebut dan sesuaikan kode dengan tambahan berikut:

![](https://user-images.githubusercontent.com/62322848/79896712-e85f1c80-8432-11ea-9f3d-bcaa59ab6999.png)

## Membuat List Daftar Alamat Otomatis Diperbarui
Setelah dialog penambahan data ditampilkan dan pengguna sudah mengisi data lalu menyimpannya, dialog akan ditutup otomatis oleh perintah this.dialogRef.close(true); yang ada pada langkah ke-2. Tapi setelah dialog tertutup data baru tersebut belum masuk ke daftar alamat. Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file app.component.ts dan sesuaikan kode menjadi seperti dibawah ini:

![](https://user-images.githubusercontent.com/62322848/79896716-e9904980-8432-11ea-8f80-201205e79d09.png)


# 14. Menampilkan Data
Tahap ini kita akan menampilkan detail data yang tersimpan. Pada tahap sebelumnya kita sudah membuat dialog untuk menampilkan data. Kita akan melakukan modifikasi kode agar data yang ditampilkan merupakan data yang sebenarnya. Ikuti langkah berikut:

Pertama, sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html.

![](https://user-images.githubusercontent.com/62322848/79896722-ea28e000-8432-11ea-88e5-286cd98facb6.png)

Membuka detail alamat dieksekusi oleh perintah (click)="detailAlamat(item)". Parameter item merupakan object yang didalamnya terdapat data-data alamat (nama, email, hp, dll).

Kedua, buka file app.component.ts dan sesuaikan kode dengan kode berikut:

![](https://user-images.githubusercontent.com/62322848/79896725-ebf2a380-8432-11ea-82ff-3654e2145c3b.png)

Atribut data:item pada object dialogRef akan mengirimkan data item ke komponen dialog detail data.

Ketiga, buka file detail-alamat.component.ts dan sesuaikan kode menjadi seperti berikut:

![](https://user-images.githubusercontent.com/62322848/79896728-ed23d080-8432-11ea-93e5-ebdc83893b7f.png)

Object data : any merupakan variabel yang dapat dibaca pada komponen HTML.

Keempat, buka file detail-alamat.component.html dan sesuaikan kode menjadi seperti berikut ini:

![](https://user-images.githubusercontent.com/62322848/79896736-eeed9400-8432-11ea-8611-958d387f034c.png)

{{data.nama}} akan menampilkan variabel nama yang diperoleh dari list data. Nama atribut pada objek data merupakan nama atribut yang ada pada database.


# 15. Memperbarui Data
Untuk memperbarui data, kita akan menggunakan desain UI yang sama dengan fungsi penambahan data. Kita akan melakukan modifikasi pada file tambah-alamat.component.ts sehingga dapat berfungsi juga untuk melakukan pembaruan data. Lakukan langkah berikut:

Pertama, buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).

![](https://user-images.githubusercontent.com/62322848/79896742-f0b75780-8432-11ea-9184-6b2acaf3571c.png)

Kedua, sesuaikan kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir menjadi seperti berikut:

![](https://user-images.githubusercontent.com/62322848/79896745-f14fee00-8432-11ea-9029-ebae759d4b86.png)

Parameter data akan dikirimkan ke dialog sebagai data masukan yang ditampilkan pada formulir. Proses ini mirip dengan prosedur untuk menampilkan detail data yang sudah dibahas pada bagian sebelum ini.

Ketiga, sesuaikan file tambah-alamat.component.ts menjadi seperti di bawah ini:

![](https://user-images.githubusercontent.com/62322848/79896751-f2811b00-8432-11ea-86a0-ecc35fa72318.png)

Variabel data akan diisi oleh data detail alamat jika nilai variabel itemData bernilai null. Kita juga perlu melakukan modifikasi juga terhadap file app.component.ts untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada. Sesuaikan kode pada app.component.ts menjadi seperti berikut ini:

![](https://user-images.githubusercontent.com/62322848/79896757-f44ade80-8432-11ea-89b8-48dd4d7d1ee5.png)

Kondisional if(data.id == undefined) pada fungsi simpan(data) adalah untuk membedakan fungsu tambah baru atau pembaruan data. Jika variabel data tidak memiliki atribut id maka berarti formulir tersebut adalah formulir baru. Oleh sebab itu perintah yang diberikan adalah perintah penambahan data baru.


# 16. Menghapus Data
Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts. Sesuaikan kode sehigga menjadi seperti berikut:

![](https://user-images.githubusercontent.com/62322848/79896763-f57c0b80-8432-11ea-876d-72e7dee48ac7.png)

Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.

![](https://user-images.githubusercontent.com/62322848/79896774-f7de6580-8432-11ea-89d7-a1cc16e57b67.png)


# 17. Mendistribusikan Aplikasi ke Website
Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah berikut ini:

![](https://user-images.githubusercontent.com/62322848/79896908-29573100-8433-11ea-8edd-6189986ce066.png)

Perintah tersebut akan menciptakan folder dist pada proyek Angular.

File-file di atas merupakan file hasil deployment Angular yang dapat dijalankan di berbagai lingkungan misalnya web, ekstensi Chrome, aplikasi desktop, maupun aplikasi mobile. Pindahkan isi folder tersebut pada folder htdocs pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat. Akses melalui browser dengan alamat localhost/buku-alamat. Itulah aplikasi Angular pertama Anda yang berhasil didistribusikan dalam web

File yang berada dalam folder dist tersebut dapat juga Anda taruh pada hosting web sehingga dapat diakses melalui internet.

