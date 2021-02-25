CHMOD adalah sebuah yang digunakan untuk mengganti permission dari sebuah file/folder.

contoh chmod nya

chmod u+w untuk menambahkan permission write pada owner.

chmod g-w untuk mengurangi permission write pada grup.

chmod o+r untuk menabahkan permission raed pada other.

chmod a=rwx untuk menabahkan permission read,write dan excute pada semua dan menimpa permission sebelumnya.

Tugasnya :

![](https://1.bp.blogspot.com/-XkMeNl2YwJM/YDMhMDFe-BI/AAAAAAAAAr8/C4FYNvAOiT07vsPW7NyFVfMVWa3p_mBjwCLcBGAsYHQ/s320/Wa_-2%255B1%255D.jpg)

![](https://1.bp.blogspot.com/-90oxgAZ-Z44/YDMyT8oRX8I/AAAAAAAAAsI/MuaBwyamDtgz47pVceW3f8Qy2DezFNk5wCLcBGAsYHQ/s320/Wa-1.jpg)

praktek pengerjaan :

1.Ketik Perintah "useradd",itu berfungsi untuk membuat/menambahkan User.

![](https://1.bp.blogspot.com/-tLROWNsXVGY/YDMz-F2kwRI/AAAAAAAAAsY/fnegn18zJfIrey0KHYfUxzYBCUJNHgB4QCLcBGAsYHQ/s320/Screenshot_1.png)

2.Ketik Perintah "addgroup",itu berfungsi untuk membuat group,contoh yang saya buat ini ada 3 group.

![](https://1.bp.blogspot.com/-TUbs-x0HN1I/YDMz-rDbPuI/AAAAAAAAAsc/u913CJW7kboWmpOXOuSoxIjfAL6Bw808gCLcBGAsYHQ/s320/Screenshot_2.png)

3.Ketik perintah "mkdir",perintah tersebut berfungsi untuk membuat/menambahkan folder .

![](https://1.bp.blogspot.com/-9tSJ0pdJ3Jg/YDMz-jF87_I/AAAAAAAAAsg/nG0JTtJyk2wRmpnt2OBNcjC7SIR4mmEbACLcBGAsYHQ/s320/Screenshot_3.png)

4.Setelah itu yang kita lakukan adalah memasukan keenam user tersebut kedalam group yang sudah kita buat tadi.

Caranya,ketik : useradd -a -G Prakerin1(namagoup) anggit(namauser). 

![](https://1.bp.blogspot.com/-Gw0W6CVu5aY/YDMz-1IVk0I/AAAAAAAAAsk/eJl-Km0wWKsFE3w-o-O2pdKJMRkWjd6iACLcBGAsYHQ/s320/Screenshot_4.png)

5.Berikut ini adalah hasilnya : 

![](https://1.bp.blogspot.com/-R-hKDpT5OBc/YDM0AQb042I/AAAAAAAAAso/QScq1WWip4otetxhrmFad9qURnsyIdhigCLcBGAsYHQ/s0/Screenshot_5.png)

6.Setelah itu masukan perintah "chmod g+W prakerin1-3"

itu berfungsi untuk 

![](https://1.bp.blogspot.com/-l_054D1HUDw/YDM0AQKlhWI/AAAAAAAAAss/pXORPYQaXekO6VJ2wAU9jmbQSEHjmWYiACLcBGAsYHQ/s320/Screenshot_6.png)

7.Setelah itu masukan perintah "chmod g-wx prakerin1-3"

itu berfungsi untuk

![](https://1.bp.blogspot.com/-ay6_4lq6HzY/YDM0A1oS7rI/AAAAAAAAAsw/vmqZS-q-IAY1Ahk9ViB5R79OFOQGcr6IwCLcBGAsYHQ/s320/Screenshot_7.png)

8.Setelah itu masukan perintah "chmod o+w prakerin1-3"

itu berfungsi untuk

![](https://1.bp.blogspot.com/-v6-beWMN8hE/YDM0B7OqGSI/AAAAAAAAAs0/fKd577i5HbgeBmqOEoETvbUo4-W58YA_ACLcBGAsYHQ/s320/Screenshot_8.png)

9.Kemudian masukan perintah "chmod o-rwx prakerin1-3"

itu berfungsi untuk

![](https://1.bp.blogspot.com/-x_WZ5JLKBe4/YDM0COxhgjI/AAAAAAAAAs4/46XjtwSkMG0m5eEhRWNxuAUogGBub635QCLcBGAsYHQ/s320/Screenshot_9.png)



