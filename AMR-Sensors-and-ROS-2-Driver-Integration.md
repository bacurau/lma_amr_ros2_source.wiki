This module handles integration and configuration of LiDAR and IMU sensors for autonomous mobile robot (AMR) platforms using ROS 2 (Jazzy).

---

## 📦 Included Drivers

- **SICK LiDAR**: via [`sick_scan_xd`](https://github.com/SICKAG/sick_scan_xd)
- **XSENS IMU**: via [`xsens`](https://github.com/xsenssupport/Xsens_MTi_ROS_Driver_and_Ntrip_Client)
- **Velodyne Puck Lite**: via [`velodyne`](https://github.com/ros-drivers/velodyne)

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
The parameter file is called xsens_mti_node.yaml. Change the parameters however you see fit (**TODO: Upload a working version of this file**).
For the alterations to take place, one parameter has to be set true and the ros2 project needs to be rebuilt.

```
enable_deviceConfig: true
``` 


---

## :cyclone: Velodyne Puck Lite driver (`velodyne`)

First, setup the internet configurations for the velodyne. Access [Setting up the velodynes](Setting-up-the-velodynes).

### 🔧 Build Instructions for single velodyne
In the current version, the velodyne was added as a submodule to the project. 

1. **Add the Driver as a Submodule**
   ```bash
   cd ./lma_amr_ros2_source/src/amr_sensors
   git submodule add https://github.com/ros-drivers/velodyne.git
   ```
2. Change the configurations in the file velodyne/velodyne/launch/VLP16-velodyne_driver_node-params.yaml.
The important parameters are: 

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

3. Launch the ros2 file velodyne/velodyne/launch/velodyne-all-nodes-VLP16-launch.py. This is the file because we are using Velodyne Puck Lite.

```
ros2 launch velodyne velodyne-all-nodes-VLP16-launch.py
```

### 🔧 Build Instructions for multiple velodynes
In our project, we have 2 velodynes. This is how it was set up:
1. **Add the Driver as a Submodule**
   ```bash
   cd ./lma_amr_ros2_source/src/amr_sensors
   git submodule add https://github.com/ros-drivers/velodyne.git
   ```
2. Make n copies of the file velodyne/velodyne/launch/VLP16-velodyne_driver_node-params.yaml and change the configuration for each one.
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

### Troubleshooting

If you are receiving the error ``` Velodyne poll timeout() ``` or no data is arriving, this might mean that the firewall (ufw) is blocking the sensor data. First, check if ufw is active and what rules are being applied.

1.

```
sudo ufw status verbose
```
<img width="949" height="98" alt="image" src="https://github.com/user-attachments/assets/f5adae5d-2af6-4b9b-b5f2-39de289bc474" />


Now, add 2 rules to your ufw:

  2. Allows enp2s0 (ethernet cable) communication from the ipv4: 192.200.253.202 and port 2368 to the ip 192.200.253.14 and port 2369 with udp.

```
 sudo ufw allow in on enp2s0 from 192.200.253.202 port 2368 to 192.200.253.14 port 2369 proto udp
```
  3. Allows enp2s0 (ethernet cable) communication from the ipv4: 192.200.253.204 and port 2368 to the ip 192.200.253.14 and port 2370 with udp.
```
sudo ufw allow in on enp2s0 from 192.200.253.204 port 2368 to 192.200.253.14 port 2370 proto udp
```

<img width="942" height="200" alt="image" src="https://github.com/user-attachments/assets/9548a962-52e7-4e30-94df-6edcddc103f4" />
 

> [!NOTE]
> If none of these rules work, you can deactivate the firewall with ``` ufw disable ``` to see if it works. This is not recommended. However, 
> if it works, check if the IPV4s match the correct ones (the IPV4s values might have changed) and check if some added rule is not blocking 
> this traffic.
> To reactivate the firewall: ``` ufw enable ```.

> [!NOTE]
> To delete a rule, check their numbers with ```sudo ufw status numbered ``` and then ``` sudo ufw delete $RULE_NUMBER ```.
> Example: ``` sudo ufw delete 1 ```.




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
