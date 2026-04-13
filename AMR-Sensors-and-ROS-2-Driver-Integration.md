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
The parameter file is called xsens_mti_node.yaml. The original file is in _amr_sensors/Xsens_MTi_ROS_Driver_and_Ntrip_Client/src/xsens_mti_ros2_driver/param/xsens_mti_node.yaml_, make a copy that you can edit.
For the alterations to take place, one parameter has to be set true and the ros2 project needs to be rebuilt.

```
enable_deviceConfig: true
``` 
Change the parameters however you see fit.
Example:
```

/**:
    ros__parameters:
        # Device Scanning Configuration
        # -----------------------------
        # This section allows you to configure how the ROS driver searches for devices.
        # You have two options:
        # 1. Automatic scanning for devices.
        # 2. Manual specification of port and baudrate.

        # Option 1: Automatic Device Scanning
        # If set to 'true', the driver will ignore 'port' and 'baudrate' settings.
        # It will automatically scan all ports and select the first device found.
        scan_for_devices: false

        # Option 2: Manual Device Configuration
        # If you prefer to manually specify the device port and baudrate,
        # first set 'scan_for_devices' to 'false', then uncomment and update
        # the 'port' and 'baudrate' settings below according to your device's specifications.
        #
        # To find your device's port, you can use the command: ls -l /dev/ttyUSB*
        #
        # Default baudrate is 115200. You can also use external tools like MT Manager
        # or Cutecom for baudrate configuration. For example, 
        # to set baudrate to 115200, send the command: FA FF 30 00 D1, 
        # or to set it to 921600, send: FA FF 18 01 80 68.

        port: '/dev/ttyUSB1' # Uncomment and set your device's port.
        baudrate: 2000000     # Uncomment and set your device's baudrate.

        # Device Scanning Selection
        # ----------------
        # Specify the device ID when operating multiple devices to select a specific one.
        # Format: Uppercase hexadecimal string.
        # Example: device_id: '00800210C2'
        #device_id: '00800210C2'

        # Publisher Configuration
        publisher_queue_size: 5

        # Time Options
        # ------------
        # Choose how timestamps are generated for the ROS Node:
        # 1) 0: Use UTCTime from MTI, recommended for accurate time synchronization.
        # 2) 1: Use UTCTime based on the SampleTimeFine from MTI.
        # 3) 2: Use UTCTime from the host device.
        # Note: Ensure "UTC Time" or "Sample Time Fine" is selected in MT Manager under Device Settings > Output Configurations, 
        # or you could also set 'enable_outputConfig: true' for once to configure output.
        time_option: 0

        # Logging Configuration
        # ---------------------
        # Enable or disable logging of sensor data into .mtb file. If enabled, logs are stored in /home/[user_name]/Documents/xsens_log.
        enable_logging: true

        # Transform Frame ID
        # ------------------
        # Default frame_id is "imu_link". Change this if using multiple devices to avoid conflicts.
        frame_id: "IMU_MTI_680g_Link"


        # Sensor Configuration
        # ---------------------------
        # If you want to configure your sensor, firstly set this flag to true, then change desired values for the parameters below.
        # Note: This configuration is required only once, once it is successful, the configurations are stored in the sensor, then you could set this to false.
        enable_deviceConfig: true

        # Sensor Extended Kalman Filter Option Configurations:
        # --------------------------
        # ref: https://base.movella.com/s/article/article/MTi-Filter-Profiles-1605869708823
        # If you want to configure the filter option, firstly set the 'enable_filter_config', then:
        # For MTi-3/7/8/30/300/G-710/670(G)/680(G): change the 'mti_filter_option' to desired index below for your model.
        # For MTi-620(R)/MTi-630(R): change the 'mti620630filterlabel_rollpitch' and 'mti620630filterlabel_yaw' to the exact labels.
        enable_filter_config: true
        # ---------------------------
        # For MTi-670(G): 3 options: 0 = "General", 1 = "GeneralNoBaro", 2 = "GeneralMag"
        # For MTi-680(G), 3 options: 0 = "General_RTK", 1 = "GeneralNoBaro_RTK", 2 = "GeneralMag_RTK"
        # For MTi-3: 4 options: 0 = "general", 1 = "high_mag_dep", 2 = "dynamic", 3 = "north_reference", 4 = "vru_general"
        # For MTi-320: 1 option: 0 = "vru_general"
        # For MTi-7:  3 options: 0 = "General", 1 = "GeneralMag",  2 = "GeneralNoBaro"
        # For MTi-8: 3 options: 0 = "General_RTK", 1 = "GeneralNoBaro_RTK", 2 = "GeneralMag_RTK"
        # For MTi-300: 0 = "general", 1 = "high_mag_dep", 2 = "dynamic", 3 = "lwo_mag_dep", 4 = "vru_general"
        # For MTI-G-710: 3 options: 0 = "General", 1 = "GeneralNoBaro",  2 = "GeneralMag", 3 = "Automotive", 4 = "HighPerformanceEDR"
        mti_filter_option: 2


        # GNSS Lever Arm Configuration 
        # -----------------------------------------------
        # Note: Adjust the GNSS lever arm settings only if the antenna's position relative to the sensor has changed.

        # GNSS Lever Arm (meters): [X, Y, Z]
        # Applicable to: MTi-8/680(G)
        # Default: [0.0, 0.0, 0.0] for unchanged antenna position.
        GNSS_LeverArm: [0.0, 0.0, 0.0] 

        # u-blox GNSS Platform Settings
        # -----------------------------
        # Options:
        # 0 = Portable
        # 2 = Stationary
        # 3 = Pedestrian
        # 4 = Automotive
        # 5 = AtSea
        # 6 = Airborne < 1g
        # 7 = Airborne < 2g
        # 8 = Airborne < 4g
        # 9 = Wrist
        # Applicable to: MTi-7/8/670(G)/680(G)/G-710 (GNSS/INS versions).
        ublox_platform: 0

        # u-blox GNSS Receiver Settings
        # -----------------------------
        # If set true: Enables Beidou, disables GLONASS
        # If set false: Disables Beidou, enables GLONASS
        # valid for MTi-7/8/670/680/710
        enable_beidou: false


        # Message Publishers, Also the output configurations if enable_outputConfig is set to true
        # ------------------
        # Enable or disable publication of various sensor data:
        pub_utctime: false
        pub_sampletime: false
        pub_imu: true
        pub_quaternion: true
        pub_euler: false
        pub_free_acceleration: true
        pub_angular_velocity: true
        pub_acceleration: true
        pub_dq: false
        pub_dv: false
        pub_mag: true
        pub_temperature: true
        pub_pressure: true
        pub_accelerationhr: false #High Rate Data Acceleration, when this is true, set enable_high_rate to true as well
        pub_angular_velocity_hr: false #High Rate Data Angular Velocity,  when this is true, set enable_high_rate to true as well
        pub_transform: false
        pub_status: false
        pub_twist: false         # For GNSS/INS Version of MTI only
        pub_gnss: false          # For GNSS/INS Version of MTI only
        pub_positionLLA: false   # For GNSS/INS Version of MTI only
        pub_velocity: false      # For GNSS/INS Version of MTI only
        pub_nmea: false          # For GNSS/INS Version of MTI only
        pub_gnsspose: false      # For GNSS/INS Version of MTI only
        pub_odometry: false      # For GNSS/INS Version of MTI only



        # Output Data Rate
        # ----------------
        # Set the desired output data rate in Hz. The driver will automatically configure the device to match this rate. 
        # options for MTi-610/620/630/670/680/710 quaternion/euler/temperature/dq/dv/rateofturn/acc/free_acc: 1, 2, 4, 5, 8, 10, 16, 20, 25, 40, 50, 80, 100, 200, 400
        # options for MTi-670/680/710 position/velocity: 1, 2, 4, 5, 8, 10, 16, 20, 25, 40, 50, 80, 100, 200, 400
        # Change 'output_data_rate' if you are using mti-600 or 100 series
        output_data_rate: 400
        # options for MTi-1/2/3/7/8: 1, 2, 4, 5, 10, 20, 25, 50, 100
        # options for MTi-600 and 710 series: mag, baro pressure, max 100Hz:1, 2, 4, 5, 10, 20, 25, 50, 100
        # options for MTi-7/8 series: baro pressure, max 50Hz:1, 2, 5, 10, 25, 50
        # Change 'output_data_rate_lower' if you are using mti-1 series or if you want to change output rate for mag, baro for other product series
        output_data_rate_lower: 400

        # High Rate Data for AccelerationHR and RateOfTurn:
        # ------------------------------------------------
        # if you want to enable high rate data, firstly change the 'enable_high_rate' to true, then change the data rate according to your sensor model.
        enable_high_rate: false
        #options for MTi-1 v2: 800, 400, 200, 160
        #options for MTi-1 v3: 1000, 500, 250, 200, 125
        #options for MTi-600: 2000, 1000, 500
        #option for MTi-100/200/300: 1000
        output_data_rate_acchr: 1000
        #options for MTi-1 v2: 800, 400, 200, 160
        #options for MTi-1 v3: 1000, 500, 250, 200, 125
        #options for MTI-600: 1600, 800
        #option for MTi-100/200/300: 1000
        output_date_rate_gyrohr: 1000


        # Filtering Option Flags 
        # -------------------------------------
        enable_orientation_smoother: true #valid for MTi-G-710, MTi-670(G), MTi-680(G)
        enable_position_velocity_smoother: true #valid for MTi-680(G) only
        enable_continuous_zero_rotation_update: true #valid for MTi-680(G) only

        # Other option flags:
        # valid for MTi-2/3/7/8/20/30/620/630/670/680/200/300/710
        enable_inrun_compass_calibration: true


        # Set baudrate
        # ---------------
        #This is necessary if you have hig output rate, and if you see error message of 'data overflow' 
        enable_setting_baudrate: false
        #options: 115200, 230400, 460800, 921600, 2000000
        set_baudrate_value: 115200


        # Manual Gyro Bias Estimation (MGBE) Configuration
        # ------------------------------------------------

        # Enable or disable manual gyro bias estimation.
        # If enabled, specify the 'event_interval' and 'duration' in 'manual_gyro_bias_param'.
        enable_manual_gyro_bias: true

        # Parameters for manual gyro bias estimation:
        # - 'event_interval': Time in seconds between two consecutive invocations.
        # - 'duration': Time in seconds for which the MGBE process executes each time.
        #   The minimum value for 'event_interval' is 10 seconds, for 'duration' is 2 seconds.
        manual_gyro_bias_param: [15, 5] # [event_interval, duration]

        # Monitoring MGBE Success:
        # To verify if MGBE was successful, use 'rostopic echo /status'.
        # If the 'no_rotation_update_status' changes from 3 to 0, MGBE was successful.



        # Sensor Standard Deviation (Optional)
        # ------------------------------------
        # Override the covariance matrix in sensor_msgs/Imu and sensor_msgs/MagneticField messages:
        linear_acceleration_stddev: [0.0, 0.0, 0.0] # [m/s^2] Standard deviation for linear acceleration
        angular_velocity_stddev: [0.0, 0.0, 0.0]   # [rad/s] Standard deviation for angular velocity
        orientation_stddev: [0.0, 0.0, 0.0]        # [rad]   Standard deviation for orientation
        magnetic_field_stddev: [0.0, 0.0, 0.0]     # [Tesla] Standard deviation for magnetic field




        ##Popular Xbus command
        # 1) GoToConfig: FA FF 30 00 D1, GoToMeasurement: FA FF 10 00 F1
        # 2) SetBaudrate: FA FF 18 01 80 68 (921k6) or FA FF 18 01 02 E6 (115k2) 
        # 3) Set Filter Profile for MTi-680(G) with GeneralMag_RTK: FA FF 64 0E 47 65 6E 65 72 61 6C 4D 61 67 5F 52 54 4B 6C
        # 4) RestoreFactoryDef: FA FF 0E 00 F3
        # 5) SetOutputConfiguration 
        ## 5.1) MTi-670(G)/680(G)/MTi-G-710, 400Hz: FA FF C0 34 10 20 FF FF 10 60 FF FF 10 10 FF FF 20 10 01 90 40 20 01 90 80 20 01 90 C0 20 00 64 08 10 01 90 E0 20 FF FF 50 42 01 90 50 22 01 90 D0 12 01 90 70 10 FF FF 6E
        ## 5.2) MTi-7/8/670(G)/680(G)/MTi-G-710, 100Hz:  FA FF C0 34 10 20 FF FF 10 60 FF FF 10 10 FF FF 20 10 00 64 40 20 00 64 80 20 00 64 C0 20 00 64 08 10 00 64 E0 20 FF FF 50 42 00 64 50 22 00 64 D0 12 00 64 70 10 FF FF A9
        ## 5.3) MTi-630(R)/MTi-300, 400Hz: FA FF C0 24 10 20 FF FF 10 60 FF FF 10 10 FF FF 20 10 01 90 40 20 01 90 80 20 01 90 C0 20 00 64 08 10 01 90 E0 20 FF FF 95
        ## 5.4) MTi-3/630(R)/MTi-300, 100Hz: FA FF C0 24 10 20 FF FF 10 60 FF FF 10 10 FF FF 20 10 00 64 40 20 00 64 80 20 00 64 C0 20 00 64 08 10 00 64 E0 20 FF FF 49



```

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
