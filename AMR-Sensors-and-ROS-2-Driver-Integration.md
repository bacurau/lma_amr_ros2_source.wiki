This module handles integration and configuration of LiDAR and IMU sensors for autonomous mobile robot (AMR) platforms using ROS 2 (Jazzy).

---

## 📦 Included Drivers

- **SICK LiDAR**: via [`sick_scan_xd`](https://github.com/SICKAG/sick_scan_xd)
- **XSENS IMU**: via [`xsens`](https://github.com/xsenssupport/Xsens_MTi_ROS_Driver_and_Ntrip_Client)
- **Velodyne Puck Lite**: via [`velodyne`](https://github.com/ros-drivers/velodyne)
- **Marvelmind Indoor GPS**: via [`marvelmind_ros2`](https://github.com/MarvelmindRobotics/marvelmind_ros2_upstream) and  [`marvelmind_ros2_msgs`](https://github.com/MarvelmindRobotics/marvelmind_ros2_msgs_upstream)

---

## 🛰️ SICK LiDAR Driver (`sick_scan_xd`)

### 🔧 Build Instructions

In the current version, the sick_scan_xd was added as a submodule to the project. 

1. **Add the Driver as a Submodule**
   ```bash
   cd ./lma_amr_ros2_source/src/amr_sensors
   git submodule add https://github.com/SICKAG/sick_scan_xd
   cd ../../
   ```

   > 📝 Only required during first-time setup or reinstallation.

2. **Build the Driver (Without LD-MRS Support)**

    `libsick_ldmrs` is only required to support LD-MRS sensors. If you do not need or want to support LD-MRS, you can skip building `libsick_ldmrs`. To build `sick_generic_caller` without LD-MRS support, switch off option `BUILD_WITH_LDMRS_SUPPORT` in `CMakeLists.txt` or call colcon with option `-DLDMRS=0`:

   ```bash
   colcon build --packages-select sick_scan_xd \
     --cmake-args " -DROS_VERSION=2" " -DLDMRS=0" \
     --event-handlers console_direct+
   ```
---

### ⚙️ Configuration

Each LiDAR device is configured through a dedicated `.launch file` containing XML-style arguments that are passed as ROS 2 launch parameters.

An example template is provided at:

```bash
   sick_scan_xd/launch/sick_tim_5xx.launch
```

#### 🔑 Key Parameters (example from `sick_back.launch`)

Some key configurable parameters are:

```xml
<arg name="hostname" default="192.200.253.206" />
<arg name="cloud_topic" default="Sick_Cloud_Back" />
<arg name="frame_id" default="Sick_Back_D_Link" />
```

- `hostname`: IP address of the device
- `cloud_topic`: Topic name where point clouds will be published
- `frame_id`: TF frame associated with the device

Additional configurable options:
- `range_min`, `range_max`
- `angle_min`, `angle_max`
- `add_transform_xyz_rpy`, etc.

> ⚠️ Each device (front/back) must have its own launch configuration, with unique IP addresses and topic names.

The current project configuration files are located at:

- `src/amr_sensors/launch/sick_front.launch`
- `src/amr_sensors/launch/sick_back.launch`

---

### 🚀 Launching Both LiDAR Devices

Use the provided launch file to start both front and back devices:

```bash
ros2 launch amr_sensors lidar.launch.py
```

This internally invokes the `sick_generic_caller` node using both launch configurations.

---

## 🧭 XSENS IMU Driver (`xsens_mti_ros2_driver` and `ntrip`)
The model being used is the MTi-680g.


### Add the Driver as a Submodule

   ```bash
   cd ./lma_amr_ros2_source/src/amr_sensors
   git submodule add https://github.com/xsenssupport/Xsens_MTi_ROS_Driver_and_Ntrip_Client
   ```


### 📦 Install Required Dependencies

```bash
sudo apt install ros-jazzy-nmea-msgs
sudo apt install ros-jazzy-mavros-msgs
```

These packages are needed for NMEA and MAVROS-compatible IMU data parsing.


### ⚙️ Configuration

There are 2 ways to set up the configurations for this sensor: [Xsens MT Manager](#xsens-mt-manager) or [ros2 parameter file (xsens_mti_node.yaml)](#ros2-parameter-file-xsens_mti_nodeyaml).

#### Xsens MT Manager
1. In the robot computer, this is already installed. You can open the software by navigating to _/home/lma/Downloads/MT_Software_Suite_linux-x64_2025.2_b20250509.1_r1744806423/MT_Software_Suite_linux-x64_2025.2/mtmanager_linux-x64_2025.2/mtmanager/linux-x64/bin/_ and executing the file mtmanager.

```
cd /home/lma/Downloads/MT_Software_Suite_linux-x64_2025.2_b20250509.1_r1744806423/MT_Software_Suite_linux-x64_2025.2/mtmanager_linux-x64_2025.2/mtmanager/linux-x64/bin/
```

```
./mtmanager
```

> [!NOTE]
> If it is not downloaded, download it at https://www.xsens.com/support/software-documentation.

2. Click on device settings

<img width="417" height="141" alt="image" src="https://github.com/user-attachments/assets/d62ce7cd-bfe1-474d-9053-74a303a0313a" />

3. Now choose the configuration you want.
**TODO: ADD THE STANDARD CONFIGURATION PHOTOS.**
> [!IMPORTANT]
> The baudrate should be set to 2.000.000.



#### Ros2 Parameter file (xsens_mti_node.yaml)
The parameter file is called xsens_mti_node.yaml. The original file is in _amr_sensors/Xsens_MTi_ROS_Driver_and_Ntrip_Client/src/xsens_mti_ros2_driver/param/xsens_mti_node.yaml_, make a copy that you can edit.
For the alterations to take place, one parameter has to be set true and the ros2 project needs to be rebuilt.

```
enable_deviceConfig: true
``` 
Change the parameters however you see fit.
Example:
[xsens_mti_node.yaml.txt](https://github.com/user-attachments/files/30941515/xsens_mti_node.yaml.txt)
> [!NOTE]
> This is a yaml file. The .txt allows the upload in the wiki.

### Launching

1. To launch the imu node, use the launch file amr_sensors/amr_sensors/imu.launch.py. If it does not exist, create it. It is important to note that the node receives parameters.
Example of the node creation:
```
    parameters_file_path = Path(get_package_share_directory('amr_sensors'), 'param', 'xsens_params.yaml')
    xsens_mti_node = Node(
            package='xsens_mti_ros2_driver',
            executable='xsens_mti_node',
            name='xsens_mti_node',
            output='screen',
            parameters=[parameters_file_path],
            arguments=[]
            )
```

2. ``` ros2 launch amr_sensors imu.launch.py ```




---

## :cyclone: Velodyne Puck Lite driver (`velodyne`)

> [!WARNING]
> The back left velodyne is not working, even though the error is ```velodyne poll timeout```, the solution presented on this wiki has not worked.

First, setup the internet configurations for the velodyne. Access [Setting up the velodynes](Setting-up-the-velodynes).

### 🔧 Build Instructions
1. **Add the Driver as a Submodule**
   ```bash
   cd ./lma_amr_ros2_source/src/amr_sensors
   git submodule add https://github.com/ros-drivers/velodyne.git
   ```

#### Single velodyne
In the current version, the velodyne was added as a submodule to the project. 

1. Make a copy of the file velodyne/velodyne/launch/VLP16-velodyne_driver_node-params.yaml and change the configuration.
This copy should be inserted in amr_sensors/amr_sensors/param/. The important parameters are: 

- device_ip: ipv4 of a velodyne
- port: udp port to be used
- frame_id: frame used in your urdf file (if you don't have one, use the standard frame "velodyne")

Example:

```
velodyne_driver_node:
    ros__parameters:
        device_ip: 192.200.253.202
        gps_time: false
        time_offset: 0.0
        enabled: true
        read_once: false
        read_fast: false
        repeat_delay: 0.0
        frame_id: Velodyne_Back_Left_D_Link
        model: VLP16
        rpm: 600.0
        port: 2369
        timestamp_first_packet: false
```


2. Make a copy of the launch file velodyne/velodyne/launch/velodyne-all-nodes-VLP16-launch.py and change the parameters file name inside the launch file.

3. Run the launch file. Example:

```
ros2 launch amr_sensors my_copy_of_velodyne-all-nodes-VLP16-launch.py
```


#### Multiple velodynes
In our project, we have 2 velodynes. This is how it was set up:

1. Make 2 copies of the file velodyne/velodyne/launch/VLP16-velodyne_driver_node-params.yaml and change the configuration for each one.
Each copy should be inserted in amr_sensors/amr_sensors/param/. The important parameters are: 

- device_ip: ipv4 of a velodyne
- port: udp port to be used
- frame_id: frame used in your urdf file (if you don't have one, use the standard frame "velodyne")

Example:

```
/velodyne_back_left/velodyne_driver_node:
    ros__parameters:
        device_ip: 192.200.253.202
        gps_time: false
        time_offset: 0.0
        enabled: true
        read_once: false
        read_fast: false
        repeat_delay: 0.0
        frame_id: Velodyne_Back_Left_D_Link
        model: VLP16
        rpm: 600.0
        port: 2369
        timestamp_first_packet: false
```

3. Create a main and a secundary launch for the velodyne, the main launch should call the secundary launch with different namespaces. The secundary file is a copy of  velodyne/velodyne/launch/velodyne-all-nodes-VLP16-launch.py. However, this file needs to be edited to receive launch arguments for the namespace and file path of the parameters file (velodyne_back_left_params.yaml)

4. Launch the velodyne main launch file velodyne_launch.py.

```
ros2 launch amr_sensors velodyne_launch.py
```

### Troubleshooting: _Velodyne poll timeout()_
Go to the page [Setting up the velodynes](#Setting-up-the-velodynes) and check the setup for the firewall ufw.


## :world_map: Marvelmind driver (`marvelmind_ros2_msgs` and `https://github.com/MarvelmindRobotics/marvelmind_ros2_upstream`)

First, access the page [Marvelmind setup](Marvelmind-setup) to configure the marvelmind setup. Then, comeback to this page.

### Add the Drivers as Submodules

   ```bash
   cd ./lma_amr_ros2_source/src/amr_sensors
   git submodule add https://github.com/MarvelmindRobotics/marvelmind_ros2_upstream
   git submodule add https://github.com/MarvelmindRobotics/marvelmind_ros2_msgs_upstream
   ```

The integration between ros2 and marvelmind is clearly explained in https://marvelmind.com/downloads/marvelmind_ROS2.pdf. If the link is not working use this file: [marvelmind_ROS2.pdf](https://github.com/user-attachments/files/30941792/marvelmind_ROS2.pdf). This file also explains what some of the topics are, but not all of them.

> [!NOTE]
> If you are using 2 mobile beacons, you will see the topic _hedge_pos_ang_ change the address between the 2 beacons.


### Troubleshooting: _Error: unable to open serial connection (possibly serial port is not available)_

You can encounter this error:

<img width="1110" height="190" alt="image" src="https://github.com/user-attachments/assets/634e76d7-cfd3-4659-bd95-7423e03d85fd" />

This is can be caused by 2 issues:
1. Not giving proper permissions to access the port being used by marvelmind. Solutions: Add user to dialout group (linux) or give temporary permission with ```chmod 0777 /dev/ttyACM0```. Your port might not be ttyACM0.
2. The port is not /dev/ttyACM0. Solution: Change the port name in the config file (marvelmind/src/marvelmind_ros2_upstream/config/marvelmind_ros2_config.yaml). Parameters to change: marvelmind_ros2.ros__parameters.marvelmind__tty_filename and marvelmind_api_ros2.ros__parameters.marvelmind__tty_filename.



## 📂 Repository Structure



```
lma_amr_ros2_source/src/amr_sensors/
├── amr_sensors
|   ├── CMakeLists.txt
|   ├── launch
|   │   ├── imu.launch.py
|   │   ├── lidar.launch.py
|   │   ├── secondary_launchs
|   │   │   ├── sick_back.launch
|   │   │   ├── sick_front.launch
|   │   │   └── velodyne_VLP16_individual_launch.py
|   │   ├── sensors_main_launch.py
|   │   └── velodyne_launch.py
|   ├── package.xml
|   └── param
|       ├── velodyne_back_left_params.yaml
|       ├── velodyne_front_right_params.yaml
|       └── xsens_params.yaml
|
├── sick_scan_xd ← Git submodule
├── velodyne ← Git submodule
└── Xsens_MTi_ROS_Driver_and_Ntrip_Client ← Git submodule
```
---






## ✅ Notes

- Compatible with **ROS 2 Jazzy**.
- Ensure network access to LiDAR devices (correct `hostname` setting).
- Each device should publish to a unique topic and frame ID.

---

## 📞 Support

For additional configuration examples and troubleshooting:
- SICK SCAN XD Docs: [https://github.com/SICKAG/sick_scan_xd](https://github.com/SICKAG/sick_scan_xd)
- XSENS ROS Drivers: [https://github.com/xsens](https://github.com/xsens)
- Velodyne ROS Drivers: [https://github.com/ros-drivers/velodyne](https://github.com/ros-drivers/velodyne)
