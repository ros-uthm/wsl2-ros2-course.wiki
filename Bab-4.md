Simulasi Fizik dalam Dunia Gazebo
===========================================
**Objektif:** Memahami perbezaan antara RVIZ2 dan Gazebo, mengintegrasikan plugin kawalan *Differential Drive*, memandu robot secara manual menggunakan papan kekunci, dan memaparkan data Lidar.

4.1 Pengenalan Simulator Gazebo: RVIZ2 vs Gazebo
------------------------------------------------

Sebelum memulakan amali simulasi, pembangun ROS2 perlu memahami perbezaan fungsi antara dua alatan utama ini:

| Aspek             | RVIZ2 (Alat Visualisasi Data)                                                                 | Gazebo (Simulator Dunia Fizik Nyata)                                                                 |
|-------------------|-----------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|
| Fungsi Utama      | Memaparkan data yang dilihat dan difahami oleh robot (peta, laser scan, imej kamera).         | Mensimulasikan dunia nyata virtual termasuk impak graviti, geseran permukaan, dan pelanggaran objek. |
| Interaksi Fizik   | Tiada pengiraan fizik. Robot tidak akan jatuh jika diletakkan di awang-awangan.               | Mempunyai enjin fizik (seperti DART (Dynamic Animation and Robotics Toolkit)). Robot boleh terbalik, menggelongsor, atau melanggar dinding.    |
| Penggunaan        | Digunakan untuk memeriksa sama ada algoritma navigasi atau sensor berfungsi dengan betul.     | Digunakan untuk menguji tindak balas robot dalam persekitaran maya sebelum turun ke perkakasan sebenar. |


4.2 Pemasangan Plugin Gazebo ROS (Differential Drive)
-----------------------------------------------------

Agar model robot 2WD kita boleh digerakkan di dalam enjin fizik Gazebo, kita memerlukan komponen pemandu virtual yang dipanggil **Plugin Gazebo**. Plugin `gazebo_ros_diff_drive` bertindak menterjemah mesej pergerakan vektor (`geometry_msgs/Twist`) kepada putaran tork motor roda kiri dan kanan.

### Langkah 1: Tambah Sifat Fizik & Makro Inersia pada Xacro

Buka fail `robot.urdf.xacro` menggunakan VSCode. Setiap *link* (chassis dan roda) kini wajib mempunyai tag `<collision>` dan `<inertial>` agar enjin fizik Gazebo dapat mengira berat dan perlanggaran.

Tambahkan makro pengiraan inersia ini di bahagian atas fail Xacro anda:

```xml
    <!-- Makro Inersia untuk Kotak (Chassis) -->
    <xacro:macro name="inertial_box" params="mass x y z *origin">
        <inertial>
            <xacro:insert_block name="origin"/>
            <mass value="${mass}"/>
            <inertia ixx="${(mass/12) * (y*y + z*z)}" ixy="0.0" ixz="0.0"
                     iyy="${(mass/12) * (x*x + z*z)}" iyz="0.0"
                     izz="${(mass/12) * (x*x + y*y)}"/>
        </inertial>
    </xacro:macro>
```

### Langkah 2: Tambah Kod Plugin Differential Drive

Masukkan tag konfigurasi plugin Gazebo ini sebelum tag penutup `</robot>` untuk menghubungkan topik `/cmd_vel` dengan roda robot:

```xml
    <gazebo>
        <plugin name="diff_drive" filename="libgazebo_ros_diff_drive.so">
            <!-- Roda Maklumat -->
            <left_joint>left_wheel_joint</left_joint>
            <right_joint>right_wheel_joint</right_joint>
            <wheel_separation>0.34</wheel_separation>
            <wheel_diameter>0.2</wheel_diameter>

            <!-- Had Batasan -->
            <max_wheel_torque>200</max_wheel_torque>
            <max_wheel_acceleration>10.0</max_wheel_acceleration>

            <!-- Output & Topik -->
            <odometry_frame>odom</odometry_frame>
            <robot_base_frame>base_link</robot_base_frame>
            <publish_odom>true</publish_odom>
            <publish_odom_tf>true</publish_odom_tf>
            <publish_wheel_tf>true</publish_wheel_tf>
        </plugin>
    </gazebo>

```

*Simpan fail tersebut (`Ctrl + S`)*.

4.3 Pemanduan Manual Robot di Gazebo
------------------------------------

### Langkah 3: Lancarkan Simulator Gazebo Bersama Model Robot

Jalankan arahan pembinaan (`colcon build`) untuk mengemas kini pakej, kemudian lancarkan persekitaran Gazebo:

```
cd ~/ros2_ws
colcon build --packages-select my_robot_description
source install/setup.bash

# Lancarkan simulator Gazebo (Pastikan versi gazebo-ros telah dipasang)
ros2 launch gazebo_ros gazebo.launch.py
```

Di dalam tetingkap terminal berasingan, masukkan model robot 2WD anda ke dalam dunia Gazebo yang sedang aktif menggunakan node *spawner*:

```
ros2 run gazebo_ros spawn_entity.py -topic robot_description -entity my_robot
```

*(Robot biru 2WD anda kini sepatutnya muncul berdiri tegak di atas lantai simulasi Gazebo)*.

### Langkah 4: Pandu Robot Menggunakan Papan Kekunci

Buka satu terminal WSL2 baharu untuk menjalankan node kawalan teleoperasi:

```
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

**Cara Mengawal:** Pastikan terminal `teleop_twist_keyboard` ini sentiasa aktif di klik. Tekan kekunci berikut pada papan kekunci laptop anda untuk memandu robot:

-   `i` : Bergerak ke hadapan

-   `k` : Berhenti / Brek

-   `j` : Pusing ke kiri

-   `l` : Pusing ke kanan

-   `m` : Bergerak ke belakang

Perhatikan model robot di dalam tetingkap 3D Gazebo bergerak secara fizikal mengikut arahan kekunci anda!

4.4 Maklum Balas Sensor Masa Nyata (Lidar di RVIZ2)
---------------------------------------------------

Apabila robot dipandu di dalam Gazebo, penderia Lidar virtual yang dipasang pada Bab 3 akan memancarkan sinar laser tidak kelihatan dan melanggar sebarang halangan terdekat. Kita mahu data imbasan ini dihantar dan dipaparkan di RVIZ2.

### Langkah 5: Semak Topik Laser Scan

Buka terminal baharu dan pastikan topik Lidar aktif menerbitkan data:

```
ros2 topic list
```

*Pastikan topik `/scan` wujud dalam senarai aktif*.

### Langkah 6: Visualisasi Data Lidar di RVIZ2

1.  Buka tetingkap RVIZ2 secara berasingan:

    ```
    ros2 run rviz2 rviz2
    ```

2.  Tukar **Fixed Frame** daripada `map` kepada `base_link`.

3.  Klik butang **Add**, pilih komponen **LaserScan**, dan klik **OK**.

4.  Kembangkan pilihan tetapan komponen *LaserScan* di panel kiri, tukar **Topic** kepada `/scan`. Tukar ukuran **Size** kepada `0.03` meter untuk penglihatan yang lebih jelas.

5.  **Hasil Jangkaan:** Anda akan melihat titik-titik kecil berwarna merah (LaserScan) terpapar di sekeliling model robot di RVIZ2 secara masa nyata. Titik merah ini akan berubah kedudukan secara dinamik apabila robot dipandu mendekati halangan di Gazebo.

☕ **Slot Tamat:** Sila matikan simulasi dengan menekan `Ctrl+C` pada semua terminal.