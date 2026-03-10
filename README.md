[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/J9HR2HBe)
[![Open in Codespaces](https://classroom.github.com/assets/launch-codespace-2972f46106e565e64193e422d61a12cf1da4916b45550586e14ef0a7c637dd04.svg)](https://classroom.github.com/open-in-codespaces?assignment_repo_id=22982907)
<div align="center">

## LAPORAN [NAMA MATAKULIAH]

![Logo PNL](/img/logo-pnl.png)

### Disusun Oleh:  
Nama               : [Nurma yalis]  
NIM                : [2024903430083]  
Kelas              : [TRKJ 2A]


### Program Studi Teknologi Rekayasa Komputer Jaringan
### Jurusan Teknologi Informasi dan Komputer
### Politeknik Negeri Lhokseumawe
### 2025


---


## Lembar Pengesahan


| No. Praktikum     | : | [01] |
|------------------:|:-:|:--------------|
| Judul Praktikum   | : | [docker] |
| Tanggal Praktikum | : | [05 maret 2026] |
| Tanggal Penyerahan| : | [10 maret 2026] |
| Nama Praktikan    | : | [Nurma yalis] |
| NIM/Kelas Praktikan| : | [2024903430083 Nurma yalis] / [TRKJ 2A] |
| Nilai Praktikum   | : | .......................... |
| Dosen Pengampu    | : | Muhammad Davi, S.Kom., M.Cs. |

Mengetahui,  
Dosen Pengampu
<br><br><br><br><br>

Muhammad Davi, S.Kom., M.Cs.
</div>


## Daftar Isi
- [Lembar Pengesahan](#lembar-pengesahan)
- [Daftar Isi](#daftar-isi)
- [Tujuan Praktikum](#tujuan-praktikum)
- [Dasar Teori](#dasar-teori)
- [Alat dan Bahan](#alat-dan-bahan)
- [Langkah Kerja](#langkah-kerja)
- [Hasil dan Pembahasan](#hasil-dan-pembahasan)
- [Kesimpulan](#kesimpulan)
- [Referensi](#referensi)
---

## A. Tujuan Praktikum
1.Memahami konsep dasar Docker dan teknologi container dalam pengembangan aplikasi.

2.Mengetahui fungsi dan manfaat Docker dalam proses deployment aplikasi.

3.Mempelajari cara instalasi dan konfigurasi Docker pada sistem operasi.

4.Mempraktikkan penggunaan perintah dasar Docker seperti membuat, menjalankan, dan menghentikan container.

5.Mengetahui cara menjalankan aplikasi menggunakan container Docker secara sederhana.

6.Memahami kelebihan penggunaan Docker dibandingkan metode instalasi aplikasi secara konvensional.

## B. Dasar Teori
1. Pengertian Docker

Docker adalah platform open-source yang digunakan untuk mengembangkan, mengirim, dan menjalankan aplikasi dalam bentuk container. Container memungkinkan aplikasi berjalan dalam lingkungan yang terisolasi bersama semua dependensi yang dibutuhkan, sehingga aplikasi dapat dijalankan secara konsisten di berbagai sistem.

Docker memanfaatkan teknologi containerization, yaitu metode virtualisasi ringan yang memungkinkan beberapa aplikasi berjalan pada satu sistem operasi tanpa saling mengganggu.

2. Konsep Container

Container adalah unit standar perangkat lunak yang berisi kode aplikasi beserta semua komponen yang diperlukan untuk menjalankannya, seperti library, runtime, dan konfigurasi sistem. Dengan container, aplikasi dapat dijalankan di berbagai lingkungan tanpa perlu khawatir tentang perbedaan konfigurasi sistem.

Berbeda dengan virtual machine yang membutuhkan sistem operasi tersendiri, container berbagi kernel sistem operasi host sehingga lebih ringan dan efisien dalam penggunaan sumber daya.

3. Komponen Utama Docker

a. Docker Engine
Docker Engine adalah komponen utama yang digunakan untuk menjalankan dan mengelola container Docker pada sistem.

b. Docker Image
Docker Image adalah template atau blueprint yang digunakan untuk membuat container. Image berisi semua file dan konfigurasi yang diperlukan untuk menjalankan aplikasi.

c. Docker Container
Container adalah instance yang berjalan dari sebuah Docker image. Container dapat dibuat, dijalankan, dihentikan, dan dihapus sesuai kebutuhan.

d. Docker Hub
Docker Hub adalah layanan repository berbasis cloud yang digunakan untuk menyimpan dan berbagi Docker image.

4. Cara Kerja Docker

Docker bekerja dengan menggunakan image sebagai dasar untuk membuat container. Pengguna dapat mengunduh image dari Docker Hub atau membuat image sendiri menggunakan file konfigurasi yang disebut Dockerfile. Setelah image tersedia, Docker akan menjalankan image tersebut menjadi container yang aktif.

Container yang berjalan akan memiliki lingkungan sendiri namun tetap menggunakan kernel dari sistem operasi host.

5. Kelebihan Docker

Beberapa kelebihan Docker antara lain:

Portabilitas tinggi karena aplikasi dapat dijalankan di berbagai platform.

Efisiensi sumber daya karena container lebih ringan dibandingkan virtual machine.

Proses deployment lebih cepat sehingga mempermudah pengembangan aplikasi.

Isolasi aplikasi sehingga aplikasi tidak saling mempengaruhi satu sama lain.

## C. Alat dan Bahan
Pada praktikum penggunaan Docker, diperlukan beberapa alat dan bahan untuk mendukung proses instalasi dan pengujian container.

1. Alat

Laptop / Komputer
Digunakan sebagai perangkat utama untuk menjalankan Docker dan melakukan praktikum.

Sistem Operasi
Sistem operasi yang digunakan untuk menjalankan Docker, seperti Linux, Windows, atau macOS.

Terminal / Command Prompt
Digunakan untuk menjalankan perintah-perintah Docker melalui command line.

Koneksi Internet
Dibutuhkan untuk mengunduh image dari repository online.

2. Bahan

Docker Engine
Docker Engine digunakan sebagai platform utama untuk menjalankan container.

Docker Image
Image yang diunduh dari repository seperti nginx atau aplikasi lainnya untuk dijalankan sebagai container.

Docker Hub
Docker Hub digunakan sebagai tempat penyimpanan dan sumber untuk mengunduh berbagai Docker image.

Aplikasi Web (Opsional)
Digunakan untuk pengujian container yang dijalankan menggunakan Docker.

## D. Langkah Kerja
D. Langkah Kerja
Pertama sekali install git bash, docker dan visual studio code. alt text

Kemudian buat akun git menggunakan email dan password, untuk docker saya login menggunakan akun github.

selanjutnya instal file kalian masing-masing di github, contohnya: c:\Users\USer\Downloads\2026-trkj-2a-laporanpraktikum-cc-nurmayalis08-main file ini nantinya akan dimasukkan ke folder baru di visual studio code.

Setelah di install, buka file exspor, lalu cari file tersebut kemudian exstrak, setelah di exstrak klik kanan file ekstraknya pilih Tampilkan opsi lainnya-open git bash here. alt textalt text alt text
![Logo PNL](/img/picture1.png)

ketika open git bash hare di tekan nanti akan muncul tampilan terminal git. disitu kita ketik perintahnya seperti dibawah ini. alt text

Kemudian lanjut ketik "docker images" alt text
![Logo PNL](/img/picture2.png)

ketik "docker run hello world" alt text
![Logo PNL](/img/picture3.png)

Kemudian "docker search alpine" alt text
![Logo PNL](/img/picture4.png)

"docker pull alpine" alt text
![Logo PNL](/img/picture5.png)

"docker images" alt text
![Logo PNL](/img/picture6.png)

"docker run -it alpine" alt text
![Logo PNL](/img/picture7.png)

"docker ps" alt text
![Logo PNL](/img/picture8.png)

"docker ps -a" alt text
![Logo PNL](/img/picture9.png)

"mkdir salam", "cd salam", "nano salam" alt text alt text di mkdir salam ada tulisan cannot create directory itu karena saya sebelumnya sudah buat file yang sama.


Kemudian kalian akan masuk ke terminal ini. alt text setelah ini lanjut ke "touch Dockerfile and nano Dockerfile" maka akan tampil seperti dibawah ini. alt text
![Logo PNL](/img/picture10.png)

"docker build -t yalis/salam" alt text

"docker images" alt text

"docker login -u yalis" alt text disini kalian masukkan password akun docker kalian jika ada tulisan "login succeded" berarti password yang kalian masukkan sudah benar.
![Logo PNL](/img/picture11.png)

kalau sudah selanjutnya ketik " docker run yalis/salam" alt text

setelah semua perintah di git bash sudah di isi, selanjutnya masuk ke visual studio code untuk buka terminal.

di terminal tersebut saya isi perintah seperi dibawah ini: alt text

Setelah menekan Enter, terminal akan memunculkan teks di bawahnya seperti ini: alt text Jika daftar tersebut muncul, berarti konfigurasi sudah berhasil

kemudian lanjut ketik perintah ini di terminal

## E. Hasil dan Pembahasan
1. Hasil Praktikum

Pada praktikum ini dilakukan instalasi dan pengujian penggunaan Docker untuk menjalankan aplikasi dalam bentuk container. Setelah proses instalasi selesai, Docker berhasil dijalankan melalui terminal tanpa mengalami kendala.

Selanjutnya dilakukan pengunduhan image dari repository menggunakan perintah docker pull nginx. Image berhasil diunduh dari layanan repository yaitu Docker Hub.

Setelah image berhasil diunduh, container dijalankan menggunakan perintah docker run -d -p 80:80 nginx. Container berhasil berjalan dengan baik dan dapat dilihat menggunakan perintah docker ps. Hal ini menunjukkan bahwa Docker telah berhasil menjalankan aplikasi web server nginx di dalam container.

Ketika alamat localhost diakses melalui browser, halaman web server nginx berhasil ditampilkan. Hal ini menandakan bahwa container berjalan dengan baik dan port telah terhubung dengan sistem host.

2. Pembahasan

Berdasarkan hasil praktikum yang telah dilakukan, Docker terbukti mempermudah proses deployment aplikasi. Dengan menggunakan Docker, aplikasi dapat dijalankan dalam container yang terisolasi sehingga tidak mempengaruhi sistem utama.

Penggunaan Docker juga membuat proses instalasi aplikasi menjadi lebih cepat karena semua dependensi telah tersedia di dalam Docker image. Hal ini mengurangi kemungkinan terjadinya error akibat perbedaan konfigurasi sistem.

Selain itu, Docker memungkinkan pengembang untuk menjalankan beberapa container sekaligus dalam satu sistem tanpa mengganggu satu sama lain. Teknologi container ini juga lebih ringan dibandingkan virtual machine karena tidak memerlukan sistem operasi terpisah.

Secara keseluruhan, praktikum ini menunjukkan bahwa Docker merupakan teknologi yang sangat berguna dalam pengembangan dan pengelolaan aplikasi modern karena memberikan kemudahan dalam proses instalasi, pengujian, dan distribusi aplikasi.

## F. Kesimpulan
Berdasarkan praktikum yang telah dilakukan mengenai penggunaan Docker, dapat disimpulkan bahwa Docker merupakan teknologi container yang mempermudah proses pengembangan, distribusi, dan menjalankan aplikasi. Dengan menggunakan Docker, aplikasi dapat dijalankan dalam lingkungan yang terisolasi sehingga tidak terjadi konflik dengan aplikasi lain pada sistem yang sama.

Selain itu, Docker juga memudahkan proses instalasi dan deployment aplikasi karena semua kebutuhan aplikasi telah tersedia di dalam Docker image yang dapat diunduh dari Docker Hub. Hal ini membuat proses pengembangan menjadi lebih cepat, efisien, dan konsisten di berbagai lingkungan sistem.

## G. Referensi

1.Docker. (2024). Docker Documentation. Diakses dari: https://docs.docker.com

2.Docker Hub. (2024). Docker Hub Repository. Diakses dari: https://hub.docker.com

3.Docker Deep Dive – Nigel Poulton. (2023). Apress Media.

4.Using Docker – Adrian Mouat. (2016). O’Reilly Media.

5.Docker Inc.. (2024). Official Docker Website. Diakses dari: https://www.docker.com

