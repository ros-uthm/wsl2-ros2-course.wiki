Pemodelan Robot Visual (URDF & Xacro)
=====================================

**Objektif:** Merekabentuk model visual robot 2WD (Two-Wheel Drive) menggunakan format URDF dan makro Xacro, serta memaparkannya secara interaktif dalam RVIZ2.

2.1 Konsep Asas URDF & Xacro
----------------------------

### A. Komponen Utama URDF

**[URDF](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/URDF/URDF-Main.html) (Unified Robot Description Format)** menggunakan struktur pokok (*tree structure*) berasaskan fail [XML](https://wiki.ros.org/urdf/XML). Dua komponen asasnya adalah:

-   **Links**: Mewakili struktur tegar robot (chassis, roda, penderia).

-   **Joints**: Mewakili sendi atau paksi putaran/pergerakan yang menyambungkan satu *link* (Parent) ke *link* lain (Child).

### B. Kelebihan Xacro (XML Macros)

**Xacro** membolehkan kita:

1.  Menggunakan **Properties**: Berfungsi seperti pemboleh ubah untuk menyimpan dimensi (panjang, lebar, jejari roda) supaya jika ada perubahan, kita hanya perlu menukar nilai pada satu tempat sahaja.

2.  Menggunakan **Macros**: Berperanan sebagai fungsi (*functions*) untuk membina kod berulang (contoh: kod membina roda kiri dan kanan secara automatik melalui parameter input).

2.2 Langkah Amali Pembangunan Model Robot 2WD
---------------------------------------------

### Langkah 1: Cipta Pakej ROS2 Description

Buka terminal WSL2 anda, masuk ke folder ruang kerja (*workspace*), dan cipta pakej baharu khusus untuk menyimpan model robot:

```
cd ~/ros2_ws/src
ros2 pkg create my_robot_description --build-type ament_python --dependencies rclpy
```

Cipta folder bernama `urdf` di dalam pakej tersebut untuk menyimpan fail reka bentuk:

```
mkdir -p my_robot_description/urdf
cd my_robot_description/urdf
```

### Langkah 2: Bina Fail Xacro Lengkap Robot 2WD

Cipta satu fail baharu bernama `robot.urdf.xacro` menggunakan *text editor* pilihan anda (cth: VS Code atau Nano):

```
nano robot.urdf.xacro
```

Salin dan tampal kod lengkap pemodelan robot 2WD di bawah:

```xml
<?xml version="1.0"?>
<robot xmlns:xacro="http://www.ros.org/wiki/xacro" name="robot_2wd">

    <!-- 1. PENGISYTISHARAN PEMBOLEH UBAH (PROPERTIES) -->
    <xacro:property name="chassis_length" value="0.4" />
    <xacro:property name="chassis_width" value="0.3" />
    <xacro:property name="chassis_height" value="0.15" />
    <xacro:property name="wheel_radius" value="0.1" />
    <xacro:property name="wheel_length" value="0.04" />
    <xacro:property name="wheel_offset_y" value="0.17" />
    <xacro:property name="wheel_offset_z" value="0.05" />

    <!-- 2. BASE LINK (Titik Rujukan Tengah Robot) -->
    <link name="base_link"></link>

    <!-- 3. CHASSIS LINK (Badan Utama Robot) -->
    <joint name="chassis_joint" type="fixed">
        <parent link="base_link"/>
        <child link="chassis"/>
        <origin xyz="-0.1 0 0" rpy="0 0 0"/>
    </joint>

    <link name="chassis">
        <visual>
            <origin xyz="${chassis_length/2} 0 ${chassis_height/2}" rpy="0 0 0"/>
            <geometry>
                <box size="${chassis_length} ${chassis_width} ${chassis_height}"/>
            </geometry>
            <material name="blue">
                <color rgba="0.2 0.2 1.0 1.0"/>
            </material>
        </visual>
        <collision>
            <origin xyz="${chassis_length/2} 0 ${chassis_height/2}" rpy="0 0 0"/>
            <geometry>
                <box size="${chassis_length} ${chassis_width} ${chassis_height}"/>
            </geometry>
        </collision>
    </link>

    <!-- 4. MAKRO UNTUK PEMBINAAN RODA (RODA KIRI & KANAN) -->
    <xacro:macro name="wheel" params="prefix y_reflect">
        <joint name="${prefix}_wheel_joint" type="continuous">
            <parent link="base_link"/>
            <child link="${prefix}_wheel"/>
            <origin xyz="0 ${y_reflect * wheel_offset_y} 0" rpy="-${pi/2} 0 0"/>
            <axis xyz="0 0 1"/>
        </joint>

        <link name="${prefix}_wheel">
            <visual>
                <geometry>
                    <cylinder radius="${wheel_radius}" length="${wheel_length}"/>
                </geometry>
                <material name="black">
                    <color rgba="0.0 0.0 0.0 1.0"/>
                </material>
            </visual>
            <collision>
                <geometry>
                    <cylinder radius="${wheel_radius}" length="${wheel_length}"/>
                </geometry>
            </collision>
        </link>
    </xacro:macro>

    <!-- Menggunakan Makro Untuk Roda Kiri (1) dan Roda Kanan (-1) -->
    <xacro:wheel prefix="left" y_reflect="1" />
    <xacro:wheel prefix="right" y_reflect="-1" />

    <!-- 5. CASTER WHEEL LINK (Roda Pasif Penstabil) -->
    <joint name="caster_wheel_joint" type="fixed">
        <parent link="chassis"/>
        <child link="caster_wheel"/>
        <!-- Pelarasan z = -0.05 supaya bahagian bawah roda caster menyentuh lantai (z = -0.1 m) -->
        <origin xyz="0.3 0 -0.05" rpy="0 0 0"/>
    </joint>

    <link name="caster_wheel">
        <visual>
            <geometry>
                <sphere radius="${wheel_radius - wheel_offset_z}"/>
            </geometry>
            <material name="grey">
                <color rgba="0.5 0.5 0.5 1.0"/>
            </material>
        </visual>
        <collision>
            <geometry>
                <sphere radius="${wheel_radius - wheel_offset_z}"/>
            </geometry>
        </collision>
    </link>

</robot>
```

*Simpan fail tersebut (Jika menggunakan Nano, tekan `Ctrl+O`, `Enter`, kemudian `Ctrl+X`).*

2.3 Langkah Melancarkan Visualisasi di RVIZ2
--------------------------------------------

### Langkah 3: Pasang Pakej Keperluan RVIZ2 (Jika belum ada)

Sebelum melancarkan visualisasi, pastikan alat sokongan URDF dan emulator *joint* dipasang pada Ubuntu 24.04 anda:

```
sudo apt update
sudo apt install ros-jazzy-joint-state-publisher-gui ros-jazzy-xacro ros-jazzy-urdf-tutorial -y
```

### Langkah 4: Lancarkan Model Menggunakan Urdf_Tutorial Launcher

Jalankan fail *launch* standard untuk memapar fail Xacro terus ke dalam persekitaran RVIZ2:

```
ros2 launch urdf_tutorial display.launch.py model:=/home/xxxx/ros2_ws/src/my_robot_description/urdf/robot.urdf.xacro
```
> Tukarkan 'xxxx' dengan nama pengguna

### Langkah 5: Konfigurasi Grafik RVIZ2 Secara Manual

Apabila tetingkap RVIZ2 berwarna kelabu gelap muncul di skrin Windows anda (menerusi WSLg), lakukan tetapan ini bagi memaparkan robot:

1.  **Fixed Frame**: Di panel kiri bawah bahagian *Global Options*, cari menu `Fixed Frame`. Tukar perkataan `map` kepada `base_link` (kemudian tekan *Enter*).

2.  **Add Robot Model**: Klik butang **`Add`** di bahagian bawah kiri tetingkap. Pilih komponen **`RobotModel`** daripada senarai paparan dan klik **`OK`**. Model badan robot berwarna biru dan roda berwarna hitam akan muncul serta-merta.

3.  **Add TF (Pepohon Rangka)**: Klik butang **`Add`** sekali lagi, pilih komponen **`TF`**, kemudian klik **`OK`**. Anda kini dapat melihat paksi koordinat X (merah), Y (hijau), dan Z (biru) pada setiap sendi robot.

### Langkah 6: Ujian Pergerakan Putaran Roda

1.  Perhatikan satu tetingkap kecil berasingan bernama **Joint State Publisher** yang mempunyai bar gelongsor (*sliders*) untuk `left_wheel_joint` dan `right_wheel_joint`.

2.  Gerakkan bar gelongsor tersebut menggunakan tetikus anda.

3.  **Hasil Jangkaan**: Roda kiri dan kanan pada model 3D di RVIZ2 akan berpusing mengikut interaksi gelongsor anda secara masa nyata, membuktikan sambungan koordinat kinematik `continuous_joint` ditulis dengan betul.

🍱 **Slot Tamat:** Sila matikan terminal RVIZ2 dengan menekan `Ctrl+C`.