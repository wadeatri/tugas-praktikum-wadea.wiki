**Praktikum 5 Job Control wadea tini azhari_09030282428047**


1. Eksekusi seluruh profile yang ada :

a. Edit file profile /etc/profile dan tampilkan pesan 
b. Asumsi nama anda stD02001, maka edit semua profile yang ada 
c. Jalankan instruksi subtitute user, kemudian keluar dengan perintah exit 
kemudian gunakan opsi – sebagai berikut :
$ su – mahasiswa
$ exit
Jelaskan perbedaan kedua utilitas tersebut.

Perbedaanya : terletak pada bagaimana lingkungan pengguna dikonfigurasi setelah perpindahan, jika menggunakan su wadea maka hanya berpindah ke pengguna tersebut tanpa mengubah lingkungan secara penuh, direktori kerja tetap di tempat sebelumnya dan variabel lingkungan seperti $PATH serta $HOME masih mengikuti pengguna sebelumnya, sedangkan jika menggunakan su - wadea maka perpindahan dilakukan secara penuh seperti simulasi login baru, direktori kerja akan berubah ke /home/alifpratama dan variabel lingkungan akan diperbarui sesuai dengan pengguna wadea .


![WhatsApp Image 2025-04-13 at 12 29 56](https://github.com/user-attachments/assets/fa135027-d6ad-46ab-93b0-62eb4b2f15a5)

2. Prompt String (PS)
a. Edit file .bash_profile, ganti prompt PS1 dengan ‘>’. Instruksi export diperlukan dengan
parameter nama variable tersebut, agar perubahan variable PS1 dikenal oleh semua shell
PS1=‟> „
export PS1

![WhatsApp Image 2025-04-14 at 00 45 07](https://github.com/user-attachments/assets/04a0aa10-3c74-4ac4-b8c1-c7f2b6679b32)

b. Eksperimen hasil PS1 :
![WhatsApp Image 2025-04-13 at 12 46 54](https://github.com/user-attachments/assets/d6a24e8a-52d9-4185-8e34-d39034243fab)

3. Logout
Edit file .bash_logout, tampilkan pesan dan tahan selama 5 detik, sebelum eksekusi logout
![WhatsApp Image 2025-04-14 at 00 50 25](https://github.com/user-attachments/assets/065e0279-11ed-472c-9373-ca9deda2581b)

4. Bash script
a. Buat 3 buah script p1.sh, p2.sh, p3.sh dengan isi masing-masing 
b. Jalankan script tersebut sebagai berikut 

![WhatsApp Image 2025-04-13 at 11 13 42](https://github.com/user-attachments/assets/b634cc25-d2f9-4ef4-beca-d40925aada11)

![WhatsApp Image 2025-04-13 at 11 14 16](https://github.com/user-attachments/assets/bfbec478-9203-4e08-bfa9-b10e668a3306)

![WhatsApp Image 2025-04-13 at 11 15 06](https://github.com/user-attachments/assets/0ab7ec9e-1966-46b6-8d23-858068154cb0)
![WhatsApp Image 2025-04-13 at 11 15 26](https://github.com/user-attachments/assets/d9442d6e-84cb-466a-b6ee-5b79ee6adc61)

5. Jobs
a. Buat shell-script yang melakukan loop dengan nama pwaktu.sh,
setiap 10 detik, kemudian menyimpan tanggal dan jam pada file hasil.
b. Jalankan sebagai background; kemudian jalankan satu program (utilitas find) di background
sebagai berikut :
$ jobs
$ find / -print > files 2>/dev/null &
$ jobs
c. Jadikan program ke 1 sebagai foreground, tekan ^Z dan kembalikan program tersebut ke
background
$ fg %1
$ bg
d. Stop program background dengan utilitas kil
$ ps x
$ kill [Nomor PID]

![WhatsApp Image 2025-04-13 at 14 21 51](https://github.com/user-attachments/assets/8fedf34a-a5c0-479d-8b39-25b2064806fc)

6. History
a. Ganti nilai HISTSIZE dari 1000 menjadi 20
$ HISTSIZE=20
$ h
b. Gunakan fasilitas history dengan mengedit instruksi baris ke 5 dari instruksi yang terakhir
dilakukan
$ !-5
c. Ulangi instruksi yang terakhir. Gunakan juga ^P dan ^N untuk bernavigasi pada history bufer
$ !!
d. Ulangi instruksi pada history bufer nomor 150
$ !150
e. Ulangi instruksi dengan prefix “ls”
$ !ls

![WhatsApp Image 2025-04-13 at 14 27 44](https://github.com/user-attachments/assets/55ee7529-83d9-4512-b0ad-3f61fe95b11b)

![WhatsApp Image 2025-04-13 at 14 28 08](https://github.com/user-attachments/assets/a2e9cc28-2c65-44e1-abf8-8a1b52931051)

![WhatsApp Image 2025-04-13 at 14 28 23 (1)](https://github.com/user-attachments/assets/319babd6-0b87-4ebf-bd31-ac174f7e8b1f)





