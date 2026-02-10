## Abstract
This page shows the nodes and topics present in the system. First with tables and then with graphs.

## Nodes table

|            Node            |                                                                     Information                                                                    |                                Git Submodule                                |
|:--------------------------:|:--------------------------------------------------------------------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------:|
|     acquisition_system     |                                                                                                                                                    |                                      No                                     |
|        odometry_node       |                                                                                                                                                    |                                      No                                     |
| robot_state_publisher_node |                                                                                                                                                    |                                      No                                     |
|     sick_scan_back_node    |  Created by the SICK LiDAR sensor ROS2 package. Responsible for  publishing data related to the sick lidar localized in  the back of the  robot. |                 Yes (https://github.com/SICKAG/sick_scan_xd)                |
|    sick_scan_front_node    | Created by the SICK LiDAR sensor ROS2 package. Responsible for  publishing data related to the sick lidar localized in  the front of the  robot. |                 Yes (https://github.com/SICKAG/sick_scan_xd)                |
|       xsens_mti_node       |                         Created by the XSENS IMU sensor ROS2 package. Responsible for  publishing data related to the imu.                         | Yes (https://github.com/xsenssupport/Xsens_MTi_ROS_Driver_and_Ntrip_Client) |

## Topics Table

| Number | Topic    | Type          | Publisher(s)           | Subscriber(s)            | Details                |
|:-----------------:|:-----------------------------:|:-------------:|:------------------------:|:--------------------------:|:----------------------:|
|1|/Sick_Cloud_Back|sensor_msgs/msg/PointCloud2|/sick_scan_back_node|/sick_scan_back_node, /sick_scan_back_node||
|2|/Sick_Cloud_Front|sensor_msgs/msg/PointCloud2|/sick_scan_front_node|/sick_scan_front_node, /sick_scan_front_node||
|3|/battery_state|sensor_msgs/msg/BatteryState|/acquisition_system|||
|4|/clock|rosgraph_msgs/msg/Clock|/acquisition_system|/odometry_node||
|5|/cmd_vel|geometry_msgs/msg/Twist||/acquisition_system||
|6|/diagnostic_array|diagnostic_msgs/msg/DiagnosticArray|/acquisition_system|||
|7|/diagnostics|diagnostic_msgs/msg/DiagnosticArray|/sick_scan_back_node, /sick_scan_front_node|||
|8|/filter/euler|geometry_msgs/msg/Vector3Stamped|/xsens_mti_node|||
|9|/filter/free_acceleration|geometry_msgs/msg/Vector3Stamped|/xsens_mti_node|||
|10|/filter/positionlla|geometry_msgs/msg/Vector3Stamped|/xsens_mti_node|||
|11|/filter/quaternion|geometry_msgs/msg/QuaternionStamped|/xsens_mti_node|||
|12|/filter/twist|geometry_msgs/msg/TwistStamped|/xsens_mti_node|||
|13|/filter/velocity|geometry_msgs/msg/Vector3Stamped|/xsens_mti_node|||
|14|/gnss|sensor_msgs/msg/NavSatFix|/xsens_mti_node|||
|15|/gnss_pose|geometry_msgs/msg/PoseStamped|/xsens_mti_node|||
|16|/imu|sensor_msgs/msg/Imu|/acquisition_system|||
|17|/imu/acceleration|geometry_msgs/msg/Vector3Stamped|/xsens_mti_node|||
|18|/imu/angular_velocity|geometry_msgs/msg/Vector3Stamped|/xsens_mti_node|||
|19|/imu/data|sensor_msgs/msg/Imu|/xsens_mti_node|||
|20|/imu/mag|sensor_msgs/msg/MagneticField|/xsens_mti_node|||
|21|/imu/time_ref|sensor_msgs/msg/TimeReference|/xsens_mti_node|||
|22|/imu/utctime|sensor_msgs/msg/TimeReference|/xsens_mti_node|||
|23|/joint_states|sensor_msgs/msg/JointState|/acquisition_system|/robot_state_publisher_node, /odometry_node||
|24|/nmea|nmea_msgs/msg/Sentence|/xsens_mti_node|||
|25|/odom|nav_msgs/msg/Odometry|/odometry_node|||
|26|/odometry_ARM|nav_msgs/msg/Odometry|/acquisition_system|||
|27|/pressure|sensor_msgs/msg/FluidPressure|/xsens_mti_node|||
|28|/range_back|sensor_msgs/msg/Range|/acquisition_system|||
|29|/range_back_left|sensor_msgs/msg/Range|/acquisition_system|||
|30|/range_back_right|sensor_msgs/msg/Range|/acquisition_system|||
|31|/range_front|sensor_msgs/msg/Range|/acquisition_system|||
|32|/range_front_left|sensor_msgs/msg/Range|/acquisition_system|||
|33|/range_front_right|sensor_msgs/msg/Range|/acquisition_system|||
|34|/range_left|sensor_msgs/msg/Range|/acquisition_system|||
|35|/range_left_left|sensor_msgs/msg/Range|/acquisition_system|||
|36|/range_left_right|sensor_msgs/msg/Range|/acquisition_system|||
|37|/range_right|sensor_msgs/msg/Range|/acquisition_system|||
|38|/range_right_left|sensor_msgs/msg/Range|/acquisition_system|||
|39|/range_right_right|sensor_msgs/msg/Range|/acquisition_system|||
|40|/robot_description|std_msgs/msg/String|/robot_state_publisher_node|||
|41|/rtcm|mavros_msgs/msg/RTCM||/xsens_mti_node||
|42|/sick_tim_5xx_back/encoder|sick_scan_xd/msg/Encoder|/sick_scan_back_node|||
|43|/sick_tim_5xx_back/scan|sensor_msgs/msg/LaserScan|/sick_scan_back_node|||
|44|/sick_tim_5xx_front/encoder|sick_scan_xd/msg/Encoder|/sick_scan_front_node|||
|45|/sick_tim_5xx_front/scan|sensor_msgs/msg/LaserScan|/sick_scan_front_node|||
|46|/status|xsens_mti_ros2_driver/msg/XsStatusWord|/xsens_mti_node|||
|47|/temperature|sensor_msgs/msg/Temperature|/xsens_mti_node|||
|48|/temperature_air|sensor_msgs/msg/Temperature|/acquisition_system|||
|49|/temperature_battery|sensor_msgs/msg/Temperature|/acquisition_system|||
|50|/temperature_left_motor|sensor_msgs/msg/Temperature|/acquisition_system|||
|51|/temperature_right_motor|sensor_msgs/msg/Temperature|/acquisition_system|||
|52|/tf|tf2_msgs/msg/TFMessage|/robot_state_publisher_node, /odometry_node|||
|53|/tf_static|tf2_msgs/msg/TFMessage|/robot_state_publisher_node|||



>[!NOTE]
> _parameter_events_ and _rosout_ are standard ROS2 topics and that is why they are not in the topics table.

## Graphs
These graphs show the publisher and subscriber relationships of the topics and nodes of the system.
First, the whole system is presented and then smaller parts are shown for better visualization.
Currently, the system is not interconnected, that means the high level sensors are not connected to the rest of the system.  

### Whole system
![whole_system](https://github.com/user-attachments/assets/1567115d-3fa4-4100-8b1f-5207f74f766d)

### High level sensors
![high_level_sensors](https://github.com/user-attachments/assets/f9c654fd-cb56-432d-8d9d-109f21f7e8d5)

### Acquisition system, robot state publisher and odometry
![acquisition_system_and_robot_state_publishe_and_odometry](https://github.com/user-attachments/assets/b195ac35-1e59-4370-8063-a195388f6070)








