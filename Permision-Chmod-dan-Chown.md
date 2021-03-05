CHMOD adalah kependekan dari CHange MODe, atau terjemahan bebasnya adalah merubah mode. Mode disini adalah mode akses dari suatu file / direktori di sistem operasi Linux. Chmod berfungsi untuk mengatur hak akses atau permission terhadap suatu file/direktori kepada user, group dan other. Ada tiga jenis hak akses yang biasanya dipakai chmod beserta simbolnya, yaitu:

r = read

w = write

x = execute

Setiap file dan folder mempunyai kepemilikan yaitu owner dan group. Sedangkan others digunakan untuk user yang tidak menjadi pemilik serta tidak di dalam group yang sama. Semua file yang ada di dalam Linux mempunyai tiga tipe user

user = Semua user yang membuat dan memiliki file/direktori.

group = Semua user merupakan anggota dari group yang sama.

others = Semua user lain di dalam sistem yang bukan owner atau member dari sebuah group.
Jadi kepemilikan file linux menjadi

Ugo . u yaitu user . g yaitu group dan o yaitu other.

Dan permission file linux akan seperti ini

d rwx rwx rwx

d diartikan sebagai direktori, rwx pertama merupakan permission untuk user , rwx kedua merupakan permission untuk group , rwx ketiga merupakan permission untuk other dan tanda - yang berarti tidak ada permission.

Perintah chmod juga dapat menggunakan angka/numerik untuk mendeklarasikan tipe hak akses yang diinginkan.

0 = — = No permission

1 = –x = Execute

2 = -w- = Write

3 = -wx = Write and Execute

4 = r– = Read

5 = r-x = Read and Execute

6 = rw- = Read and Write

7 = rwx = Read, Write, and Execute
Atau 7 berasal dari 1+2+4 yang artinya 1 (execute), 2 (write), 4 (read) jadi 7 menjadi (execute, write, dan read).

Konfigurasi : 

1.Pertama buatlah user baru dengan perintah useradd [namauser] sebanyak yang diperlukan.

![](https://1.bp.blogspot.com/-y-KpgeMQ6e0/YEHJ0wx67GI/AAAAAAAAA4A/yenN9G3NDWsmm9ZQ8sS6WUKWL1Aq4PxQgCLcBGAsYHQ/s320/Screenshot_1.png)

2.Setelah itu buat grup dengan perintah groupadd [namagroup] sebanyak yang diperlukan.

![](https://1.bp.blogspot.com/-hMrne-MYPkk/YEHKZyn5QHI/AAAAAAAAA4I/nI0TGoQFxEYsQG2Vs-LiW5lbTBF-5p6vwCLcBGAsYHQ/s320/Screenshot_2.png)

3.Kemudian buat folder baru dengan perintah mkdir -p [namafolder].

![](https://1.bp.blogspot.com/-Mu8eek6tQLI/YEHK4JNBg1I/AAAAAAAAA4Q/mfbkD5iukjovnTaUniAWuhjU0mCDKoP2QCLcBGAsYHQ/s320/Screenshot_3.png)

4.Setelah itu, atur user yang dengan membaginya kedalam grup yang berbeda.

![](https://1.bp.blogspot.com/-lAafZ1epwOw/YEHLQhXZV5I/AAAAAAAAA4Y/UUnnQvTEtgwzuOJ_7u0aQlfRQK4L06XIwCLcBGAsYHQ/s320/Screenshot_4.png)

5.Cek apakah user telah masuk kedalam grup yang tadi dibuat dengan perintah cat /etc/group.

![](https://1.bp.blogspot.com/-KjHEjDTOG1I/YEHMeosZyyI/AAAAAAAAA4g/bKQvF6pI7zQv1gP5vWAu56ZhjRtQtNJTgCLcBGAsYHQ/s320/Screenshot_5.png)

6.Kemudian masuk ke folder yang telah dibuat dan buatlah file baru dengan perintah touch [namafile.txt].

![](https://1.bp.blogspot.com/-piNo0yQSwm8/YEHOOL_C-LI/AAAAAAAAA4s/56pRrew1bS885xIdpddQa05-YKjBxzpKACLcBGAsYHQ/s320/Screenshot_7.png)

![](https://1.bp.blogspot.com/-Ja_KCAGgr_o/YEHOcHi3LNI/AAAAAAAAA4w/kewTOHdF6FUNw2EInGYlLmVAmL63bK29wCLcBGAsYHQ/s320/Screenshot_8.png)

1.g+w filename

Cara : 

1.Pertama,pindah direktori dengan perintah cd /tkj-a kemudian ketik ls -lah untuk menampilkan permission dan kepemilikan flie nya.

![](https://1.bp.blogspot.com/-fLjkqlsITew/YEHPXEWB2hI/AAAAAAAAA5A/K0idZb0TkMsC5nrpTatEuvkvbbil5HlbwCLcBGAsYHQ/s320/Screenshot_9.png)

2.Setelah itu,bah permission filenya dengan perintah chmod -R [namafile]

![](https://1.bp.blogspot.com/-1P9khcUl95g/YEHPzGxnIZI/AAAAAAAAA5M/8QOsSpGIKAsJnxEfLcRmvtPmrnK6YfYOACLcBGAsYHQ/s320/Screenshot_10.png)

3.Ubah kepemilikan filenya dengan perintah chown -R [namauser]:[namagrup] [namafile].

![](https://1.bp.blogspot.com/-z41bv5p06Ok/YEHQNDTe9iI/AAAAAAAAA5U/4-2Dvn35-jQufdhIrOdNX3oD0NmI39SggCLcBGAsYHQ/s320/Screenshot_11.png)

4.Masuk sebagai user dapa untuk mengetes permission dan kepemilikan dengan perintah su dapa kemudian nano dapa.txt

![](https://1.bp.blogspot.com/-aYxZG-DV1EU/YEHQoqsiOXI/AAAAAAAAA5c/j9RCLr3qIv80aYQsgIUFFy6eAVWrm8WyQCLcBGAsYHQ/s320/Screenshot_12.png)

5.Coba edit filenya kemudian save dengan ctrl x lalu ketik y lalu enter. Maka file dapat disimpan karena telah mendapat hak akses dan diedit oleh pemilik folder.

![](https://1.bp.blogspot.com/-QQ5vOfVgWVY/YEHShKxiruI/AAAAAAAAA5k/jFL6cmGCZaUHvRcL-q2PB0KXkELrZWSoQCLcBGAsYHQ/s320/Screenshot_13.png)

6.Selanjutnya coba untuk mengedit filenya dengan user lain yang beda group.

![](https://1.bp.blogspot.com/-MMky9e50OAc/YEHUu129oHI/AAAAAAAAA5s/7-u3pZFV1AgoqrMINa5hWKx9YYRZfIJfwCLcBGAsYHQ/s320/Screenshot_14.png.)

7.Maka ketika di save akan terdapat error permission denied.

![](https://1.bp.blogspot.com/-0bXMpnJXXUA/YEHVUbQVGkI/AAAAAAAAA50/e4oR5ryFB-Q0FyzkUCbLXHrgXH_R-Pl-ACLcBGAsYHQ/s320/Screenshot_15.png)

G-WX Filename

1.Masuk ke folder lain dengan perintah cd [namafolder] kemudian ls -lah untuk melihat hak akases dan kepemilikan filenya.

![](https://1.bp.blogspot.com/-RAKd-Ox937w/YEHV_iCbHWI/AAAAAAAAA58/Z0PXeJN3NOw3MwH9MwVG7E860HPqNDy8gCLcBGAsYHQ/s320/Screenshot_16.png)

2.coba ubah hak aksesnya dengan perintah chmod g-wx.

![](https://1.bp.blogspot.com/-jd2qZmbJDJQ/YEHWgtqqsaI/AAAAAAAAA6E/LRkYNU36JlEU1u-M-4HE2udXIY8nLvV_wCLcBGAsYHQ/s320/Screenshot_18.png)

3.Ubah kepemilikan dengan perintah chown.

![](https://1.bp.blogspot.com/-rVe-tXBLLQY/YEHW8ZNqY6I/AAAAAAAAA6M/UqBxZ3dhH1w_HOpHefXh6qd7sldOeZMdACLcBGAsYHQ/s320/Screenshot_19.png)

4.Selanjutnya tes edit file dengan masuk sebagai user yang memegang kepemilikan file.

![](https://1.bp.blogspot.com/-SQ97INSP17c/YEHcG6P9dgI/AAAAAAAAA6U/An3_gu0LATkqZQsTBP8QtpsfLlpnDua7gCLcBGAsYHQ/s320/Screenshot_20.png)

5.Terdapat tulisan is not writable yang berarti file dapat diedit.

![](https://1.bp.blogspot.com/-Vp3HOyEtio8/YEHcZ8O9YhI/AAAAAAAAA6c/sAks2kWrWPwRNxnnUyxmN9caxVj4z8FGgCLcBGAsYHQ/s320/Screenshot_21.png)

6.Selanjutnya ke user yang berbeda group dan coba edit filenya.

![](https://1.bp.blogspot.com/-a9ac5JDUHrw/YEHgXrLuW3I/AAAAAAAAA60/JxYqXrbh8q4pIwJEE4RRkJs-IRc2kTNWwCLcBGAsYHQ/s320/bener%2B1.png)

7.Terdapat tulisan is unwritable yang berarti file tersebut tidak dapat diedit karena tidak mendapat hak akses.

![](https://1.bp.blogspot.com/-suMyRIBgE5I/YEHgjwSNUHI/AAAAAAAAA64/rF0lTYydrgwgCvisJ7mWs_F2CEGmtBOwwCLcBGAsYHQ/s320/bener%2B2.png)

O+W

1.Masuk ke folder dengan perintah cd kemudian ls -lah.

![](https://1.bp.blogspot.com/-me1dfvvZH1c/YEHo9kVoMGI/AAAAAAAAA7c/mGELbvqz6_kz62uKhfsL8tw3WohpR3UOQCLcBGAsYHQ/s320/O%252BW%2B1.png)

2.Ubah kepemilikan fle dengan chown.

![](https://1.bp.blogspot.com/-msvsWL5SGgw/YEHpMDJBmUI/AAAAAAAAA7g/VV_6RYdff1oRceMws86VQa5rVbd65VuKgCLcBGAsYHQ/s320/O%252BW%2B2.png)

3.Ubah permission file dengan perintah chmod.

![](https://1.bp.blogspot.com/-fC7QeI7RYmM/YEHpfmgAq0I/AAAAAAAAA7s/je1QrInCRpIxSf7-2VuwsF7CZdUz4JLvQCLcBGAsYHQ/s320/O%252BW%2B3.png)

4.Masuk sebagai user yang berbeda group atau sebagai other.

![](https://1.bp.blogspot.com/-HiABBe6KwL8/YEHprolUlGI/AAAAAAAAA7w/etLM_AyyoXIMygevzcCxHg8N-FAB4Nx5ACLcBGAsYHQ/s320/O%252BW%2B4.png)

5.File tersebut dapat diedit karena dengan mendapat permission untuk other atau user yang berbeda group.

![](https://1.bp.blogspot.com/-uCGita3wMm0/YEHp8o6ZBWI/AAAAAAAAA78/YcEHuQhL2x0mfy9_RqdoFAGzLPBovJxAgCLcBGAsYHQ/s320/O%252BW%2B5.png)

6.Kemudian masuk sebagai user di group yang sama.

![](https://1.bp.blogspot.com/-NnruCGMgO8Y/YEHqV4TVEbI/AAAAAAAAA8E/BbF22iYAxfMP5MNC3HP56ecjEPTVWQk1QCLcBGAsYHQ/s320/O%252BW%2B6.png)

7.Maka file tidak dapat diedit karena user di group yang sama tidak mendapat permission file.


O-RWX

1.Pindah ke direktori utama dengan perintah cd .. kemudian ls -lah.

![](https://1.bp.blogspot.com/-vQJs6CWcg-A/YEHq86669fI/AAAAAAAAA8Q/1waJRu9la9EoHS1DJTRb1lqp8xkpiPUVgCLcBGAsYHQ/s320/Screenshot_26.png)

2.Ubah permission folder nya dengan chmod kemudian ls -lah.

![](https://1.bp.blogspot.com/-f0IQ41oZHKM/YEHrNaq4AqI/AAAAAAAAA8c/ojtiKAxGYGgsOO5zfMK4bAIY5-YdsgBzgCLcBGAsYHQ/s320/Screenshot_27.png)

3.Setelah itu pindah kefolder yang telah diubah permission nya kemudian masuk sebagai salah user di group yang berbeda atau other dan buka salah satu file didalamnya.

![](https://1.bp.blogspot.com/-SpMbhzv-_4Y/YEHrl4CuveI/AAAAAAAAA8k/UijHgms2fc02CKvbIENomRB1yw1E55xYwCLcBGAsYHQ/s320/Screenshot_28.png)

4.Maka akan ada _error permission denied _karena user yang diluar grup tidak menndapat aksen raed, write dan execute.

![](https://1.bp.blogspot.com/-DOrR4GpblJE/YEHroyceY6I/AAAAAAAAA8o/Qn8V9lWVXQEuK7J7ZqsJjssTZA6ZfVsOQCLcBGAsYHQ/s0/Screenshot_29.png)







