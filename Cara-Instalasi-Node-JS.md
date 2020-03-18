### Node.js

Node.js adalah platform perangkat lunak pada sisi peladen dan aplikasi jaringan. Ditulis dengan bahasa JavaScript dan dijalankan pada Windows, Mac OS X, dan Linux tanpa perubahan kode program.


### Ekosistem Sistem Operasi Pada Perangkat Anda

Sistem operasi stand alone
Sistem yang pertama adalah stand alone, masuk dari stand alone ini adalah sistem operasi tersebut memang sudah sangat lengkap, dapat berdiri sendiri serta mampu untuk digunakan sebagai single user dan juga multi user. Sistem operasi stand alone ini juga mempunyai beberapa fitur tertentu dimana sistem operasinya sudah kita kenal yakni seperti windows, linux dan juga OS mac yang mana merupakan contoh dari sebuah sistem operasi stand alone.

Sistem operasi jaringan
Untuk yang kedua adalah sistem operasi jaringan, dimana sistem ini sistem yang khusus digunakan untuk menangani jaringan. Fungsi dari sebuah sistem operasi jaringan memang sangat  banyak, diantaranya adalah yang memungkinkan para pengguna untuk bisa membagikan berkas, penggunaan printer atau alat cetak secara bersama- sama, HTTP servise, DNS servise dan lain sebagainya.

Sistem operasi embedded
Untuk selanjutnya ini adalah sistem operasi embedded. Embedded ini memiliki arti ditanamkan, yang berarti sistem operasi ini merupakan sebuah sistem yang tertanam di dalam sebuah komputer serta hanya di program untuk melakukan atau melaksanakan fungsi tertentu secara spesifik.

sistem operasi live CD
Selanjutnya ada sistem operasi live CD, dimana sistem ini tersimpan pada bootable CD maupuan VCD yang bisa langsung di jalankan tanpa perlu melakukan penginstalan secara permanen. Sistem operasi yang seperti ini mempunyai sebuah kapasitas yang cukup ringan, kurang lebih ukurannya dibawah CD dan hanya mempunyai fitur yang cukup terbatas.
Didalam sebuah perkembangannya, sistem operasi live CD ini dapat memungkinkan seluruh pengguna untuk tidak perlu repot- repot melakukan instal ulang pada komputernya.


### Instalasi Node.js dan Npm

Instalasi Node.js di Windows
Untuk instalasi di Windows, Kamu cukup mengunduh installer yang telah disediakan untuk Windows. Buka halaman download Node.js dan klik tautan unduhan untuk Windows Installer. Jalankan installer dan ikuti panduannya seperti menginstal aplikasi lainnya pada Windows.

Instalasi Node.js di Mac OS
Sama seperti di Windows, untuk instalasi di Mac OS pun Kamu cukup mengunduh installer yang telah disediakan untuk Mac OS. Buka halaman download Node.js dan klik tautan unduhan untuk Macintosh Installer. Jalankan installer dan ikuti panduannya seperti menginstal aplikasi pada umumnya.

Instalasi Pada Linux berbasis Ubuntu dan Debian
Untuk instalasi di Ubuntu, lebih mudah menggunakan Package Manager. Langkah-langkah berikut dapat diterapkan pada Ubuntu 14.04 LTS ke atas dan Debian 8 ke atas. Selain itu juga dapat diterapkan pada distribusi turunannya seperti Linux Mint 17, Elementary OS Freya dan Trisquel 7.

Pada terminal jalankan perintah berikut:

curl -sL https://deb.nodesource.com/setup_4.x | sudo -E bash -
sudo apt-get install -y nodejs
sudo apt-get install -y build-essential

Adapun untuk instalasi di distribusi linux lainnya, Kamu bisa merujuk ke halaman panduan instalasi langsung di website Node.js disini.

Cek Hasil Instalasi
Untuk memastikan NodeJS sudah terinstal dengan baik dan sudah terdaftar di path (untuk Windows), buka jendela baru terminal atau cmd lalu ketikkan perintah berikut:

node -v

npm -v

Kedua perintah di atas berfungsi untuk mengecek nomor versi  nodejs dan npm. Apabila nomor versi muncul maka itu artinya nodejs dan npm sudah siap digunakan.


###  Cantumkan hasil instalasi berupa screenshot versi nodejs dan npm yang berhasil dipasang
Versi yang saya gunakan adalah

## $npm -v
6.11.3

## $node -v
v10.17.0