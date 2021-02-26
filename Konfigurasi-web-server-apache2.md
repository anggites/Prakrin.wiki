   Apache merupakan perangkat lunak sumber terbuka dikembangkan oleh komunitas terbuka yang terdiri dari pengembang-pengembang di bawah naungan Apache Software Foundation.Apache memiliki fitur-fitur canggih seperti pesan keslalahan yang dapat dikonfigur, autentikasi berbasis basis data dan lain-lain. Apache juga didukung oleh sejumlah antarmuka pengguna berbasis grafik (GUI) yang memungkinkan penanganan server menjadi mudah.

Berikut tutorialnya :

1.Pertama login terlebih dahulu setelah itu masuk ke superuser.

![](https://1.bp.blogspot.com/-Y-n46ANennw/YDg1wSOpVXI/AAAAAAAAAtU/KWAVe4FoVm4O0I1lpEFE5CagMoHMd26_gCLcBGAsYHQ/s320/Screenshot_1.png)

2.Setelah itu ketik perintah "nano /etc/apt/sources.list" itu berfungsi untuk memasukan repository.

![](https://1.bp.blogspot.com/-UeJL1fVRS7Q/YDg2WBwY8ZI/AAAAAAAAAtc/i-HcY5MRt_kAIeZnbMvWr-iGlWLxfdYawCLcBGAsYHQ/s320/Screenshot_2.png) 

3.Masukan repository tersebut

![](https://1.bp.blogspot.com/-gygCbkaLbLk/YDg3dub_GsI/AAAAAAAAAtk/FBSmVK3gPqoPF5qNgXIHkELVLEpt_EBZgCLcBGAsYHQ/s320/Screenshot_3.png)

4.setelah itu update repository tersebut

caranya ketik : apt-get update

![](https://1.bp.blogspot.com/-4BPqRQ7RGm0/YDg3trFeQAI/AAAAAAAAAts/C2ZUAgQZxGcwZ09Q-zWtxr6g2VgZmAAagCLcBGAsYHQ/s320/Screenshot_4.png)

5.lakukan pengistallan apache2 dengan perintah:apt install apache2

![](https://1.bp.blogspot.com/-l3B8JN4UVPU/YDg48JD1MAI/AAAAAAAAAt0/5Vv7jYzygWgvruXWHhRep9VSR1F63y4IwCLcBGAsYHQ/s320/Screenshot_5.png)

6.setelah itu lakukan penginstalan lynx perintahnya : apt-get lynx

bagi yang belum tau Lynx Browser adalah Browser non Grafik untuk sistem UNIX dan DOS. Lynx merupakan salah satu solusi bagi anda yang ingin browsing dengan kuota terbatas karena tidak menampilkan gambar dan elemen kode lain seperti html, css, js, dll, browser ini hanya akan menampilkan teks dan tidak ada elemen lain yang akan muncul dalam jendela browsingnya. 

![](https://1.bp.blogspot.com/-GIM3JSnnT8c/YDg6BRwzBGI/AAAAAAAAAt8/5IM1X7Tx8XATpP8Fjgor6mUIJ0eWg68rwCLcBGAsYHQ/s320/Screenshot_6.png)

7.Masuk kedirectory dari apache2 lalu cek directory atau file yang ada di apache2.

![](https://1.bp.blogspot.com/-RLy0_sfek30/YDg6ulhzr9I/AAAAAAAAAuE/xhYVzRHBsTMkFvbcWkDDKHB9Fw4_VpzMACLcBGAsYHQ/s320/Screenshot_7.png)

8.Cek hasilnya : 

![](https://1.bp.blogspot.com/-665ueZawzH0/YDg7ADZh6XI/AAAAAAAAAuM/aAINbJghbpMePlJwEZLVZtBB2vN_DRzHQCLcBGAsYHQ/s320/Screenshot_8.png)

9.Setelah itu buka file ports.conf .

![](https://1.bp.blogspot.com/-71HDOl4JU5g/YDg7gZNR_XI/AAAAAAAAAuU/aDXNIauywBIlb2ZWU02JNx4fMZfQTQV-QCLcBGAsYHQ/s320/Screenshot_9.png)

10.Tambahkan listen ports 8080 untuk membuat virtual host lalu save hasil konfigurasi nya.

![](https://1.bp.blogspot.com/-195gGRKyYGk/YDg8IKAAq5I/AAAAAAAAAuc/351oWZzC2VgnUDab70IXiED7Reh7SAImACLcBGAsYHQ/s320/Screenshot_10.png)

11.Selanjutnya masuk ke directory apache2/sites-available dan cek file directory nya

![](https://1.bp.blogspot.com/-hwAnxIS2hj4/YDhBxyBUhmI/AAAAAAAAAuk/kpDl8joYTmsPfAWGq0S0NOxt1vjs6Ze6ACLcBGAsYHQ/s320/Screenshot_11.png)

![](https://1.bp.blogspot.com/-B0tLyI1qU4A/YDhCRqw51BI/AAAAAAAAAus/axH8gP6UomsEMqy1DBrmT5itz2fc2Pt8ACLcBGAsYHQ/s320/Screenshot_12.png)

12.Copy dan buat file dari 000-defaullt.conf carannya ketik "cp 000-default.conf virtual.conf,baru masukan perintah ls -lah.

![](https://1.bp.blogspot.com/-mUA4JJS6-Xk/YDhDJvpX-OI/AAAAAAAAAvA/2uvOZw-yza4nZtTa22ZiBMF2r9uNWJ2FQCLcBGAsYHQ/s320/Screenshot_13.png)

13.Buka file yang sudah anda copy tadi,lalu ubah virtual host nya menajadi port 8080 yang sebelumnya port 80,lalu save hasil konfigurasi nya.

![](https://1.bp.blogspot.com/-qwxNOZD315I/YDhEun96fgI/AAAAAAAAAvY/mlsPq8URV6cwS99sCaO-k1vivxYWVFHwACLcBGAsYHQ/s320/Screenshot_14.png)

![](https://1.bp.blogspot.com/-VDQVzAJTx1k/YDhFEd-onpI/AAAAAAAAAvg/QeVeLZQ55woHlDvfsZrAWM4TNWQliiBSQCLcBGAsYHQ/s320/Screenshot_15.png)

14.Selanjutnya masuk kedirectory var/www dan cek file yang ada di sana.

![](https://1.bp.blogspot.com/-iYwVag4qLfE/YDhFn6yvR4I/AAAAAAAAAvo/gDYv_3DtLMMi_qIassdsCp2lAB5wgGVuQCLcBGAsYHQ/s320/Screenshot_16.png)

15.buat file directory baru di var/www

caranya masukan perintah mkdir-p hosts,setelah itu baru masukan perintah ls -lah.

![](https://1.bp.blogspot.com/-0cii5lfJdiU/YDhINSZQX4I/AAAAAAAAAvw/6UL3CEgGzxwNxuC2Kqn6lVHqG9Uw1TFYgCLcBGAsYHQ/s320/Screenshot_17.png)

16.Masuk ke directory yang baru saja anda buat tadi dan buat file baru disana

![](https://1.bp.blogspot.com/-iLOP0dulWNQ/YDhIwNEomAI/AAAAAAAAAv4/kjiaFIIbZnEaNT86n5WmKzFzDsNLes7oQCLcBGAsYHQ/s320/Screenshot_18.png)

17.Buka file yang telah di buat dan tulis suatu kata-kata bebas disana.

![](https://1.bp.blogspot.com/-z-H-Dpru22I/YDhKF3sTDHI/AAAAAAAAAwA/nNYDiGcSQuc66cGl6rSG0DVNycYJox9TgCLcBGAsYHQ/s320/Screenshot_19.png)

![](https://1.bp.blogspot.com/-JWgsAfNvjo8/YDhKgucKUaI/AAAAAAAAAwI/7yp1m7SKxDsilJSDoEM2z-EyKBVPf9YxQCLcBGAsYHQ/s320/Screenshot_20.png)

18.Keluar dari directory yang anda buat tadi ke var/www lalu berikan perizin an pada directory yang anda buat dengan perintah chmod

![](https://1.bp.blogspot.com/-SS_UYsmdX3M/YDhK44FW_vI/AAAAAAAAAwQ/83v78UC2rvoQDdpMPz4s8rxuW46BnPYbACLcBGAsYHQ/s320/Screenshot_21.png)

19.selanjutnya masuk kedirectory etc/apache2/sites-available

![](https://1.bp.blogspot.com/-PsQXDY3JUW4/YDhLJroY37I/AAAAAAAAAwU/Qgo0AjucAjsOaHGpb4ENQvy7P3u8RwqAACLcBGAsYHQ/s320/Screenshot_22.png)

20.Buka file yang sudah anda copy tadi,lalu ubah document root nya menjadi directory yang anda buat tadi di var/www jangan lupa save hasil konfigurasi

![](https://1.bp.blogspot.com/-3ury29p7apE/YDhL3LiIWXI/AAAAAAAAAwg/rMyqLpTpKrYkLNYbhs3wpl2Sxi74czcMQCLcBGAsYHQ/s320/Screenshot_23.png)

![](https://1.bp.blogspot.com/-F0PM6KPcuCY/YDhMP62ujdI/AAAAAAAAAwo/G1j4Cw-wCSkb1T6tiP0NnOb73C97A60mwCLcBGAsYHQ/s320/Screenshot_24.png)

21.Lakukan perintah a2ensite pada file directory anda agar sistem dapat berjalan.

![](https://1.bp.blogspot.com/-Id74nkwRIWQ/YDhMwtUqsvI/AAAAAAAAAww/rzp-7T9WW4oOAlvAJlKrp6fq9iyW6FbNgCLcBGAsYHQ/s320/Screenshot_25.png)

22.lakukan restart sistem apache nya

![](https://1.bp.blogspot.com/-mYAkJG8pwTw/YDhNLEzeHuI/AAAAAAAAAw4/VLzZTMUlDH4_DAmX5pkkk8Ml-eQ8RNt0QCLcBGAsYHQ/s320/Screenshot_26.png)

Berikut konfigurasinya mohon maaf jika ada kekurangan.




