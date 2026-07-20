# 🤖 KURSUS INTENSIF ROS2: PEMBANGUNAN & SIMULASI ROBOT 2WD AUTONOMI (WSL2 & GAZEBO)

Selamat datang ke Wiki Rasmi **ros-uthm**! Wiki ini dibina khas sebagai hab rujukan, nota kuliah, dan panduan amali sepanjang Kursus Intensif ROS2 sempena [National Training Week 2026](https://www.nationaltrainingweek.gov.my/courseDetails?courseId=33558). 

Sistem robotik autonomi ialah nadi kepada industri masa depan (IR4.0), namun kekangan kos perkakasan (hardware) sering menjadi penghalang. Kursus ini ialah kunci pantas untuk anda menguasai ekosistem ROS2 Jazzy—standard industri global secara simulasi virtual terus dari laptop Windows anda.

---

## 📅 Jadual Perjalanan & Tentatif Kursus
*Tempat: Makmal IoT, Blok G1 (Had 15 Peserta)*[cite: 1]

| Masa | Aktiviti Hari 1 (27 Julai 2026) | Aktiviti Hari 2 (28 Julai 2026) |
| :--- | :--- | :--- |
| **08:30 - 10:30** | [Bab 1: Ekosistem ROS2 Jazzy & WSL2](#-bab-1-pengenalan-kepada-ekosistem-ros2-jazzy--wsl2) | [Bab 4: Simulasi Fizik & Gazebo](#-bab-4-simulasi-fizik-dalam-dunia-gazebo) |
| **10:30 - 11:00** | ☕ *Rehat / Pagi* | ☕ *Rehat / Pagi* |
| **11:00 - 13:00** | [Bab 2: Pemodelan Robot Visual (URDF)](#-bab-2-pemodelan-robot-visual-urdf--xacro) | [Bab 5: Pemetaan Digital Ruang (SLAM)](#-bab-5-pemetaan-digital-ruang-slam) |
| **13:00 - 14:30** | 🍱 *Rehat / Makan Tengah Hari* | 🍱 *Rehat / Makan Tengah Hari* |
| **14:30 - 16:30** | [Bab 3: Sensor Virtual & Pepohon Koordinat (TF)](#-bab-3-integrasi-sensor-virtual--pepohon-koordinat-tf) | [Bab 6: Navigasi Autonomi Pintar (Nav2)](#-bab-6-navigasi-autonomi-pintar-nav2-stack) |
| **16:30** | 🏁 Tamat Hari 1 | 🏆 Tamat Kursus & Bersurai |

---

## 🗂️ Kandungan Silabus Modul

### 📄 [Bab 1: Pengenalan kepada Ekosistem ROS2 Jazzy & WSL2](Bab-1:-Ekosistem-ROS2-dan-WSL2)
*   **Pengenalan ROS2 Jazzy Jalisco:** Memahami evolusi daripada ROS1 kepada ROS2, seni bina mikroperisian (*middleware* DDS), dan kelebihan versi Jazzy dalam industri.
*   **Pengoptimuman WSL2 untuk Robotik:** Konfigurasi sistem grafik (GUI) antara Ubuntu 24.04 dan Windows menggunakan WSLg/X-Server.
*   **Struktur Ruang Kerja (Workspace):** Cara mencipta, mengurus, dan mengkompilasi pakej ROS2 menggunakan alat `colcon`.
*   **Komunikasi Asas ROS2:** Amali interaksi antara Nodes, Topics, Publishers, Subscribers, dan kaedah menyemak aliran data melalui terminal (CLI).

### 📄 [Bab 2: Pemodelan Robot Visual (URDF & Xacro)](Bab-2:-Pemodelan-Robot-Visual)
*   **Asas URDF:** Memahami elemen `link` (fizikal/visual) dan `joint` (pergerakan) dalam reka bentuk fail XML robot.
*   **Sintaks Xacro (XML Macros):** Teknik menulis kod pemodelan yang efisien menggunakan pemboleh ubah, fungsi matematik, dan makro.
*   **Pemodelan Kinematik Robot 2WD:** Membina badan robot (*chassis*), roda memandu (kiri & kanan), serta roda pasif (*caster wheel*).
*   **Visualisasi di RVIZ2:** Memaparkan model robot secara 3D dan menguji pergerakan sendi menggunakan tool `joint_state_publisher_gui`.

### 📄 [Bab 3: Integrasi Sensor Virtual & Pepohon Koordinat (TF)](Bab-3:-Sensor-Virtual-dan-TF)
*   **Konsep TF2 (Transform Tree):** Kepentingan sistem koordinat robotik dalam menentukan kedudukan relatif komponen robot terhadap dunia luar.
*   **Penambahan Penderia Virtual:** Mengintegrasikan komponen penderia jarak (Lidar / Laser Scanner) dan Kamera ke atas model robot 2WD.
*   **Analisis Ralat Reka Bentuk:** Teknik untuk mengesan dan membetulkan ralat koordinat (*misalignment*) dalam model URDF.

### 📄 [Bab 4: Simulasi Fizik dalam Dunia Gazebo](Bab-4:-Simulasi-Gazebo)
*   **Pengenalan Simulator Gazebo:** Memahami perbezaan antara RVIZ2 (visualisasi data) dan Gazebo (simulator dunia fizik nyata).
*   **Pemasangan Plugin Gazebo ROS:** Menambah plugin *Differential Drive* untuk menterjemah data pergerakan (`geometry_msgs/Twist`) kepada putaran roda robot.
*   **Pemanduan Manual Robot:** Mengawal robot dalam ruang simulasi Gazebo menggunakan papan kekunci laptop (`teleop_twist_keyboard`).
*   **Maklum Balas Sensor:** Membaca dan memaparkan data imbasan laser (Lidar) yang dihasilkan di dunia Gazebo dalam RVIZ2 secara masa nyata.

### 📄 [Bab 5: Pemetaan Digital Ruang (SLAM)](Bab-5:-Pemetaan-SLAM)
*   **Teori Asas SLAM:** Bagaimana robot membina peta sambil mengetahui kedudukannya sendiri (*Simultaneous Localization and Mapping*).
*   **Konfigurasi Slam Toolbox:** Membuka dan menetapkan parameter pakej `slam_toolbox` untuk ROS2 Jazzy.
*   **Amali Pemetaan:** Memandu robot meneroka ruang bilik/makmal maya di Gazebo untuk menghasilkan peta *Occupancy Grid 2D*.
*   **Pengurusan Peta (Map Server):** Kaedah untuk menyimpan peta yang telah siap dibina dalam format fail `.yaml` dan `.pgm`.

### 📄 [Bab 6: Navigasi Autonomi Pintar (Nav2 Stack)](Bab-6:-Navigasi-Nav2)
*   **Pengenalan Nav2:** Memahami komponen utama navigasi seperti *Costmaps* (Global & Local), *Planners* (perancangan laluan), dan *Controllers* (pengelakan halangan).
*   **Lokalisasi Robot (AMCL):** Menggunakan algoritma *Adaptive Monte Carlo Localization* untuk membantu robot mengenal pasti kedudukannya di dalam peta.
*   **Navigasi Autonomi Guna RVIZ2:** Menggunakan fungsi *2WD Goal Pose* untuk menghantar robot ke destinasi pilihan secara automatik, selamat dan bijak mengelak halangan.

---

## 🚨 Keperluan Perkakasan & Persediaan Penting
Sebelum memulakan modul amali, sila pastikan anda telah menyediakan perkakasan berikut[cite: 1]:
1.  **Laptop Sendiri:** Spesifikasi minimum RAM 8 GB (disyorkan 16 GB), fungsi *Virtualization* (VT-x) telah diaktifkan di BIOS, dengan OS Windows 11.
2.  **Tetikus (Mouse):** ⚠️ **Sangat Penting!** Anda memerlukan fizikal tetikus untuk mengawal pandangan 3D (pan, orbit, zoom) di dalam Gazebo dan RVIZ2 secara lancar.
