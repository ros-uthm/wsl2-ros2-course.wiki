Pemetaan Digital Ruang (SLAM)
=======================================

**Objektif:**

-   Memahami teori asas SLAM.

-   Mengkonfigurasi pakej `slam_toolbox` dalam ROS 2 Jazzy.

-   Menjalankan amali pemetaan ruang makmal maya secara interaktif menggunakan Gazebo Harmonic.

-   Menyimpan hasil peta digital (format `.yaml` dan `.pgm`).

5.1 Teori Asas SLAM (Simultaneous Localization and Mapping)
-----------------------------------------------------------

**SLAM** ialah singkatan kepada *Simultaneous Localization and Mapping* (Pemetaan dan Lokalisasi Serentak). Ini merupakan salah satu keupayaan teras yang membolehkan sesebuah robot bertindak secara autonomi di kawasan atau persekitaran baharu.

Robot menghadapi masalah "ayam dan telur" (*chicken-and-egg problem*) seperti berikut:

-   🗺️ **Untuk membina peta yang tepat:** Robot perlu mengetahui kedudukan/lokasi dirinya terlebih dahulu di dalam ruang.

-   📍 **Untuk mengetahui kedudukan dirinya secara tepat:** Robot memerlukan sebuah peta rujukan yang lengkap.

### Bagaimana SLAM Menyelesaikan Masalah Ini?

Algoritma SLAM menggunakan gabungan data daripada **penderia jarak (Lidar)** untuk mengesan dinding/halangan dan **data odometri** (putaran roda robot) untuk mengira anggaran pergerakan dari semasa ke semasa. Dengan menyilangkan kedua-dua data ini secara masa nyata, robot mampu membina peta 2D (berformat *Occupancy Grid*) sambil menjejaki lokasinya sendiri secara serentak.

5.2 Konfigurasi Slam Toolbox dalam ROS 2 Jazzy
----------------------------------------------

Di dalam ekosistem ROS 2 Jazzy Jalisco, **`slam_toolbox`** ialah pakej standard industri yang paling stabil dan efisien untuk melakukan pemetaan 2D.

### 📝 Langkah 1: Pasang Pakej SLAM Toolbox

Buka terminal WSL2 anda dan pastikan pakej ini dipasang pada Ubuntu 24.04:

```bash
sudo apt update
sudo apt install ros-jazzy-slam-toolbox ros-jazzy-nav2-map-server -y
```

### 📝 Langkah 2: Menyediakan Fail Konfigurasi `.yaml`

Pakej `slam_toolbox` memerlukan fail konfigurasi untuk menetapkan parameter pemetaan. Cipta folder `config` di dalam pakej anda:

```bash
mkdir -p ~/ros2_ws/src/my_robot_description/config
cd ~/ros2_ws/src/my_robot_description/config
nano mapper_params_online_async.yaml
```

Tampal tetapan parameter asas ini di dalam fail tersebut:

```yaml
slam_toolbox:
  ros__parameters:
    # Frame koordinat standard ROS 2
    odom_frame: odom
    base_frame: base_link
    map_frame: map

    # Topik input Lidar
    scan_topic: /scan

    # Parameter Peta
    mode: mapping
    resolution: 0.05       # Resolusi peta: 5cm per piksel
    max_laser_range: 20.0  # Jarak maksimum laser Lidar diambil kira (meter)

```

Simpan fail (`Ctrl + O`, `Enter`, `Ctrl + X`).

5.3 Amali Pemetaan (Membina Peta Ruang Maya)
--------------------------------------------

### 📝 Langkah 3: Lancarkan Komponen Simulasi

Kita memerlukan tiga terminal utama untuk menjalankan amali ini:

-   **Terminal 1 (Simulator Gazebo Harmonic, Bridge & RVIZ2):** Lancarkan persekitaran simulasi yang telah disatukan dalam Bab 4:

    ```bash
    cd ~/ros2_ws
    source install/setup.bash
    ros2 launch my_robot_description gazebo.launch.py

    ```

-   **Terminal 2 (Node SLAM Toolbox):** Jalankan *node* pemetaan bersama fail parameter yang telah dikonfigurasi:

    ```bash
    cd ~/ros2_ws
    source install/setup.bash
    ros2 run slam_toolbox async_slam_toolbox_node --ros-args --params-file ~/ros2_ws/src/my_robot_description/config/mapper_params_online_async.yaml

    ```

-   **Tetapan RVIZ2:**

    1.  Di tetingkap RVIZ2 yang terbuka, tukar **Fixed Frame** di panel kiri daripada `odom` kepada **`map`**.

    2.  Klik **Add** ➕ -> Pilih komponen **Map** -> Klik **OK**. Kembangkan pilihan Map dan tukar **Topic** kepada **`/map`**. Anda akan melihat kawasan kelabu mula terbentuk.

    3.  Klik **Add** ➕ -> Pilih komponen **LaserScan** -> Tukar **Topic** kepada **`/scan`** bagi melihat pancaran Lidar.

### 📝 Langkah 4: Pandu Robot untuk Meneroka Ruang

-   **Terminal 3 (Teleoperasi Papan Kekunci):**

    ```bash
    ros2 run teleop_twist_keyboard teleop_twist_keyboard

    ```

💡 **Panduan Amali:** Pandu robot anda secara perlahan-lahan mengelilingi ruang bilik/makmal maya di Gazebo Harmonic. Jangan memandu terlalu laju agar data Lidar dan odometri tidak lari.

Perhatikan di RVIZ2 bagaimana:

-   ⬛ **Kawasan hitam:** Dinding / halangan.

-   ⬜ **Kawasan putih:** Jalan kosong yang selamat.

-   🩶 **Kawasan kelabu:** Kawasan misteri yang belum diterokai robot.

5.4 Pengurusan Peta (Menyimpan Fail Peta)
-----------------------------------------

Setelah anda berpuas hati dengan peta yang tertera di RVIZ2, anda wajib menyimpan peta tersebut sebelum menutup terminal simulasi. Kita akan menggunakan utiliti daripada `nav2_map_server`.

### 📝 Langkah 5: Simpan Peta Menggunakan CLI

Cipta folder khas bernama `maps` dan jalankan arahan menyimpan peta:

```bash
mkdir -p ~/ros2_ws/src/my_robot_description/maps
cd ~/ros2_ws/src/my_robot_description/maps

# Jalankan arahan menyimpan peta dengan nama 'my_map'
ros2 run nav2_map_server map_saver_cli -f my_map

```

### 🔍 Hasil Jangkaan (Analisis Fail Output):

Periksa folder `maps` anda. Anda akan mendapati dua fail baharu telah berjaya dijana:

1.  **`my_map.pgm` (Portable Graymap):** Fail imej 2D hitam putih yang menunjukkan rupa bentuk peta.

2.  **`my_map.yaml`:** Fail teks metadata yang menyimpan tetapan kritikal peta seperti resolusi grid (`resolution`), koordinat titik asal (`origin`), dan nama fail `.pgm` yang dipadankan. Fail ini akan digunakan oleh **Nav2 Stack** untuk navigasi autonomi pada bab seterusnya.
