| Number |             Node            |                                                                                                            Information                                                                                                            | Git Submodule                                                               |
|:------:|:---------------------------:|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:-----------------------------------------------------------------------------:|
| 1      | acquisition_system         |                                                                                                                                                                                                                                   | No                                                                          |
| 2      | odometry_node              |                                                                                                                                                                                                                                   | No                                                                          |
| 3      | robot_state_publisher_node |                                                                                                                                                                                                                                   | No                                                                          |
| 4      | sick_scan_back_node        | Created by the SICK LiDAR sensor ROS2 package . Responsible for  publishing data related to the sick lidar localized in the back of the  robot.                                                                                   | Yes (https://github.com/SICKAG/sick_scan_xd)                                |
| 5      | sick_scan_front_node       | Created by the SICK LiDAR sensor ROS2 package . Responsible for  publishing data related to the sick lidar localized in the front of the  robot. | Yes (https://github.com/SICKAG/sick_scan_xd)                                |
| 6      | xsens_mti_node             | Created by the XSENS IMU sensor ROS2 package. Responsible for  publishing data related to the imu.                                                                                                                                | Yes (https://github.com/xsenssupport/Xsens_MTi_ROS_Driver_and_Ntrip_Client) |





| Topic                       | Publisher(s)                                                   | Subscriber(s) | Details |
|-----------------------------|----------------------------------------------------------------|---------------|---------|
| /Sick_Cloud_Back            | sick_scan_back_node                                            |               |         |
| /Sick_Cloud_Front           | sick_scan_front_node                                           |               |         |
| /battery_state              | acquisition_system                                             |               |         |
| /clock                      | acquisition_system??, odometry_node                            |               |         |
| /cmd_vel                    | acquisition_system                                             |               |         |
| /diagnostic_array           | acquisition_system                                             |               |         |
| /diagnostics                | sick_scan_back_node, sick_scan_front_node                      |               |         |
| /filter/euler               | xsens_mti_node                                                 |               |         |
| /filter/free_acceleration   | xsens_mti_node                                                 |               |         |
| /filter/positionlla         | xsens_mti_node                                                 |               |         |
| /filter/quaternion          | xsens_mti_node                                                 |               |         |
| /filter/twist               | xsens_mti_node                                                 |               |         |
| /filter/velocity            | xsens_mti_node                                                 |               |         |
| /gnss                       | xsens_mti_node                                                 |               |         |
| /gnss_pose                  | xsens_mti_node                                                 |               |         |
| /imu                        | acquisition_system,sick_scan_back_node                         |               |         |
| /imu/acceleration           | xsens_mti_node                                                 |               |         |
| /imu/angular_velocity       | xsens_mti_node                                                 |               |         |
| /imu/data                   | xsens_mti_node                                                 |               |         |
| /imu/mag                    | xsens_mti_node                                                 |               |         |
| /imu/time_ref               | xsens_mti_node                                                 |               |         |
| /imu/utctime                | xsens_mti_node                                                 |               |         |
| /joint_states               | acquisition_system??,robot_state_publisher_node, odometry_node |               |         |
| /nmea                       | xsens_mti_node                                                 |               |         |
| /odom                       | odometry_node                                                  |               |         |
| /odometry_ARM               | acquisition_system                                             |               |         |
| /pressure                   | xsens_mti_node                                                 |               |         |
| /range_back                 | acquisition_system                                             |               |         |
| /range_back_left            | acquisition_system                                             |               |         |
| /range_back_right           | acquisition_system                                             |               |         |
| /range_front                | acquisition_system                                             |               |         |
| /range_front_left           | acquisition_system                                             |               |         |
| /range_front_right          | acquisition_system                                             |               |         |
| /range_left                 | acquisition_system                                             |               |         |
| /range_left_left            | acquisition_system                                             |               |         |
| /range_left_right           | acquisition_system                                             |               |         |
| /range_right                | acquisition_system                                             |               |         |
| /range_right_left           | acquisition_system                                             |               |         |
| /range_right_right          | acquisition_system                                             |               |         |
| /robot_description          | robot_state_publisher_node                                     |               |         |
| /rtcm                       | mencionado no git de XSENS IMU sensor                          |               |         |
| /sick_tim_5xx_back/encoder  | sick_scan_back_node                                            |               |         |
| /sick_tim_5xx_back/scan     | sick_scan_back_node                                            |               |         |
| /sick_tim_5xx_front/encoder | sick_scan_front_node                                           |               |         |
| /sick_tim_5xx_front/scan    | sick_scan_front_node                                           |               |         |
| /status                     | xsens_mti_node                                                 |               |         |
| /temperature                | xsens_mti_node                                                 |               |         |
| /temperature_air            | acquisition_system                                             |               |         |
| /temperature_battery        | acquisition_system                                             |               |         |
| /temperature_left_motor     | acquisition_system                                             |               |         |
| /temperature_right_motor    | acquisition_system                                             |               |         |
| /tf                         | xsens_mti_node, robot_state_publisher_node,odometry_node       |               |         |
| /tf_static                  | robot_state_publisher_node                                     |               |         |
| /tf                         | xsens_mti_node,                                                |               |         |
| /tf_static                  |                                                                |               |         |

>[!NOTE]
> _parameter_events_ and _rosout_ are standard ROS2 topics and that is why they are not in the topics table.

