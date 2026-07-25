Simulasi Fizik dalam Dunia Gazebo
===========================================
**Objektif:** Memahami perbezaan antara RVIZ2 dan Gazebo, mengintegrasikan plugin kawalan *Differential Drive*, memandu robot secara manual menggunakan papan kekunci, dan memaparkan data Lidar.

4.1 Pengenalan Simulator Gazebo: RVIZ2 vs Gazebo
------------------------------------------------

Sebelum memulakan amali simulasi, pembangun ROS2 perlu memahami perbezaan fungsi antara dua alatan utama ini:

| **Aspek** | **👁️ RVIZ2 (Alat Visualisasi Data)** | **🌍 Gazebo Harmonic (Simulator Fizik)** |
| --- | --- | --- |
| **Fungsi Utama** | Memaparkan data yang dilihat dan difahami oleh robot (peta, *laser scan*, imej kamera). | Mensimulasikan dunia nyata virtual termasuk impak graviti, geseran permukaan, dan pelanggaran objek. |
| **Interaksi Fizik** | **Tiada pengiraan fizik.** Robot tidak akan jatuh jika diletakkan di awang-awangan. | **Mempunyai enjin fizik** (secara maya menggunakan **DART** ⚙️). Robot boleh terbalik, menggelongsor, atau melanggar dinding. |
| **Integrasi ROS 2** | Membaca topik ROS 2 secara terus melalui infrastruktur ROS 2 Jazzy. | Memerlukan pemalam (plugin) **`ros_gz_bridge`** 🌉 untuk menterjemahkan topik antara Gazebo Harmonic dan ROS 2 Jazzy. |
| **Penggunaan** | Memeriksa sama ada algoritma navigasi (Nav2) atau sensor berfungsi dengan betul. | Menguji tindak balas robot dalam persekitaran maya sebelum turun ke perkakasan sebenar. |


4.2 Pemasangan Plugin Gazebo Harmonic (Differential Drive)
-----------------------------------------------------

Agar model robot 2WD kita boleh digerakkan di dalam enjin fizik Gazebo Harmonic, kita memerlukan komponen pemandu virtual. Palam masuk **`gz-sim-diff-drive-system`** bertindak menterjemah perintah pergerakan roda kepada putaran motor roda kiri dan kanan.

### 📝 Langkah 1: Tambah Sifat Fizik & Makro Inersia pada Xacro

Setiap *link* (*chassis* dan roda) wajib mempunyai tag `<collision>` dan `<inertial>` agar enjin fizik Gazebo Harmonic (DART) dapat mengira berat dan perlanggaran objek.

Makro pengiraan inersia dalam fail Xacro kekal sama:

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

### 📝 Langkah 2: Tambah Kod Palam Masuk Differential Drive (Format Harmonic)

Masukkan tag konfigurasi palam masuk Gazebo ini sebelum tag penutup `</robot>`. Perhatikan penggunaan sintaks `gz-sim-diff-drive-system`:

```xml
<gazebo>
    <plugin filename="gz-sim-diff-drive-system" name="gz::sim::systems::DiffDrive">
        <!-- Roda Maklumat -->
        <left_joint>left_wheel_joint</left_joint>
        <right_joint>right_wheel_joint</right_joint>
        <wheel_separation>0.34</wheel_separation>
        <wheel_radius>0.1</wheel_radius> <!-- Nota: Harmonic menggunakan jejari (radius), bukannya diameter -->

        <!-- Had Batasan -->
        <max_linear_acceleration>10.0</max_linear_acceleration>
        <min_linear_acceleration>-10.0</min_linear_acceleration>
        <max_angular_acceleration>5.0</max_angular_acceleration>
        <min_angular_acceleration>-5.0</min_angular_acceleration>

        <!-- Topik Dalaman Gazebo -->
        <topic>/cmd_vel</topic>
        <odom_topic>/odom</odom_topic>
        <tf_topic>/tf</tf_topic>
        <frame_id>odom</frame_id>
        <child_frame_id>base_link</child_frame_id>
        <odom_publisher_frequency>30</odom_publisher_frequency>
    </plugin>
</gazebo>
```
*Simpan fail tersebut (`Ctrl + S`)*.

4.3 Pemanduan Manual Robot di Gazebo
------------------------------------

### 📝 Langkah 3: Lancarkan Simulator Gazebo Bersama Model Robot

1.  Bina semula pakej anda:

```bash
cd ~/ros2_ws
colcon build --packages-select my_robot_description
source install/setup.bash
```

2.  Lancarkan persekitaran kosong Gazebo Harmonic:

```bash
ros2 launch ros_gz_sim gz_sim.launch.py gz_args:='-r empty.sdf'
```

*(Nota: Parameter `-r` memastikan simulasi terus berjalan (play) secara automatik).*

3.  Buka terminal baharu dan masukkan (*spawn*) model robot anda menggunakan düğum (*node*) **`ros_gz_sim create`**:

```bash
ros2 run ros_gz_sim create -topic robot_description -name my_robot
```

### 📝 Langkah 4: Jalankan Jambatan Topik (Bridge) & Kawal Robot

Oleh kerana Gazebo Harmonic dan ROS 2 Jazzy menggunakan sistem komunikasi yang berbeza, kita **wajib** menjalankan jambatan `ros_gz_bridge` supaya arahan pergerakan `/cmd_vel` dapat dihantar ke Gazebo.

1.  Buka terminal baharu dan jalankan jambatan topik `/cmd_vel`:

```bash
ros2 run ros_gz_bridge parameter_bridge /cmd_vel@geometry_msgs/msg/Twist@gz.msgs.Twist
```

2.  Buka satu lagi terminal baharu untuk menjalankan *node* teleoperasi papan kekunci:

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

**Cara Mengawal:**

-   **`i`** : Bergerak ke hadapan

-   **`k`** : Berhenti / Brek

-   **`j`** : Pusing ke kiri

-   **`l`** : Pusing ke kanan

-   **`<space>`** : Bertenang/Berhenti serta-merta

4.4 Maklum Balas Sensor Masa Nyata (Lidar di RVIZ2)
---------------------------------------------------

### 📝 Langkah 5: Jambatan Topik Lidar (`/scan`) dan Transformasi (`/tf`)

Supaya data Lidar dan kedudukan robot boleh dibaca oleh RVIZ2, kita perlu menambah topik `/scan` dan `/tf` ke dalam jambatan `ros_gz_bridge`.

Gantikan perintah jambatan di Langkah 4 dengan perintah lengkap ini (atau jalankan di terminal jambatan):

```bash
ros2 run ros_gz_bridge parameter_bridge\
  /cmd_vel@geometry_msgs/msg/Twist@gz.msgs.Twist\
  /scan@sensor_msgs/msg/LaserScan@gz.msgs.LaserScan\
  /tf@tf2_msgs/msg/TFMessage@gz.msgs.Pose_V
```

| **Topik ROS 2** | **Jenis Mesej ROS 2** | **Jenis Mesej Gazebo Harmonic** | **Fungsi** |
| --- | --- | --- | --- |
| **`/cmd_vel`** 🚗 | `geometry_msgs/msg/Twist` | `gz.msgs.Twist` | Menghantar arahan pergerakan ke Gazebo |
| **`/scan`** 📡 | `sensor_msgs/msg/LaserScan` | `gz.msgs.LaserScan` | Menghantar data Lidar ke RVIZ2 |
| **`/tf`** 📐 | `tf2_msgs/msg/TFMessage` | `gz.msgs.Pose_V` | Menghantar koordinat/kedudukan robot |

Semak sama ada topik `/scan` wujud di ROS 2:

```bash
ros2 topic list
```

### 📝 Langkah 6: Visualisasi Data Lidar di RVIZ2

1.  Buka RVIZ2:

```bash
ros2 run rviz2 rviz2
```

1.  Tukar **Fixed Frame** daripada `map` kepada `odom` atau `base_link`.

2.  Klik **Add** ➕ -> Pilih **LaserScan** -> Klik **OK**.

3.  Setkan **Topic** kepada `/scan`.

4.  Tukar **Size (m)** kepada **`0.03`** meter.

**Hasil Jangkaan:** Anda akan melihat titik-titik imbasan Lidar terpapar di RVIZ2 yang bergerak seiring dengan pergerakan robot di Gazebo Harmonic.

4.5: Automasi Simulasi Menggunakan Fail Pelancar (Launch File)
---------------------------------------------------

Bandingkan kaedah manual sebelum ini dengan skrip pelancar automatik. Kita akan mencipta fail `launch/gazebo.launch.py` dalam pakej `my_robot_description`.

### 📝 Langkah 1: Cipta Fail `launch/gazebo.launch.py`

Bina fail baharu bernama `gazebo.launch.py` di dalam direktori `launch/` dan masukkan skrip berikut:

```python
import os
from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch.actions import IncludeLaunchDescription
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch_ros.actions import Node
import xacro

def generate_launch_description():

    package_name = 'my_robot_description'

    # 1. Memproses Fail Xacro / URDF
    pkg_share = get_package_share_directory(package_name)
    xacro_file = os.path.join(pkg_share, 'description', 'robot.urdf.xacro')
    robot_description_config = xacro.process_file(xacro_file)
    robot_description = {'robot_description': robot_description_config.toxml()}

    # 2. Node Robot State Publisher
    node_robot_state_publisher = Node(
        package='robot_state_publisher',
        executable='robot_state_publisher',
        output='screen',
        parameters=[robot_description]
    )

    # 3. Lancarkan Gazebo Harmonic (ros_gz_sim)
    gazebo = IncludeLaunchDescription(
        PythonLaunchDescriptionSource(
            os.path.join(get_package_share_directory('ros_gz_sim'), 'launch', 'gz_sim.launch.py')
        ),
        launch_arguments={'gz_args': '-r empty.sdf'}.items()
    )

    # 4. Spawner Robot di Gazebo
    spawn_entity = Node(
        package='ros_gz_sim',
        executable='create',
        arguments=['-topic', 'robot_description', '-name', 'my_robot'],
        output='screen'
    )

    # 5. Jambatan Topik ROS 2 - Gazebo Harmonic (Bridge)
    bridge = Node(
        package='ros_gz_bridge',
        executable='parameter_bridge',
        arguments=[
            '/cmd_vel@geometry_msgs/msg/Twist@gz.msgs.Twist',
            '/scan@sensor_msgs/msg/LaserScan@gz.msgs.LaserScan',
            '/tf@tf2_msgs/msg/TFMessage@gz.msgs.Pose_V'
        ],
        output='screen'
    )

    # 6. Jalankan RVIZ2
    rviz = Node(
        package='rviz2',
        executable='rviz2',
        output='screen'
    )

    return LaunchDescription([
        node_robot_state_publisher,
        gazebo,
        spawn_entity,
        bridge,
        rviz
    ])

```

### 📝 Langkah 2: Kemas Kini `setup.py`

Pastikan folder `launch/` dipasang (*installed*) dengan memasukkan baris berikut dalam fail konfigurasi pembinaan anda:

Jika menggunakan `setup.py`:

```python
import os
from glob import glob

# Di dalam data_files:
(os.path.join('share', package_name, 'launch'), glob('launch/*.launch.py')),

```

### 📝 Langkah 3: Bina dan Lancarkan Simulasi

Buka terminal dan jalankan satu arahan ini sahaja:

```bash
cd ~/ros2_ws
colcon build --packages-select my_robot_description
source install/setup.bash

# Lancarkan kesemua komponen serentak!
ros2 launch my_robot_description gazebo.launch.py

```

**Hasil Jangkaan:**

1.  Gazebo Harmonic akan terbuka bersama persekitaran kosong.

2.  Model robot 2WD akan dimasukkan secara automatik.

3.  RVIZ2 akan terbuka dan bersedia membaca topik `/scan` dan `/tf`.

4.  Jambatan topik sedia menerima arahan `/cmd_vel`.