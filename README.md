<div align="center">

# LAPORAN PROJECT AKHIR

## Perancangan dan Implementasi System Daemon Linux untuk Monitoring Sistem dan Backup Otomatis Menggunakan systemd pada Kali Linux

<!-- Taruh logo di images/logo-umrah.png -->
<img width="250" height="250" alt="image" src="https://github.com/user-attachments/assets/f27bb94d-b578-4bea-8898-f135442d6d30" />


**Dosen pengampu:** Feri Irawan, S.Kom., M.Kom.
**Project:** Sistem Daemon Linux

### Disusun oleh Tim 8

| Nama | NIM |
|------|-----|
| Eyja Kurniawan | 2501020094 |
| Sandriza Herlingga Putra | 2501020078 |
| M. Fatur Islami | 2501020072 |
| Hanna Winda Nurilla | 2501020096 |
| Adey Devana | 2501020082 |

**Program Studi Teknik Informatika**
**Fakultas Teknik dan Teknologi Kemaritiman**
**Universitas Maritim Raja Ali Haji**

</div>

---

## Daftar Isi

- [Abstrak](#abstrak)
- [BAB I Pendahuluan](#bab-i-pendahuluan)
- [BAB II Landasan Teori dan Teknologi](#bab-ii-landasan-teori-dan-teknologi)
- [BAB III Analisis dan Perancangan](#bab-iii-analisis-dan-perancangan)
- [BAB IV Implementasi](#bab-iv-implementasi)
- [BAB V Pengujian dan Analisis](#bab-v-pengujian-dan-analisis)
- [BAB VI Kesimpulan dan Saran](#bab-vi-kesimpulan-dan-saran)
- [Daftar Pustaka](#daftar-pustaka)
- [Lampiran](#lampiran)

---

## Abstrak

Pemantauan sistem dan pencadangan data secara manual rawan terlewat dan menambah beban kerja pengguna. Project ini mengimplementasikan Linux System Daemon pada Kali Linux untuk mengotomatisasi kedua tugas tersebut menggunakan script Bash yang dikelola oleh systemd. Daemon memantau uptime dan penggunaan disk, mencatat aktivitasnya ke file log, dan membuat backup direktori data dalam arsip `.tar.gz` secara berkala. Service dikonfigurasi dengan `systemctl enable` agar aktif saat boot, dan dikendalikan melalui perintah `start`, `stop`, `restart`, dan `status`. Pengujian menunjukkan service berstatus `active (running)`, log tercatat dengan benar, arsip backup terbentuk berkala dan isinya dapat dibaca dengan `tar -tzf`, serta service berhasil dihentikan dan dijalankan kembali. Project ini menunjukkan bahwa kombinasi Bash dan systemd efektif untuk otomatisasi tugas sistem sederhana pada Linux.

**Kata kunci:** Daemon, systemd, Bash, Monitoring sistem, backup otomatis, Kali Linux

---

## BAB I
## PENDAHULUAN

### 1.1 Latar Belakang

Sistem operasi yang berjalan terus-menerus memerlukan pemantauan kondisi dan pengamanan data agar tetap stabil. Pemantauan manual, seperti memeriksa uptime dan kapasitas disk, menuntut perhatian pengguna secara berkala. Backup manual juga rawan terlupakan, dan kehilangan data akibat kelalaian ini dapat merugikan. Karena itu, tugas-tugas rutin tersebut perlu diotomatisasi.

Linux menyediakan mekanisme daemon, yaitu proses latar belakang yang berjalan tanpa interaksi langsung pengguna. Pada distribusi modern, daemon dikelola oleh systemd, yang mengatur siklus hidup layanan: dijalankan, dihentikan, dimulai ulang, diperiksa statusnya, dan diaktifkan otomatis saat boot. Dengan Bash sebagai bahasa scripting, systemd dapat menjalankan monitoring dan backup secara terjadwal, terkontrol, dan terdokumentasi melalui log.

Berdasarkan hal tersebut, project ini membangun Linux System Daemon pada Kali Linux yang memantau uptime dan penggunaan disk, mencatat aktivitasnya ke file log, dan membuat backup data dalam arsip `.tar.gz` secara otomatis. Project ini juga menjadi sarana praktik pengelolaan service Linux dan otomatisasi tugas sistem sebagaimana dipelajari dalam mata kuliah Sistem Operasi.

### 1.2 Rumusan Masalah

- Bagaimana merancang script Bash yang melakukan monitoring sistem dan backup data secara otomatis di latar belakang?
- Bagaimana mengonfigurasi script tersebut sebagai service systemd yang dapat dijalankan, dihentikan, dimulai ulang, dan diperiksa statusnya?
- Bagaimana mencatat aktivitas daemon ke file log dan membuat backup terkompresi secara berkala dengan jumlah arsip yang dibatasi?
- Bagaimana memastikan service aktif otomatis saat sistem boot dan arsip backup dapat diverifikasi integritasnya?

### 1.3 Tujuan

- Memahami konsep daemon atau service yang berjalan di latar belakang pada Linux.
- Mengimplementasikan script Bash untuk monitoring uptime dan penggunaan disk.
- Menerapkan systemd sebagai pengelola service daemon pada Kali Linux.
- Mengimplementasikan backup berkala dalam arsip terkompresi `.tar.gz` dengan retensi maksimal 7 file sesuai rancangan.
- Menerapkan pencatatan aktivitas daemon melalui file log.

### 1.4 Ruang Lingkup dan Batasan

**Ruang lingkup project ini adalah:**

- Satu daemon berbasis script Bash yang dikelola systemd pada Kali Linux (dual boot) di laptop Intel Core i5 dengan RAM 8 GB.
- Monitoring uptime dan penggunaan disk setiap 60 detik, dicatat ke `logs/daemon.log`.
- Backup direktori `data/backup_source` ke arsip `.tar.gz` setiap 5 menit, dengan retensi maksimal 7 arsip terbaru.
- Pengelolaan service melalui `systemctl` (`start`, `stop`, `restart`, `status`, `is-enabled`) dan aktivasi otomatis saat boot.

**Batasan project ini adalah:**

- Backup disimpan pada partisi yang sama dengan sumber data (partisi root `/dev/nvme0n1p7`), bukan pada media terpisah.
- Daemon belum mengirim notifikasi atau peringatan otomatis saat disk hampir penuh atau backup gagal.
- Script belum menangani sinyal SIGTERM (`trap`), sehingga proses pengarsipan dapat terpotong bila service dihentikan saat backup berjalan.
- Ekstraksi dan perbandingan isi backup dengan sumber, pengukuran waktu startup dengan `systemd-analyze`, uji restart otomatis saat proses mati, serta pembatasan CPU dan memori belum diuji.
- Pengujian dilakukan pada satu perangkat dan satu distribusi (Kali Linux).

### 1.5 Manfaat

- Menambah pemahaman praktis tentang pengelolaan service dan daemon pada Linux.
- Menerapkan otomatisasi monitoring dan backup melalui script Bash.
- Mengenal penggunaan systemd dalam pengelolaan proses service.
- Membiasakan pencatatan log dan pengelolaan file backup secara terstruktur.

### 1.6 Capaian Pembelajaran yang Dituju

Project Based Learning berbobot 40% dari nilai akhir mata kuliah, dengan kontribusi 10% pada CPMK061 dan 30% pada CPMK062.

| Kode | Rumusan | Wujud pemenuhan dalam laporan |
|------|---------|-------------------------------|
| CPL 06 | Mampu merancang dan menerapkan solusi permasalahan infrastruktur TI sesuai kebutuhan pengguna | Seluruh laporan |
| CPMK061 | Mampu merancang solusi permasalahan infrastruktur TI sesuai kebutuhan pengguna | BAB III (analisis dan perancangan) |
| CPMK062 | Mampu menerapkan solusi permasalahan infrastruktur TI sesuai kebutuhan pengguna | BAB IV dan BAB V (implementasi dan pengujian) |
| Sub-CPMK0618 | Merancang solusi sistem operasi berdasarkan analisis kebutuhan, meliputi konfigurasi, pengelolaan sumber daya, keamanan, dan pengujian | BAB III, bagian 3.1 sampai 3.6 |
| Sub-CPMK0622 | Menerapkan instalasi, konfigurasi, pengelolaan, keamanan, pengujian, dan troubleshooting sistem operasi Windows/Linux | BAB IV, BAB V, dan bagian 5.10 (troubleshooting) |

---

## BAB II
## LANDASAN TEORI DAN TEKNOLOGI

### 2.1 Sistem Operasi dan Daemon

Sistem operasi mengelola proses, memori, penyimpanan, dan layanan sistem bagi aplikasi pengguna (Silberschatz dkk., 2018). Sebagian layanan berjalan terus di latar belakang tanpa terminal pengendali. Layanan jenis ini disebut daemon pada sistem Unix/Linux, contohnya layanan log, penjadwal tugas, dan server jaringan. Daemon klasik biasanya melepaskan diri dari terminal dengan `fork`, sedangkan di bawah systemd sebuah layanan cukup berjalan di latar depan dan systemd yang mengelolanya (`systemd.service(5)`).

### 2.2 systemd

systemd adalah init system dan service manager pada banyak distribusi Linux modern. Ia berjalan sebagai proses pertama (PID 1), memuat unit file, mengatur dependensi antarlayanan, menjalankan dan menghentikan layanan, serta memantau statusnya. Setiap layanan ditempatkan dalam control group (cgroup) sendiri sehingga seluruh proses turunannya dapat dilacak dan dihentikan bersama (`systemd.unit(5)`). Hal ini terlihat pada bukti uji project ini, yaitu cgroup `/system.slice/system-monitor.service` yang memuat proses `bash` dan proses `sleep`.


<img width="1376" height="768" alt="WhatsApp Image 2026-11-22 at 10 20 03" src="https://github.com/user-attachments/assets/4145212f-ba27-4c07-937a-6bd5446846bd" />

<div align="center">
Gambar 2.1 Alur kerja systemd dari perintah pengguna sampai service berjalan
</div>

### 2.3 Unit File Service

Unit file adalah berkas teks deklaratif yang menjelaskan cara systemd menjalankan sebuah layanan. File buatan administrator ditempatkan di `/etc/systemd/system`, sedangkan file bawaan paket berada di direktori sistem. Sebuah unit service umumnya terdiri atas tiga bagian.

| Bagian | Direktif utama | Fungsi |
|--------|----------------|--------|
| `[Unit]` | `Description`, `After` | Deskripsi layanan dan urutan start terhadap unit lain |
| `[Service]` | `ExecStart`, `Restart`, `User` | Perintah yang dijalankan, kebijakan restart otomatis, dan akun pelaksana |
| `[Install]` | `WantedBy` | Target yang menarik layanan ini saat di-enable, misalnya `multi-user.target` |

Perintah `systemctl daemon-reload` diperlukan agar systemd membaca ulang unit file yang baru atau berubah. Perintah `systemctl enable` membuat tautan simbolik pada direktori `.wants` milik target sehingga layanan ikut dijalankan saat boot, sedangkan `systemctl start` hanya menjalankannya pada sesi berjalan (`systemctl(1)`).

### 2.4 systemctl dan Journal

`systemctl` adalah antarmuka baris perintah ke systemd. Perintah yang dipakai dalam project ini adalah `start`, `stop`, `restart`, `status`, dan `is-enabled`. Keluaran status menampilkan keadaan *Loaded* (terbaca atau tidak, enabled atau disabled), keadaan *Active* (misalnya `active (running)` atau `inactive (dead)`), PID utama, jumlah tasks, memori, waktu CPU, cgroup, dan potongan log terbaru dari journal. Saat sebuah layanan dihentikan, systemd mengirim sinyal SIGTERM ke prosesnya dan baru mengirim SIGKILL jika proses tidak berhenti dalam batas waktu tertentu (`systemd.service(5)`).

### 2.5 Shell Script Bash

Bash adalah interpreter perintah yang juga dapat menjalankan script berisi perulangan, percabangan, dan pemanggilan program lain (GNU Bash Reference Manual). Berdasarkan perilaku yang teramati pada bukti uji, script dalam project ini bekerja sebagai loop tak berhingga: mencatat informasi sistem, membuat backup bila waktunya tiba, lalu tidur selama 60 detik dengan perintah `sleep`. Bukti uji memperlihatkan proses `sleep 60` sebagai turunan dari proses bash utama.

### 2.6 Backup dengan tar dan gzip

`tar` mengemas banyak file dan direktori menjadi satu arsip, dan opsi gzip memampatkannya menjadi berkas `.tar.gz`. Opsi umum yang relevan ialah membuat arsip (`c`), memampatkan (`z`), menamai berkas (`f`), melihat daftar isi (`t`), dan mengekstrak (`x`) (GNU tar Manual). Secara bawaan GNU tar menghapus tanda `/` di awal nama anggota arsip dan menampilkan pesan peringatan yang sesuai. Pesan ini muncul pada log project dan bukan merupakan kegagalan.

### 2.7 Kali Linux

Kali Linux adalah distribusi berbasis Debian yang banyak dipakai untuk keamanan informasi dan menggunakan systemd sebagai init system (Kali Linux Documentation). Karena dasarnya Debian, konsep unit file dan `systemctl` yang dipakai dalam project ini berlaku sama pada distribusi Linux lain berbasis systemd.

---

## BAB III
## ANALISIS DAN PERANCANGAN

### 3.1 Analisis Kebutuhan

Project System Daemon Linux membutuhkan sebuah layanan yang dapat berjalan di latar belakang untuk melakukan pemantauan sistem dan pencadangan data. Pengguna sasaran adalah administrator atau pengguna Kali Linux yang ingin kondisi sistemnya tercatat dan datanya tercadang secara rutin tanpa menjalankan perintah manual.

**Kebutuhan fungsional sistem:**

| Kode | Kebutuhan |
|------|-----------|
| F1 | Mencatat waktu eksekusi, uptime, dan penggunaan disk ke `logs/daemon.log` |
| F2 | Membuat arsip `tar.gz` dari `data/backup_source` ke folder `backup/` dengan nama berstempel waktu setiap 5 menit, dan menyimpan maksimal 7 arsip terbaru |
| F3 | Berjalan di latar belakang secara berulang dengan jeda 60 detik |
| F4 | Dapat dikendalikan dengan `systemctl` (`start`, `stop`, `restart`, `status`) |
| F5 | Berjalan otomatis saat sistem menyala (`enable`) |

**Kebutuhan non-fungsional sistem:**

| Kode | Kebutuhan |
|------|-----------|
| N1 | Konsumsi sumber daya rendah: CPU dan memori daemon tetap kecil selama berjalan terus-menerus |
| N2 | Keamanan: service berjalan dengan akun pengguna biasa (`User=eyjakurniawan`), bukan root |
| N3 | Keandalan: service dapat dijalankan ulang otomatis bila prosesnya gagal (`Restart=on-failure`, `RestartSec=5`) |

**Kebutuhan perangkat:**

| Komponen | Keterangan |
|----------|------------|
| Laptop | Perangkat untuk menjalankan Kali Linux |
| Processor | Intel Core i5 |
| RAM | 8 GB (Kali Linux berjalan sebagai dual boot) |
| Storage | Ruang untuk sistem, log, dan file backup (partisi root `/dev/nvme0n1p7`, 54 GB) |

### 3.2 Alur Kerja Sistem

systemd membaca `system-monitor.service`, lalu menjalankan `system_monitor.sh` melalui `ExecStart`. Setelah dimulai, script mencatat bahwa daemon berjalan. Setiap siklus script melakukan langkah berikut:

1. Mencatat pesan monitoring berjalan beserta tanggal dan waktunya.
2. Mencatat uptime sistem.
3. Mencatat penggunaan disk.
4. Memeriksa waktu backup terakhir. Bila belum pernah backup atau sudah 5 menit (300 detik), script membuat arsip `backup_YYYYMMDD_HHMMSS.tar.gz` di folder `backup/`.
5. Mencatat hasil backup ke log, lalu menghapus arsip terlama bila jumlah arsip melebihi 7.
6. Menunggu 60 detik (`sleep 60`), lalu kembali ke langkah 1.

### 3.3 Struktur Direktori

Direktori utama: `linux-daemon-project`. Direktori ini digunakan untuk menyimpan seluruh komponen yang dibutuhkan oleh program.

```text
linux-daemon-project/
├── script/
│   └── system_monitor.sh
├── data/
│   └── backup_source/
├── backup/
├── logs/
│   └── daemon.log
└── systemd/
    └── system-monitor.service
```

**Penjelasan struktur direktori:**

1. `linux-daemon-project/` merupakan direktori utama proyek.
2. `script/` digunakan untuk menyimpan program utama daemon.
3. `system_monitor.sh` merupakan script yang menjalankan tugas pemantauan sistem dan backup.
4. `data/` digunakan untuk menyimpan data yang akan dicadangkan.
5. `backup_source/` merupakan direktori sumber data backup.
6. `backup/` digunakan untuk menyimpan file hasil pencadangan.
7. `logs/` digunakan untuk menyimpan catatan aktivitas daemon.
8. `daemon.log` merupakan file yang mencatat hasil aktivitas program.
9. `systemd/` digunakan untuk menyimpan file konfigurasi service.
10. `system-monitor.service` merupakan file konfigurasi layanan systemd.

| Lokasi | Fungsi |
|--------|--------|
| `script/system_monitor.sh` | Script Bash monitoring dan backup |
| `data/backup_source/` | Data sumber backup (berisi `data1.txt` dan `data2.txt`) |
| `backup/` | Tempat arsip backup |
| `logs/daemon.log` | Log hasil monitoring dan backup |
| `systemd/system-monitor.service` | Unit file service |

### 3.4 Perancangan Alur Kerja Sistem

Sistem dirancang agar dapat menjalankan program daemon melalui pengelola layanan systemd.

Alur kerja sistem dimulai ketika pengguna memberikan perintah melalui terminal menggunakan `systemctl`. Perintah tersebut kemudian diteruskan kepada systemd untuk mengatur layanan sesuai konfigurasi yang telah dibuat.

Setelah layanan dijalankan, systemd akan menjalankan script `system_monitor.sh` sebagai proses di latar belakang. Script kemudian menjalankan fungsi pemantauan sistem dan pencadangan data. Informasi aktivitas dicatat ke dalam file log, sedangkan hasil pencadangan disimpan dalam direktori backup.

Secara umum, alur kerja sistem adalah sebagai berikut:

1. Pengguna menjalankan perintah `systemctl` melalui terminal.
2. Systemd menerima perintah untuk mengelola service.
3. Systemd membaca konfigurasi service.
4. Systemd menjalankan script daemon.
5. Script melakukan pemantauan sistem.
6. Script menjalankan proses pencadangan data.
7. Aktivitas program dicatat ke dalam file log.
8. File backup disimpan pada direktori backup.
9. Pengguna dapat memeriksa hasil pekerjaan melalui terminal.

### 3.5 Perancangan Fungsi Sistem

Sistem yang dibuat memiliki beberapa fungsi utama.

1. **Pemantauan Sistem:** Digunakan untuk memperoleh informasi mengenai waktu daemon berjalan, uptime sistem, dan penggunaan disk.
2. **Pencadangan Data:** Digunakan untuk membuat arsip backup dari direktori sumber yang telah disiapkan.
3. **Pencatatan Log:** Digunakan untuk menyimpan informasi aktivitas daemon dan hasil proses backup.
4. **Pengelolaan Service:** Digunakan untuk menjalankan, menghentikan, memulai ulang, dan memeriksa status layanan.
5. **Auto-Start:** Digunakan untuk mengaktifkan layanan agar dapat dijalankan secara otomatis ketika sistem Linux dinyalakan.

### 3.6 Rancangan Pengujian

| No | Kode | Pengujian | Kriteria berhasil |
|----|------|-----------|-------------------|
| 1 | U1 | Start service | Status `active (running)` |
| 2 | U2 | Log | `daemon.log` berisi hasil monitoring dan backup |
| 3 | U3 | File backup | Arsip terbentuk setiap 5 menit di folder `backup/` dan jumlahnya tidak melebihi 7 |
| 4 | U4 | Isi backup | Isi arsip dapat dibaca dengan `tar -tzf` |
| 5 | U5 | Stop service | Status `inactive (dead)` |
| 6 | U6 | Restart service | Service kembali `active (running)` |
| 7 | U7 | Enable | `is-enabled` menunjukkan `enabled` |
| 8 | U8 | Auto-start saat boot | Service `active (running)` setelah laptop dinyalakan |
| 9 | U9 | Penggunaan sumber daya | CPU dan memori daemon kecil dan stabil, jumlah task konsisten |
| 10 | U10 | Ekstraksi backup | Hasil ekstraksi arsip sama dengan data sumber |
| 11 | U11 | Batas CPU dan memori | Service tetap berjalan dengan batas `MemoryMax` dan `CPUQuota` |

---

## BAB IV
## IMPLEMENTASI

### 4.1 Lingkungan Implementasi

| Komponen | Keterangan |
|----------|------------|
| Sistem operasi | Kali Linux (dual boot) |
| Perangkat keras | Laptop Intel Core i5, RAM 8 GB |
| Pengguna dan host | `eyjakurniawan@kali` |
| Partisi root | `/dev/nvme0n1p7`, 54 GB |
| Zona waktu | WIB |
| Direktori proyek | `/home/eyjakurniawan/linux-daemon-project/` |

### 4.2 Script Monitoring dan Backup

Script `script/system_monitor.sh` dijalankan oleh `/bin/bash` dan berulang dengan jeda `sleep 60`. Backup arsip dibuat setiap 5 menit. Pada siklus yang disertai backup, script menulis ke `logs/daemon.log` dengan format berikut (contoh log dari sesi 1, versi script awal):

```text
Daemon berjalan : Sat Nov 21 02:59:06 PM WIB 2026
Uptime : up 1 hour, 32 minutes
Penggunaan disk:
Filesystem      Size  Used Avail Use% Mounted on
/dev/nvme0n1p7   54G   46G  5.6G  90% /
tar: Removing leading `/' from member names
Backup berhasil dibuat: /home/eyjakurniawan/linux-daemon-project/backup/backup_20261121_145906.tar.gz
Daemon selesai menjalankan tugas.
```

| Perilaku teramati | Bukti |
|-------------------|-------|
| Mencatat waktu mulai siklus | Baris `Daemon berjalan : Sat Nov 21 02:59:06 PM WIB 2026` |
| Mencatat uptime | Baris `Uptime : up 1 hour, 32 minutes` |
| Mencatat penggunaan disk | Tabel `df`: `/dev/nvme0n1p7`, 54G, 46G terpakai, 5.6G tersedia, 90% |
| Membuat arsip backup dan melaporkannya | Baris `Backup berhasil dibuat` dengan nama `backup_20261121_145906.tar.gz` |
| Menandai akhir siklus | Baris `Daemon selesai menjalankan tugas` |
| Tidur antarsiklus | Proses anak `sleep 60` pada cgroup service |
| Berjalan terus sebagai satu proses utama | Main PID tetap sama selama service aktif (70064 pada uji start sampai stop) |

Kode lengkap script final ada di [Lampiran B](#lampiran-b-kode-script).

### 4.3 Unit File systemd

Service bernama `system-monitor` dengan deskripsi *System Monitor and Automatic Backup Daemon*. Unit file terpasang di `/etc/systemd/system/system-monitor.service` dan menjalankan `/bin/bash /home/eyjakurniawan/linux-daemon-project/script/system_monitor.sh` melalui `ExecStart`. Sumber unit file disimpan pada folder `systemd/` di struktur proyek.

| Atribut | Nilai |
|---------|-------|
| Lokasi unit aktif | `/etc/systemd/system/system-monitor.service` |
| Description | System Monitor and Automatic Backup Daemon |
| ExecStart | `/home/eyjakurniawan/linux-daemon-project/script/system_monitor.sh` |
| Status Loaded | loaded, enabled; vendor preset: disabled |
| Cgroup | `/system.slice/system-monitor.service` |

### 4.4 Aktivasi Service

Unit file harus berada di `/etc/systemd/system`, kemudian systemd diminta membaca ulang konfigurasi, dan service dijalankan serta di-enable.

| Tujuan | Perintah |
|--------|----------|
| Salin unit file | `sudo cp ~/linux-daemon-project/systemd/system-monitor.service /etc/systemd/system/` |
| Baca ulang konfigurasi | `sudo systemctl daemon-reload` |
| Enable (auto-start) | `sudo systemctl enable system-monitor` |
| Start | `sudo systemctl start system-monitor` |
| Status | `sudo systemctl status system-monitor` |
| Stop | `sudo systemctl stop system-monitor` |
| Restart | `sudo systemctl restart system-monitor` |
| Cek auto-start | `sudo systemctl is-enabled system-monitor` |
| Lihat log | `cat ~/linux-daemon-project/logs/daemon.log` |
| Lihat daftar backup | `ls -lh ~/linux-daemon-project/backup/` |
| Lihat isi backup | `tar -tzf ~/linux-daemon-project/backup/backup_20261121_145106.tar.gz` |

### 4.5 Repositori GitHub

- GitHub: <https://github.com/Eyjakurniawan/PJBL-SISTEM-OPERASI.git>

---

## BAB V
## PENGUJIAN DAN ANALISIS

### 5.1 Lingkungan dan Skenario Uji

Pengujian dilakukan dalam tiga sesi. Sesi 1 pada Sabtu, 21 November 2026 menggunakan versi awal script dengan interval 1 menit. Sesi 2 (pengujian ulang) pada Kamis, 3 Desember 2026 setelah script disesuaikan dengan rancangan. Sesi 3 pada Senin, 7 Desember 2026 direkam dalam video demonstrasi (tautan pada Lampiran F). Tangkapan layar tiap pengujian ada di Lampiran C.

| Sesi | Waktu (WIB) | Kejadian | Uji |
|------|-------------|----------|-----|
| 1 | 14:51:05 | Service dijalankan (`systemctl start`) | U1 |
| 1 | sekitar 14:57 | Status diperiksa, service sudah aktif sekitar 6 menit | U1 |
| 1 | 14:59:06 | Siklus yang tercatat pada `daemon.log` | U2 |
| 1 | 15:05:08 | Service dihentikan (`systemctl stop`) | U5 |
| 1 | 15:17:00 | Service dijalankan ulang (`systemctl restart`) | U6 |
| 1 | 15:20:39 | Service aktif otomatis setelah laptop dinyalakan ulang | U7, U8 |
| 2 | 10:50:32 | Arsip backup pertama pada sesi pengujian ulang | U3 |
| 2 | 10:51:13 sampai 11:16:14 | Arsip backup berikutnya dibuat setiap 5 menit | U3 |
| 3 | 21:35:13 | Service dijalankan, lalu status diperiksa | U1 |
| 3 | sekitar 21:35 | Isi `daemon.log` dibaca (entri 21:11:18 sampai 21:19:18 terlihat pada video) | U2 |
| 3 | sekitar 21:36 | Daftar backup ditampilkan: 7 arsip | U3 |

Setiap hasil dibandingkan dengan kriteria lulus pada rencana pengujian (bagian 3.6).

### 5.2 Uji Start dan Status (U1)

Setelah `sudo systemctl start system-monitor`, perintah status menunjukkan data berikut (sesi 1, Lampiran C1).

| Atribut | Nilai |
|---------|-------|
| Unit | `system-monitor.service`, System Monitor and Automatic Backup Daemon |
| Loaded | loaded; enabled; preset: disabled |
| Active | active (running) sejak Sat 2026-11-21 14:51:05 WIB, 6 menit lalu |
| Invocation | `83cdfd9c752c44d3bdf98e266f55a96c` |
| Main PID | 70064 (system_monitor.sh) |
| Tasks | 2 (limit: 9120) |
| Memori | 1,2 MB (puncak 3,4 MB) |
| CPU | 195 ms |
| Proses dalam cgroup | 70064 `/bin/bash .../script/system_monitor.sh` dan 73566 `sleep 60` |
| Log journal | Started system-monitor.service - System Monitor and Automatic Backup Daemon |

**Analisis:** kedua task adalah proses bash utama dan satu proses `sleep 60`, sesuai rancangan loop pada bagian 3.2. Memori puncak (3,4 MB) lebih besar daripada memori saat diamati (1,2 MB). Hal ini wajar bila tambahan memori dipakai sesaat ketika script memanggil program lain seperti `tar` saat membuat backup; penyebab pastinya tidak diukur.

Pada sesi 3 (video demonstrasi, Lampiran C9), status yang sama diperoleh 8 detik setelah start:

| Atribut | Nilai |
|---------|-------|
| Loaded | loaded; enabled; preset: disabled |
| Active | active (running) sejak Mon 2026-12-07 21:35:13 WIB, 8 detik lalu |
| Invocation | `191bd352c83e4a6f93d0aef29d248f45` |
| Main PID | 47989 (system_monitor.) |
| Tasks | 2 (limit: 9120) |
| Memori | 1,4 MB (puncak 4,7 MB) |
| CPU | 33 ms |
| Proses dalam cgroup | 47989 `/bin/bash .../script/system_monitor.sh` dan 48013 `sleep 60` |

**Hasil U1:** lulus pada kedua sesi (kriteria U1 terpenuhi).

### 5.3 Uji Log dan Ketepatan Tugas Backup (U2, U3)

#### Sesi 1: 21 November 2026

Isi `logs/daemon.log` yang diperhatikan pada bukti (Lampiran C2):

- Daemon berjalan: Sat Nov 21 02:59:06 PM WIB 2026
- Uptime: up 1 hour, 32 minutes
- Penggunaan disk: `/dev/nvme0n1p7`, ukuran 54G, terpakai 46G, tersedia 5.6G, 90%, dipasang di `/`
- Peringatan tar: `Removing leading '/' from member names`
- Backup berhasil dibuat: `/home/eyjakurniawan/linux-daemon-project/backup/backup_20261121_145906.tar.gz`
- Daemon selesai menjalankan tugas.

**Analisis:**

- **Keterbatasan bukti:** isi `daemon.log` pada sesi ini hanya menampilkan satu siklus (pukul 14:59:06 WIB), sedangkan service dihentikan pukul 15:05 WIB.

#### Sesi 2: Pengujian Ulang, 3 Desember 2026

Setelah script disesuaikan (backup 5 menit, retensi 7 arsip), perintah `ls -lh ~/linux-daemon-project/backup/` menampilkan 7 arsip berikut (Lampiran C3).

| Berkas | Waktu (WIB) |
|--------|-------------|
| `backup_20261203_105032.tar.gz` | 10:50 |
| `backup_20261203_105113.tar.gz` | 10:51 |
| `backup_20261203_105613.tar.gz` | 10:56 |
| `backup_20261203_110113.tar.gz` | 11:01 |
| `backup_20261203_110613.tar.gz` | 11:06 |
| `backup_20261203_111113.tar.gz` | 11:11 |
| `backup_20261203_111614.tar.gz` | 11:16 |

Seluruhnya berukuran 242 byte, berizin `-rw-r--r--`, dimiliki pengguna `eyjakurniawan`, dengan total 28K.

**Analisis:**

- **Interval:** arsip dari 10:51:13 sampai 11:16:14 dibuat dengan selang 5 menit. Pergeseran hanya satu detik pada arsip terakhir (11:16:14), sehingga interval sesuai rancangan.
- **Retensi:** jumlah arsip tepat 7, sesuai batas maksimal pada rancangan. Pemangkasan arsip lama belum teramati langsung pada sesi ini karena arsip kedelapan belum terbentuk saat bukti diambil.
- **Ukuran:** setiap arsip berukuran 242 byte. Total 28K sesuai alokasi blok sekitar 4 KB per berkas (7 x 4K).
- **Arsip 10:50:32:** arsip ini berada di luar pola 5 menit karena dibuat 41 detik sebelum arsip 10:51:13, kemungkinan akibat start awal atau uji coba script.

#### Sesi 3: Video Demonstrasi, 7 Desember 2026

Pada video, `daemon.log` dibaca dengan `cat ~/linux-daemon-project/logs/daemon.log`. Cuplikan yang terlihat memuat siklus berurutan dari `[2026-12-07 21:11:18]` sampai `[2026-12-07 21:19:18]`. Setiap siklus berisi tiga baris (*Monitoring sistem berjalan*, *Uptime*, *Penggunaan disk*) dan keluaran `df` yang menunjukkan `/dev/nvme0n1p7`, 54G, 46G terpakai, 5.3G tersedia, 90%. Uptime naik dari 43 menit sampai 50 menit. Kemudian `ls -lh ~/linux-daemon-project/backup/` menampilkan 7 arsip (Lampiran C10):

| Berkas | Waktu berkas |
|--------|--------------|
| `backup_20261203_125117.tar.gz` | 3 Des 12:51 |
| `backup_20261203_125617.tar.gz` | 3 Des 12:56 |
| `backup_20261203_130117.tar.gz` | 3 Des 13:01 |
| `backup_20261203_130617.tar.gz` | 3 Des 13:06 |
| `backup_20261203_131117.tar.gz` | 3 Des 13:11 |
| `backup_20261207_213513.tar.gz` | 7 Des 21:35 |
| `backup_20261208_032916.tar.gz` | 8 Des 2026 (lihat bagian 5.10) |

Seluruhnya berukuran 242 byte dan berizin `-rw-r--r--`, dengan total 28K.

**Analisis:**

- **Log:** pada cuplikan 21:11:18 sampai 21:19:18, entri tercatat dengan selang 60 detik. Pada log lengkap, stempel sempat bergeser satu detik (21:08:17 ke 21:09:18), setiap baris berstempel waktu, dan log menyimpan riwayat karena ditulis dengan operator tambah (`>>`). Ini memperbaiki temuan sesi 1 yang hanya menampilkan satu siklus. Pada log lengkap di video terlihat jeda dari 21:32:18 ke 21:35:13 sebelum service dijalankan pukul 21:35:13 (baris *Daemon System Monitor dimulai*); penyebab jeda tidak diamati.
- **Interval:** lima arsip 3 Desember dibuat tepat 5 menit sekali (12:51:17, 12:56:17, 13:01:17, 13:06:17, 13:11:17).
- **Retensi:** jumlah arsip tetap 7. Arsip sesi 2 (10:50 sampai 11:16) sudah tidak ada pada daftar dan arsip tertua sekarang 12:51:17. Hal ini sesuai dengan pemangkasan arsip lama oleh retensi, sehingga hal yang belum teramati pada sesi 2 kini terbukti. Bukti langsung terlihat pada log video: entri 21:35:13 mencatat *Backup berhasil: backup_20261207_213513.tar.gz*, disusul *Backup lama dihapus: backup_20261203_124616.tar.gz*.
- **Backup saat start:** arsip `backup_20261207_213513` bernama sama dengan waktu start service (21:35:13). Hal ini sesuai perilaku script yang langsung membuat backup pada siklus pertama (`last_backup=0`).
- **Disk:** pada entri 21:35:13, keluaran `df` menunjukkan 46G menjadi 47G terpakai, 4.4G tersedia, dan 92%, naik dari 90% pada entri sebelumnya. Entri `df` tersebut tercatat sebelum baris backup; penyebab kenaikan tidak diukur.
- **Ukuran:** 242 byte per arsip, sama dengan sesi 2.

**Hasil:** U2 lulus. U3 lulus pada sesi 2 dan sesi 3. Sesi 2 menunjukkan interval 5 menit dan 7 arsip sesuai rancangan, dan sesi 3 memperlihatkan retensi bekerja.

### 5.4 Uji Isi Backup (U4)

Perintah `tar -tzf ~/linux-daemon-project/backup/backup_20261121_145106.tar.gz` menampilkan tiga entri (Lampiran C4):

```text
home/eyjakurniawan/linux-daemon-project/data/backup_source/
home/eyjakurniawan/linux-daemon-project/data/backup_source/data2.txt
home/eyjakurniawan/linux-daemon-project/data/backup_source/data1.txt
```

**Analisis:** arsip memuat direktori sumber beserta berkas `data1.txt` dan `data2.txt` sesuai sasaran pencadangan. Tanda `/` di awal path otomatis dihapus oleh `tar` sebagai mekanisme keamanan, sementara struktur direktori lengkap dari `home/` tetap dipertahankan. Urutan `data2.txt` sebelum `data1.txt` mengikuti indeks filesystem dan tidak memengaruhi keutuhan arsip. Daftar isi terbaca hingga akhir tanpa pesan galat sehingga kompresi `.tar.gz` dipastikan valid. Uji ini memakai arsip sesi 1 (script awal); uji ekstraksi dan perbandingan isi berkas secara langsung (U10) serta pembacaan isi arsip dari script final belum dilakukan.

**Hasil U4:** lulus.

### 5.5 Uji Stop (U5)

Setelah `sudo systemctl stop system-monitor`, status menunjukkan (Lampiran C5):

| Atribut | Nilai |
|---------|-------|
| Active | inactive (dead) sejak Sat 2026-11-21 15:05:08 WIB, 18 detik lalu |
| Loaded | loaded; enabled; preset: disabled |
| Duration | 14 menit 2,173 detik |
| Process / Main PID | 70064, ExecStart ... `system_monitor.sh` (code=killed, signal=TERM) |
| Memori puncak | 3,7 MB |
| CPU | 394 ms |
| Log journal | Started 14:51:05; Stopping 15:05:08; system-monitor.service: Deactivated successfully; Stopped |

**Analisis:** durasi aktif selama 14 menit 2,173 detik sesuai dengan selisih waktu antara start (14:51:05) dan stop (15:05:08), dengan PID yang dihentikan sama (70064). Status `code=killed, signal=TERM` menunjukkan bahwa systemd menghentikan proses menggunakan sinyal standar SIGTERM dan mencatat penghentian bersih (*Deactivated successfully*). Karena script belum dilengkapi penanganan sinyal (`trap`), proses pengarsipan berpotensi terpotong apabila perintah stop dijalankan tepat saat kompresi berlangsung. Status *Loaded* tetap `enabled` sehingga pengaturan auto-start saat boot tetap berlaku.

**Hasil U5:** lulus.

### 5.6 Uji Restart (U6)

Setelah `sudo systemctl restart system-monitor`, status menunjukkan `active (running)` sejak Sat 2026-11-21 15:17:00 WIB (9 detik lalu), Invocation `7b9a43de23fd4ecaa54365f2e5af8e21`, Main PID 87009, Tasks 2 (limit 9120), memori 832 KB (puncak 3 MB), CPU 26 ms, dan proses anak `sleep 60` dengan PID 87021 (Lampiran C6).

**Analisis:** perubahan Main PID dari 70064 menjadi 87009 dan pergantian invocation ID membuktikan bahwa service membentuk instans proses yang baru. Namun, restart dijalankan saat service berstatus `inactive` (setelah dihentikan pukul 15:05:08), sehingga perilakunya menyerupai start. Restart dari kondisi `active` dan pemulihan otomatis saat proses berhenti mendadak (`Restart=on-failure`) belum diuji.

**Hasil U6:** lulus dengan catatan pengujian lanjutan.

### 5.7 Uji Enable dan Auto-Start Saat Boot (U7, U8)

Perintah `sudo systemctl is-enabled system-monitor` mengembalikan `enabled` (Lampiran C7). Setelah laptop Linux dinyalakan ulang, perintah status (hanya status, tanpa start manual) menunjukkan `active (running)` sejak Sat 2026-11-21 15:20:39 WIB (39 detik lalu), Invocation `9438d208bf394bcfbc20d4718ab281b5`, Main PID 725, Tasks 2 (limit 9120), memori 4 MB (puncak 6,6 MB), CPU 18 ms, dengan proses anak `sleep 60` (PID 754). Log journal mencatat *Started system-monitor.service* pada 15:20:39 (Lampiran C8).

**Analisis:** service berjalan otomatis segera setelah boot tanpa intervensi pengguna, sehingga konfigurasi `enable` terbukti bekerja. PID yang kecil (725) menunjukkan bahwa proses dimulai pada tahap awal inisialisasi sistem. Memori puncak saat boot (6,6 MB) sedikit lebih tinggi daripada sesi biasa, kemungkinan karena bertepatan dengan beban awal sistem operasi. Durasi startup layanan belum diukur secara rinci dengan `systemd-analyze`.

**Hasil U7 dan U8:** lulus.

### 5.8 Analisis Sumber Daya (U9)

Data resource berikut dibaca dari lima keluaran status. Rata-rata CPU dihitung sebagai waktu CPU dibagi lama aktif; untuk uji start sesi 1, lama aktif dibulatkan ke 6 menit sehingga nilainya perkiraan.

| Kondisi | Lama aktif saat diamati | Memori (puncak) | Waktu CPU | Rata-rata CPU | Main PID |
|---------|-------------------------|-----------------|-----------|---------------|----------|
| Setelah start (sesi 1) | sekitar 6 menit | 1,2 MB (3,4 MB) | 195 ms | sekitar 0,05% | 70064 |
| Saat stop (sesi 1) | 14 menit 2,173 detik | puncak 3,7 MB | 394 ms | sekitar 0,05% | 70064 |
| Setelah restart (sesi 1) | 9 detik | 832 KB (3 MB) | 26 ms | sekitar 0,3% | 87009 |
| Setelah boot (sesi 1) | 39 detik | 4 MB (6,6 MB) | 18 ms | sekitar 0,05% | 725 |
| Setelah start (sesi 3) | 8 detik | 1,4 MB (4,7 MB) | 33 ms | sekitar 0,4% | 47989 |

**Analisis:** pada kondisi operasional normal, daemon menggunakan CPU rata-rata sekitar 0,05% dan memori di bawah 7 MB, dengan jumlah task yang selalu konsisten (2 proses: bash dan sleep). Angka 0,3% dan 0,4% setelah restart dan start sesi 3 muncul karena jendela pengamatan yang sangat singkat (8 sampai 9 detik) sehingga masih didominasi inisialisasi awal dan siklus backup pertama. Dengan demikian, kebutuhan non-fungsional N1 (konsumsi sumber daya rendah) terpenuhi, meskipun data ini masih berupa cuplikan sesaat dan belum ada pengujian pembatasan sumber daya (`MemoryMax` dan `CPUQuota`).

**Hasil U9:** lulus.

### 5.9 Evaluasi terhadap Spesifikasi Minimum Panduan

| Butir pada panduan | Bukti | Status | Catatan |
|--------------------|-------|--------|---------|
| Script | `system_monitor.sh` dijalankan service (PID 70064 dan 47989) | Terpenuhi | Berjalan sesuai alur loop |
| Unit file systemd | `system-monitor.service` ter-load dari `/etc/systemd/system` | Terpenuhi | Terdaftar dan terbaca oleh systemd |
| Status service | Keluaran `systemctl status` (bagian 5.2 sampai 5.7) | Terpenuhi | Menampilkan status, PID, memori, dan CPU |
| Log | `daemon.log` dan journal | Terpenuhi | Sesi 3 menunjukkan entri berstempel waktu per 60 detik |
| Start, stop, restart | Bagian 5.2, 5.5, 5.6 | Terpenuhi | Restart dilakukan dari kondisi inactive |
| Bukti auto-start | `is-enabled` dan status setelah boot | Terpenuhi | Status enabled dan aktif otomatis |
| Uji auto-start | Bagian 5.7 | Terpenuhi | Waktu startup belum diukur secara spesifik |
| Uji restart | Bagian 5.6 | Terpenuhi sebagian | Restart otomatis saat proses mati belum diuji |
| Uji log | Bagian 5.3 | Terpenuhi | Log script final bersifat menambah (`>>`) |
| Ketepatan tugas | Sesi 2 dan 3: 7 arsip, interval 5 menit | Terpenuhi | Interval dan jumlah arsip sesuai rancangan setelah script disesuaikan |
| Resource | Memori, CPU, tasks pada status | Terpenuhi sebagian | Cuplikan, bukan pemantauan berkelanjutan |
| Integritas dan pemulihan backup | `tar -tzf` terbaca; isi `data1.txt` dan `data2.txt` | Terpenuhi sebagian | Ekstrak dan perbandingan dengan sumber belum dilakukan |
| Batas CPU/memori (jika berlaku) | Tidak ada | Belum terbukti | Uji pengayaan |

Secara keseluruhan, 9 dari 13 butir evaluasi terpenuhi sepenuhnya, 3 butir terpenuhi sebagian, dan 1 butir belum diuji. Seluruh fungsi inti daemon terbukti berjalan dengan baik, sedangkan kekurangan terletak pada kedalaman skenario uji lanjutan.

### 5.10 Troubleshooting dan Temuan

Selama pengujian berlangsung tidak ditemukan galat fatal yang menghentikan layanan. Temuan teknis dari hasil pengamatan dan penanganannya dirangkum berikut.

| Temuan | Penyebab | Penanganan atau saran |
|--------|----------|-----------------------|
| Pesan `tar: Removing leading '/' from member names` (sesi 1) | `tar` menghapus `/` pada path absolut; bukan galat | Script final memakai `tar -C` dengan path relatif sehingga pesan ini tidak diharapkan muncul lagi (belum diverifikasi pada log) |
| Disk root terpakai 90% | Partisi hampir penuh; tersedia 5,6 GB (21 November) dan 5,3 GB (7 Desember) | Pastikan retensi 7 arsip tetap berjalan, simpan backup pada partisi atau media lain, dan bersihkan disk |
| `daemon.log` hanya menampilkan satu siklus (sesi 1) | Penulisan log memakai operator timpa (`>`) pada setiap iterasi | Script final memakai `>>` dengan stempel waktu; sesi 3 menampilkan entri berurutan |
| Status `code=killed, signal=TERM` saat stop | Script tidak menangkap sinyal SIGTERM sehingga langsung dihentikan oleh systemd | Tambahkan `trap` SIGTERM agar siklus berjalan selesai dan log penghentian tertulis |
| Teks *Pengunaan disk* pada log (sesi 1) | Salah ketik pada script awal | Diperbaiki menjadi *Penggunaan disk* pada script final |
| Arsip `backup_20261208_032916` bertanda 8 Desember 2026, padahal jam sistem saat video sekitar 21:36 pada 7 Desember 2026 | Cap waktu arsip lebih maju daripada jam sistem. Penyebab belum diselidiki; kemungkinan selisih jam sistem pada dual boot | Periksa jam sistem dengan `timedatectl` dan sinkronkan; atur RTC pada dual boot dengan `timedatectl set-local-rtc` |

### 5.11 Kesesuaian dengan Rancangan Project

Dokumen Rancangan Project Kelompok 8 menetapkan fitur dan delapan indikator keberhasilan. Tabel berikut membandingkan rancangan tersebut dengan bukti uji.

| Fitur pada rancangan | Bukti uji | Kesesuaian |
|----------------------|-----------|------------|
| Monitoring setiap 60 detik | Proses `sleep 60` pada cgroup service; entri log sesi 3 (21:11:18 sampai 21:19:18) bersela sekitar 60 detik | Sesuai |
| Backup setiap 5 menit | Sesi 2: selang 5 menit (10:51:13 sampai 11:16:14). Sesi 3: selang 5 menit (12:51:17 sampai 13:11:17) | Sesuai |
| Retensi maksimal 7 backup terakhir | Sesi 2: 7 arsip. Sesi 3: 7 arsip dan arsip sesi 2 sudah tidak ada | Sesuai |
| Monitoring uptime dan disk, log, arsip `.tar.gz`, systemd, auto-start | Bagian 5.2 sampai 5.7 | Sesuai |

| No | Indikator keberhasilan (ringkas) | Status | Dasar |
|----|----------------------------------|--------|-------|
| 1 | Daemon berjalan di background dan status aktif | Sukses | Bagian 5.2 |
| 2 | Monitoring uptime dan disk berkala | Sukses | Bagian 5.3; entri log per 60 detik pada sesi 3 |
| 3 | Aktivitas tercatat di log | Sukses | Bagian 5.3 |
| 4 | Backup berformat `.tar.gz` | Sukses | Bagian 5.3 |
| 5 | Arsip dapat diperiksa dengan `tar` | Sukses | Bagian 5.4 |
| 6 | Jumlah backup tidak melebihi batas retensi | Sukses setelah script disesuaikan | Sesi 2 dan 3: 7 arsip |
| 7 | Service dapat start, stop, restart, dan dicek statusnya | Sukses | Bagian 5.2, 5.5, 5.6 |
| 8 | Service berjalan otomatis setelah boot | Sukses | Bagian 5.7 |

Pada sesi 2 dan sesi 3 (script disesuaikan dengan rancangan: backup setiap 5 menit dengan retensi 7 arsip), indikator 6 tercapai sehingga kedelapan indikator terpenuhi. Pengujian stop, restart, dan auto-start pada sesi 1 memakai script awal dan belum diulang dengan script final.

---

## BAB VI
## KESIMPULAN DAN SARAN

### 6.1 Kesimpulan

1. **Perancangan** (rumusan masalah 1, CPMK061 dan Sub-CPMK0618). Solusi berupa satu daemon Bash yang dikelola unit file systemd, dengan lima folder kerja, lima kebutuhan fungsional, dan tiga kebutuhan non-fungsional. Rancangan memuat pemilihan teknologi, pertimbangan sumber daya dan keamanan, serta sebelas skenario uji.
2. **Penerapan** (rumusan masalah 2, CPMK062 dan Sub-CPMK0622). Service `system-monitor` terpasang di `/etc/systemd/system`, dapat dijalankan, dihentikan, dan di-restart dengan `systemctl`, berstatus `enabled`, dan aktif otomatis setelah laptop dinyalakan ulang (PID 725 pada 15:20:39 WIB).
3. **Pembuktian** (rumusan masalah 3 dan 4). Service berstatus `active (running)` dengan PID utama 70064 pada sesi 1. Pada sesi itu, arsip backup memuat `backup_source` beserta `data1.txt` dan `data2.txt`. Setelah script disesuaikan, pengujian ulang pada 3 Desember 2026 menunjukkan 7 arsip dengan selang 5 menit, dan video demonstrasi 7 Desember 2026 menunjukkan jumlah arsip tetap 7 dengan arsip lama sudah terpangkas. Memori berkisar 0,8 sampai 4 MB (puncak tertinggi 6,6 MB) dengan CPU rata-rata sekitar 0,05% pada kondisi stabil. Perintah stop berjalan bersih (`inactive (dead)`, *Deactivated successfully*).
4. **Evaluasi.** Dari 13 butir panduan, 9 terpenuhi, 3 terpenuhi sebagian (uji restart, resource, dan integritas/pemulihan backup), dan 1 belum terbukti (batas CPU/memori). Seluruh delapan indikator keberhasilan tercapai setelah script disesuaikan dengan Rancangan Project (backup 5 menit, retensi maksimal 7 arsip).

### 6.2 Saran

- **Ulangi uji dengan script final.** Uji stop, restart, auto-start saat boot, dan `tar -tzf` pada sesi 1 memakai script awal. Ulangi dengan script final agar seluruh bukti berasal dari versi yang sama.
- **Lengkapi pengujian.** Lakukan pemulihan backup (ekstrak lalu bandingkan dengan sumber), pengukuran waktu startup dengan `systemd-analyze`, restart dari kondisi aktif, uji `Restart=on-failure` dengan mematikan proses secara paksa, dan pengujian batas CPU dan memori (`MemoryMax` dan `CPUQuota`).
- **Perbaiki script.** Tambahkan `trap` SIGTERM agar proses pengarsipan tidak terpotong saat service dihentikan.
- **Periksa jam sistem.** Sinkronkan jam sistem pada dual boot agar cap waktu arsip dan log konsisten (lihat bagian 5.10).
- **Amankan backup.** Simpan backup pada partisi atau media yang berbeda dari sumber data karena partisi root sudah terpakai 90%, dan batasi izin berkas backup bila isinya sensitif.
- **Pengembangan lanjutan.** Pertimbangkan systemd timer sebagai pengganti loop `sleep` untuk penjadwalan, serta verifikasi otomatis arsip setelah dibuat (misalnya dengan `tar -tzf` atau checksum).

---

## DAFTAR PUSTAKA

- Silberschatz, A., Galvin, P. B., & Gagne, G. (2018). *Operating System Concepts* (10th ed.). Wiley.
- Kerrisk, M. (2010). *The Linux Programming Interface*. No Starch Press.
- systemd Project. *systemd - System and Service Manager*. <https://www.freedesktop.org/software/systemd/man/latest/systemd.html>
- systemd Project. *systemd.unit* dan *systemd.service*. <https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html>
- systemd Project. *systemctl*. <https://www.freedesktop.org/software/systemd/man/latest/systemctl.html>
- Free Software Foundation. *GNU Bash Reference Manual*. <https://www.gnu.org/software/bash/manual/bash.html>
- Free Software Foundation. *GNU tar Manual*. <https://www.gnu.org/software/tar/manual/tar.html>
- systemd Project. *systemd.resource-control*. <https://www.freedesktop.org/software/systemd/man/latest/systemd.resource-control.html>

---

## LAMPIRAN

### Lampiran A. Konfigurasi Unit File

Berkas `/etc/systemd/system/system-monitor.service`:

```ini
[Unit]
Description=System Monitor and Automatic Backup Daemon
After=network.target

[Service]
Type=simple
User=eyjakurniawan
ExecStart=/home/eyjakurniawan/linux-daemon-project/script/system_monitor.sh
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### Lampiran B. Kode Script

Berkas `script/system_monitor.sh`:

```bash
#!/bin/bash

BASE_DIR="$HOME/linux-daemon-project"

SOURCE="$BASE_DIR/data/backup_source"
BACKUP="$BASE_DIR/backup"
LOG="$BASE_DIR/logs/daemon.log"

MONITOR_INTERVAL=60
BACKUP_INTERVAL=300
MAX_BACKUPS=7

mkdir -p "$BACKUP" "$(dirname "$LOG")"

log_message() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" >> "$LOG"
}

create_backup() {
    BACKUP_FILE="$BACKUP/backup_$(date '+%Y%m%d_%H%M%S').tar.gz"

    if tar -czf "$BACKUP_FILE" -C "$BASE_DIR/data" backup_source 2>> "$LOG"; then
        log_message "Backup berhasil: $(basename "$BACKUP_FILE")"
    else
        log_message "ERROR: Backup gagal"
        rm -f "$BACKUP_FILE"
        return 1
    fi

    # Menyimpan maksimal 7 backup terbaru
    backups=( "$BACKUP"/backup_*.tar.gz )

    if [ -e "${backups[0]}" ]; then
        if [ "${#backups[@]}" -gt "$MAX_BACKUPS" ]; then
            ls -1t "$BACKUP"/backup_*.tar.gz | tail -n +8 | while read -r old_backup; do
                rm -f "$old_backup"
                log_message "Backup lama dihapus: $(basename "$old_backup")"
            done
        fi
    fi
}

log_message "Daemon System Monitor dimulai"

last_backup=0

while true
do
    log_message "Monitoring sistem berjalan"
    log_message "Uptime: $(uptime -p)"

    log_message "Penggunaan disk:"
    df -h / >> "$LOG"

    current_time=$(date +%s)

    if [ "$last_backup" -eq 0 ] || \
       [ $((current_time - last_backup)) -ge "$BACKUP_INTERVAL" ]; then

        create_backup
        last_backup=$(date +%s)
    fi

    sleep "$MONITOR_INTERVAL"
done
```

### Lampiran C. Tangkapan Layar Pengujian

| No | Pengujian | Perintah |
|----|-----------|----------|
| C1 | Start service | `sudo systemctl start system-monitor` dan status |
| C2 | Log | `cat ~/linux-daemon-project/logs/daemon.log` |
| C3 | File backup | `ls -lh ~/linux-daemon-project/backup/` |
| C4 | Isi backup | `tar -tzf ...backup_20261121_145106.tar.gz` |
| C5 | Stop service | `sudo systemctl stop system-monitor` dan status |
| C6 | Restart service | `sudo systemctl restart system-monitor` dan status |
| C7 | Enable | `sudo systemctl is-enabled system-monitor` |
| C8 | Auto-start saat boot | `sudo systemctl status system-monitor` setelah laptop dinyalakan |

<!-- Simpan screenshot di folder images/ dengan nama sesuai di bawah -->

**C1. Start Service**

<img width="903" height="367" alt="WhatsApp Image 2026-11-22 at 00 16 32" src="https://github.com/user-attachments/assets/e3ef6747-755e-4882-8401-5633fba3d7b0" />


**C2. Log**

<img width="842" height="254" alt="WhatsApp Image 2026-11-22 at 00 16 58" src="https://github.com/user-attachments/assets/78586f8f-aee0-432b-8f78-fbeeff562912" />


**C3. File Backup**

<img width="732" height="301" alt="WhatsApp Image 2026-11-22 at 00 17 16" src="https://github.com/user-attachments/assets/1543180b-5ea4-4a51-9007-b4a6ed653a41" />


**C4. Isi Backup**

<img width="598" height="221" alt="WhatsApp Image 2026-11-22 at 00 17 30" src="https://github.com/user-attachments/assets/b126f53c-5c97-45d6-a99f-7132855ca270" />


**C5. Stop Service**

<img width="1010" height="323" alt="WhatsApp Image 2026-11-22 at 00 18 23" src="https://github.com/user-attachments/assets/9a6bf7d9-1520-469f-a2d2-c3d29311499b" />


**C6. Restart Service**

<img width="890" height="308" alt="WhatsApp Image 2026-11-22 at 00 19 33" src="https://github.com/user-attachments/assets/7e29a1e2-1e6b-473f-9908-f258f6ad0ff5" />


**C7. Enable**

<img width="408" height="221" alt="WhatsApp Image 2026-11-22 at 00 20 19" src="https://github.com/user-attachments/assets/c0a0abc4-77cf-4b40-81ad-b591fc94842f" />


**C8. Auto-start saat boot**

<img width="886" height="393" alt="image" src="https://github.com/user-attachments/assets/1cc16fc0-11ea-402c-997e-13bccebebd4e" />


### Lampiran D. Log Hasil Pengujian

Isi `daemon.log` saat dibaca (pengujian 2):

```text
Daemon berjalan : Sat Nov 21 02:59:06 PM WIB 2026
Uptime : up 1 hour, 32 minutes
Penggunaan disk:
Filesystem      Size  Used Avail Use% Mounted on
/dev/nvme0n1p7   54G   46G  5.6G  90% /
tar: Removing leading `/' from member names
Backup berhasil dibuat: /home/eyjakurniawan/linux-daemon-project/backup/backup_20261121_145906.tar.gz
Daemon selesai menjalankan tugas.
```

Catatan jurnal systemd:

```text
Nov 21 14:51:05 kali systemd[1]: Started system-monitor.service - System Monitor and Automatic Backup Daemon.
Nov 21 15:05:08 kali systemd[1]: Stopping system-monitor.service - System Monitor and Automatic Backup Daemon...
Nov 21 15:05:08 kali systemd[1]: system-monitor.service: Deactivated successfully.
Nov 21 15:05:08 kali systemd[1]: Stopped system-monitor.service - System Monitor and Automatic Backup Daemon.
Nov 21 15:17:00 kali systemd[1]: Started system-monitor.service - System Monitor and Automatic Backup Daemon.
Nov 21 15:20:39 kali systemd[1]: Started system-monitor.service - System Monitor and Automatic Backup Daemon.
```

### Lampiran E. Kontribusi Anggota

| Anggota | Tugas |
|---------|-------|
| Adey Devana | Perencanaan project, kebutuhan sistem, dan slide presentasi |
| Eyja Kurniawan (Ketua) | Pembuatan script monitoring Bash, pengujian, dan slide presentasi |
| Sandriza Herlingga Putra | Penyusunan laporan akhir PjBL dan slide presentasi |
| M. Fatur Islami | Penyusunan laporan akhir PjBL dan slide presentasi |
| Hanna Winda Nurilla | Quality Assurance |

### Lampiran F. Repositori

<https://github.com/Eyjakurniawan/PJBL-SISTEM-OPERASI.git>
