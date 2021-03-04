  FTP (File Transfer Protocol) adalah internet service yang dirancang untuk membuat sambungan ke server internet tertentu atau komputer, sehingga user dapat mengirimkan file ke komputer (download) atau mengirimkan file ke server (upload).

Konfigurasi : 

1.update repository kalian terlebih dahulu.

![](https://1.bp.blogspot.com/-IAGEfnsXp_o/YEBbd6WuVkI/AAAAAAAAAxQ/NGm6_PbGIxkutvHrRwVWeqaU2UiPiau-gCLcBGAsYHQ/s320/apt-get%2Bupdate.png)

2.Lakukan pengisntallan proftpd 

![](https://1.bp.blogspot.com/-SH-wnrRUSSw/YEBc0PiWoxI/AAAAAAAAAxY/KcMLYLchi3AK5dbakcdBqRtotKMGfcXWACLcBGAsYHQ/s320/Screenshot_2.png)

3.lakukan pengecekan versi proftp kalian.

![](https://1.bp.blogspot.com/--EqhkFACBeU/YEBddWX5LLI/AAAAAAAAAxg/2vGRARhmj7Qfc49uj0kxYfr2HgSW6cbWgCLcBGAsYHQ/s0/Screenshot_3.png)

4.Setelah itu buat file direktory baru.

![](https://1.bp.blogspot.com/-mra9vBSXOrQ/YEBeDQv0ZGI/AAAAAAAAAxo/Iwyw6e4ottQYTrHRsD5bWYq1-fSnnWF1ACLcBGAsYHQ/s320/Screenshot_4.png)

5.Buat 2 user baru.

![](https://1.bp.blogspot.com/--dAL_hv4ukg/YEBfDpkCJ3I/AAAAAAAAAx4/QpcOjTV3GWsWm8ahX23N1GZFL4atGMoGgCLcBGAsYHQ/s320/Screenshot_5.png)

![](https://1.bp.blogspot.com/-9uoI60qQrkY/YEBfxgnzY-I/AAAAAAAAAyA/gtQ7Yb9W24gzj-lYdPxUnDpteFttJ8HHQCLcBGAsYHQ/s320/Screenshot_6.png)

6.Setelah itu buat grup baru ,berfungsi untuk menjadi tempat untuk mengirim file .

![](https://1.bp.blogspot.com/-CS8KuxEwOQ4/YEBgFjHBkYI/AAAAAAAAAyM/f5os2LvPK5Au0_JCIV9V3pZSM1MC6jOBwCLcBGAsYHQ/s320/Screenshot_7.png)

7.Tambahkan 2 user yang telah dibuat kedalam grup !

![](https://1.bp.blogspot.com/-oSEQPu_pLv8/YEBhFhcU4yI/AAAAAAAAAyY/Lqo7de_HIJsie4GE90RX_rqWiaLiyDMzACLcBGAsYHQ/s320/Screenshot_8.png)

8.cek apakah user ada pada grup tadi

![](https://1.bp.blogspot.com/-11zfXSUqx9U/YEBhbUxSEiI/AAAAAAAAAyg/Fbrf6osgi5Q-YK2yOXlkmwucpIC8EgkcwCLcBGAsYHQ/s320/Screenshot_9.png)

9.Buka file proftpd.conf nano /etc/proftpd/proftpd.conf lalu cari defaultroot dan tambahkan nama directory yang tadi sudah di buat serta tambahkan nama grup dibelakang nama file

![](https://1.bp.blogspot.com/-Pe-1td9v-vw/YEBh-hnt9rI/AAAAAAAAAyo/TjpcThY_ms8zOOarp_iQeHVtRTDsbbiggCLcBGAsYHQ/s320/Screenshot_10.png)

![](https://1.bp.blogspot.com/-U6sKh0PZVmA/YEBiIDix6CI/AAAAAAAAAys/S-5ttcSEVIY59rGuJ7IZvyelm65_nXO6ACLcBGAsYHQ/s320/Screenshot_11.png)

10.Restart FTP tersebut.

![](https://1.bp.blogspot.com/-ZV9y8Stkp80/YEBilCSndsI/AAAAAAAAAy4/G2gvHbopcMcHaq5xJ6G6vGNkwWo8FMBGQCLcBGAsYHQ/s320/Screenshot_12.png)

11.Setelah itu ubah kepemilikan dari darictory yang tadi sudah di buat

![](https://1.bp.blogspot.com/-BYsKSA6N90E/YEBkNsO2wZI/AAAAAAAAAzA/OLT1Cf6tPloYDw5rNC9n_A8q_muWxhlBQCLcBGAsYHQ/s320/Screenshot_13.png)

12.berikan perizin an untuk user pada file direcotory yang anda buat

![](https://1.bp.blogspot.com/-dDgb66sc2L8/YEBk-q_w_LI/AAAAAAAAAzI/jYd7HCaP8aUgW7bjSYGnbP5p3hhN-MK7QCLcBGAsYHQ/s320/Screenshot_14.png)

Pengujuan : 

saya menguji dengan mengirim file AnggitEkaSaputra_Tugas2.docx menggunakan user anggit ke file drectory yang telah di buat tadi 

![](https://1.bp.blogspot.com/-LHfyuxv_b5A/YEBmL1w7_AI/AAAAAAAAAzQ/oUUrZgtHfHQnw3RAEMsTo7rdMOUF1R7YACLcBGAsYHQ/s320/Screenshot_15.png)

berikut hasilnya : 

![](https://1.bp.blogspot.com/-OoeWxOKq25c/YEBmt5Zl57I/AAAAAAAAAzY/O1LoeiPDXvUniVe_DIxFwceEQWudCUW5ACLcBGAsYHQ/s320/Screenshot_16.png)







