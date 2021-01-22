Hi, Devs, kali ini kita akan membahas bagaimana cara mengakses webserver beserta phpmyadmin pada komputer kita, berikut tahapannya, yang pasti hidupkan terlebih dahulu program Webserver masing-masing, seperti XAMPP Control Panel untuk pengguna Windows, LAMPP untuk pengguna Linux, disesuaikan saja.

### Tahapan Pertama: Mengecek IP Komputer (Pastikan terhubung kedalam Internet)
Ditahapan pertama memang wajib kita memahami 1 hal, untuk dapat mengakses webserver kita perlu mengaktifkan service terlebih dahulu, seperti Apache2 Webserver, jika sudah kita akan mengaksesnya dengan beberapa cara, pertama dengan mengakses menggunakan `localhost`, kita cukup ketikkan `localhost` pada webbrowser kita dan berikut webserver kita sudah bisa diakses (dengan catatan service apache2 sudah aktif)<br><br>

<img src="https://github.com/eljitech/notepadinhand/blob/master/pictures/wiki/webserver/Screenshot%20from%202021-01-21%2021-02-34.png"/>
<br><br>

Atau bisa dengan `IP` pada komputer kita, pastikan sudah terhubung dengan internet atau menggunakan ip local `127.1.1.0`, untuk mengeceknya buka terlebih dahulu command line, jika diwindows itu ada CMD, bisa mencarinya dengan mengetikkan `CMD` pada menu windows, jika linux bisa menggunakan `Terminal`, dan command untuk melihat ip pada windows bisa gunakan `ipconfig` untuk linux bisa menggunakan `ifconfig`<br><br>

<img src="https://github.com/eljitech/notepadinhand/blob/master/pictures/wiki/webserver/1.PNG"/>
<br><br>

Atau bisa juga dengan menekan tombol `Windows + R` dan berikut tampilannya dan kemudian ketikkan `CMD`, dan akan tampil seperti berikut<br><br>

<img src="https://github.com/eljitech/notepadinhand/blob/master/pictures/wiki/webserver/2.PNG"/>
<br><br>

<img src="https://github.com/eljitech/notepadinhand/blob/master/pictures/wiki/webserver/3.PNG"/>
<br><br>

Jika sudah kemudian ketikkan ip yang sudah kita lihat tersebut ke `Web Browser` seperti gambar diatas, dan ini untuk linux<br><br>

<img src="https://github.com/eljitech/notepadinhand/blob/master/pictures/wiki/webserver/Screenshot%20from%202021-01-21%2021-18-19.png"/>
<br><br>

Jika sudah tampak perhatian di OS `Windows` terdapat `IPv4 Address`, Nomor IP tersebut lah komputer kita sekarang, untuk di `linux` disini kita dapat melihatnya di bagian `enps3s0` terdapat pada bagian `inet` dan berikut tampilannya<br><br>

<img src="https://github.com/eljitech/notepadinhand/blob/master/pictures/wiki/webserver/Screenshot%20from%202021-01-21%2021-18-19.png"/>
<br><br>

Dan berikut tampilan dalam Web Browser kita<br><br>

<img src="https://github.com/eljitech/notepadinhand/blob/master/pictures/wiki/webserver/Screenshot%20from%202021-01-21%2021-11-07.png"/>
<br><br>

### Tahapan Kedua : Mengakses phpMyAdmin
Untuk dapat mengakses `phpMyAdmin` kita juga perlu mengaktifkan terlebih dahulu service `MySQL Server` pada paket web server kita, jika sudah kemudian kita cukup mengaksesnya dengan menggunakan `http://ip-address/phpmyadmin/` dan akses melalui web browser seperti tampak berikut<br><br>

<img src="https://github.com/eljitech/notepadinhand/blob/master/pictures/wiki/webserver/Screenshot%20from%202021-01-21%2021-34-27.png"/>
<br><br>

Ketik dulu ip beserta akses terhadap phpmyadminnya seperti gambar diatas, dan akan tampak halaman web phpmyadmin login seperti berikut,<br><br>

<img src="https://github.com/eljitech/notepadinhand/blob/master/pictures/wiki/webserver/Screenshot%20from%202021-01-21%2021-34-49.png"/>
<br><br>

Dan berikut jika tanpa login user<br><br>

<img src="https://github.com/eljitech/notepadinhand/blob/master/pictures/wiki/webserver/Screenshot%20from%202021-01-21%2021-37-37.png"/>
<br><br>

Pada tulisan ini kita cukup, selanjutnya bisa dilihat list tulisan yang dibutuhkan. Sampai jumpa
