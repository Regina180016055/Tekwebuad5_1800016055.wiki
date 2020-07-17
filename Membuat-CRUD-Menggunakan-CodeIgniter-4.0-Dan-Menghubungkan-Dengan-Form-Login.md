# Cara Membuat Project Sederhana Dengan mengaplikasikan CRUD 
Pada pertemuan kali ini kita akan membuat project sederhana CRUD dengan menggunakan CodeIgniter 4.0 dan menggunakan Bootstrap untuk membuat tampilan project lebih bagus, rapi, dan lebih atraktif. Untuk langkah pembuatannya dijelaskan sebagai berikut :

## Persiapan
1. Kita akan menggunakan hasil project Form Login yang terdahulu
![Screenshot (145)](https://user-images.githubusercontent.com/62317330/87792949-c5e07200-c86e-11ea-8f82-2f2a578804ac.png)

2. Download Bootstrap yang akan digunakan untuk tampilan project
![Screenshot (139)](https://user-images.githubusercontent.com/62317330/87791686-e3144100-c86c-11ea-9eab-0a723e1270c8.png)

3. Download Jquery 
![Screenshot (140)](https://user-images.githubusercontent.com/62317330/87792568-42bf1c00-c86e-11ea-91f9-a3ff7dc162d1.png)

![Screenshot (141)](https://user-images.githubusercontent.com/62317330/87791975-62097980-c86d-11ea-9c1b-9c08a3cc972e.png)

4. siapkan teks editor yang akan digunakan
![Screenshot (142)](https://user-images.githubusercontent.com/62317330/87792694-7732d800-c86e-11ea-9ee0-0b3d548a4d97.png)

5. Mengaktifkan xampp
![Screenshot (143)](https://user-images.githubusercontent.com/62317330/87792780-92054c80-c86e-11ea-860a-6912a3b6ecd1.png)

## Menghubungkan Project CRUD dengan Form Login yang Telah Dibuat Sebelumnya
1. Membuat folder baru yang berada di formlogin/App/views dengan nama "templatess" kemudian buat file Header.php, Footer.php, Sidebar.php, Topbar.php
![Screenshot (146)](https://user-images.githubusercontent.com/62317330/87794121-5ec3bd00-c870-11ea-8d57-651bfe8c1ea2.png)

2. Membuat folder baru yang berada di formlogin/App/views dengan nama  "Home" lalu membuat file baru di dalam folder Home dengan nama Indexs.php
![Screenshot (147)](https://user-images.githubusercontent.com/62317330/87794164-7307ba00-c870-11ea-82a7-c83cccea85cd.png)

3. Extract file Bootstrap yang telah didownload. Buat folder baru pada FormLogin/public dengan nama templatee, kemudian copy hasil extract kedalam folder tersebut ubah nama folder dengan nama assets2
![Screenshot (148)](https://user-images.githubusercontent.com/62317330/87794373-b7935580-c870-11ea-95d7-41dafdab6e3b.png)

4. Hasil download Jquery dicopy kedalam folder LoginForm/Public/templatee/assets2/js. Kemudian buat file dengan nama script.js dengan isi code sebegai berikut :
![Screenshot (149)](https://user-images.githubusercontent.com/62317330/87794418-c974f880-c870-11ea-8203-f81ac1b27f9c.png)

(isi code file script.js)
![Screenshot (194)](https://user-images.githubusercontent.com/62317330/87805011-e284a600-c87e-11ea-899f-e1a5ba8612e0.png)

5. Kemudian buka file controller yaitu User.php lalu buat function indexc
![Screenshot (150)](https://user-images.githubusercontent.com/62317330/87794845-6a63b380-c871-11ea-912e-66c8c9abf523.png)

6. Buka file M_user.php pada folder Models lalu tambah function contruct dan getAllData
![Screenshot (151)](https://user-images.githubusercontent.com/62317330/87794870-78b1cf80-c871-11ea-937b-e5c4527c89d6.png)

7. Buka file blank.html yang berada pada folder public/templatee/assets2. Kemudian pecah isi code menjadi 4 bagian dengan cara copy masing-masing code kedalam file, yaitu Header.php, Foote.phpr, Sidebar.php, dan Topbar.php. Lalu sisa Code yang ada di blank.html copy kedalam file indexs.php .
- File Blank.html
![Screenshot (152)](https://user-images.githubusercontent.com/62317330/87794911-849d9180-c871-11ea-96ec-9829fd479bde.png)

- File Header.php
![Screenshot (155)](https://user-images.githubusercontent.com/62317330/87795215-efe76380-c871-11ea-8e13-813529114c8a.png)

- File Footer.php
(Awal)
![Screenshot (153)](https://user-images.githubusercontent.com/62317330/87794951-94b57100-c871-11ea-97d8-0a15332fe5cd.png)

(akhir)
![Screenshot (154)](https://user-images.githubusercontent.com/62317330/87795005-aa2a9b00-c871-11ea-9a7e-8f6ba3d32576.png)

- File Sidebar.php
(Awal)
![Screenshot (156)](https://user-images.githubusercontent.com/62317330/87795249-fd9ce900-c871-11ea-8d1f-5c98d0ed3a72.png)

(akhir)
![Screenshot (157)](https://user-images.githubusercontent.com/62317330/87795412-3341d200-c872-11ea-83cb-516e5df2485f.png)

- File Topbar.php
(Awal)
![Screenshot (158)](https://user-images.githubusercontent.com/62317330/87795518-608e8000-c872-11ea-8c3b-aac6d43fc767.png)

(Akhir)
![Screenshot (159)](https://user-images.githubusercontent.com/62317330/87795973-f4f8e280-c872-11ea-9dce-d624a1bffea2.png)

- File indexs.php 
![Screenshot (160)](https://user-images.githubusercontent.com/62317330/87796353-7486b180-c873-11ea-929a-8b4406c551e4.png)

9. Tambahkan judul pada indexs.php
![Screenshot (161)](https://user-images.githubusercontent.com/62317330/87796999-566d8100-c874-11ea-89b6-3e219153be2b.png)

10. Buka file login.php kemudian ubah kode hingga seperti berikut : (agar saat klik login akan menuju ke tampilan CRUD)
![Screenshot (162)](https://user-images.githubusercontent.com/62317330/87797407-d4318c80-c874-11ea-8dd6-66b17674faed.png)

11. Kemudian coba buka localhost untuk melihat hasil sebagai berikut : 

(tampilan login-> isi email dan password yang benar)
![Screenshot (195)](https://user-images.githubusercontent.com/62317330/87805414-7a828f80-c87f-11ea-95bc-5c42cc5fdf0a.png)

(muncul tampilan CRUD setelah berhasil login)
![Screenshot (196)](https://user-images.githubusercontent.com/62317330/87805429-7f474380-c87f-11ea-8922-04571dcf137f.png)

## Menghubungkan Dengan Database dan Membaca Database (Read)
1. Database yang akan kita gunakan adalah database sebelumnya yaitu user, akan tetapi kita menabahkan data nim 
![Screenshot (164)](https://user-images.githubusercontent.com/62317330/87799039-f1fff100-c876-11ea-9cb1-180c31f992e2.png)

2. Buka file user.php dan M_user.php dan samakan code nya seperti berikut ini : 
- File User.php
![Screenshot (165)](https://user-images.githubusercontent.com/62317330/87799111-09d77500-c877-11ea-90d8-02de33fd5abf.png)

- File M_user.php
![Screenshot (166)](https://user-images.githubusercontent.com/62317330/87799281-3b504080-c877-11ea-860f-33b56c7100f4.png)

3. Kemudian tambahkan code membuat table pada file indexs.php
![Screenshot (167)](https://user-images.githubusercontent.com/62317330/87799912-009ad800-c878-11ea-9863-84cc289a777e.png)

4. Lalu buka Localhost dan tampilan yang akan muncul sebagai berikut (hanya tabel data database): 
![Screenshot (168)](https://user-images.githubusercontent.com/62317330/87799946-0bee0380-c878-11ea-98ab-c2c786d9beab.png)

## Tambah Data (Create)
1. Buka file indexs.php tambahkan button tambah data, lalu tambahan code hingga seperti berikut ini : 
![Screenshot (169)](https://user-images.githubusercontent.com/62317330/87800926-34c2c880-c879-11ea-9f19-8bde2bf3de59.png)

2. Buka file User.php pada Controller kemudian tambahkan function tambah
![Screenshot (170)](https://user-images.githubusercontent.com/62317330/87801113-70f62900-c879-11ea-9dfe-0c1f868b799e.png)

3. Buka file M_user.php dan tambahkan fungction tambah, seperti berikut ini : 
![Screenshot (171)](https://user-images.githubusercontent.com/62317330/87801170-85d2bc80-c879-11ea-9015-d379d4de88ab.png)

4. Menambahkan Flashdata saat penambahan data. Buka file User.php dan tambahkan code berikut ini : 
![Screenshot (172)](https://user-images.githubusercontent.com/62317330/87801211-97b45f80-c879-11ea-92ea-37e1014e12c4.png)

5. Kemudian pada file indexs.php tambahkan code seperti berikut ini : 
![Screenshot (173)](https://user-images.githubusercontent.com/62317330/87801266-ac90f300-c879-11ea-934d-84e044d3b939.png)

(code untuk membuat form tambah data)
![Screenshot (174)](https://user-images.githubusercontent.com/62317330/87801312-bfa3c300-c879-11ea-9975-df22455cec94.png)

6. Buka Localhost dan muncul tampilan sebagai berikut ini : 
(muncul button Tambah Data)
![Screenshot (175)](https://user-images.githubusercontent.com/62317330/87801492-fed21400-c879-11ea-9068-a3cf923980a8.png)

(Mengisi form tambah data)
![Screenshot (180)](https://user-images.githubusercontent.com/62317330/87802483-7fdddb00-c87b-11ea-849d-9b9ee29ca7d5.png)

(muncul flashdata data berhasil ditambah)
![Screenshot (181)](https://user-images.githubusercontent.com/62317330/87802507-8b310680-c87b-11ea-9083-51e96bfed8a4.png)

## Hapus Data (Delete)
1. Buka file indexs.php kemudian tambahkan code seperti code dibawah ini : 
![Screenshot (176)](https://user-images.githubusercontent.com/62317330/87802091-d991d580-c87a-11ea-8b68-b3e6cfb87a80.png)

2. Dan tambahkan seperti berikut : (tambahkan code yang memiliki tanda 000)
![Screenshot (177)](https://user-images.githubusercontent.com/62317330/87802137-f1695980-c87a-11ea-95e7-0787cd7394b3.png)

3. Buat function hapus di file user.php
![Screenshot (178)](https://user-images.githubusercontent.com/62317330/87802185-ff1edf00-c87a-11ea-8791-0b9376d3c8b5.png)

4. Buat function hapus di file M_user.php
![Screenshot (179)](https://user-images.githubusercontent.com/62317330/87802264-1a89ea00-c87b-11ea-9377-123446766709.png)

5. Kemudian, buka Localhost dan tampilannya sebagai berikut : 

(terdapat button delete apabila diklik akan muncul allert)
![Screenshot (182)](https://user-images.githubusercontent.com/62317330/87802641-aac82f00-c87b-11ea-9f7e-538c0581bb0e.png)

(muncul flashdata data berhasil dihapus)
![Screenshot (183)](https://user-images.githubusercontent.com/62317330/87802780-e236db80-c87b-11ea-8538-5329db09bcb4.png)

## Edit Data (Update)
1. Tambahkan code seperti berikut ini pada file index.php
![Screenshot (184)](https://user-images.githubusercontent.com/62317330/87803849-4d34e200-c87d-11ea-9be4-bbfa289fbd17.png)

![Screenshot (185)](https://user-images.githubusercontent.com/62317330/87803908-5e7dee80-c87d-11ea-936f-5893383260ab.png)

![Screenshot (186)](https://user-images.githubusercontent.com/62317330/87803969-6c337400-c87d-11ea-951d-34802fb46420.png)

2. Buka file Footer.php dan Header.php kemudian tambahkan code, seperti berikut ini :

- File Footer.php
![Screenshot (187)](https://user-images.githubusercontent.com/62317330/87804028-7b1a2680-c87d-11ea-965a-3b0aee2f8c51.png)

- File Header.php
![Screenshot (188)](https://user-images.githubusercontent.com/62317330/87804085-984ef500-c87d-11ea-984a-042482cc1bd7.png)

3. Buat function ubah di file user.php
![Screenshot (189)](https://user-images.githubusercontent.com/62317330/87804191-b7e61d80-c87d-11ea-9e6b-968a96170d5f.png)

4. Buat function ubah di file M_user.php
![Screenshot (190)](https://user-images.githubusercontent.com/62317330/87804213-c2a0b280-c87d-11ea-839a-f846da3fd4a8.png)

5. Buka Localhost kemudian akan muncul tampilan seperti dibawah ini : 

(akan mengubah data kedua)
![Screenshot (191)](https://user-images.githubusercontent.com/62317330/87804572-4195eb00-c87e-11ea-89d4-e4fb00017006.png)

(mengisi form ubah data)
![Screenshot (192)](https://user-images.githubusercontent.com/62317330/87804730-7dc94b80-c87e-11ea-9ed5-31bb96befe64.png)

(data berhasil diubah)
![Screenshot (193)](https://user-images.githubusercontent.com/62317330/87804768-89b50d80-c87e-11ea-9e7c-51c03ee63f0a.png)

## Penutup
Terima kasih atas perhatian dan waktu yang telah diluangkan untuk membaca tugas cara membuat project CRUD sederhana dengan CodeIgnite 4.0. Semoga materi ini menjadi berkah dan menjadi ladang pahala serta dapat bermanfaat bagi semua orang 👍 



