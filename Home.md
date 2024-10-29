**NAMA           : PANI PERMATASARI**  
**NIM            : 09011182328088**  
**KELAS          : SK3A**  
**DOSEN PENGAMPU : ADI HERMANSYAH,S.Kom.,M.T**  

***
**REMOTE SERVER DENGAN SSH**  

**A. Dasar Teori**  
**1. Sistem Operasi Linux**  
Linux adalah sistem operasi open-source berbasis kernel Linux, dikembangkan pertama kali oleh Linus Torvalds pada 1991. Linux terkenal aman, stabil, dan ringan, sering dipakai pada server, komputer desktop, dan perangkat mobile. Linux hadir dalam berbagai distribusi, seperti Ubuntu, Debian, dan Fedora, masing-masing dengan kelebihan sesuai kebutuhan pengguna. Keunggulan Linux meliputi keamanan tinggi, gratis, dan fleksibel. Namun, Linux bisa sulit bagi pemula dan memiliki keterbatasan dalam menjalankan software komersial tertentu.

**2. Remote Server**  
Remote server adalah server yang dapat diakses dan dikelola dari jarak jauh melalui jaringan internet atau jaringan lokal, memungkinkan pengguna untuk menjalankan aplikasi, mengelola data, dan melakukan konfigurasi tanpa berada di lokasi fisik server tersebut. Akses ke remote server sering dilakukan menggunakan protokol-protokol seperti SSH (Secure Shell) untuk server berbasis Linux atau RDP (Remote Desktop Protocol) untuk server Windows, yang menawarkan koneksi aman dan terenkripsi. Remote server banyak digunakan dalam berbagai kebutuhan, seperti hosting website, penyimpanan data, atau menjalankan aplikasi perusahaan, sehingga memudahkan administrator sistem untuk melakukan pengelolaan server kapan saja dan dari mana saja dengan perangkat yang mendukung koneksi jaringan.

***
**3. Langkah Kerja**  
1. buka virtual box, lalu login kehalaman root    
![cara 1](https://github.com/user-attachments/assets/296eacdd-d5bb-4534-aff8-2771a2f19d9c)  

2. buka terminal dan menginstal SSH Server  
![7](https://github.com/user-attachments/assets/ca165275-3177-4372-bd3e-926be9cc0026)  
![8](https://github.com/user-attachments/assets/08943632-19bc-4449-8331-a7d090d59c00)  

3. membuka dan megkonfigurasi SSH Server, dengan peritah  
"nano /etc/ssh/sshd_config"  
![8 (2)](https://github.com/user-attachments/assets/aa9fabd4-aeaf-450f-8efb-cb50502ff694)  

4. membuka dan menkonfigurasi network interfaces, dengan perintah
"nano /etc/network/interfaces
![2](https://github.com/user-attachments/assets/0aedd890-4088-4269-8036-3cb90e25d249)  

5. membuka dan mengkonfigurasi Ip address dengan membuka kontrol panel
![cara 3](https://github.com/user-attachments/assets/228aae68-7eb3-4d3b-9c52-dbc6f73a7967)  

6. memastikan IP address bisa saling terhubung (ping)  
- Ping divirtualbox
![cara 5](https://github.com/user-attachments/assets/47d2bdf5-39aa-4d05-b4e5-5b55c721537a)  

- Ping di CMD  
![cara 4](https://github.com/user-attachments/assets/7093ba6a-cb05-4a79-a884-b5f38bb33cb9)  

7. masuk ke aplikasi puTTY dan masukan IP Address (192.168.10.1) dengan port 40  
![9](https://github.com/user-attachments/assets/7e7203a8-63b3-46d5-9e35-827d0485ba86)  

8. login kehalaman root pada aplikasi puTTY  
![11](https://github.com/user-attachments/assets/0d4128ed-c832-48d7-81da-6981450081ca)  

9. selesai, perangkat sudah dikendalikan  menggukan metode SSH Server  

***
**KESIMPULAN**  
Kita bisa mengendalikan suatu perangkat dari jauh dengan menggunakan metode SSH server, dalam melakukan remote server kita diharuskan untuk mengkonfigurasi perangkat yang akan diremote, dan membutuhkan IP Adress dari perangkat  tersebut.   











