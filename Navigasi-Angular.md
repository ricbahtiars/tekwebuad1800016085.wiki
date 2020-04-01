Langkah-Langkah untuk membuat navigasi pada angular di windows:

1.Masukkana perintah 
ng g component pages/praktikum 1
ng g component pages/praktikum 2
ng g component pages/praktikum 3
untuk membuat isi baru pada folder pages yang terdapat pada folder app.
<img width="489" alt="ng g compoonent" src="https://user-images.githubusercontent.com/62317618/78114095-efde6780-742a-11ea-99ec-1bdfb65603b1.PNG">

2.Jika sudah berhasil, kemudian cek isi dari folder pages.

<img width="190" alt="isi pages" src="https://user-images.githubusercontent.com/62317618/78114695-dee22600-742b-11ea-9e58-2224c799524d.PNG">

Jika berhasil, terdapat praktikum3.component.html, praktikum3.component.scss, praktikum3.component.spec.ts, praktikum3.component.ts.

3.Buka app-routing.module.ts, untuk membuat path baru dengan nama praktikum1,2,&3. Dan component Praktikum1,2,&3Component.

<img width="915" alt="app routing module" src="https://user-images.githubusercontent.com/62317618/78114252-2b793180-742b-11ea-81c7-0e74aac54ab9.PNG">

Kemudian melakukan Import baru, seperti yang di select pada gambar dibawah ini.
<img width="914" alt="import" src="https://user-images.githubusercontent.com/62317618/78114321-477cd300-742b-11ea-96aa-77fbe6132540.PNG">

4.Buka app.modules.ts untuk melihat import dan declarations yang telah kita buat
<img width="915" alt="app modules" src="https://user-images.githubusercontent.com/62317618/78114362-58c5df80-742b-11ea-8a3e-329030751a71.PNG">

5.Buka halaman-utama.html, tambahkan bagian yang akan di link kan, seperti yg sudah saya tandai.
<img width="915" alt="hala2" src="https://user-images.githubusercontent.com/62317618/78114423-7430ea80-742b-11ea-85cf-fa464a9e7e56.PNG">

6.Tambahkan perintah untuk mengatur tata letak bagian.
<img width="914" alt="halaman-utama" src="https://user-images.githubusercontent.com/62317618/78114469-86ab2400-742b-11ea-8cf3-d5c9be41f80c.PNG">

7.Bagian ini membuat bagian “Back” yang berfungsi untuk kembali pada bagian awal.
<img width="913" alt="back" src="https://user-images.githubusercontent.com/62317618/78114508-99255d80-742b-11ea-9f5d-400daed14b5d.PNG">

8.Bagian ini adalah isi dari link praktikum yang dapat diedit. 
<img width="914" alt="prak3" src="https://user-images.githubusercontent.com/62317618/78114563-ac382d80-742b-11ea-9075-d8dd644d14b4.PNG">

9.Inilah hasil dari Praktikum 3 (Navigasi Angular), sudah ada beberapa bagian yang sudah menjadi link, serta hasilnya “Navigasi Angular”, dan sudah bisa kembali ke bagian awal.
<img width="914" alt="hasil" src="https://user-images.githubusercontent.com/62317618/78114610-bce8a380-742b-11ea-9e9e-706a9dbaa3a9.PNG">

Terima Kasih 💃 


