# Cara Membuat Project Sederhana Dengan mengaplikasikan CRUD 
Pada pertemuan kali ini kita akan membuat project sederhana CRUD dengan menggunakan CodeIgniter 4.0 dan menggunakan Bootstrap untuk membuat tampilan project lebih bagus, rapi, dan lebih atraktif. Untuk langkah pembuatannya dijelaskan sebagai berikut :

## Persiapan
1. Kita akan menggunakan hasil project Form Login yang terdahulu
2. Download Bootstrap yang akan digunakan untuk tampilan project
3. Download Jquery 
4. siapkan teks editor yang akan digunakan
5. Mengaktifkan xampp

## Menghubungkan Project CRUD dengan Form Login yang Telah Dibuat Sebelumnya
1. Membuat folder baru yang berada di formlogin/App/views dengan nama "templatess" kemudian buat file Header.php, Footer.php, Sidebar.php, Topbar.php
2. Membuat folder baru yang berada di formlogin/App/views dengan nama  "Home" lalu membuat file baru di dalam folder Home dengan nama Indexs.php
3. Extract file Bootstrap yang telah didownload. Buat folder baru pada FormLogin/public dengan nama templatee, kemudian copy hasil extract kedalam folder tersebut ubah nama folder dengan nama assets2
4. Hasil download Jquery dicopy kedalam folder LoginForm/Public/templatee/assets2/js. Kemudian buat file dengan nama script.js dengan isi code sebegai berikut :
5. Kemudian buka file controller yaitu User.php lalu buat function indexc
6. Buka file M_user.php pada folder Models lalu tambah function contruct dan getAllData
7. Buka file blank.html yang berada pada folder public/templatee/assets2. Kemudian pecah isi code menjadi 4 bagian dengan cara copy masing-masing code kedalam file, yaitu Header.php, Foote.phpr, Sidebar.php, dan Topbar.php. Lalu sisa Code yang ada di blank.html copy kedalam file indexs.php .
9. Tambahkan judul pada indexs.php
10. Buka file logn.php kemudian ubah kode hingga seperti berikut : (agar saat klik login akan menuju ke tampilan CRUD)
10. Kemudian coba buka localhost untuk melihat hasil sebagi berikut

## Menghubungkan Dengan Database dan Membaca Database (Read)
1. Database yang akan kita gunakan adalah database sebelumnya yaitu user, akan tetapi kita menabahkan data nim 
2. Buka file user.php dan M_user.php dan samakan code nya seperti berikut ini : 
3. Kemudian tambahkan code membuat table pada file indexs.php
4. Lalu buka Localhost dan tampilan yang akan muncul sebagai berikut : 

## Tambah Data (Create)
1. Buka file indexs.php tambahkan button tambah data, lalu tambahan code hingga seperti berikut ini : 
2. Buka file User.php pada Controller kemudian tambahkan function tambah
3. Buka file M_user.php dan tambahkan fungction tambah, seperti berikut ini : 
4. Menambahkan Flashdata saat penambahan data. Buka file User.php dan tambahkan code berikut ini : 
5. Kemudian pada file indexs.php tambahkan code seperti berikut ini : 
6. Buka Localhost dan muncul tampilan sebagai berikut ini : 

## Hapus Data (Delete)
1. Buka file indexs.php kemudian tambahkan code seperti code dibawah ini : 
2. Dan tambahkan seperti berikut : 
3. Buat function hapus di file user.php
4. Buat function hapus di file M_user.php
5. Kemudian, buka Localhost dan tampilannya sebagai berikut : 

## Edit Data (Update)
1. Tambahkan code seperti berikut ini pada file index.php
2. Buka file Footer.php kemudian tambahkan “assets2/” seperti berikut ini :
3. Buat function ubah di file user.php
4. Buat function ubah di file M_user.php
5. Buka LOcalhost kemudian akan muncul tampilan seperti dibawah ini : 

## Penutup
Terima kasih atas perhatian dan waktu yang telah diluangkan untuk membaca tugas cara membuat project CRUD sederhana dengan CodeIgnite 4.0. Semoga materi ini menjadi berkah dan menjadi ladang pahala serta dapat bermanfaat bagi semua orang 👍 



