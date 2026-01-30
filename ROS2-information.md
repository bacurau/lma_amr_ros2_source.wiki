| Number |             Node            |                                                                                                            Information                                                                                                            | Git Submodule                                                               |
|:------:|:---------------------------:|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:-----------------------------------------------------------------------------:|
| 1      | acquisition_system         |                                                                                                                                                                                                                                   | No                                                                          |
| 2      | odometry_node              |                                                                                                                                                                                                                                   | No                                                                          |
| 3      | robot_state_publisher_node |                                                                                                                                                                                                                                   | No                                                                          |
| 4      | sick_scan_back_node        | Created by the SICK LiDAR sensor ROS2 package . Responsible for  publishing data related to the sick lidar localized in the back of the  robot.                                                                                   | Yes (https://github.com/SICKAG/sick_scan_xd)                                |
| 5      | sick_scan_front_node       | Created by the SICK LiDAR sensor ROS2 package . Responsible for  publishing data related to the sick lidar localized in the front of the  robot. | Yes (https://github.com/SICKAG/sick_scan_xd)                                |
| 6      | xsens_mti_node             | Created by the XSENS IMU sensor ROS2 package. Responsible for  publishing data related to the imu.                                                                                                                                | Yes (https://github.com/xsenssupport/Xsens_MTi_ROS_Driver_and_Ntrip_Client) |





| Number |            Topic            |              Publisher(s)             | Subscriber(s) | Details |
|:------:|:---------------------------:|:-------------------------------------:|:-------------:|:-------:|
| 1      | /Sick_Cloud_Back            |                                       |               |         |
| 2      | /Sick_Cloud_Front           |                                       |               |         |
| 3      | /battery_state              |                                       |               |         |
| 4      | /clock                      |                                       |               |         |
| 5      | /cmd_vel                    |                                       |               |         |
| 6      | /diagnostic_array           |                                       |               |         |
| 7      | /diagnostics                |                                       |               |         |
| 8      | /filter/euler               | xsens_mti_node                        |               |         |
| 9      | /filter/free_acceleration   | xsens_mti_node                        |               |         |
| 10     | /filter/positionlla         | xsens_mti_node                        |               |         |
| 11     | /filter/quaternion          | xsens_mti_node                        |               |         |
| 12     | /filter/twist               | xsens_mti_node                        |               |         |
| 13     | /filter/velocity            | xsens_mti_node                        |               |         |
| 14     | /gnss                       | xsens_mti_node                        |               |         |
| 15     | /gnss_pose                  | xsens_mti_node                        |               |         |
| 16     | /imu                        | ????                                  |               |         |
| 17     | /imu/acceleration           | xsens_mti_node                        |               |         |
| 18     | /imu/angular_velocity       | xsens_mti_node                        |               |         |
| 19     | /imu/data                   | xsens_mti_node                        |               |         |
| 20     | /imu/mag                    | xsens_mti_node                        |               |         |
| 21     | /imu/time_ref               | xsens_mti_node                        |               |         |
| 22     | /imu/utctime                | xsens_mti_node                        |               |         |
| 23     | /joint_states               |                                       |               |         |
| 24     | /nmea                       | xsens_mti_node                        |               |         |
| 25     | /odom                       |                                       |               |         |
| 26     | /odometry_ARM               |                                       |               |         |
| 27     | /parameter_events           |                                       |               |         |
| 28     | /pressure                   | xsens_mti_node                        |               |         |
| 29     | /range_back                 |                                       |               |         |
| 30     | /range_back_left            |                                       |               |         |
| 31     | /range_back_right           |                                       |               |         |
| 32     | /range_front                |                                       |               |         |
| 33     | /range_front_left           |                                       |               |         |
| 34     | /range_front_right          |                                       |               |         |
| 35     | /range_left                 |                                       |               |         |
| 36     | /range_left_left            |                                       |               |         |
| 37     | /range_left_right           |                                       |               |         |
| 38     | /range_right                |                                       |               |         |
| 39     | /range_right_left           |                                       |               |         |
| 40     | /range_right_right          |                                       |               |         |
| 41     | /robot_description          |                                       |               |         |
| 42     | /rosout                     |                                       |               |         |
| 43     | /rtcm                       | mencionado no git de XSENS IMU sensor |               |         |
| 44     | /sick_tim_5xx_back/encoder  |                                       |               |         |
| 45     | /sick_tim_5xx_back/scan     |                                       |               |         |
| 46     | /sick_tim_5xx_front/encoder |                                       |               |         |
| 47     | /sick_tim_5xx_front/scan    |                                       |               |         |
| 48     | /status                     | xsens_mti_node                        |               |         |
| 49     | /temperature                | xsens_mti_node                        |               |         |
| 50     | /temperature_air            |                                       |               |         |
| 51     | /temperature_battery        |                                       |               |         |
| 52     | /temperature_left_motor     |                                       |               |         |
| 53     | /temperature_right_motor    |                                       |               |         |
| 54     | /tf                         | xsens_mti_node,                       |               |         |
| 55     | /tf_static                  |                                       |               |         |

