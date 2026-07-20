Pengenalan kepada Ekosistem ROS2 Jazzy & WSL2
=======================================================

**Objektif:** Memahami seni bina baharu ROS2 Jazzy, konfigurasi grafik (GUI) pada WSL2, penyediaan ruang kerja robotik (Workspace), dan asas arahan komunikasi terminal (CLI).

1.1 Pengenalan ROS2 Jazzy Jalisco
---------------------------------

Ekosistem **ROS (Robot Operating System)** telah melalui fasa evolusi yang besar untuk memenuhi kehendak industri robotik moden (IR4.0).

### A. Evolusi ROS1 kepada ROS2

-   **ROS1 (Kekurangan Master Node):** ROS1 bergantung sepenuhnya kepada satu pusat kawalan tunggal yang dipanggil `roscore` (*Master node*). Jika `roscore` tergendala atau lumpuh, keseluruhan jaringan komunikasi robot akan terputus. ROS1 juga tidak direka untuk rangkaian wayarles yang tidak stabil atau sistem multi-robot.

-   **ROS2 (Seni Bina Teragih DDS):** ROS2 menyingkirkan *Master node*. Komunikasi antara komponen robot dilakukan secara terus (*peer-to-peer*) menggunakan standard industri global yang dipanggil **DDS (Data Distribution Service)** sebagai lapisan *middleware*. Ini memastikan sistem lebih selamat, pantas, mempunyai kependaman rendah (*low latency*), dan kalis kegagalan tunggal.

### B. Versi ROS2 Jazzy Jalisco

-   **Jazzy Jalisco** ialah versi *Long Term Support* (LTS) terbaru ROS2 yang dikeluarkan pada tahun 2024.

-   Ditetapkan secara rasmi untuk berjalan di atas sistem operasi **Ubuntu 24.04 LTS (Noble Numbat)**.

-   Membawa peningkatan prestasi pengurusan memori, kestabilan pemandu simulasi Gazebo, dan sokongan penuh pemetaan/navigasi terkini industri robotik.

1.2 Pengoptimuman WSL2 untuk Robotik
------------------------------------

Bagi mengelakkan kekangan kaedah *dual-boot* yang rumit, kita menggunakan **WSL2 (Windows Subsystem for Linux)** yang membolehkan persekitaran Linux Ubuntu berjalan secara natif di dalam Windows 11.

### A. Mengapa WSL2?

-   **Akses Pantas:** Peserta boleh mengekalkan persekitaran kerja Windows mereka tetapi masih mempunyai akses penuh terminal Linux berprestasi tinggi.

-   **Sistem Grafik WSLg:** Versi WSL2 terkini menyertakan **WSLg** (Windows Subsystem for Linux GUI). Ciri ini membolehkan paparan aplikasi X-Server / grafik Linux dipaparkan terus ke desktop Windows secara automatik tanpa memerlukan perisian pihak ketiga. Ini penting untuk memaparkan alat 3D robotik seperti RVIZ2 dan Gazebo.

### B. Semakan Grafik & ROS2 di Terminal WSL2

Untuk memastikan grafik berfungsi dengan betul di terminal Ubuntu anda, jalankan arahan berikut:

```
# Menguji paparan grafik asas (aplikasi mata bergerak akan keluar jika sukses)
xeyes

# Menyemak pemasangan persekitaran ROS2 Jazzy
ros2 --help
```

1.3 Struktur Ruang Kerja (Workspace) & Kompilasi
------------------------------------------------

Aplikasi robotik di dalam ROS2 dibina dan diuruskan di dalam sebuah direktori khas yang dipanggil **Workspace** (Ruang Kerja).

### A. Anatomi Fail Sistem ROS2 Workspace

Apabila sesuatu workspace (contoh: `ros2_ws`) dikompilasi, sistem akan menjana 4 folder utama:

1.  **`src/` (Source):** Tempat utama di mana anda mencipta pakej (*packages*) ROS2 dan menulis kod sumber (skrip Python atau C++).

2.  **`build/`:** Mengandungi fail perantaraan yang digunakan oleh sistem semasa proses kompilasi.

3.  **`install/`:** Menyimpan fail boleh laksana (*executables*) yang sedia untuk dijalankan serta skrip persediaan rangkaian (seperti `setup.bash`).

4.  **`log/`:** Menyimpan fail log aktiviti kompilasi, sangat berguna untuk tujuan pencarian punca ralat (*debugging*).

### B. Amali Mencipta & Membina Workspace

Ikuti langkah terminal ini untuk menyediakan ruang kerja kursus anda:

```
# 1. Cipta folder workspace dan sub-folder src
mkdir -p ~/ros2_ws/src

# 2. Masuk ke dalam direktori workspace
cd ~/ros2_ws

# 3. Jalankan kompilasi awal menggunakan alat 'colcon'
colcon build

# 4. Aktifkan persekitaran workspace anda
source install/setup.bash
```

> 💡 **Tip Industri:** Agar anda tidak perlu menaip arahan `source` ini pada setiap kali terminal baharu dibuka, masukkan arahan tersebut ke dalam profil bash anda:
>
> `echo "source ~/ros2_ws/install/setup.bash" >> ~/.bashrc`

1.4 Komunikasi Asas ROS2 (CLI Tools)
------------------------------------

Komunikasi di dalam rangkaian ROS2 adalah berasaskan konsep modulariti dan rangkaian teragih.

### A. Konsep Asas Elemen ROS2

-   **Nodes:** Unit pemprosesan (seumpama program mini atau ejen) yang melakukan tugas khusus (contoh: satu node membaca data Lidar, satu node lagi mengawal motor roda).

-   **Topics:** Saluran paip maklumat digital bertindak berasaskan model *Publisher-Subscriber* (Penerbit-Pengguna). Node Penerbit akan menghantar data ke topik, manakala Node Pengguna akan mendengar data daripada topik tersebut.

```
[Node Penerbit] --(Menerbitkan Mesej)--> /nama_topik --(Mendengar Mesej)--> [Node Pengguna]
```

### B. Amali Menggunakan Arahan CLI Terminal

Untuk menguji aliran komunikasi ini, kita akan menggunakan simulasi klasik `turtlesim`. Buka dua terminal WSL2 yang berbeza:

**Terminal 1 (Jalankan Node Utama):**

```
ros2 run turtlesim turtlesim_node
```

*(Sebuah tetingkap grafik mengandungi gambar penyu akan muncul di skrin Windows anda melalui WSLg)*.

**Terminal 2 (Jalankan Node Kawalan Papan Kekunci):**

```
ros2 run turtlesim draw_square
# ATAU untuk mengawal secara manual menggunakan anak panah:
ros2 run turtlesim turtle_teleop_key
```

### C. Arahan Penting untuk Menyemak Rangkaian (Introspection)

Buka terminal baharu dan gunakan arahan CLI ini untuk memantau sistem:

1.  **Senarai Node Aktif:**
    ```
    ros2 node list
    ```
    *Output jangkaan:* `/turtlesim` dan `/teleop_turtle`.

2.  **Senarai Topik Aktif:**
    ```
    ros2 topic list
    ```
    *Output jangkaan:* `/turtle1/cmd_vel` dan `/turtle1/pose`.

3.  **Membaca Data Topik Secara Masa Nyata:**
    ```
    ros2 topic echo /turtle1/cmd_vel
    ```
    *(Tekan anak panah pada terminal kawalan penyu untuk melihat perubahan data koordinat `x`, `y`, `z` yang dipaparkan)*.

4.  **Melihat Info Terperinci Node:**
    ```
    ros2 node info /turtlesim
    ```
    *(Arahan ini memaparkan senarai penuh topik yang diterbitkan atau didengar oleh node tersebut)*.