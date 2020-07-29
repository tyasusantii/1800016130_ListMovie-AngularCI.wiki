Nama : Tia Susanti

NIM : 1800016130

Kelas : Tekweb Lanjut C

Kelas Praktikum : C

Langkah - langkah dalam Editing Membuat Daftar menggunakan Angular dan CodeIgniter CRUD :

- Pertama membuat aplikasi angular dengan mengetikkan ng daftar_drakor di cmd.

- Setelah selesai pembuatan aplikasi jalankan perintah untuk masuk ke project aplikasi dengan mengetikkan cd ng daftar_drakor

- Kemudian untuk memastikan bahwa aplikasi Angular sudah berhasil dibuat, jalankan dengan mengetikkan ng s –open.

- Selanjutnya membuat material design dengan mengetikkan perintah di cmd ng add @angular/material.

- lalu masuk sublime untuk memulai mengcoding

1. Buka XAMPP lalu nayalakan Apache dan Mysql

![image](https://user-images.githubusercontent.com/62322069/88698874-d0352280-d130-11ea-948d-9e184889e7bc.png)

2. buka cmd ketik ng new daftar-drakor ( membuat folder angular) untuk tambah,hapus dan folder home ng g c tambah ng g c hapus akan menciptakan folder material : ng add

3. Selanjutnya, buat folder AppModule.ts

![image](https://user-images.githubusercontent.com/62322069/88699581-bc3df080-d131-11ea-9f3b-09d594368f37.png)

4. Kemudian, AppComponent.html ( MENGATUR ROUTER)

![image](https://user-images.githubusercontent.com/62322069/88701290-03c57c00-d134-11ea-9ee7-a5697cab1e12.png)

5. Lalu, coding pada login sekaligus pengaturan untuk routing dan CSS dan hanya bisa login sesuai nama yang ada di coding

![image](https://user-images.githubusercontent.com/62322069/88701637-79314c80-d134-11ea-88c2-b9d341d3b9e5.png)

6. Dan, login.component.ts

![image](https://user-images.githubusercontent.com/62322069/88701829-c3b2c900-d134-11ea-9d34-81b48bc8549e.png)

7. Selanjutnya, login.component.css

![image](https://user-images.githubusercontent.com/62322069/88702056-0379b080-d135-11ea-8d30-be1efa167d36.png)

8. Maka, hasil tampilan login nya seperti berikut

![image](https://user-images.githubusercontent.com/62322069/88702420-7be07180-d135-11ea-93bf-ac40f01f57d9.png)

9. Setelah itu, coding tambah.component.html

![image](https://user-images.githubusercontent.com/62322069/88702731-e85b7080-d135-11ea-8100-935fbcac77f1.png)

10. Kemudian, tambah.component.ts

![image](https://user-images.githubusercontent.com/62322069/88702855-25276780-d136-11ea-81e2-d55193976134.png)

11. Lalu, coding hapus.component.html

![image](https://user-images.githubusercontent.com/62322069/88703045-6b7cc680-d136-11ea-8264-7020cb679064.png)

12. coding hapus.component.ts

![image](https://user-images.githubusercontent.com/62322069/88703291-b5fe4300-d136-11ea-9124-961c99cdd1a6.png)

13. coding Home ( Ini adalah inti dari coding halaman yang memuat CRUD)

![image](https://user-images.githubusercontent.com/62322069/88703511-fc53a200-d136-11ea-8c9d-92b58872c102.png)

14. coding home.compenent.ts

![image](https://user-images.githubusercontent.com/62322069/88707387-5c007c00-d13c-11ea-9923-8f7d3d0639ed.png)

BAGIAN BACK END CODEIGNITER

- Download CodeIgniter pindahkan ke htdocs ubah menjadi rest-api Buat Database di localhost/phpmyadmin, maka tampilan database nya seperti berikut

![image](https://user-images.githubusercontent.com/62322069/88782163-73c91600-d1b7-11ea-8022-9af82a24af12.png)

- Buka File database.php sesuaikan dengan nama database

![image](https://user-images.githubusercontent.com/62322069/88704600-83ede080-d138-11ea-96c8-9f3dcb498986.png)

- coding fungsi api.php agar koneksi ke database

![image](https://user-images.githubusercontent.com/62322069/88704815-d7602e80-d138-11ea-95db-e5f7c6a33a7e.png)

BAGIAN INTEGRASI ANGULAR DAN CI

- Koneksikan ke Rest Api untuk membuat service api ng g service api dan coding service api.ts agar connect

![image](https://user-images.githubusercontent.com/62322069/88705046-2e660380-d139-11ea-8161-1f3d819cbbe8.png)

BAGIAN MELAKUKAN CRUD

- Bagian Login Tampilan

![image](https://user-images.githubusercontent.com/62322069/88705281-800e8e00-d139-11ea-8239-8f06b799eb23.png)

- Ketik username sesuai isi coding kalau salah tidak akan masuk

![image](https://user-images.githubusercontent.com/62322069/88705708-1a6ed180-d13a-11ea-95d0-94713c91e492.png)

- Maka, tampilan home seperti berikut

![image](https://user-images.githubusercontent.com/62322069/88778955-60b44700-d1b3-11ea-8dcc-d01424107e81.png)

- Menambahkan Data Tampilan

![image](https://user-images.githubusercontent.com/62322069/88779003-6d389f80-d1b3-11ea-83f7-273185b9aeb8.png)

-  Dan, hasil nya seperti berikut

![image](https://user-images.githubusercontent.com/62322069/88780473-3bc0d380-d1b5-11ea-9135-b2cf2557c553.png)

-  Mengisi data kembali

![image](https://user-images.githubusercontent.com/62322069/88779178-aa049680-d1b3-11ea-84b8-3de0fd2330d5.png)

- Hasilnya, seperti berikut

![image](https://user-images.githubusercontent.com/62322069/88779746-50e93280-d1b4-11ea-85cc-7ad2d17488dc.png)

- Menghapus data drakor

![image](https://user-images.githubusercontent.com/62322069/88781224-521b5f00-d1b6-11ea-89a2-cc08274194ef.png)

- Terakhir, hasilnya seperti berikut

![image](https://user-images.githubusercontent.com/62322069/88781271-60697b00-d1b6-11ea-993b-eaa32c3f4794.png)
