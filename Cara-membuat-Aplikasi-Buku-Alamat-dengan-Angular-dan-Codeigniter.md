### Untuk membuat aplikasinya, apa saja yang di butuhkan?
1.  Instalasi Angular
2.  Memasang Template
3. Instalasi Codeigniter
4. Membuat Data Server

### bagaimana langkah instalasinya ? berikut langkah pembuatan Aplikasi Buku Alamat

***



1. langkah pertama Instalasi Angular terlebih dahulu caranya ketik ng new buku-alamat pada command line (cmd) NodeJs jika menggunakan Windows seperti berikut lalu ketik Y
![image](https://user-images.githubusercontent.com/62318627/79035480-5a409600-7be9-11ea-949f-ccdb676626c8.png)

***


3. nanti akan muncul pertanyaan Which stylesheet format would you like to use? Pilihlah CSS agar style desainnya menggunakan CSS.
![image](https://user-images.githubusercontent.com/62318627/79035494-73494700-7be9-11ea-818f-a6aad4d78264.png)

***


3. setelah selesai maka aka nada folder baru bernama buku-alamat. Masuk kedalam folder dengan cmd
Caranya cd buku-alamat setelah itu masuk ke server dengan cara ng serve seperti gambar berikut                     
![image](https://user-images.githubusercontent.com/62318627/79035510-8f4ce880-7be9-11ea-9e04-9ce3ad8f90e7.png)

***


4. setelah Compiled successfully. Buka browser lalu masuk localhost:4200.                             
![image](https://user-images.githubusercontent.com/62318627/79035527-ae4b7a80-7be9-11ea-8add-0a721e9e5eaa.png)

***


5. File utama pengembangan ada pada folder app. Folder tersebut berisi beberapa file diantaranya:
* app-routing-module.ts untuk mengatur navigasi.
* app.component.css untuk membuat style desain user interface
* app.component.html untuk membuat desain user interface.
* app.component.spec.ts
* app.component.ts untuk menuliskan perintah-perintah program termasuk algoritma.
* app.module.ts file utama aplikasi untuk mengatur library-libary yang digunakan termasuk mengatur routing dan component yang digunakan.                                                 
![image](https://user-images.githubusercontent.com/62318627/79035533-be635a00-7be9-11ea-9b0d-89ae01cf31e2.png)

***


6. selanjutnya Memasang Template, pada kesempatan ini kita dapat menggabungkan sistem Angular dengan beberapa framework user interface seperti Material Desain, Bootstrap, Uikit, maupun Onsen.
Cara memasangnya dengan perintah 
![image](https://user-images.githubusercontent.com/62318627/79035548-e6eb5400-7be9-11ea-86d7-091c2bd681e7.png)                                 
Pastikan terminal sudah masuk ke folder project Angular yang sebelumnya sudah dibuat. Jika server sebelumnya masih berjalan, tekan Ctrl+C untuk menghentikan server Angular yang berjalan.

***



7. Lalu akan muncul pilihan tema dan pilihlah sesuai selera kemudian klik enter > pilih Yes > kemudian pilih Yes lagi
![image](https://user-images.githubusercontent.com/62318627/79035557-fe2a4180-7be9-11ea-924f-538e51b9477d.png)

***


### Langkah selanjutnya yaitu mengedit Template yang sudah kita download tadi, caranya

1. kita buka file app.module.ts dan import material desain seperti pada program di bawah ini.    
![image](https://user-images.githubusercontent.com/62318627/79035574-37fb4800-7bea-11ea-8f45-609a20cd965c.png)

***


2. Pada file app.component.html , ketikkan perintah seperti gambar di bawah ini.    
![image](https://user-images.githubusercontent.com/62318627/79035588-4a758180-7bea-11ea-8feb-b5e6e0939437.png)

***


3. Selanjutnya membuat UI desingen catanya, Tambahkan CSS pada file app.component.css dengan kode berikut ini:   
![image](https://user-images.githubusercontent.com/62318627/79035595-58c39d80-7bea-11ea-99cf-85dd319019dd.png)

***


4. Tambahkan modul komponen Button pada app.module.ts   
![image](https://user-images.githubusercontent.com/62318627/79035603-6711b980-7bea-11ea-8c56-04b947871b62.png)

***


5. Selanjutnya Tambahkan button pada app.component.html didalam Toolbar   
 ![image](https://user-images.githubusercontent.com/62318627/79035607-75f86c00-7bea-11ea-8e05-fa1cef2d1430.png)

***


6. Selanjutnya membuat Card Daftar Alamat, caranya dengan  Memasukkan komponen Card, List, dan Icon kedalam app.module.ts seperti gambar berikut     
![image](https://user-images.githubusercontent.com/62318627/79035613-8577b500-7bea-11ea-8aa4-848ecdc23662.png)

***


7. Selanjutnya desain card pada app.component.html. simpan gambar pada folder src/assets. Simpan dengan nama avatar.png agar gambar tersebut muncul sebagai avatar pada list yang dibuat.     
![image](https://user-images.githubusercontent.com/62318627/79035620-945e6780-7bea-11ea-985c-2f7b60ee78d4.png)

***


8. Langkah selanjutnya membuat list menu, caranya dengan  memasukkan MatListModule kedalam app.module.ts.      
![image](https://user-images.githubusercontent.com/62318627/79035630-a3451a00-7bea-11ea-8ed5-dedfde9b10b5.png)

***


9. Selanjutnya kita tambahkan kode HTML pada file app.component.html yang sebelumnya sudah diberikan kode untuk menampilkan Card dan List. Tambahkan kode pada bagian berikut ini:      
![image](https://user-images.githubusercontent.com/62318627/79035640-bc4dcb00-7bea-11ea-8764-ca6e925f85ea.png)
***



10. Selanjutnya membuat Dialog penambahan Alamat, caranya Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts               
![image](https://user-images.githubusercontent.com/62318627/79035650-d7203f80-7bea-11ea-9953-b1a0bc09edc5.png)

***


11. Selanjutnya Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut.
![image](https://user-images.githubusercontent.com/62318627/79035654-e8694c00-7bea-11ea-8c40-70e74817359d.png)

  Lalu tunggu sampai                
![image](https://user-images.githubusercontent.com/62318627/79035661-fae38580-7bea-11ea-8667-0f79f57a275f.png)

***


12. Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Kode baru tersebut adalah:         
![image](https://user-images.githubusercontent.com/62318627/79035667-09ca3800-7beb-11ea-8ea1-9a7b7618b4ef.png)

***


13. Selanjutnya kita perlu menambahkan komponen tersebut pada atribut EntryComponents yang ada pada app.module.ts.         
![image](https://user-images.githubusercontent.com/62318627/79035676-1b134480-7beb-11ea-85df-5f8be1c06763.png)

***


14. Selanjutnya kita buat dialog tambah alamatnya caranya dengan  menambahkan alamat baru. Pada file tambah-alamat/tambah-alamat.component.html                
![image](https://user-images.githubusercontent.com/62318627/79035692-29f9f700-7beb-11ea-9b81-c24e81814dfc.png)

***


15. Selanjutnya berikan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts.         
![image](https://user-images.githubusercontent.com/62318627/79035698-3f6f2100-7beb-11ea-8fc5-cf068f8d91ae.png)

***


16. Selanjutnya Tambahkan perintah (click)="tambahAlamat()" pada file app.component.html.
![image](https://user-images.githubusercontent.com/62318627/79035706-50b82d80-7beb-11ea-8c71-17997ceb3788.png)

***


### Selanjutnya membuat Dialog detail almat
Caranya    
   
1. Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal. Dengan cara          
![image](https://user-images.githubusercontent.com/62318627/79035723-6e859280-7beb-11ea-81c5-de7c2547f150.png)

***


2. Tambahkan kode HTML berikut ini pada detail-alamat.component.html:              
![image](https://user-images.githubusercontent.com/62318627/79035730-7c3b1800-7beb-11ea-932e-d575619498ea.png)

***


3. Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts, lalu tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog                 
![image](https://user-images.githubusercontent.com/62318627/79035739-8bba6100-7beb-11ea-8078-7f21199aa78e.png)

***


4. Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.               
![image](https://user-images.githubusercontent.com/62318627/79035744-996fe680-7beb-11ea-9c15-9048395b6438.png)

***


***

### Membuat Dialog Konfirmasi Hapus Data

***

1.membuat komponen dialog-konfirmasi menggunakan perintah berikut ini.                    
![image](https://user-images.githubusercontent.com/62318627/79035761-b3112e00-7beb-11ea-8d54-9f8cdaa481d9.png)

***


 2.selanjutnya Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.Import komponen DialogKonfirmasiComponent pada app.component.ts                  
![image](https://user-images.githubusercontent.com/62318627/79035769-c2907700-7beb-11ea-9d90-9e0dbb1bdc19.png)

***


3. lalu beri kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.            
![image](https://user-images.githubusercontent.com/62318627/79035780-cfad6600-7beb-11ea-9548-93bac7bb23c4.png)

***


4. lalu menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol hapus                      
![image](https://user-images.githubusercontent.com/62318627/79035785-e05ddc00-7beb-11ea-995b-1fcb69c07784.png)

***


### Membuat Dialog Edit Data

***

Selanjutnya membuat dialog edit data, caranya bagaimana?
Berikut ini caranya 

***

1. kita akan menggunakan Codeigniter yang sudah dikonfirgurasi agar dapat digunakan untuk keperluan pembuatan API. Unduh file dari repositori github `https://github.com/faridsurya/restapi_codeigniter3` . Setelah selesai download, maka Ekstrak dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api.                               
![image](https://user-images.githubusercontent.com/62318627/79035808-04b9b880-7bec-11ea-9e1e-02e46d2f878b.png)

***


2. selanjutnya kita atur koneksi http angularnya pada app.module.ts seperti berikut                
![image](https://user-images.githubusercontent.com/62318627/79035820-22871d80-7bec-11ea-97d9-75639c7f0a8c.png)

***


3. Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut           
![image](https://user-images.githubusercontent.com/62318627/79035826-3af73800-7bec-11ea-9cea-d29918f5028f.png)

***


4. Tuliskan kode berikut ini pada file api.service.ts.            
![image](https://user-images.githubusercontent.com/62318627/79035832-4ea29e80-7bec-11ea-89aa-a5dc197a02e6.png)

***


5. Selanjutnya membuat fungsi pada api.service.ts. caranya sebagai berikut                    
![image](https://user-images.githubusercontent.com/62318627/79035849-6d089a00-7bec-11ea-8edb-9bb1e242ed71.png)

***


6. Setelah itu, memanggil data pada server melalui komponen app.component.ts. catanya sebagai berikut.              
![image](https://user-images.githubusercontent.com/62318627/79035866-8a3d6880-7bec-11ea-8511-d7c460033a19.png)

***


7. Service yang dipanggil pada fungsi tersebut adalah fungsi status() yang memanggil data dari server http://localhost/rest-api/index.php/api/status.                      
Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network dan perhatikan gambar berikut apabila sudah benar maka akan seperti berikut                                                                   
![image](https://user-images.githubusercontent.com/62318627/79035872-9d503880-7bec-11ea-9307-0bf77c46cae9.png)

***


***

### Menyediakan Data pada API 

***
                                                            
Langkah selanjutnya membuat database yang akan di tampilkan nanti, caranya sebagai berikut :

***

1. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat, dan table dengan nama alamat seperti gambar berikut, apabila sudah selesai maka insertkan script brikut `INSERT INTO `alamat` (`id`, `nama`, `hp`, `email`, `alamat`, `kota`, `propinsi`,`kodepos`) VALUES (001, 'Hasanuddin', '0868393826', 'hasanudin@gmail.com', 'Jl. Kenangan No. 66 Umbulharjo', 'Yogyakarta', 'DIY','23456');`                         
![image](https://user-images.githubusercontent.com/62318627/79035886-b9ec7080-7bec-11ea-8cb5-d2b1f5ca0ff4.png)

***


2. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database                             
![image](https://user-images.githubusercontent.com/62318627/79035890-c83a8c80-7bec-11ea-810d-83e9f154fc6f.png)

***


3. Berikutnya buka file application/controllers/Api.php, lalu masukkan script seperti d bawah ini. underscore (_) adalah metode transmisi data via HTTP. Misalnya data_get() maka itu berarti fungsi tersebut dapat diakses melalui url http://localhost/rest-api/index.php/api/data dengan metode GET                                                               
![image](https://user-images.githubusercontent.com/62318627/79035897-ed2eff80-7bec-11ea-9ab7-23d690027181.png)

***


### Menampilkan Data pada Aplikasi Angular

***

1. update file api.service.ts sehingga menjadi seperti kode berikut:                                     
![image](https://user-images.githubusercontent.com/62318627/79035909-020b9300-7bed-11ea-8c17-40e0cb0abd97.png)

***


2. selanjutnya Update file app.component.ts.                                    
![image](https://user-images.githubusercontent.com/62318627/79035920-249dac00-7bed-11ea-88e4-3c49a296d0eb.png)

***


3. selanjutnya untuk memeriksa maka Jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser. Maka kalua sukses tampilannya akan menjadi seperti berikut                                                                                                            
![image](https://user-images.githubusercontent.com/62318627/79035925-31ba9b00-7bed-11ea-8803-332cc9a4a257.png)

***


4. setelah iyu update file app.component.html sehingga seperti pada kode berikut:                                                                                 
![image](https://user-images.githubusercontent.com/62318627/79035929-3f702080-7bed-11ea-8662-3af501adaf6a.png)
 
***


5. apabila semua sudah benar maka tampilannya akan seperti berikut, tampilan ini mengambil data dari database yang tadi sudah kita buat                                                                          
![image](https://user-images.githubusercontent.com/62318627/79035938-4dbe3c80-7bed-11ea-89ed-5b388f4048ee.png)

***


***

### Menambahkan Data Baru

***

Sekarang kita akan membuat dialog tambah data baru untuk menyimpan data ke database. Caranya sebagai berikut :

1. buka kembali file api.service.ts lalu ubah menjadi seperti gambar berikut . fungsi simpan(data) akan mengirimkan data ke server dengan metode POST                                                                       
![image](https://user-images.githubusercontent.com/62318627/79035957-69294780-7bed-11ea-8afd-3e69da070a24.png)

***


2. setelah itu buka file tambah-alamat.component.ts. Parameter data pada fungsi simpan() diperoleh dari tombol yang terdapat pada tambah-alamat.component.html. Parameter data tersebut merupakan objek yang berisi data-data formulir. Ubahlah kodingannya hingga menjadi seperti gambar berikut                                                                    
![image](https://user-images.githubusercontent.com/62318627/79035966-79d9bd80-7bed-11ea-9d80-63c812d1a307.png)

***


3. selanjutnya  buka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti berikut ini:                                                                             
![image](https://user-images.githubusercontent.com/62318627/79035972-8c53f700-7bed-11ea-9f3f-c912247396e4.png)

***


4. tambahkan modul Form pada app.module.ts. Buka file tersebut dan sesuaikan kode dengan tambahan berikut:                                        
![image](https://user-images.githubusercontent.com/62318627/79035977-9d046d00-7bed-11ea-988b-6c76ef2a64d7.png)

***


***

### Membuat List Daftar Alamat Otomatis Diperbarui

***

1. Selanjutnya membuat daftar alamat otomatis diperbarui caranya dengan buka file app.component.ts lalu tambahkan kodingan berikut                                                             
![image](https://user-images.githubusercontent.com/62318627/79035980-b4435a80-7bed-11ea-953d-6e2198809157.png)

***


***

### Menampilkan Data

***

Selanjutnya menampilkan data 

1. sesuaiakan button yang membuka dialog detail data pada file app.component.html.                                          
![image](https://user-images.githubusercontent.com/62318627/79035995-d5a44680-7bed-11ea-8680-2cb0a41d2831.png)

***


2. langkah selanjutnya buka file app.component.ts dan beri kodingan berikut                                         
![image](https://user-images.githubusercontent.com/62318627/79036058-814d9680-7bee-11ea-95f1-95df609e6bec.png)

***


3. lalu buka file detail-alamat.component.ts dan beri kodingan seperti berikut ini                                                                
![image](https://user-images.githubusercontent.com/62318627/79036068-95919380-7bee-11ea-9c79-2aef7b0ac983.png)

***


4. lalu selanjutnya buka file detail-alamat.component.html, dan ubah kodinagnnya menjadi seperti berikut ini                              
![image](https://user-images.githubusercontent.com/62318627/79036072-a4784600-7bee-11ea-84ac-001a1d6b2deb.png)

***


***

### Memperbarui Data

***

 Pada langkah memperbarui data, kita akan menggunakan fungsi yang sama dengan penambahan data. Kita akan melakukan modifikasi pada file tambah-alamat.component.ts sehingga dapat berfungsi juga untuk melakukan pembaruan data

1. buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).                                                       
![image](https://user-images.githubusercontent.com/62318627/79036083-c1147e00-7bee-11ea-8cc4-c6f51d0c785f.png)

***


2. setelah itu ubah kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir seperti gambar berikut                                                             
![image](https://user-images.githubusercontent.com/62318627/79036088-ce316d00-7bee-11ea-9572-6791d003dcc9.png)

***


3. setelah itu ubah file tambah-alamat.component.ts seperti gambar berikut                                                 
![image](https://user-images.githubusercontent.com/62318627/79036092-dc7f8900-7bee-11ea-8259-bc3564f012e6.png)

***


4. selanjutnya kita juga ubah file app.component.ts untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada. Lakukan seperti gambar berikut                                                                    
![image](https://user-images.githubusercontent.com/62318627/79036097-f4efa380-7bee-11ea-8805-5791ab8f4af3.png)

***


***

### Menghapus Data

***

Membuat fungsi hapus data caranya 

1. Untuk membuat fungsi penghapusan data, kita perlu untuk menambahkan kodiingan pada app.component.ts. Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.                                                          
![image](https://user-images.githubusercontent.com/62318627/79036107-0afd6400-7bef-11ea-9271-e8785a05c302.png)

***


Terahir Mendistribusikan Aplikasi ke Website 
Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Caranya dengan menuniskan perintah berikut ini                                                              
![image](https://user-images.githubusercontent.com/62318627/79036114-1badda00-7bef-11ea-9a73-8d501fec2cde.png)

***


Perintah tersebut akan menciptakan folder dist pada proyek Angular.
Setelah iyu maka akan jadi folder yang berisikan file file berikut ini, lalu pindah ke dalam file htdoc agasr bias di panggil dengan cara menuliskan perintah `localhost/buku-alamat`                                                             
![image](https://user-images.githubusercontent.com/62318627/79036119-28cac900-7bef-11ea-9ac1-701295b56bbc.png)

***
### Beberapa Eror Yang Sempat Saya Dapati
***

apabila kalian kedapatan eror seperti gambar berikut, jangan panik, kalian hanya perlu hapus data.data.id, dan sisakan kaliamat data saja pada halaman tambah-alamat.componen.ts, lalu priksa bagian api.service.ts nya, pastikan sama dengan yang di modul                
![image](https://user-images.githubusercontent.com/62318627/79068828-f8208780-7cf3-11ea-89d7-8b564844d7fa.png)


***
Apa bila kalian mendapati **eror failed to load resource the server responded with a status of 500**
jangan panik, periksa kembali inputan ke database kalian, pastikan nama colom inputan sama dengan yang kalian inputkan, contohnya apabila di database tulisannya propinsi, maka kalian juga harus menginputkan propinsi.. 

![image](https://user-images.githubusercontent.com/62318627/79068676-e7234680-7cf2-11ea-946c-e16ad5f8cbad.png)


***
apabila menemui eror saat localhost di inspect, dan kedapatan status code 405 No allowd seperti gambar ini

![image](https://user-images.githubusercontent.com/62318627/79069176-5f3f3b80-7cf6-11ea-9a13-19ed96a297eb.png)

maka cara memperbaikinya dengan cara buka Api.php lalu pada bagian header di ubah `header("Access-Control-Allow-Origin: *"); ` lalu refresh browser anda maka statusnya akan berubah menjadi OK




## selesai, selamat mencoba............
 