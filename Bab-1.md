Pengenalan kepada Ekosistem ROS2 Jazzy & WSL2
=======================================================

**Objektif:** Memahami seni bina ROS2 Jazzy, konfigurasi grafik (GUI) pada WSL2, penyediaan ruang kerja robotik (Workspace), dan asas arahan komunikasi terminal (Command Line Interface (CLI)).

1.1 Pengenalan ROS2 Jazzy Jalisco
---------------------------------

Ekosistem **ROS (Robot Operating System)** telah melalui fasa evolusi yang besar untuk memenuhi kehendak industri robotik moden (IR4.0).

### A. Evolusi ROS1 kepada ROS2

-   **ROS1 (Kekurangan Master Node):** ROS1 bergantung sepenuhnya pada satu pusat kawalan tunggal yang dipanggil `roscore` (*Master Node*). Jika `roscore` tergendala atau lumpuh, keseluruhan jaringan komunikasi robot akan terputus. ROS1 juga tidak direka untuk rangkaian wayarles yang tidak stabil atau sistem multi-robot.

-   **ROS2 (Seni Bina Teragih DDS):** ROS2 menyingkirkan *Master node*. Komunikasi antara komponen robot dilakukan secara terus-menerus (*peer-to-peer*) menggunakan standard industri global yang dipanggil **DDS (Data Distribution Service)** sebagai lapisan *middleware*. Ini memastikan sistem lebih selamat, pantas, mempunyai kependaman rendah (*low latency*), dan kalis terhadap kegagalan tunggal (single-failure-proof).

### B. Versi ROS2 Jazzy Jalisco

-   **Jazzy Jalisco** ialah versi *Long Term Support* (LTS) ROS2 yang dikeluarkan pada tahun 2024.

-   Ditetapkan secara rasmi untuk berjalan pada sistem operasi **Ubuntu 24.04 LTS (Noble Numbat)**.

-   Membawa peningkatan prestasi pengurusan memori, kestabilan pemandu simulasi Gazebo, serta sokongan penuh untuk pemetaan/navigasi terkini dalam industri robotik.

1.2 Pengoptimuman WSL2 untuk Robotik
------------------------------------

Bagi mengelakkan kekangan kaedah *dual-boot* yang rumit, kita menggunakan **WSL2 (Windows Subsystem for Linux)** yang membolehkan persekitaran Linux Ubuntu berjalan secara natif di dalam Windows 11.

### A. Mengapa WSL2?

-   **Akses Pantas:** Anda boleh mengekalkan persekitaran kerja Windows tetapi masih mempunyai akses penuh terminal Linux berprestasi tinggi.

-   **Sistem Grafik WSLg:** Versi WSL2 terkini menyertakan **WSLg** (Windows Subsystem for Linux GUI). Ciri ini membolehkan paparan aplikasi X-Server/grafik Linux dipaparkan terus ke desktop Windows secara automatik tanpa memerlukan perisian pihak ketiga. Ini penting untuk memaparkan alat robotik 3D seperti RVIZ2 (untuk melihat data robot secara grafik) dan Gazebo.

### B. Semakan Grafik & ROS2 di Terminal WSL2

Untuk memastikan grafik berfungsi dengan betul di terminal Ubuntu anda, jalankan arahan berikut:

```
# Menguji paparan grafik asas (aplikasi mata bergerak akan keluar jika sukses)
xeyes

# Menyemak pemasangan persekitaran ROS2 Jazzy
ros2 --help
```

### C. Langkah Pemasangan WSL2 & Ubuntu 24.04 LTS
Sebelum memulakan pemasangan, pastikan fungsi **Virtualization (VT-x)** telah diaktifkan di dalam BIOS laptop anda dan anda menggunakan **Windows 11**.

1.  **Aktifkan Ciri Windows Features (Jika belum diaktifkan):**
    Buka *PowerShell* sebagai Administrator pada Windows, dan jalankan arahan berikut untuk mengaktifkan fungsi WSL dan Virtual Machine:
    ```
    dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
    dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
    ```
    *Sila mulakan semula (restart) laptop anda selepas proses ini selesai.*

2.  **Pasang Ubuntu 24.04 LTS Menggunakan Terminal:**
    Buka *Command Prompt* atau *PowerShell* (biasa), kemudian taip arahan berikut untuk melihat senarai pengedaran (distro) Linux yang tersedia:

    ```
    wsl --list --online
    ```

    Pasang versi Ubuntu 24.04 secara spesifik dengan arahan ini:
    ```
    wsl --install -d Ubuntu-24.04
    ```
    *Tunggu sehingga tetingkap terminal Linux hitam muncul. Anda akan diminta untuk memasukkan **Username** dan **Password** baharu untuk persekitaran Ubuntu anda.*

3.  **Kemas Kini Rangkaian Ubuntu:**
    Di dalam terminal Ubuntu yang baharu, pastikan semua repositori sistem dikemas kini ke versi terkini sebelum memasang ROS2:

    ```
    sudo apt update && sudo apt upgrade -y
    ```

### D. Langkah Pemasangan ROS2 Jazzy Jalisco

Pemasangan ROS2 Jazzy memerlukan tetapan repositori rasmi Open Robotics pada Ubuntu 24.04. Ikuti langkah-langkah di bawah:

1.  **Tetapkan Lokal (Locale) Sistem:**

    Pastikan sistem Linux anda menyokong pengekodan UTF-8 untuk mengelakkan ralat komunikasi aksara pada ROS2:

    ```
    sudo apt update && sudo apt install locales
    sudo locale-gen en_US en_US.UTF-8
    sudo update-locale lc_all=en_US.UTF-8 lang=en_US.UTF-8
    export LANG=en_US.UTF-8
    ```

2.  **Masukkan Repositori Rasmi ROS2 (APT Repository):**

    Anda perlu menambah kunci keselamatan (GPG key) dan pautan repositori ROS2 ke dalam sistem pengurusan pakej Ubuntu:

    ```
    # 1. Pasang alat keperluan asas
    sudo apt install software-properties-common-y
    sudo add-apt-repository universe

    # 2. Tambah kunci GPG ROS2
    sudo apt update && sudo apt install curl -y
    sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg

    # 3. Tambah repositori ke senarai sumber sistem
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.distro-info/ros2.list > /dev/null
    ```

3.  **Pasang Pakej Penuh ROS2 Jazzy Desktop (Disyorkan):** Lakukan kemas kini senarai pakej sekali lagi, kemudian pasang versi **Desktop** yang merangkumi semua alat visualisasi penting seperti RVIZ2:

    ```
    sudo apt update
    sudo apt upgrade -y
    sudo apt install ros-jazzy-desktop -y
    ```

4.  **Pasang Alat Kompilasi & Pembangunan (Colcon & Pakej Tambahan):** Untuk membolehkan peserta membina fail workspace dan mengurus projek robotik mereka nanti, pasang alat `colcon` serta compiler penting:

    ```
    sudo apt install python3-colcon-common-extensions python3-rosdep ros-jazzy-rmw-cyclonedds-cpp -y
    ```

5.  **Pengaktifan Automatik Persekitaran ROS2 (Environment Setup):**

    Bagi mengelakkan peserta terpaksa mengaktifkan ROS2 secara manual setiap kali terminal dibuka, masukkan arahan *source* terus ke dalam fail `.bashrc`:

    ```
    echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
    source ~/.bashrc
    ```

### E. Pengesahan Pemasangan Sukses
Buka terminal WSL2 yang baharu dan taip arahan ini untuk memastikan persekitaran ROS2 Jazzy telah sedia digunakan:
```
printenv | grep ROS
```
Jika output memaparkan `ROS_DISTRO=jazzy` dan `ROS_VERSION=2`, bermakna laptop anda sudah sedia untuk peringkat amali seterusnya!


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

Ikuti langkah terminal ini untuk menyediakan ruang kerja kursus (course workspace) anda:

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

Komunikasi dalam rangkaian ROS2 berasaskan konsep modulariti dan rangkaian teragih (distributed networks).

### A. Konsep Asas Elemen ROS2

-   **Nodes:** Unit pemprosesan (seumpama program mini atau ejen) yang melakukan tugas khusus (contoh: satu node membaca data Lidar, satu node lagi mengawal motor roda).

-   **Topics:** Saluran paip maklumat digital bertindak berasaskan model *Publisher-Subscriber* (Penerbit-Pelanggan). Node Penerbit akan menghantar data ke topik, manakala Node Pelanggan akan mendengar data daripada topik tersebut.

```mermaid
flowchart LR
    A[Node Penerbit] -- Menerbitkan Mesej --> B(/nama_topik)
    B -- Melanggan Mesej --> C[Node Pengguna]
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
    *Arahan ini memaparkan senarai penuh topik yang diterbitkan (published) atau dilanggan (subscribed) oleh node tersebut*.


1.5 Integrasi Visual Studio Code (VSCode) sebagai IDE
------------------------------------

Untuk memudahkan proses penulisan kod URDF, Xacro, dan skrip ROS2, kita akan menggunakan VSCode yang disambungkan terus ke dalam sistem WSL2 Windows 11 anda. Ini membolehkan anda menulis kod menggunakan antaramuka Windows yang mesra pengguna, manakala fail kod tersebut disimpan dan dikompilasi terus di dalam Linux Ubuntu.

#### Langkah 1: Pasang VSCode pada Windows 11

1.  Muat turun dan pasang **VSCode** versi Windows melalui laman rasmi [code.visualstudio.com](https://code.visualstudio.com/).

2.  Semasa proses pemasangan, pastikan anda menanda (*tick*) pilihan **"Add to PATH"** supaya VSCode boleh dipanggil terus dari terminal Linux.

#### Langkah 2: Pasang Extension "WSL" di VSCode

1.  Buka aplikasi VSCode di Windows anda.

2.  Klik pada ikon **Extensions** di panel sebelah kiri (atau tekan `Ctrl + Shift + X`).

3.  Cari extension bernama **"WSL"** (diterbitkan oleh Microsoft) dan klik **Install**.

    > 💡 *Extension ini adalah jambatan utama yang membolehkan VSCode Windows mengakses sistem fail Ubuntu di dalam WSL2 secara lancar.*

#### Langkah 3: Membuka Ruang Kerja (Workspace) dari Terminal Ubuntu

1.  Buka terminal WSL2 Ubuntu anda.

2.  Masuk ke dalam folder workspace ROS2 yang telah dicipta dalam Bab 1.3:

    ```
    cd ~/ros2_ws
    ```

3.  Lancarkan VSCode terus dari terminal Linux dengan menaip arahan ini:
    ```
    code .
    ```

4.  **Hasil Jangkaan:** Aplikasi VSCode Windows akan terbuka secara automatik. Perhatikan pada bucu bawah sebelah kiri fail VSCode anda---terdapat bar kecil berwarna biru/hijau yang tertulis **"WSL: Ubuntu-24.04"**, menandakan VSCode anda kini sedang beroperasi di dalam persekitaran Linux!

#### Langkah 4: Konfigurasi VSCode Extensions Khusus untuk ROS2 Developer

Setelah VSCode anda terhubung ke persekitaran `WSL: Ubuntu-24.04`, anda perlu memasang beberapa *extensions* penting. Buka bahagian **Extensions** (`Ctrl + Shift + X`) dan pastikan anda memasangnya di bawah bahagian **"Install in WSL: Ubuntu-24.04"**.

#### 1\. ROS2 (oleh *Toby* atau *Common Robotics Tools*)

-   **Fungsi:** Ini adalah pengganti utama kepada extension Microsoft lama yang telah ditamatkan. Ia direka khusus untuk menyokong ekosistem ROS2 moden. Extension ini membantu mengesan distro aktif (ROS2 Jazzy), menguruskan *autocompletion* untuk arahan CLI ROS2, memberikan sokongan untuk fail *launch* Python, serta memudahkan proses memantau topik secara terus dalam IDE.

-   **Cara Tetapan:** Cari `ROS2` pada ruangan carian dan pilih extension yang mempunyai penilaian komuniti terbaik untuk ROS2, kemudian klik **Install**.

#### 2\. C/C++ (oleh Microsoft) & Pylance (oleh Microsoft)

-   **Fungsi:** ROS2 menyokong sepenuhnya penulisan kod berasaskan C++ (`rclcpp`) dan Python (`rclpy`). Dua *extension* ini menyediakan fungsi *Auto-Completion*, *Code Navigation* (Go to Definition), dan semakan ralat taip (*syntax checking*) semasa anda menulis skrip *nodes*.

-   **Cara Tetapan:** Cari `C/C++` dan `Pylance` kemudian klik **Install**.

#### 3\. XML (oleh Red Hat) & URDF (oleh smilerobotics)

-   **Fungsi:** Fail pemodelan robot seperti URDF dan Xacro ditulis berasaskan format XML[cite: 1, 2].

    -   **XML (Red Hat):** Membantu menyusun kod XML secara kemas (*formatting*) serta menandakan tag XML yang rosak atau belum ditutup.

    -   **URDF:** Memberikan sokongan khas *syntax highlighting* (pewarnaan kod) untuk tag khusus robotik seperti `<link>`, `<joint>`, `<visual>`, dan `<collision>`.

-   **Konfigurasi Tambahan (Penting untuk Xacro):**

    Secara lalai, VSCode tidak mengenali fail `.xacro` sebagai fail XML. Untuk membetulkannya:

    1.  Buka *Settings* (`Ctrl + ,`).

    2.  Cari **"Files: Associations"**.

    3.  Klik **Add Item**.

    4.  Masukkan **Item**: `*.xacro` dan **Value**: `xml`. Fail Xacro anda kini akan diwarnakan dengan betul secara automatik!

#### 4\. CMake Tools (oleh Microsoft) & Colcon Tasks (oleh *bradanlane*)

-   **Fungsi:**

    -   **CMake Tools:** Membantu VSCode memahami *dependencies* pakej robotik berasaskan C++ yang menggunakan sistem pembinaan `CMakeLists.txt`.

    -   **Colcon Tasks:** Membolehkan anda menjalankan proses kompilasi `colcon build` terus daripada *Task Runner* VSCode tanpa perlu menaipnya secara manual di terminal setiap masa.

### 🛠️ Tip Penggunaan Terminal ROS2 di Dalam VSCode

Daripada menggunakan terminal Ubuntu luaran yang berasingan, anda boleh menggunakan terminal bersepadu di dalam VSCode:

1.  Tekan `Ctrl + `` (butang *backtick* di bawah *Esc*) untuk membuka terminal terbina dalam VSCode.

2.  Terminal ini secara automatik berada dalam persekitaran Linux WSL2 anda, membolehkan anda terus menaip arahan seperti `colcon build` atau `ros2 run` sambil melihat kod anda pada skrin yang sama!