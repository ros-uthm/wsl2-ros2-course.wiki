Pemetaan Digital Ruang (SLAM)
=======================================
**Objektif:** Memahami teori asas SLAM, mengkonfigurasi pakej `slam_toolbox`, menjalankan amali pemetaan ruang makmal maya secara interaktif, dan menyimpan hasil peta digital (format `.yaml` dan `.pgm`).

5.1 Teori Asas SLAM (Simultaneous Localization and Mapping)
-----------------------------------------------------------

**SLAM** ialah singkatan kepada *Simultaneous Localization and Mapping* (Pemetaan dan Lokalisasi Serentak). Ini merupakan salah satu keupayaan teras yang membolehkan sesebuah robot bertindak secara autonomi di kawasan atau persekitaran baharu.

Robot menghadapi masalah berbentuk bulatan (*chicken-and-egg problem*) seperti berikut:

-   Untuk membina peta yang tepat, robot perlu mengetahui kedudukan/lokasi dirinya terlebih dahulu di dalam ruang.

-   Untuk mengetahui kedudukan dirinya secara tepat, robot memerlukan sebuah peta rujukan yang lengkap.

**Bagaimana SLAM menyelesaikan masalah ini?** Algoritma SLAM menggunakan gabungan data daripada **penderia jarak (Lidar)** untuk mengesan dinding/halangan dan data **odometri (putaran roda robot)** untuk mengira anggaran pergerakan dari semasa ke semasa. Dengan menyilangkan kedua-dua data ini secara masa nyata, robot mampu membina peta 2D (berformat *Occupancy Grid*) sambil menjejaki lokasinya sendiri secara serentak.

5.2 Konfigurasi Slam Toolbox dalam ROS2 Jazzy
---------------------------------------------

Di dalam ekosistem ROS2 Jazzy Jalisco, **`slam_toolbox`** ialah pakej standard industri yang paling stabil dan efisien untuk melakukan pemetaan 2D. Ia menggantikan pakej lama (seperti *Gmapping*) kerana mempunyai pengurusan memori yang lebih baik untuk ruang berskala besar.

### Langkah 1: Pasang Pakej SLAM Toolbox

Buka terminal WSL2 anda dan pastikan pakej ini dipasang pada Ubuntu 24.04 anda:

```
sudo apt update
sudo apt install ros-jazzy-slam-toolbox ros-jazzy-nav2-map-server -y
```

### Langkah 2: Menyediakan Fail Konfigurasi `.yaml`

Pakej `slam_toolbox` memerlukan fail konfigurasi untuk menetapkan parameter pemetaan. Cipta folder `config` di dalam pakej description anda melalui terminal VSCode:

```
mkdir -p ~/ros2_ws/src/my_robot_description/config
cd ~/ros2_ws/src/my_robot_description/config
nano mapper_params_online_async.yaml
```

Tampal tetapan parameter asas ini di dalam fail tersebut:

```yaml
xacro_node:
  ros__parameters:
    # Frame koordinat standard ROS2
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

*Simpan fail (`Ctrl + O`, `Enter`, `Ctrl + X`).*

5.3 Amali Pemetaan (Membina Peta Ruang Maya)
--------------------------------------------

### Langkah 3: Lancarkan Semua Komponen Simulasi

Kita perlu mengaktifkan tiga komponen utama secara serentak (Gunakan terminal terbina dalam VSCode atau terminal berasingan):

1.  **Terminal 1 (Simulator Gazebo):** Lancarkan dunia fizikal makmal maya bersama robot 2WD anda.
    ```
    ros2 launch gazebo_ros gazebo.launch.py
    # Di terminal lain, spawn robot anda jika belum ada
    ros2 run gazebo_ros spawn_entity.py -topic robot_description -entity my_robot
    ```

2.  **Terminal 2 (Slam Toolbox):** Jalankan node pemetaan bersama fail parameter yang telah dikonfigurasi.
    ```
    ros2 run slam_toolbox async_slam_toolbox_node --ros-args --params-file ~/ros2_ws/src/my_robot_description/config/mapper_params_online_async.yaml
    ```

3.  **Terminal 3 (RVIZ2 Visualizer):** Buka RVIZ2 untuk melihat pembentukan peta secara visual.
    ```
    ros2 run rviz2 rviz2
    ```

    -   Di dalam RVIZ2, tukar **Fixed Frame** kepada `map`.

    -   Klik **Add**, pilih komponen **Map**, klik OK. Kembangkan pilihan *Map* dan tukar **Topic** kepada `/map`. Anda akan melihat kawasan kelabu mula terbentuk.

    -   Klik **Add** sekali lagi untuk menambah komponen **LaserScan** (Topic: `/scan`) bagi melihat pancaran Lidar.

### Langkah 4: Pandu Robot untuk Meneroka Ruang

Buka terminal baharu dan jalankan node kawalan papan kekunci:

```
ros2 run teleop_twist_keyboard teleop_twist_keyboard

```

**Panduan Amali:** Pandu robot anda secara perlahan-lahan mengelilingi ruang bilik/makmal maya di Gazebo. Jangan memandu terlalu laju agar data Lidar dan odometri tidak lari (mengurangkan ralat akumulasi). Perhatikan di RVIZ2 bagaimana kawasan hitam (dinding/halangan) dan kawasan putih (ruang bebas berjalan) dikemas kini sedikit demi sedikit sehingga membentuk satu peta bilik yang lengkap.

5.4 Pengurusan Peta (Menyimpan Fail Peta)
-----------------------------------------

Setelah anda berpuas hati dengan peta yang tertera di RVIZ2, anda wajib menyimpan peta tersebut sebelum menutup terminal simulasi. Kita akan menggunakan utiliti daripada `nav2_map_server`.

### Langkah 5: Simpan Peta Menggunakan CLI

Cipta folder khas bernama `maps` dan jalankan arahan *map saver* berikut:

```
mkdir -p ~/ros2_ws/src/my_robot_description/maps
cd ~/ros2_ws/src/my_robot_description/maps

# Jalankan arahan menyimpan peta dengan nama 'my_map'
ros2 run nav2_map_server map_saver_cli -f my_map
```

### Hasil Jangkaan (Analisis Fail Output):

Periksa folder `maps` anda menggunakan VSCode. Anda akan mendapati **dua fail baharu** telah berjaya dijana:

1.  **`my_map.pgm` (Portable Graymap):** Fail imej 2D hitam putih yang menunjukkan rupa bentuk peta. Piksel hitam mewakili dinding/halangan, piksel putih mewakili jalan kosong yang selamat, dan piksel kelabu mewakili kawasan misteri yang belum diterokai robot.

2.  **`my_map.yaml`:** Fail teks metadata yang menyimpan tetapan kritikal peta seperti resolusi grid, koordinat titik asal (*origin*), dan nama fail `.pgm` yang dipadankan. Fail ini akan digunakan oleh *Nav2 Stack* dalam bab seterusnya.

🍱 **Slot Tamat:** Sila matikan semua terminal dengan menekan `Ctrl+C`.