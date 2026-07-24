Integrasi Sensor Virtual & Pepohon Koordinat (TF)
===========================================================

**Objektif:** Memahami kepentingan sistem koordinat robotik (TF2), mengintegrasikan penderia virtual Lidar dan Kamera pada fail Xacro, serta menganalisis ralat penjajaran (*misalignment*).

3.1 Konsep TF2 (Transform Tree)
-------------------------------

Di dalam robotik, **TF2 (Transform Tree)** ialah perpustakaan penting yang menjejaki hubungan kedudukan posisi (koordinat 3D) dan orientasi (putaran sudut) antara semua komponen robot dari masa ke masa.

-   **Sistem Koordinat Dinamik:** Apabila robot bergerak, kedudukan roda dan penderia berubah berbanding dunia luar. TF2 memastikan pusat pemprosesan robot sentiasa mengetahui koordinat Lidar, kamera, dan roda secara tepat relatif kepada badan utama (`base_link`).

-   **Struktur Pohon (Tree):** Hubungan ini berhierarki dari *Parent Link* ke *Child Link*. Sesuatu komponen hanya boleh mempunyai **satu Parent**, tetapi boleh memiliki **banyak Child**.

-   **Arah Paksi Standard ROS2:**

    -   **Paksi X (Merah):** Menghala ke hadapan robot.

    -   **Paksi Y (Hijau):** Menghala ke kiri robot.

    -   **Paksi Z (Biru):** Menghala ke atas robot.

3.2 Penambahan Penderia Virtual (Lidar & Kamera)
------------------------------------------------

Mari kita tambah komponen penderia virtual ini ke dalam fail model robot `robot.urdf.xacro` yang telah dicipta dalam Bab 2 dengan menggunakan IDE VSCode.

### A. Langkah 1: Buka Fail Xacro di VSCode

Buka terminal bersepadu VSCode dan pastikan anda berada di direktori fail:

```
cd ~/ros2_ws/src/my_robot_description/urdf/
```

### B. Langkah 2: Tambah Kod Sendi & Pautan Lidar

Masukkan kod XML berikut ke dalam fail `robot.urdf.xacro` sebelum tag penutup `</robot>`:

```xml
    <!-- PENGISYTISYHARAN DIMENSI LIDAR -->
    <xacro:property name="lidar_radius" value="0.05" />
    <xacro:property name="lidar_height" value="0.04" />

    <!-- JOINT LIDAR (Menghubungkan Chassis ke Lidar - Fixed) -->
    <joint name="laser_joint" type="fixed">
        <parent link="chassis"/>
        <child link="laser_frame"/>
        <origin xyz="0.1 0 ${chassis_height}" rpy="0 0 0"/>
    </joint>

    <!-- LINK LIDAR (Bentuk Silinder) -->
    <link name="laser_frame">
        <visual>
            <geometry>
                <cylinder radius="${lidar_radius}" length="${lidar_height}"/>
            </geometry>
            <material name="red">
                <color rgba="1.0 0.0 0.0 1.0"/>
            </material>
        </visual>
    </link>
```

### C. Langkah 3: Tambah Kod Sendi & Pautan Kamera

Masukkan pula kod XML di bawah bagi menambah kamera virtual pada bahagian hadapan robot:
```xml
    <!-- JOINT KAMERA (Fixed) -->
    <joint name="camera_joint" type="fixed">
        <parent link="chassis"/>
        <child link="camera_link"/>
        <origin xyz="${chassis_length} 0 0.08" rpy="0 0 0"/>
    </joint>

    <!-- LINK KAMERA (Bentuk Kotak Kecil) -->
    <link name="camera_link">
        <visual>
            <geometry>
                <box size="0.03 0.03 0.03"/>
            </geometry>
            <material name="black"/>
        </visual>
    </link>
```

*Simpan fail tersebut (`Ctrl + S` di VSCode).*

3.3 Analisis Ralat Reka Bentuk (Misalignment) & Semakan TF
----------------------------------------------------------

Sekiranya terdapat ralat salah jajaran (*misalignment*), kedudukan penderia Lidar atau Kamera akan kelihatan terapung atau condong pada sudut yang tidak sepatutnya di RVIZ2. Kita perlu menyemak keutuhan struktur hierarki koordinat ini.

### Langkah 4: Lancarkan Model Kemas Kini di RVIZ2

Jalankan fail *launch* semula untuk melihat perubahan model robot yang dilengkapi penderia:

```
ros2 launch urdf_tutorial display.launch.py model:=/home/xxxx/ros2_ws/src/my_robot_description/urdf/robot.urdf.xacro
```
> Tukarkan 'xxxx' dengan nama pengguna

*Di dalam RVIZ2, anda akan melihat komponen baharu: silinder merah (Lidar) di bahagian atas dan kotak hitam kecil (Kamera) di hadapan robot.*

### Langkah 5: Analisis Pepohon TF (TF2 Tools)

Untuk mengesahkan tiada pautan koordinat yang rosak, buka satu terminal WSL2 baharu dan jalankan alat diagnostik pepohon TF berikut:

```
# Pasang alat bantuan tf2_tools jika belum ada
sudo apt install ros-jazzy-tf2-tools -y

# Janjana rajah graf pepohon TF semasa
ros2 run tf2_tools view_frames
```

### Hasil Jangkaan Analisis:

1.  Arahan di atas akan menjana satu fail PDF bernama `frames.pdf` dalam direktori terminal anda.

2.  Buka fail PDF tersebut untuk melihat struktur carta alir rangka kerja koordinat.

3.  **Hierarki Betul**: `base_link` $\rightarrow$ `chassis` $\rightarrow$ `laser_frame` & `camera_link`. Jika terdapat link yang terputus (tiada garisan penyambung), ini menunjukkan terdapat kesalahan ejaan nama link pada tag `<parent>` atau `<child>` dalam kod Xacro anda.