                                  ** Langkah langkah membuat buku alamat **

1.Sebelum membuat buku alamat menggunakan angular, pastikan node js dan Angular sudah terinstall pada computer atau laptop

2.Langkah kedua, buatlah project baru pada CMD dengan nama “buku-alamat”. Caranya buat perintah ng new buku-alamat. Perintah tersebut akan menghasilkan output would you like to add Angular routing?Y/N. maka ketik Y untuk melanjutkan. Selanjutnya akan muncul pertanyaan which stylesheet format would you like to use? Kemudian pilih pengaturan style desain menggunakan CSS. Sebelumnya pastikan perangkat computer atau laptop terhubung dengan internet. Tunggu sampai muncul pernyataan “ Packaged installed Successfully”
![1](https://user-images.githubusercontent.com/62317429/79836265-c8f9be00-8364-11ea-85bb-cf5c80289db7.png)

3.Selanjutnya masuk kedalam project Angular yang sudah dibuat dengan cara menuliskan perintah cd buku-alamat(nama project). Lalu tuliskan perintah ng serve untuk menjalankan project. Tunggu hingga muncul pernyataan “Compiled Success”

![2](https://user-images.githubusercontent.com/62317429/79836305-d616ad00-8364-11ea-8246-1ade8dc657db.png)

4.Pada angular, ada beberapa struktur file dan fungsinya. Diantaranya :

•	e2e

•	node_modules

•	src

•	app

 	app-routing-module.ts untuk mengatur navigasi

 	app.component.css untuk membuat style desain user interface

 	app.component.html untuk membuat desain user interface

 	app.component.spec.ts

 	app.component.ts untuk menuliskan perintah-perintah program termasuk algoritma.

 	App.module.ts file utama aplikasi untuk mengatur library-library yang digunakan termasuk mengatur routing dan component yang digunakan

5.Langkah berikutnya yaitu menambahkan material desain kedalam project angular dengan menuliskan perintah ng add @angular/material, kemudian akan muncul beberapa pertanyaan seperti
•	Choose a prebuilt theme name, or custome for a custome theme: pilih Indigo/pink
•	Set up global Angular material typography styles? Klik yes
•	Set up browser animation for Angular Material? Klik yes
![3](https://user-images.githubusercontent.com/62317429/79836307-d7e07080-8364-11ea-8e85-e3ae22606d9b.png)

6.Keenam adalah menerapkan template dalam aplikasi. Untuk memasang beberapa komponen UI kedalam aplikasi ada beberapa langkah yang harus dilakukan. Diantaranya :
•	Masukkan module komponen material desain kedalam file app.module.ts seperti gambar dibawah ini
![4](https://user-images.githubusercontent.com/62317429/79836308-d8790700-8364-11ea-9d62-974d5e89c583.png)

•Masukkan komponen desain pada kedalam file app.component.html
![5](https://user-images.githubusercontent.com/62317429/79836310-d8790700-8364-11ea-9d1c-6de24e5bbfcd.png)

7.	Membuat Toolbar
Sekarang kita akan tambahkan tombol Buat Alamat yang diletakkan pada sisi kanan Toolbar. Untuk membuatnya ikuti langkah berikut:
•	Tambahkan CSS pada file app.component.css seperti gambar dibawah ini
![6](https://user-images.githubusercontent.com/62317429/79836312-d9119d80-8364-11ea-87e6-554a85a432a9.png)

•	Tambahkan  import {MatButtonModule} from '@angular/material/button';  dan MatCardModule pada app.module.ts/ Tambahkan modul komponen Button pada app.module.ts
![7](https://user-images.githubusercontent.com/62317429/79836314-d9aa3400-8364-11ea-8eef-97936207b3c9.png)

•	Tambahkan pula button pada app.component.html
![8](https://user-images.githubusercontent.com/62317429/79836316-da42ca80-8364-11ea-998c-b01025cca631.png)

Untuk mengetahui apakah langkah sukses, maka masuk pada localhost:4200, kemudian cek cmd jika pada cmd tertulis compiled success berarti langkah ini berhasil
![9](https://user-images.githubusercontent.com/62317429/79836321-dadb6100-8364-11ea-9dd1-fa72f8927158.png)
Setiap melakukan pengecekan pada localhost, pastikan proses pada CMD sukses. Jika terjadi error maka dapat dilihat pada cmd.
![10](https://user-images.githubusercontent.com/62317429/79836324-dadb6100-8364-11ea-8594-1cb7212391c9.png)

8.	Card daftar alamat digunakan untuk menampilkan data alamat. Komponen yang digunakan adalah Card, List, Icon, dan Button.
•	Memasukkan komponen Card, List, dan Icon kedalam app.module.ts
![11](https://user-images.githubusercontent.com/62317429/79836325-db73f780-8364-11ea-84db-addb63d7c4ce.png)

•	Membuat desain card pada app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets. Oleh sebab itu Anda perlu menambahkan gambar dengan nama avatar.png agar gambar tersebut muncul sebagai avatar pada list yang dibuat.
![12](https://user-images.githubusercontent.com/62317429/79836327-dc0c8e00-8364-11ea-8a5e-1b1d62f8a7a0.png)

•	Menambahkan CSS pada app.component.css. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.
![13](https://user-images.githubusercontent.com/62317429/79836329-dca52480-8364-11ea-9472-a3e1e72996f5.png)

•	Membuat list menu. List menu merupakan komponen Material Desain untuk menampilkan daftar menu dalam tampilan popup yang muncul setelah sebuah tombol ditekan. Daftar menu yang akan kita tampilkan adalah DETAIL, EDIT, dan DELETE. Untuk lebih detail, lihat referensi pada https://material.angular.io/components/menu/examples.
Pada app module.ts
![14](https://user-images.githubusercontent.com/62317429/79836333-dca52480-8364-11ea-8bd1-555dc0c0fa38.png)

Pada app.component.html
![15](https://user-images.githubusercontent.com/62317429/79836338-df077e80-8364-11ea-8020-52fba9028240.png)
Kemudian cek pada localhost:4200
![16](https://user-images.githubusercontent.com/62317429/79836341-dfa01500-8364-11ea-88c7-794bbdb7c472.png)

9.	Dialog Penambahan Alamat
•	Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts
![17](https://user-images.githubusercontent.com/62317429/79836345-e0d14200-8364-11ea-88a2-68a46aaf4f7c.png)

•	Membuat Component baru untuk membuat desain dialog
ng generate component tambah-alamat pada cmd
![18](https://user-images.githubusercontent.com/62317429/79836354-e29b0580-8364-11ea-9790-9fe003cb68c1.png)

•	Kemudian secara otomatis pada file app.module.ts akan langsung menambahkan import TambahAlamatComponent
![19](https://user-images.githubusercontent.com/62317429/79836359-e464c900-8364-11ea-9c40-bc09e643e8bb.png)

•	Kemudian tambahkan entryalamat pada app.module.ts
![20](https://user-images.githubusercontent.com/62317429/79836366-e75fb980-8364-11ea-8719-686b8850ddf4.png)

•	Buat desain html pada file tambah-alamat.component.html
![21](https://user-images.githubusercontent.com/62317429/79836369-e890e680-8364-11ea-832c-21da38d2424c.png)

•	Tambahkan  perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts.
![22](https://user-images.githubusercontent.com/62317429/79836370-e9297d00-8364-11ea-89e9-f7679576aba3.png)


•	Tambahkan  trigger pada tombol TAMBAH ALAMAT yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi buatAlamat() yang sudah dibuat pada proses sebelum ini. Tambahkan perintah (click)="tambahAlamat()" pada file app.component.html.
![23](https://user-images.githubusercontent.com/62317429/79836372-e9c21380-8364-11ea-87a3-87c5ad34e949.png)

Cek localhost, tampilannya akan seperti gambar dibawah
![24](https://user-images.githubusercontent.com/62317429/79836373-ea5aaa00-8364-11ea-8186-1634b9918c66.png)

10.	Dialog Detail Alamat
Dialog detail alamat digunakan untuk menampilkan data alamat secara detail. Proses untuk membuat dialog detail alamat ini sama seperti saat membuat dialog tambah alamat. Perbedaannya hanyalah pada kode HTML pada dialog yang dibuat. Ikuti langkah berikut:
•	Buat komponen baru dengan menuliskan perintah ng generate component detail-alamat pada cmd
![25](https://user-images.githubusercontent.com/62317429/79836376-ec246d80-8364-11ea-802f-6eb9344d9545.png)

•	Tambahkan kode html pada detail-alamat.component.html seperti berikut
![26](https://user-images.githubusercontent.com/62317429/79836379-ecbd0400-8364-11ea-882d-65b3f243c5fb.png)

•	Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts. (Lihat langkah serupa pada bagian sebelum ini). Tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.
App module.ts
![27](https://user-images.githubusercontent.com/62317429/79836381-ecbd0400-8364-11ea-8e4b-26b021add6b8.png)

App.component.ts
![28](https://user-images.githubusercontent.com/62317429/79836382-ed559a80-8364-11ea-94b1-8f589a40a0af.png)

Kemudian cek kembali pada localhost:4200, klik list, klik detail
![29](https://user-images.githubusercontent.com/62317429/79836385-edee3100-8364-11ea-9291-da24b9450599.png)

Membuat dialog hapus data
Pertama, membuat komponen dialog-konfirmasi menggunakan perintah	 berikut ini. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular.
ng g c dialog-konfirmasi
![30](https://user-images.githubusercontent.com/62317429/79836388-ee86c780-8364-11ea-9617-46590fe2af61.png)

Kedua, Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog.
App.module.ts
![31](https://user-images.githubusercontent.com/62317429/79836390-ef1f5e00-8364-11ea-9039-cf3e82613555.png)

App.component.ts
![32](https://user-images.githubusercontent.com/62317429/79836391-efb7f480-8364-11ea-8653-e995de7f15a6.png)

![33](https://user-images.githubusercontent.com/62317429/79836392-efb7f480-8364-11ea-8007-296994578a1e.png)

dialog-konfirmasi/dialog-konfirmasi.html.
pertama, buka file dengan notepade
![34](https://user-images.githubusercontent.com/62317429/79836394-f0508b00-8364-11ea-9d41-9fb558d7184b.png)

Kemudian edit 
![35](https://user-images.githubusercontent.com/62317429/79836397-f0e92180-8364-11ea-8144-b0dc5c2fa2ed.png)
Keempat, menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.
![36](https://user-images.githubusercontent.com/62317429/79836401-f181b800-8364-11ea-8126-50966e858239.png)

![37](https://user-images.githubusercontent.com/62317429/79836404-f2b2e500-8364-11ea-9804-3a3156a8d40e.png)

Cek pada localhost:4200 
Klik bagian list, kemudian pilih delete, sehingga akan muncul seperti gambar dibawah ini
![38](https://user-images.githubusercontent.com/62317429/79836407-f34b7b80-8364-11ea-8a4d-16326215a9ef.png)

![39](https://user-images.githubusercontent.com/62317429/79836409-f3e41200-8364-11ea-87d3-93c3dca4e06c.png)

11. Membuat Dialog Edit Data
Dialog edit data para prinsipnya sama dengan dialog membuat data baru. Oleh sebab itu kita akan memanfaatkan desain UI membuat data baru untuk keperluan edit data. Langkah teknis untuk melakukan hal tersebut akan kita bahas secara spesifik pada bagian edit data. Oleh sebab itu, menu EDIT pada list alamat akan kita kerjakan pada tahap selanjutnya.

12. . Komunikasi Angular dengan Server
Angular merupakan framework yang berorientasi pada perangkat klien seperti browser. Aplikasi angular dapat berjalan tanpa server, meskipun dapat juga berjalan pada server. Namun jika aplikasi yang kita buat memerlukan kemampuan untuk penyimpanan data secara online maka data-data tersebut harus tersedia pada server.
Angular menyediakan modul agar aplikasi dapat berkomunikasi dengan server melalui HTTP. Kali ini kita akan membuat koneksi sederhana antara aplikasi Angular dengan server yang akan kita buat menggunakan PHP.

13. Membuat API menggunakan Codeigniter
Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api.
Buka terlebih dahulu https://github.com/faridsurya/restapi_codeigniter3
![40](https://user-images.githubusercontent.com/62317429/79836412-f47ca880-8364-11ea-8546-b0b7a60f2c61.png)

Kemudian download file dengan cara klik clone or download pada sisi kanan atas
Kemudian klik download zip
![41](https://user-images.githubusercontent.com/62317429/79836415-f5153f00-8364-11ea-8d8b-d232fe137933.png)

Setelah itu akan file akan tersimpan pada laptop dengan format zip
![42](https://user-images.githubusercontent.com/62317429/79836416-f5153f00-8364-11ea-8fc4-bf4c2e4ead2f.png)

Kemudian ekstrak file yang sebelumnya masih dalam bentuk zip, simpan pada folder htdoc(xampp), ganti nama folder menjadi rest_api
![43](https://user-images.githubusercontent.com/62317429/79836419-f6466c00-8364-11ea-9a97-0246a5f510b6.png)

Buka folder rest_api, pastikan isi folder sesuai
![44](https://user-images.githubusercontent.com/62317429/79836422-f6466c00-8364-11ea-8972-1d595414aa1a.png)

Mengatur Koneksi HTTP Angular
•	Pertama, kita perlu untuk memasang modul HTTP pada app.module.ts
![45](https://user-images.githubusercontent.com/62317429/79836425-f6df0280-8364-11ea-8d9a-4bc79727787b.png)

•	Berikutnya adalah membuat api.service.ts dengan menjalankan perintah ng g service api
Pada cmd
![46](https://user-images.githubusercontent.com/62317429/79836434-f8a8c600-8364-11ea-8c55-c1767ee7dd66.png)

Perintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts.
![47](https://user-images.githubusercontent.com/62317429/79836437-f9415c80-8364-11ea-9a09-2c4831712f86.png)

Kemudian buka file api.service.ts, buka file pada notepad ++ kemudian masukkan kode seperti gambar dibawah ini
![48](https://user-images.githubusercontent.com/62317429/79836439-f9d9f300-8364-11ea-91b4-f8c4bab187f0.png)

•	Selanjutnya adalah membuat fungsi pada api.service.ts seperti pada gambar dibawah
![49](https://user-images.githubusercontent.com/62317429/79836445-f9d9f300-8364-11ea-8575-2aa3cf6e9c75.png)

•	Setelah itu, memanggil data pada server melalui komponen app.component.ts
![50](https://user-images.githubusercontent.com/62317429/79836447-fa728980-8364-11ea-9253-b03261735cc5.png)

Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network dan perhatikan gambar berikut:

SEBELUM
![51](https://user-images.githubusercontent.com/62317429/79836970-9f8d6200-8365-11ea-9ef6-1cc987c06dcc.png)

Sebelumnya terjadi masalah, dimana status ok yang ingin ditampilkan ternyata tidak berhasil (failed). kesalahan terdapat pada pemberian nama folder codeigniter yang tidak sesuai dengan link yang sudah ada dan digunakan. Sehingga setelah nama folder diperbaharui sesuai dengan perintah dan link yang ada, maka status berubah menjadi ok

SESUDAH
![52](https://user-images.githubusercontent.com/62317429/79836996-a916ca00-8365-11ea-8531-74b6bd7dad05.png)

14.  Menampilkan Data Server
Pertama, Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat, kemudian buatlah table dengan nama alamat, kemudian row 8 lakukan seperti gambar dibawah ini
![53](https://user-images.githubusercontent.com/62317429/79837002-aae08d80-8365-11ea-9b6f-2f32a82d4bef.png)

Kemudian buat id menjadi kunci utama dengan cara seperti gambar dibawah ini
![54](https://user-images.githubusercontent.com/62317429/79837006-ab792400-8365-11ea-8786-d15ed6c63f77.png)

Buatlah data sample dengan mengeksekusi kode sql berikut ini:
INSERT INTO `alamat` (`id`, `nama`, `hp`, `email`, `alamat`, `kota`, `propinsi`,`kodepos`) VALUES (NULL, 'Hasanuddin', '0868393826', 'hasanudin@gmail.com', 'Jl. Kenangan No. 66 Umbulharjo', 'Yogyakarta', 'DIY','23456');
![55](https://user-images.githubusercontent.com/62317429/79837008-ac11ba80-8365-11ea-98d7-7668acda3d9e.png)

Setelah itu, kita perlu menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama. Seperti gambar dibawah ini
![56](https://user-images.githubusercontent.com/62317429/79837009-acaa5100-8365-11ea-87e9-67caad206fb3.png)

Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.
![57](https://user-images.githubusercontent.com/62317429/79837011-acaa5100-8365-11ea-8985-62a94ad54fc6.png)

Menampilkan Data pada Aplikasi Angular
Pertama, update file api.service.ts sehingga menjadi seperti kode berikut:
![58](https://user-images.githubusercontent.com/62317429/79837012-ad42e780-8365-11ea-9483-7222dc4b8bb4.png)

kedua, Update file app.component.ts.
![59](https://user-images.githubusercontent.com/62317429/79837014-addb7e00-8365-11ea-9882-a76172a38afa.png)

Jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser.
![60](https://user-images.githubusercontent.com/62317429/79837016-ae741480-8365-11ea-956b-70922541091f.png)

Ketiga, update file app.component.html sehingga seperti pada kode berikut:
![61](https://user-images.githubusercontent.com/62317429/79837172-e9764800-8365-11ea-9616-854d6fa58b1a.png)

![62](https://user-images.githubusercontent.com/62317429/79837177-ea0ede80-8365-11ea-86f2-beebe7df4f70.png)

15. Menambahkan Data Baru
•	Pertama, buka kembali file api.service.ts dan sesuaikan kode sehingga menjadi seperti dibawah ini:
![63](https://user-images.githubusercontent.com/62317429/79837178-ea0ede80-8365-11ea-8855-40cd4bd9c3c8.png)

•	Kedua, buka file tambah-alamat.component.ts. Sesuaikan kode terhadap penambahan kode berikut:
![64](https://user-images.githubusercontent.com/62317429/79837181-eaa77500-8365-11ea-84f0-46bb19558331.png)

•	Ketiga, buka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti berikut ini
![65](https://user-images.githubusercontent.com/62317429/79837183-eb400b80-8365-11ea-8b8a-f55d86c86f37.png)

•	Keempat, tambahkan modul Form pada app.module.ts. Buka file tersebut dan sesuaikan kode dengan tambahan berikut:
![66](https://user-images.githubusercontent.com/62317429/79837187-ebd8a200-8365-11ea-8978-2a4631c9ffc4.png)

Membuat List Daftar Alamat Otomatis Diperbarui
Setelah dialog penambahan data ditampilkan dan pengguna sudah mengisi data lalu menyimpannya, dialog akan ditutup otomatis oleh perintah this.dialogRef.close(true); yang ada pada langkah ke-2. Tapi setelah dialog tertutup data baru tersebut belum masuk ke daftar alamat. Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file app.component.ts dan sesuaikan kode menjadi seperti dibawah ini:
![67](https://user-images.githubusercontent.com/62317429/79837201-ee3afc00-8365-11ea-8cfa-0e72105ebfc8.png)

![67 1](https://user-images.githubusercontent.com/62317429/79837195-ed09cf00-8365-11ea-9405-38ffb64c5522.png)

![67 2](https://user-images.githubusercontent.com/62317429/79837199-eda26580-8365-11ea-9711-d43c874d78c5.png)

16. Menampilkan Data
Tahap ini kita akan menampilkan detail data yang tersimpan. Pada tahap sebelumnya kita sudah membuat dialog untuk menampilkan data. Kita akan melakukan modifikasi kode agar data yang ditampilkan merupakan data yang sebenarnya. Ikuti langkah berikut:
Pertama, sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html.
![68](https://user-images.githubusercontent.com/62317429/79837207-eed39280-8365-11ea-8389-3650e76dd15b.png)

Kedua, buka file app.component.ts dan sesuaikan kode dengan kode berikut:
![69](https://user-images.githubusercontent.com/62317429/79837209-eed39280-8365-11ea-92a0-9a043bb4090e.png)

Ketiga, buka file detail-alamat.component.ts dan sesuaikan kode menjadi seperti berikut:
![70](https://user-images.githubusercontent.com/62317429/79837170-e7ac8480-8365-11ea-9454-ba1933e7867d.png)

Keempat, buka file detail-alamat.component.html dan sesuaikan kode menjadi seperti berikut ini:
![71](https://user-images.githubusercontent.com/62317429/79837307-10cd1500-8366-11ea-8397-09a6055cfbb4.png)

![71 1](https://user-images.githubusercontent.com/62317429/79837296-0e6abb00-8366-11ea-86df-d5410fb0929a.png)

![71 2](https://user-images.githubusercontent.com/62317429/79837304-10347e80-8366-11ea-9c86-3a9060f9d083.png)

17. Memperbarui Data
Untuk memperbarui data, kita akan menggunakan desain UI yang sama dengan fungsi penambahan data. Kita akan melakukan modifikasi pada file tambah-alamat.component.ts sehingga dapat berfungsi juga untuk melakukan pembaruan data. Lakukan langkah berikut:
Pertama, buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).
Kedua, sesuaikan kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir menjadi seperti berikut:
![72](https://user-images.githubusercontent.com/62317429/79837308-1165ab80-8366-11ea-815c-4684dcd86cc1.png)

Ketiga, sesuaikan file tambah-alamat.component.ts menjadi seperti di bawah ini:
![73](https://user-images.githubusercontent.com/62317429/79837310-11fe4200-8366-11ea-99fa-d3cb1f5e0c52.png)
Variabel data akan diisi oleh data detail alamat jika nilai variabel itemData bernilai null. Kita juga perlu melakukan modifikasi juga terhadap file app.component.ts untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada. Sesuaikan kode pada app.component.ts menjadi seperti berikut ini:
![74](https://user-images.githubusercontent.com/62317429/79837326-14f93280-8366-11ea-9b44-63dfe05110ee.png)

SEBELUM
![74 A](https://user-images.githubusercontent.com/62317429/79837311-1296d880-8366-11ea-8c60-a2141ecb218a.png)
![74 B](https://user-images.githubusercontent.com/62317429/79837312-132f6f00-8366-11ea-92f7-5c5e0122a779.png)

SESUDAH
![74 C](https://user-images.githubusercontent.com/62317429/79837318-13c80580-8366-11ea-8960-7d0b84fb490b.png)
![74 D](https://user-images.githubusercontent.com/62317429/79837321-13c80580-8366-11ea-91a2-4970d1250158.png)
![74 E](https://user-images.githubusercontent.com/62317429/79837323-14609c00-8366-11ea-8006-4e7bd83fc474.png)

18.  Menghapus data
Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts. Sesuaikan kode sehigga menjadi seperti berikut:
![75](https://user-images.githubusercontent.com/62317429/79837327-1591c900-8366-11ea-9399-6efb43620c0f.png)

Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.
![76](https://user-images.githubusercontent.com/62317429/79837330-16c2f600-8366-11ea-8289-55ef37ef4143.png)

Pastikan proses sukses di cmd
![77](https://user-images.githubusercontent.com/62317429/79837332-175b8c80-8366-11ea-9783-c787e6625ca5.png)

19. Mendistribusikan Aplikasi ke Website
Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah berikut ini:
ng build --base-href ./
![78](https://user-images.githubusercontent.com/62317429/79837334-17f42300-8366-11ea-8c4f-a46c6e9ecaaa.png)

Perintah tersebut akan menciptakan folder dist pada proyek Angular.
![79](https://user-images.githubusercontent.com/62317429/79837335-188cb980-8366-11ea-93e0-fdae99901c4e.png)

![80](https://user-images.githubusercontent.com/62317429/79837336-19255000-8366-11ea-8122-f1c170980b1a.png)

File-file di atas merupakan file hasil deployment Angular yang dapat dijalankan di berbagai lingkungan misalnya web, ekstensi Chrome, aplikasi desktop, maupun aplikasi mobile. Pindahkan isi folder tersebut pada folder htdocs pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat. Akses melalui browser dengan alamat localhost/buku-alamat. Itulah aplikasi Angular pertama Anda yang berhasil didistribusikan dalam web.
![81](https://user-images.githubusercontent.com/62317429/79837340-19bde680-8366-11ea-8ad3-e3a2693398ba.png)

Buka localhost/buku-alamat
![812](https://user-images.githubusercontent.com/62317429/79837343-1a567d00-8366-11ea-844a-6c1aa99249e1.png)

20. Push ke localhost
![813](https://user-images.githubusercontent.com/62317429/79837348-1aef1380-8366-11ea-8478-eb921c74f870.png)

![814](https://user-images.githubusercontent.com/62317429/79837349-1b87aa00-8366-11ea-8a0b-94d3d102fd6a.png)

![815](https://user-images.githubusercontent.com/62317429/79837350-1c204080-8366-11ea-9565-c3b7fb0068bf.png)

![816](https://user-images.githubusercontent.com/62317429/79837352-1c204080-8366-11ea-9780-c11508c65875.png)

![817](https://user-images.githubusercontent.com/62317429/79837355-1d516d80-8366-11ea-894b-75ccc0e05c7f.png)

![818](https://user-images.githubusercontent.com/62317429/79837356-1d516d80-8366-11ea-8adc-327089127662.png)

                                           “ ALHAMDULILLAH “










