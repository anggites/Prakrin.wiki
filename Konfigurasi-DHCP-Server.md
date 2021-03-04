DHCP (Dynamic Host Configuration Protocol) adalah protokol yang dipakai untuk memudahkan penyebaran alamat IP (internet protocol) secara otomatis ke perangkat lainnya.

Konfigurasi

1.Pertama,periksa dan update repository yang kalian gunakan dengan menggunakan perintah: nano /etc/apt/sources.list

![](https://1.bp.blogspot.com/-YTHi0ypP1Qc/YECQtgs22HI/AAAAAAAAA14/X3-kOBO07EQuy2KMrHVMYbBmmuvzatsjQCLcBGAsYHQ/s320/Screenshot_1.png)

![](https://1.bp.blogspot.com/-cTmTz9w7aj8/YECQ7VmbsHI/AAAAAAAAA18/RxDwK5oiycsx9Gv26TXjPHmTWmgENfQywCLcBGAsYHQ/s320/Screenshot_2.png)

2.Jika sudah memeriksa lakukan update repository dengan perintah: apt-get update.

![](https://1.bp.blogspot.com/-TJI4mWJMnTg/YECRhMLLkLI/AAAAAAAAA2Q/AlIuMGfmFZ0ALx-iJzasp96I5qnLHpb7gCLcBGAsYHQ/s320/apt-get%2Bupdate.png)

3.Setelah itu lakukan penginstallan DHCP dengan perintah: apt-get install isc-dhcp-server-ldap.

![](https://1.bp.blogspot.com/-kRnptixNi7k/YECR_pCiQ1I/AAAAAAAAA2c/Gg-mVbYbMCgpvMlhBtZ7btyLokN_R2fvwCLcBGAsYHQ/s320/Screenshot_3.png)

4.Kemudian masuk ke direktori etc dhcp seperti perintah pada gambar dan copy file dhcp.conf

![](https://1.bp.blogspot.com/-F2FmIHQ1YOA/YECSVMHK3JI/AAAAAAAAA2k/FI-SzoFQN30hoaGUsZ1_oh16GDuLzdenwCLcBGAsYHQ/s320/Screenshot_4.png)

5.setelah itu buka fie dari dhco.conf dengan perintah: nano dhcp.conf lalu ubah file seperti pada gambar (step ini dilakukan untuk menyeting ip dhcp yang akan diberikan pada client).

![](https://1.bp.blogspot.com/-Gh6pPOhciQk/YECS6icxJ6I/AAAAAAAAA2s/IKcCBdVto4AMuCgYev39cpSY1eQFpEnvgCLcBGAsYHQ/s320/Screenshot_5.png)

![](https://1.bp.blogspot.com/-3rEGWFJDeGA/YECVKrLlq_I/AAAAAAAAA3U/rjEqnRscBxUmNSW7YL_VdFZMoGLwvxwQwCLcBGAsYHQ/s320/subnet.png)

6.Buka file isc-dhcp-server dengan perintah: nano /etc/default/isc-dhcp-server lalu masuk an interfaces yang digunakan untuk setting dhcp.

![](https://1.bp.blogspot.com/-jEdalnz7gmk/YECTkX9iVsI/AAAAAAAAA28/jvZ00BRUhc8sHh66hWIlGFhvDZyByvUQgCLcBGAsYHQ/s320/Screenshot_7.png)

7.Masuk ke file untuk settting ip interfaces dengan perintah: nano /etc/network/interfaces.

![](https://1.bp.blogspot.com/-9S4DKx7uiCg/YECTzuTWIEI/AAAAAAAAA3A/dwCo4U-NolosYTvEAXzH4yjN1wsCL_ajgCLcBGAsYHQ/s320/Screenshot_8.png)

![](https://1.bp.blogspot.com/-YrDcMcqtTrA/YECWeF5WjnI/AAAAAAAAA3g/Zm1rx48_e0gLV8EW4stDF2OIbTGFsEiRgCLcBGAsYHQ/s320/Screenshot_9.png)

8.Setelah itu restart netwrok dengan perintah: /etc/init.d/neworking restart.

![](https://1.bp.blogspot.com/-FfAf7diQW-Q/YECXC-vWQ7I/AAAAAAAAA3w/vjcV_p7wvlI93qe6yXMqcoMETkkgIpnZQCLcBGAsYHQ/s320/Screenshot_10.png)

9.Langkah terakhir resart dhcp dengan perintah: systemctl dhcp restart.

![](https://1.bp.blogspot.com/-iOi20Y6keVY/YECXC0iOT2I/AAAAAAAAA3s/Jz-jJAe-55c96BKHO10LtfTOfKGXAkfygCLcBGAsYHQ/s320/Screenshot_11.png)







