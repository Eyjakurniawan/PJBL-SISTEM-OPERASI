# PJBL-SISTEM-OPERASI
LAPORAN PROJECT AKHIR 
Perancangan dan Implementasi System Daemon Linux untuk Monitoring Sistem dan Backup Otomatis Menggunakan systemd pada Kali Linux 
<img width="920" height="300" alt="logo-umrah" src="https://github.com/user-attachments/assets/c35d6a83-e7cd-4c09-9a84-635abe9651fd" />


Dosen pengampu: Feri Irawan, S.Kom., M.Kom. 

Project:Sistem Daemon Linux 

Di susun oleh Tim 8 

Eyja Kurniawan 

2501020094 

Sandriza Herlingga Putra 

2501020078 

M. Fatur Islami 

2501020072 

Hanna Winda Nurilla 

2501020096 

Adey Devana 

2501020082 

 

Program Studi Teknik Informatika 
Fakultas Teknik dan Teknologi Kemaritiman 
Universitas Maritim Raja Ali Haji 

Abstrak 

 

Pemantauan sistem dan pencadangan data secara manual rawan terlewat dan menambah beban kerja pengguna. Project ini mengimplementasikan Linux System Daemon pada Kali Linux untuk mengotomatisasi kedua tugas tersebut menggunakan script Bash yang dikelola oleh systemd. Daemon memantau uptime dan penggunaan disk, mencatat aktivitasnya ke file log, dan membuat backup direktori data dalam arsip .tar.gz secara berkala. Service dikonfigurasi dengan systemctl enable agar aktif saat boot, dan dikendalikan melalui perintah start, stop, restart, dan status. Pengujian menunjukkan service berstatus active (running), log tercatat dengan benar, arsip backup terbentuk berkala dan isinya dapat dibaca dengan tar -tzf, serta service berhasil dihentikan dan dijalankan kembali. Project ini menunjukkan bahwa kombinasi Bash dan systemd efektif untuk otomatisasi tugas sistem sederhana pada Linux. 

Kata kunci: Daemon, systemd, Bash, Monitoring sistem, backup otomatis, Kali Linux 

 

 

 

BAB I 

PENDAHULUAN 

1.1 Latar Belakang 

Sistem operasi yang berjalan terus-menerus memerlukan pemantauan kondisi dan pengamanan data agar tetap stabil. Pemantauan manual, seperti memeriksa uptime dan kapasitas disk, menuntut perhatian pengguna secara berkala. Backup manual juga rawan terlupakan, dan kehilangan data akibat kelalaian ini dapat merugikan. Karena itu, tugas-tugas rutin tersebut perlu diotomatisasi. 

Linux menyediakan mekanisme daemon, yaitu proses latar belakang yang berjalan tanpa interaksi langsung pengguna. Pada distribusi modern, daemon dikelola oleh systemd, yang mengatur siklus hidup layanan: dijalankan, dihentikan, dimulai ulang, diperiksa statusnya, dan diaktifkan otomatis saat boot. Dengan Bash sebagai bahasa scripting, systemd dapat menjalankan monitoring dan backup secara terjadwal, terkontrol, dan terdokumentasi melalui log. 

Berdasarkan hal tersebut, project ini membangun Linux System Daemon pada Kali Linux yang memantau uptime dan penggunaan disk, mencatat aktivitasnya ke file log, dan membuat backup data dalam arsip .tar.gz secara otomatis. Project ini juga menjadi sarana praktik pengelolaan service Linux dan otomatisasi tugas sistem sebagaimana dipelajari dalam mata kuliah Sistem Operasi. 

 

1.2 Rumusan Masalah 

Bagaimana merancang script Bash yang melakukan monitoring sistem dan backup data secara otomatis di latar belakang? 

Bagaimana mengonfigurasi script tersebut sebagai service systemd yang dapat dijalankan, dihentikan, dimulai ulang, dan diperiksa statusnya? 

Bagaimana mencatat aktivitas daemon ke file log dan membuat backup terkompresi secara berkala dengan jumlah arsip yang dibatasi? 

Bagaimana memastikan service aktif otomatis saat sistem boot dan arsip backup dapat diverifikasi integritasnya? 

1.3 Tujuan 

Memahami konsep daemon atau service yang berjalan di latar belakang pada Linux. 

Mengimplementasikan script Bash untuk monitoring uptime dan penggunaan disk. 

Menerapkan systemd sebagai pengelola service daemon pada Kali Linux. 

Mengimplementasikan backup berkala dalam arsip terkompresi .tar.gz dengan retensi maksimal 7 file sesuai rancangan. 

Menerapkan pencatatan aktivitas daemon melalui file log. 

Bagaimana memastikan service aktif otomatis saat sistem boot dan arsip backup dapat diverifikasi integritasnya? 

 

1.4 Ruang Lingkup dan Batasan 

Ruang lingkup project ini adalah: 

Satu daemon berbasis script Bash yang dikelola systemd pada Kali Linux (dual boot) di laptop Intel Core i5 dengan RAM 8 GB. 

Monitoring uptime dan penggunaan disk setiap 60 detik, dicatat ke logs/daemon.log. 

Backup direktori data/backup_source ke arsip .tar.gz setiap 5 menit, dengan retensi maksimal 7 arsip terbaru. 

Pengelolaan service melalui systemctl (start, stop, restart, status, is-enabled) dan aktivasi otomatis saat boot. 

Batasan project ini adalah: 

Backup disimpan pada partisi yang sama dengan sumber data (partisi root /dev/nvme0n1p7), bukan pada media terpisah. 

Daemon belum mengirim notifikasi atau peringatan otomatis saat disk hampir penuh atau backup gagal. 

Script belum menangani sinyal SIGTERM (trap), sehingga proses pengarsipan dapat terpotong bila service dihentikan saat backup berjalan. 

Ekstraksi dan perbandingan isi backup dengan sumber, pengukuran waktu startup dengan systemd-analyze, uji restart otomatis saat proses mati, serta pembatasan CPU dan memori belum diuji. 

Pengujian dilakukan pada satu perangkat dan satu distribusi (Kali Linux). 

 

 

1.5 Manfaat 

Menambah pemahaman praktis tentang pengelolaan service dan daemon pada Linux. 

Menerapkan otomatisasi monitoring dan backup melalui script Bash. 

Mengenal penggunaan systemd dalam pengelolaan proses service. 

Membiasakan pencatatan log dan pengelolaan file backup secara terstruktur. 

 

1.6 Capaian Pembelajaran yang Dituju 

Project Based Learning berbobot 40% dari nilai akhir mata kuliah, dengan kontribusi 10% pada CPMK061 dan 30% pada CPMK062. 

Kode 

Rumusan 

Wujud pemenuhan dalam laporan 

CPL 06 

Mampu merancang dan menerapkan solusi permasalahan infrastruktur TI sesuai kebutuhan pengguna 

Seluruh laporan 

CPMK061 

Mampu merancang solusi permasalahan infrastruktur TI sesuai kebutuhan pengguna 

BAB III (analisis dan perancangan) 

CPMK062 

Mampu menerapkan solusi permasalahan infrastruktur TI sesuai kebutuhan pengguna 

BAB IV dan BAB V (implementasi dan pengujian) 

Sub-CPMK0618 

Merancang solusi sistem operasi berdasarkan analisis kebutuhan, meliputi konfigurasi, pengelolaan sumber daya, keamanan, dan pengujian 

BAB III, bagian 3.1 sampai 3.6 

Sub-CPMK0622 

Menerapkan instalasi, konfigurasi, pengelolaan, keamanan, pengujian, dan troubleshooting sistem operasi Windows/Linux 

BAB IV, BAB V, dan bagian 5.10 (troubleshooting) 

 

 

BAB II 

LANDASAN TEORI DAN TEKNOLOGI 

2.1 Sistem Operasi dan Daemon 

Sistem operasi mengelola proses, memori, penyimpanan, dan layanan sistem bagi aplikasi pengguna (Silberschatz dkk., 2018). Sebagian layanan berjalan terus di latar belakang tanpa terminal pengendali. Layanan jenis ini disebut daemon pada sistem Unix/Linux, contohnya layanan log, penjadwal tugas, dan server jaringan. Daemon klasik biasanya melepaskan diri dari terminal dengan fork, sedangkan di bawah systemd sebuah layanan cukup berjalan di latar depan dan systemd yang mengelolanya (systemd.service(5)). 

 

2.2 systemd 

systemd adalah init system dan service manager pada banyak distribusi Linux modern. Ia berjalan sebagai proses pertama (PID 1), memuat unit file, mengatur dependensi antarlayanan, menjalankan dan menghentikan layanan, serta memantau statusnya. Setiap layanan ditempatkan dalam control group (cgroup) sendiri sehingga seluruh proses turunannya dapat dilacak dan dihentikan bersama (systemd.unit(5)). Hal ini terlihat pada bukti uji project ini, yaitu cgroup /system.slice/system-monitor.service yang memuat proses bash dan proses sleep. 

Alur kerja systemd dari perintah pengguna sampai service berjalan 

Gambar 2.1 Alur kerja systemd dari perintah pengguna sampai service berjalan (ilustrasi umum) 

 

2.3 Unit File Service 

Unit file adalah berkas teks deklaratif yang menjelaskan cara systemd menjalankan sebuah layanan. File buatan administrator ditempatkan di /etc/systemd/system, sedangkan file bawaan paket berada di direktori sistem. Sebuah unit service umumnya terdiri atas tiga bagian. 

Bagian 

Direktif utama 

Fungsi 

[Unit] 

Description, After 

Deskripsi layanan dan urutan start terhadap unit lain 

[Service] 

ExecStart, Restart, User 

Perintah yang dijalankan, kebijakan restart otomatis, dan akun pelaksana 

[Install] 

WantedBy 

Target yang menarik layanan ini saat di-enable, misalnya multi-user.target 

Perintah systemctl daemon-reload diperlukan agar systemd membaca ulang unit file yang baru atau berubah. Perintah systemctl enable membuat tautan simbolik pada direktori .wants milik target sehingga layanan ikut dijalankan saat boot, sedangkan systemctl start hanya menjalankannya pada sesi berjalan (systemctl(1)). 

 

2.4 systemctl dan Journal 

systemctl adalah antarmuka baris perintah ke systemd. Perintah yang dipakai dalam project ini adalah start, stop, restart, status, dan is-enabled. Keluaran status menampilkan keadaan Loaded (terbaca atau tidak, enabled atau disabled), keadaan Active (misalnya active (running) atau inactive (dead)), PID utama, jumlah tasks, memori, waktu CPU, cgroup, dan potongan log terbaru dari journal. Saat sebuah layanan dihentikan, systemd mengirim sinyal SIGTERM ke prosesnya dan baru mengirim SIGKILL jika proses tidak berhenti dalam batas waktu tertentu (systemd.service(5)). 

 

2.5 Shell Script Bash 

Bash adalah interpreter perintah yang juga dapat menjalankan script berisi perulangan, percabangan, dan pemanggilan program lain (GNU Bash Reference Manual). Berdasarkan perilaku yang teramati pada bukti uji, script dalam project ini bekerja sebagai loop tak berhingga: mencatat informasi sistem, membuat backup bila waktunya tiba, lalu tidur selama 60 detik dengan perintah sleep. Bukti uji memperlihatkan proses sleep 60 sebagai turunan dari proses bash utama. 

 

2.6 Backup dengan tar dan gzip 

tar mengemas banyak file dan direktori menjadi satu arsip, dan opsi gzip memampatkannya menjadi berkas .tar.gz. Opsi umum yang relevan ialah membuat arsip (c), memampatkan (z), menamai berkas (f), melihat daftar isi (t), dan mengekstrak (x) (GNU tar Manual). Secara bawaan GNU tar menghapus tanda / di awal nama anggota arsip dan menampilkan pesan peringatan yang sesuai. Pesan ini muncul pada log project dan bukan merupakan kegagalan. 

 

2.7 Kali Linux 

Kali Linux adalah distribusi berbasis Debian yang banyak dipakai untuk keamanan informasi dan menggunakan systemd sebagai init system (Kali Linux Documentation). Karena dasarnya Debian, konsep unit file dan systemctl yang dipakai dalam project ini berlaku sama pada distribusi Linux lain berbasis systemd. 

