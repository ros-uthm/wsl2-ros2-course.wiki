📑 Bab 6: Navigasi Autonomi Pintar (Nav2 Stack)
===============================================

**Objektif:** Memahami seni bina utama tindanan Nav2, mengkonfigurasi algoritma lokalisasi AMCL, dan melaksanakan pemanduan autonomi yang mengelak halangan secara langsung melalui fungsi matlamat di RVIZ2.

6.1 Pengenalan Nav2 Stack (Tindanan Navigasi ROS2)
--------------------------------------------------

**Nav2 Stack** ialah sistem navigasi autonomi generasi baharu industri untuk ROS2 Jazzy yang membolehkan robot bergerak dari titik asal ke titik destinasi dengan selamat, bijak, dan cekap.

Nav2 dibahagikan kepada tiga komponen reka bentuk utama yang saling berinteraksi secara masa nyata:

-   **Costmaps (Peta Kos):** Lapangan grid 2D yang menanda kawasan bahaya berdasarkan fail peta lama dan penderia dinamik.

    -   *Global Costmap:* Digunakan untuk merancang keseluruhan pelan jalan jauh dari mula hingga tamat destinasi (berasaskan fail `.yaml`).

    -   *Local Costmap:* Mengesan halangan persekitaran semasa di sekeliling robot secara dekat menggunakan Lidar untuk mengelak benda bergerak secara mengejut.

-   **Planners (Perancang Laluan Global):** Algoritma (seperti NavFn atau Smac Planner) yang bertanggungjawab mengira dan merangka garisan laluan paling optimum dan terdekat merentasi *Global Costmap*.

-   **Controllers (Pengawal Motor Tempatan):** Algoritma (seperti DWB atau TEB Controller) yang menerima garisan rancangan laluan global dan menterjemahkannya kepada arahan kelajuan motor pantas (`cmd_vel`) sambil memastikan robot tidak melanggar dinding.

6.2 Lokalisasi Robot Berasaskan AMCL
------------------------------------

Apabila fail peta `my_map.yaml` dimuatkan semula untuk navigasi, robot tidak lagi membina peta baharu. Sebaliknya, ia menggunakan **AMCL (Adaptive Monte Carlo Localization)** untuk menjejaki koordinat lokasinya pada peta tersebut.

-   **Penapis Zarah (Particle Filter):** AMCL akan menaburkan ratusan zarah (titik hijau rawak) di sekeliling peta anggaran asal robot.

-   **Konvergens:** Apabila robot mula bergerak dan Lidar mengesan dinding sebenar, AMCL akan membandingkan data imbasan Lidar semasa dengan dinding dalam fail peta lama. Zarah-zarah kedudukan tersebut akan bertumpu (*converge*) menjadi satu kelompok titik padat pada kedudukan sebenar robot.

### Langkah 1: Pasang Pakej Nav2 Lengkap

Buka terminal WSL2 anda dan pastikan pakej penuh Nav2 dipasang pada Ubuntu 24.04 anda:

```
sudo apt update
sudo apt install ros-jazzy-navigation2 ros-jazzy-nav2-bringup -y
```

6.3 Amali Navigasi Autonomi Pintar Menggunakan RVIZ2
----------------------------------------------------

### Langkah 2: Sediakan Fail Launch Navigasi

Cipta satu fail konfigurasi atau *launch* ringkas untuk memanggil tindanan Nav2 bersama fail peta `my_map.yaml` yang telah disimpan dalam Bab 5:

```
# Masuk ke direktori maps anda
cd ~/ros2_ws/src/my_robot_description/maps
```

### Langkah 3: Lancarkan Simulasi & Sistem Navigasi Serentak

Buka terminal berasingan untuk menjalankan ekosistem penuh navigasi robot:

1.  **Terminal 1 (Gazebo):** Lancarkan dunia makmal maya bersama robot 2WD.

    ```
    ros2 launch gazebo_ros gazebo.launch.py
    # Spawn robot anda semula jika belum wujud
    ros2 run gazebo_ros spawn_entity.py -topic robot_description -entity my_robot
    ```

2.  **Terminal 2 (Nav2 Bringup):** Aktifkan tindanan navigasi bersama fail peta anda.

    ```
    ros2 launch nav2_bringup bringup_launch.py use_sim_time:=true map:=~/ros2_ws/src/my_robot_description/maps/my_map.yaml
    ```

3.  **Terminal 3 (RVIZ2 Nav2 Config):** Buka tetingkap visualisasi navigasi khas.

    ```
    ros2 run rviz2 rviz2 -d $(ros2 pkg prefix nav2_bringup)/share/nav2_bringup/rviz/nav2_default_view.rviz
    ```

### Langkah 4: Menetapkan Lokalisasi Awal (2D Pose Estimate)

Apabila tetingkap RVIZ2 terbuka, anda akan melihat peta lama yang telah disimpan dimuatkan semula, namun kedudukan visual robot mungkin lari dari posisi asal.

1.  Klik butang **"2D Pose Estimate"** pada panel menu atas RVIZ2.

2.  Klik pada peta di lokasi anggaran kedudukan robot di dalam Gazebo, tahan tetikus, dan tarik anak panah mengikut arah orientasi hadapan robot, kemudian lepaskan.

3.  **Hasil Jangkaan:** Zarah hijau AMCL akan muncul dan model robot akan melompat ke lokasi penjajaran koordinat yang tepat.

### Langkah 5: Menghantar Destinasi Autonomi (Nav2 Goal Pose)

Sekarang robot anda telah sedia untuk bergerak sendiri tanpa kawalan papan kekunci:

1.  Klik butang **"Nav2 Goal"** (atau **2WD Goal Pose**) pada panel menu atas RVIZ2.

2.  Pilih mana-mana lokasi bilik atau laluan kosong di dalam peta sebagai destinasi sasaran anda, klik dan seret tetikus untuk menentukan arah hadapan akhir robot.

3.  **Hasil Jangkaan:**

    -   RVIZ2 akan melukis garisan pelan laluan (warna hijau/kuning) yang dihitung oleh *Planner*.

    -   Robot dalam simulasi Gazebo akan mula menggerakkan roda motornya secara automatik dan bergerak ke arah destinasi tersebut.

    -   Jika anda menambah objek halangan baharu secara mengejut di dalam dunia Gazebo, *Local Costmap* akan mengesannya dan *Controller* robot akan melencongkan kendalian motor untuk memintas halangan dengan selamat tanpa sebarang perlanggaran.

🏆 **Tamat Kursus:** Tahniah! Anda telah berjaya membina sistem simulasi robotik 2WD autonomi pintar yang lengkap daripada asas reka bentuk reka bentuk visual sehinggalah navigasi autonomi.