Nama: FItriani Syukur
Nim: 1800016133

Langkah-langkah dalam membuat navigasi:
1. mengakses (mengaktifkan) localhost:4200 via cmd terlebih dahulu. kemudian membuka lagi lewat chrome/mozila.
![image](https://user-images.githubusercontent.com/62318131/78155333-86307e80-7467-11ea-8cd4-0f94045ddef1.png)

2. kemudian membuat halaman pages home,pages student, dan pages teacher.
component-component tersebut yang nantinya akan menjadi navigasi. 
untuk membuat halaman-halaman tersebut di butuhkan aplikasi git bash. 
sintaknya adalah ng generate component pages/home, ng generate component pages/student, 
ng generate component pages/teacher.
untuk lebih jelasnya lihatlah gambar di bawah ini:

![image](https://user-images.githubusercontent.com/62318131/78158692-c4c83800-746b-11ea-8a08-4736363e447b.png)


setelah selesai di buat, maka folder akan otomatis terinstall.

3. lalu kita membuka folder src, kemudian kita drug ke aplikasi sublime.
selanjutnya kita membuat halaman utama dengan format html, untuk di tampilkan pada layar komputer. 
berikut adalah codingannya: 

![image](https://user-images.githubusercontent.com/62318131/78158705-c85bbf00-746b-11ea-882c-461fe4a3b0b3.png)

perlu di perhatikan bahwa untuk membuat navigasi, kita harus membuat routingLink-nya pada masing-masing component. 
for example:( <li><a href="" routerLink="/home"> HOME </a></li>) .


4. selanjutnya kita akan me-routing component home, student, dan teacher. perlu di perhatikan pada file app.routing.moudule.ts ada penambahan sintaks. 
untuk lebih jelasnya perhatikanlah gambar di bawah ini ada beberapa kalimat yang di highlight. 
sintak-sintak yang di highlight itulah lah yang penting.

![image](https://user-images.githubusercontent.com/62318131/78158717-cc87dc80-746b-11ea-983e-41bf84e41d58.png)


5. kemudian membuka file app.component.ts lalu inputkan template url sesuai alamat url yang ingin di tampilkan.

![image](https://user-images.githubusercontent.com/62318131/78158730-d0b3fa00-746b-11ea-9dc5-70543cd209e8.png)



6. lalu bukalah file app.module.ts perhatikanlah gambar di bawah ini. komponen-komponen yang tadinya telah dibuat, 
harus di import ke dalam file app.module.ts untuk lebih jelasnya lihatlah gambar di bawah ini:

![image](https://user-images.githubusercontent.com/62318131/78158743-d4e01780-746b-11ea-899c-feef468f81d3.png)

7. berikut adalah tampilan dari halaman utama.  
![image](https://user-images.githubusercontent.com/62318131/78162745-86ce1280-7471-11ea-8923-a25b18c15460.png)

8. ini adalah tampilan ketika halaman Home di klik. 
![image](https://user-images.githubusercontent.com/62318131/78158760-d8739e80-746b-11ea-9e00-241a7ffd138b.png)

9. ini adalah tampilan ketika halaman Student di klik. 
![image](https://user-images.githubusercontent.com/62318131/78158774-dc9fbc00-746b-11ea-87d0-95b32a1d3237.png)

10. ini adalah tampilan ketika halaman Teacher di klik. 
![image](https://user-images.githubusercontent.com/62318131/78158790-e45f6080-746b-11ea-94fb-dd0cae06f7dc.png)

berikut adalah screenshoot cara mengapload file pada github:

![image](https://user-images.githubusercontent.com/62318131/78158811-e9bcab00-746b-11ea-8685-b72834c3b75e.png)
![image](https://user-images.githubusercontent.com/62318131/78158833-efb28c00-746b-11ea-98f5-82b2ac7c1c9d.png)
![image](https://user-images.githubusercontent.com/62318131/78158852-f5a86d00-746b-11ea-9018-57eaf8bf311e.png)
![image](https://user-images.githubusercontent.com/62318131/78158864-fb05b780-746b-11ea-96e6-ab98a0c0be6e.png)
![image](https://user-images.githubusercontent.com/62318131/78158883-01942f00-746c-11ea-9c4d-e09e8821b826.png)
