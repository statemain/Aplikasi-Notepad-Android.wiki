<!-- Update tulisan 22 Jan 2021 -->

Hi, Devs kali ini kita kaan menginstallkan ekstension / plugin untuk MySQL Server database kita agar bisa / dapat diakses menggunakan Visual Studio Code kita, berikut pembahasannya

### Installasi Ekstension MySQL (Database Client for VS Code)
Pada bagian ini kita akan menginstallkan plugin pada Visual Studio Code, Pertama buka terlebih dahulu Visual Studio Code terlebih dahulu seperti berikut<br><br>

<img src="https://github.com/eljitech/notepadinhand/blob/master/pictures/wiki/webserver/10.PNG"/>
<br><br>

Jika sudah terbuka program Visual Studio Code kita seperti tampak gambar dibawah ini kita buka/akses bagian extension bagian samping seperti gambar dibawah ini<br><br>

<img src="https://github.com/eljitech/notepadinhand/blob/master/pictures/wiki/webserver/12.PNG"/>
<br><br>

Kemudian cari dibagian Keyword seperti gambar dibawah ini dengan mengetikkan `MySQL` lalu akan muncul beberapa list, dan pilih `MySQL (Database Client for vscode)`, <br><br>

<img src="https://github.com/eljitech/notepadinhand/blob/master/pictures/wiki/webserver/13.PNG"/>
<br><br>

Kemudian lakukan penginstallan dengan menekan tombol install seperti gambar dibawah ini<br><br>

<img src="https://github.com/eljitech/notepadinhand/blob/master/pictures/wiki/webserver/14.PNG"/>
<br><br>

Jika sudah maka akan tampak seperti gambar dibawah ini, kemudian akses icon yang ditunjukan panah merah pada samping kiri layar, klik icon database tersebut<br><br>

<img src="https://github.com/eljitech/notepadinhand/blob/master/pictures/wiki/webserver/15.PNG"/>
<br><br>

<img src="https://github.com/eljitech/notepadinhand/blob/master/pictures/wiki/webserver/16.PNG"/>
<br><br>

Kemudian akan tampak seperti gambar berikut kemudian untuk menambahkan koneksi baru ke database MySQL Server kita bisa klik tombol + pada panah merah yang ditunjukan dibawah ini<br><br>

<img src="https://github.com/eljitech/notepadinhand/blob/master/pictures/wiki/webserver/17.PNG"/>
<br><br>

### Konfigurasi Connect ke MySQL Server pada Ekstension MySQL

Jika sudah kemudian sesuaikan pengaturan seperti gambar dibawah ini, pastikan Web server kita sudah aktif beserta MySQL Server seperti tampak pada gambar dibawah ini<br><br>

<img src="https://github.com/eljitech/notepadinhand/blob/master/pictures/wiki/webserver/18.PNG"/>
<br><br>

Klik tombol connect pada bagian bawah jika konfigurasi dirasa sudah disesuaikan dengan kebutuhannya<br><br>

<img src="https://github.com/eljitech/notepadinhand/blob/master/pictures/wiki/webserver/19.PNG"/>
<br><br>

Gambar diatas sudah menunjukan bahwa kita sudah berhasil terhubung dengan MySQL server

### Melakukan Quering pada VS Code kita untuk akses MySQL dari Client
Jika sudah terhubung dengan MySQL Server kita sudah bisa membangun database dengan menggunakan Query di Visual Studio Code kita, namun bagaimana cara menggunakannya. Berikut tahapannya<br><br>

<img src="https://github.com/eljitech/notepadinhand/blob/master/pictures/wiki/webserver/Screenshot%20from%202021-01-22%2010-37-52.png"/>
<br><br>

Klik tanda + pada bagian Server seperti ditunjukan gambar diatas, kemudian akan muncul kotak dialog seperti berikut<br><br>

<img src="https://github.com/eljitech/notepadinhand/blob/master/pictures/wiki/webserver/Screenshot%20from%202021-01-22%2010-40-36.png"/>
<br><br>

Pada kotak dialog tersebut ketikkan nama database, disini untuk nama tidak diperkenankan berawalkan simbol, nomor ataupun mengandung space, misal disini seperti `db_name` jika sudah klik `Enter`<br><br>

<img src="https://github.com/eljitech/notepadinhand/blob/master/pictures/wiki/webserver/Screenshot%20from%202021-01-22%2010-41-49.png"/>
<br><br>

Pastikan muncul informasi untuk pembuatan database sudah berhasil. Kemudian untuk selanjutnya apabila kita ingin menjalankan query kita bisa mengklik icon file seperti gambar dibawah ini<br><br>

<img src="https://github.com/eljitech/notepadinhand/blob/master/pictures/wiki/webserver/Screenshot%20from%202021-01-22%2010-45-59.png"/>
<br><br>

Jika sudah maka akan muncul tampak tab baru dengan nama file sql, kemudian pastikan `db_name` (atau database yang kita pilih) sudah dalam posisi `Active`<br><br>

<img src="https://github.com/eljitech/notepadinhand/blob/master/pictures/wiki/webserver/Screenshot%20from%202021-01-22%2010-50-04.png"/>
<br><br>

Untuk menjalankan Query kita harus mengetikkan terlebih dahulu seperti gambar diatas, kemudian blok query yang ingin kita execute, selanjutnya kita klik icon Run pada gambar yang ditunjukan oleh panah putih diatas. Dan berikut merupakan demo untuk membuat table dengan query dan menjalankannya<br><br>

<img src="https://github.com/eljitech/notepadinhand/blob/master/pictures/wiki/webserver/Peek%202021-01-22%2010-51.gif"/>
<br><br>

Pada tulisan ini kita cukup, selanjutnya bisa dilihat list tulisan yang dibutuhkan. Sampai jumpa