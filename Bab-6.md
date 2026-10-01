Navigasi Autonomi Pintar (Nav2 Stack)
===============================================

**Objektif:**

-   Memahami seni bina utama tindanan Nav2 (Costmaps, Planners, Controllers).

-   Mengkonfigurasi fail parameter utama Nav2 (`nav2_params.yaml`) termasuk jejari zon bahaya (*inflation radius*).

-   Mengkonfigurasi dan memahami algoritma lokalisasi AMCL.

-   Melaksanakan pemanduan autonomi yang mengelak halangan secara dinamik menggunakan RVIZ2.

6.1 Pengenalan Nav2 Stack (Tindanan Navigasi ROS 2)
---------------------------------------------------

**Nav2 Stack** ialah sistem navigasi autonomi generasi baharu industri untuk ROS 2 Jazzy yang membolehkan robot bergerak dari titik asal ke titik destinasi dengan selamat, bijak, dan cekap.

Nav2 dibahagikan kepada tiga komponen reka bentuk utama yang saling berinteraksi secara masa nyata:

-   🗺️ **Costmaps (Peta Kos):** Lapangan grid 2D yang menanda kawasan bahaya berdasarkan fail peta lama dan penderia dinamik.

    -   **Global Costmap:** Digunakan untuk merancang keseluruhan pelan jalan jauh dari mula hingga tamat destinasi (berasaskan fail `.yaml`).

    -   **Local Costmap:** Mengesan halangan persekitaran semasa di sekeliling robot secara dekat menggunakan Lidar untuk mengelak objek bergerak secara mengejut.

-   🧭 **Planners (Perancang Laluan Global):** Algoritma (seperti *NavFn* atau *Smac Planner*) yang bertanggungjawab mengira dan merangka garisan laluan paling optimum dan terdekat merentasi *Global Costmap*.

-   🎮 **Controllers (Pengawal Motor Tempatan):** Algoritma (seperti *DWB Controller* atau *TEB*) yang menerima garisan rancangan laluan global dan menterjemahkannya kepada arahan kelajuan motor pantas (`/cmd_vel`) sambil memastikan robot tidak melanggar dinding.

### 💡 Contoh Pengiraan *Inflation Radius* (Zon Bahaya Costmap)

Untuk memastikan robot tidak melanggar dinding atau halangan, kita perlu menentukan nilai `inflation_radius` dalam fail konfigurasi Nav2 (`nav2_params.yaml`).

Berikut ialah langkah pengiraan untuk robot 2WD yang kita gunakan:

1.  📏 **Mengira Jejari Fizikal Robot ($r$):**

    Diukur dari titik tengah putaran (`base_link`) ke bucu fizikal terluar robot (Panjang $L = 0.40\text{ m}$, Lebar $W = 0.30\text{ m}$) menggunakan Teorem Pythagoras:

    $$r = \sqrt{\left(\frac{L}{2}\right)^2 + \left(\frac{W}{2}\right)^2}$$

    $$r = \sqrt{(0.20)^2 + (0.15)^2} = \mathbf{0.25\text{ meter}}$$

2.  🛡️ **Menentukan *Inflation Radius* Ideal:**

    Kita menambah margin keselamatan (*safety buffer*) sebanyak $0.30\text{ m}$ di sekeliling robot:

    $$\text{Inflation Radius} = \text{Jejari Fizikal Robot} + \text{Margin Keselamatan}$$

    $$\text{Inflation Radius} = 0.25\text{ m} + 0.30\text{ m} = \mathbf{0.55\text{ meter}}$$

6.2 Konfigurasi Fail Parameter Nav2 (`nav2_params.yaml`)
--------------------------------------------------------

Tindanan Nav2 memerlukan fail konfigurasi parameter untuk menetapkan tingkah laku robot, kelajuan maksimum, serta jejari zon bahaya (*inflation radius*).

### 📝 Langkah 1: Cipta Fail Konfigurasi Parameter

Cipta folder `config` di dalam pakej anda dan bina fail parameter Nav2:

```bash
mkdir -p ~/ros2_ws/src/my_robot_description/config
cd ~/ros2_ws/src/my_robot_description/config
nano nav2_params.yaml

```

### 📝 Langkah 2: Masukkan Kod Konfigurasi Asas

Tampal kod konfigurasi parameter ini ke dalam fail `nav2_params.yaml`:

```yaml
amcl:
  ros__parameters:
    use_sim_time: true
    alpha1: 0.2
    alpha2: 0.2
    alpha3: 0.2
    alpha4: 0.2
    alpha5: 0.2
    base_frame_id: "base_link"
    odom_frame_id: "odom"
    scan_topic: "scan"

controller_server:
  ros__parameters:
    use_sim_time: true
    controller_frequency: 20.0
    min_x_velocity_threshold: 0.001
    min_y_velocity_threshold: 0.05
    min_theta_velocity_threshold: 0.001
    progress_checker_plugin: "progress_checker"
    goal_checker_plugin: "goal_checker"
    controller_plugins: ["FollowPath"]

    FollowPath:
      plugin: "dwb_core::DWBLocalPlanner"
      max_vel_x: 0.26
      min_vel_x: 0.0
      max_vel_theta: 1.0
      min_speed_xy: 0.0
      max_speed_xy: 0.26

local_costmap:
  local_costmap:
    ros__parameters:
      use_sim_time: true
      global_frame: odom
      robot_base_frame: base_link
      update_frequency: 5.0
      publish_frequency: 2.0
      rolling_window: true
      width: 3
      height: 3
      resolution: 0.05
      robot_radius: 0.25
      plugins: ["obstacle_layer", "inflation_layer"]
      obstacle_layer:
        plugin: "nav2_costmap_2d::ObstacleLayer"
        enabled: true
        scan:
          topic: /scan
      inflation_layer:
        plugin: "nav2_costmap_2d::InflationLayer"
        cost_scaling_factor: 3.0
        inflation_radius: 0.55  # 🛡️ Zon amaran bahaya berdasarkan dimensi robot

global_costmap:
  global_costmap:
    ros__parameters:
      use_sim_time: true
      global_frame: map
      robot_base_frame: base_link
      update_frequency: 1.0
      publish_frequency: 1.0
      robot_radius: 0.25
      resolution: 0.05
      track_unknown_space: true
      plugins: ["static_layer", "obstacle_layer", "inflation_layer"]
      static_layer:
        plugin: "nav2_costmap_2d::StaticLayer"
        map_subscribe_transient_local: true
      obstacle_layer:
        plugin: "nav2_costmap_2d::ObstacleLayer"
        enabled: true
        scan:
          topic: /scan
      inflation_layer:
        plugin: "nav2_costmap_2d::InflationLayer"
        cost_scaling_factor: 3.0
        inflation_radius: 0.55

```

Simpan fail dengan menekan `Ctrl + O`, `Enter`, kemudian `Ctrl + X`.

6.3 Lokalisasi Robot Berasaskan AMCL
------------------------------------

Apabila fail peta `my_map.yaml` dimuatkan semula untuk navigasi, robot tidak lagi membina peta baharu. Sebaliknya, ia menggunakan **AMCL** (*Adaptive Monte Carlo Localization*) untuk menjejaki koordinat lokasinya pada peta tersebut.

-   🟢 **Penapis Zarah (*Particle Filter*):** AMCL akan menaburkan ratusan zarah (titik hijau rawak) di sekeliling peta anggaran asal robot.

-   🎯 **Konvergens (*Convergence*):** Apabila robot mula bergerak dan Lidar mengesan dinding sebenar, AMCL akan membandingkan data imbasan Lidar semasa dengan dinding dalam fail peta lama. Zarah-zarah kedudukan tersebut akan bertumpu (*converge*) menjadi satu kelompok titik padat pada kedudukan sebenar robot.

6.4 Amali Navigasi Autonomi Pintar Menggunakan RVIZ2
----------------------------------------------------

### 📝 Langkah 1: Pasang Pakej Nav2 Lengkap

Buka terminal WSL2 dan pastikan pakej penuh Nav2 dipasang pada Ubuntu 24.04:

```bash
sudo apt update
sudo apt install ros-jazzy-navigation2 ros-jazzy-nav2-bringup -y

```

### 📝 Langkah 2: Lancarkan Simulasi & Sistem Navigasi Serentak

Buka tiga terminal berasingan untuk menjalankan ekosistem penuh navigasi robot:

-   **Terminal 1 (Simulator Gazebo Harmonic & Bridge):**

    Lancarkan persekitaran fizikal makmal maya bersama robot 2WD:

    ```bash
    cd ~/ros2_ws
    source install/setup.bash
    ros2 launch my_robot_description gazebo.launch.py

    ```

-   **Terminal 2 (Nav2 Bringup bersama Fail Parameter):**

    Aktifkan tindanan navigasi bersama fail peta dan fail parameter `nav2_params.yaml`:

    ```bash
    cd ~/ros2_ws
    source install/setup.bash
    ros2 launch nav2_bringup bringup_launch.py\
      use_sim_time:=true\
      map:=~/ros2_ws/src/my_robot_description/maps/my_map.yaml\
      params_file:=~/ros2_ws/src/my_robot_description/config/nav2_params.yaml

    ```

-   **Terminal 3 (RVIZ2 Nav2 Config):**

    Buka tetingkap visualisasi navigasi khas Nav2:

    ```bash
    ros2 run rviz2 rviz2 -d $(ros2 pkg prefix nav2_bringup)/share/nav2_bringup/rviz/nav2_default_view.rviz

    ```

### 📝 Langkah 3: Menetapkan Lokalisasi Awal (2D Pose Estimate)

Apabila tetingkap RVIZ2 terbuka, anda akan melihat peta lama dimuatkan, namun kedudukan visual robot mungkin belum selari dengan Gazebo.

1.  Klik butang **"2D Pose Estimate"** 📍 pada panel menu atas RVIZ2.

2.  Klik pada peta di lokasi anggaran kedudukan robot di dalam Gazebo, tahan tetikus, dan tarik anak panah mengikut arah orientasi hadapan robot, kemudian lepaskan.

**Hasil Jangkaan:** Zarah hijau AMCL akan muncul dan model robot akan melompat ke lokasi penjajaran koordinat yang tepat.

### 📝 Langkah 4: Menghantar Destinasi Autonomi (Nav2 Goal Pose)

Sekarang robot anda sedia untuk bergerak sendiri secara autonomi:

1.  Klik butang **"Nav2 Goal"** 🎯 (atau *2D Goal Pose*) pada panel menu atas RVIZ2.

2.  Pilih mana-mana lokasi bilik atau laluan kosong di dalam peta sebagai destinasi sasaran anda, klik dan seret tetikus untuk menentukan arah hadapan akhir robot.

**Hasil Jangkaan:**

-   RVIZ2 akan melukis garisan pelan laluan (warna hijau/kuning) yang dihitung oleh *Planner*.

-   Robot dalam simulasi Gazebo Harmonic akan mula menggerakkan roda motornya secara automatik dan bergerak ke arah destinasi tersebut.

-   Jika anda menambah objek halangan baharu secara mengejut di dalam dunia Gazebo, *Local Costmap* akan mengesannya dan *Controller* robot akan melencongkan kendalian motor untuk memintas halangan dengan selamat! 🛑🚗

🏆 **Tamat Kursus:** Tahniah! Anda telah berjaya mengikuti keseluruhan modul kursus daripada asas reka bentuk robot 2WD, simulasi Gazebo Harmonic, pemetaan SLAM, hinggalah kepada konfigurasi parameter dan navigasi autonomi pintar menggunakan Nav2 Stack dalam ROS 2 Jazzy.
