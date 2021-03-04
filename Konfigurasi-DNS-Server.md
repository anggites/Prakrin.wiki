Domain Name Server atau DNS adalah sebuah sistem yang menghubungkan Uniform Resource Locator (URL) dengan Internet Protocol Address (IP Address).

Konfigurasi :

1.Pertama lakukan update pada repository kalian apt-get update

![](https://1.bp.blogspot.com/-WF8fvne_05s/YECHXwLTNRI/AAAAAAAAAzg/HrLiiwfPKdEWp4L9yZqs3g_ZhMGs23BHACLcBGAsYHQ/s320/apt-get%2Bupdate.png)

2.Setelah itu install bind9 dengan perintah apt-get install bind9.

![](https://1.bp.blogspot.com/-JTXdhsIyaTI/YECHsm4UqEI/AAAAAAAAAzo/YygSpgWgwdEDqJ0pH_tAPBrSIPKXMpIrQCLcBGAsYHQ/s320/Screenshot_2.png)

3.Lalu,masuklah ke directory pada bind cd /etc/bind.

![](https://1.bp.blogspot.com/-ekiaFMjspSE/YECIPpuwF1I/AAAAAAAAAzw/lCbmjg4I03Mn7f6y_gEhPTCw-f6FkkN2gCLcBGAsYHQ/s320/Screenshot_3.png)

4.buka file host name nano /etc/hostname lalu ubah hostname nya dengan nama domain yang ingin di buat,save file nya.

![](https://1.bp.blogspot.com/-08CwKjFX-8A/YECIgYT1iJI/AAAAAAAAAz4/fknRhq-idDUUAm7Sb5KC2Su8lxl-bj_TQCLcBGAsYHQ/s421/Screenshot_4.png)

![](https://1.bp.blogspot.com/-lipZx1EQIY8/YECIqzoerwI/AAAAAAAAAz8/Stl2MJEVyCUb2nZ80u2DslZUOZmIRRIFACLcBGAsYHQ/s320/Screenshot_5.png)

5.Kemudian buka file host nano /etc/hostlalu ubah ip nya menjadi ip yang ingin digunakan serta ubah nama nya menjadi domain anda dan tambahkan www di belakang nya.

![](https://1.bp.blogspot.com/-fN2SXDzTn1c/YECJBajnIDI/AAAAAAAAA0I/MSCMXZfOthgXJBaS1jlMto3TKcrRBR9jwCLcBGAsYHQ/s320/Screenshot_6.png)

![](https://1.bp.blogspot.com/-iZlNON7kwm4/YECJK7ulDKI/AAAAAAAAA0M/YVN-XLQ35HcY4XBBXTBbne_M9nhus0IJwCLcBGAsYHQ/s320/Screenshot_7.png)

6.Setelah itu lakukan konfigurasi pada file named.conf.default.zones nano named.conf.default-zones lalu buat zone untuk ip domain dan nama domain anda jangan lupa untuk save hasil konfigurasi tersebut.

![](https://1.bp.blogspot.com/-6hfOBuzKGRc/YECKH2ci2II/AAAAAAAAA0Y/3NUSCXgoPPo_ohQLTQ5GQww3BNhT9-DKACLcBGAsYHQ/s320/Screenshot_9.png)

7.Copy file db.127 dan db.local

![](https://1.bp.blogspot.com/-xaVmDq0NubE/YECKfJLbsHI/AAAAAAAAA0k/9yJjmn8BkLcIrf3M7noca3_6t_Wyhc66ACLcBGAsYHQ/s320/Screenshot_10.png)

8.Kemudian buka file yang tadi anda copy dari file db.127 masuk an nama domain anda seperti pada gambar lalu masukan segmen ip yang dicontohkan.

![](https://1.bp.blogspot.com/--2aa_aZkwqs/YECLBBN1eSI/AAAAAAAAA0s/E5pWjO4HHoIGWVvxPcqvZ608CMEGxe-UACLcBGAsYHQ/s0/Screenshot_11.png)

Ubah sesuai dengan yang dicontohkan : 

![](https://1.bp.blogspot.com/-8vqDbMh4YGY/YECLTD2n8rI/AAAAAAAAA00/7iXnYensCEM6kv6Wff0cbUu9GbXj01cIgCLcBGAsYHQ/s320/Screenshot_12.png)

9.Setelah itu ,buka file yang tadi anda copy dari file dban.local masuk an nama domain anda seperti gambar lalu masuk an ip yang anda gunakan.

![](https://1.bp.blogspot.com/-I_9Ao-uyGdQ/YECL0ZFtdWI/AAAAAAAAA08/vyZn3hRWjpcJRdMmY0Nq2Sd6hz3xGX8bwCLcBGAsYHQ/s320/Screenshot_13.png)

Ubah lagi sesuai dengan yang dicontohkan : 

![](https://1.bp.blogspot.com/-IRhs3zK8y5Q/YECMIUcU1-I/AAAAAAAAA1E/KRd4lO_UmuoloFpENVV9evmH1SPXdhmGwCLcBGAsYHQ/s320/Screenshot_14.png)

10.Masuk ke file resolv.conf nano /etc/resolv.conf lalu masuk an search domain anda lalu name server ,pastikan sesuai ip domain anda.

![](https://1.bp.blogspot.com/-xL8xxUrdNcQ/YECMbkoZTVI/AAAAAAAAA1M/wjAexn2XnpQO8BfVsM2g9Vz8YYOWb22dACLcBGAsYHQ/s320/Screenshot_15.png)

![](https://1.bp.blogspot.com/-QYRetPo0LVg/YECMp34SViI/AAAAAAAAA1Q/3xs01rFqkYUABH2g1_o5R7mXq9WjpVVowCLcBGAsYHQ/s320/Screenshot_16.png)

11.Lakukan restaart pada bind9!

![](https://1.bp.blogspot.com/-NV8UpGfe4M4/YECNbdHvUlI/AAAAAAAAA1k/mEIIgQU4078hUNvYeupThDfDIgGlGrG0wCLcBGAsYHQ/s320/Screenshot_17.png)

12.Setelah itu,lakukan pengecekan port dns dengan perintah netstat -tulpen.

![](https://1.bp.blogspot.com/-THNU6Nk9XjQ/YECNIsaWVkI/AAAAAAAAA1c/i2uDrTf4xhU3MwC4Q0QI4w7VJSNlznkjgCLcBGAsYHQ/s320/Screenshot_18.png)

13.Terakhir lakukan pengecekan nslookup untuk melihat apakah dns nya berjalan atau tidak,sebelum perintah nslookup install lah terlebih dahulu dnsutils apt-get install dnsutils.

![](https://1.bp.blogspot.com/-EExzI1wmpO0/YECOExYs22I/AAAAAAAAA1s/b5GRv27tct0V6SOkkxq9S63f-DGX8PUSACLcBGAsYHQ/s320/Screenshot_19.png)

![](https://1.bp.blogspot.com/-xLmlRZBDxOs/YECOIQiKEZI/AAAAAAAAA1w/uBXnFeDgszkAH5uyR7WbXh3zSE7Cd8hkgCLcBGAsYHQ/s320/Screenshot_20.png)


