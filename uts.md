# LAPORAN UTS ADMINISTRASI SERVER

# PROVIOSIONING SERVER
1. Membuat instance EC2 dengan OS Ubuntu dan tipe t3.micro
2. Menjalankan instance hingga status Running
3. Membuat dan menghubungkan Elastic IP ke instance
![alt text](image-8.png)

# Konfigurasi Security Group
1. Mengatur inbound rules pada Security Group
2. Membuka port 80 (HTTP) untuk semua akses
3. Membatasi port 22 (SSH) hanya untuk My IP
![alt text](image-9.png)

# Konfigurasi Web Server (Nginx)
1. Mengakses server melalui SSH
2. Menginstall web server Nginx
3. Menjalankan dan mengaktifkan service Nginx
4. Memastikan status Nginx active (running)
![alt text](image-10.png)

# Monitoring (CloudWatch Alarm)
1. Membuat alarm pada CloudWatch untuk CPU Utilization
2. Menentukan batas maksimal penggunaan CPU (>80%)
3. Memastikan status alarm dalam kondisi OK
![alt text](image-11.png)

# Deployment Website CV
1. Mengupload file website ke server menggunakan SFTP
2. Memindahkan file ke direktori /var/www/html
3. Mengatur permission agar dapat diakses oleh Nginx
4. Mengakses website melalui Elastic IP
![alt text](image-12.png)