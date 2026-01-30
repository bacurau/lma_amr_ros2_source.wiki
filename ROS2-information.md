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
| 1      | /Sick_Cloud_Back            |   sick_scan_back_node                                    |               |         |
| 2      | /Sick_Cloud_Front           |   sick_scan_front_node                                    |               |         |
| 3      | /battery_state              |   acquisition_system                                    |               |         |
| 4      | /clock                      |   acquisition_system??, odometry_node                                      |               |         |
| 5      | /cmd_vel                    |   acquisition_system                                     |               |         |
| 6      | /diagnostic_array           |   acquisition_system                                    |               |         |
| 7      | /diagnostics                |  sick_scan_back_node, sick_scan_front_node                                     |               |         |
| 8      | /filter/euler               | xsens_mti_node                        |               |         |
| 9      | /filter/free_acceleration   | xsens_mti_node                        |               |         |
| 10     | /filter/positionlla         | xsens_mti_node                        |               |         |
| 11     | /filter/quaternion          | xsens_mti_node                        |               |         |
| 12     | /filter/twist               | xsens_mti_node                        |               |         |
| 13     | /filter/velocity            | xsens_mti_node                        |               |         |
| 14     | /gnss                       | xsens_mti_node                        |               |         |
| 15     | /gnss_pose                  | xsens_mti_node                        |               |         |
| 16     | /imu                        | acquisition_system,sick_scan_back_node                                  |               |         |
| 17     | /imu/acceleration           | xsens_mti_node                        |               |         |
| 18     | /imu/angular_velocity       | xsens_mti_node                        |               |         |
| 19     | /imu/data                   | xsens_mti_node                        |               |         |
| 20     | /imu/mag                    | xsens_mti_node                        |               |         |
| 21     | /imu/time_ref               | xsens_mti_node                        |               |         |
| 22     | /imu/utctime                | xsens_mti_node                        |               |         |
| 23     | /joint_states               | acquisition_system??,robot_state_publisher_node, odometry_node                                      |               |         |
| 24     | /nmea                       | xsens_mti_node                        |               |         |
| 25     | /odom                       | odometry_node                                      |               |         |
| 26     | /odometry_ARM               | acquisition_system                                      |               |         |   
| 28     | /pressure                   | xsens_mti_node                        |               |         |
| 29     | /range_back                 | acquisition_system                                      |               |         |
| 30     | /range_back_left            | acquisition_system                                      |               |         |
| 31     | /range_back_right           | acquisition_system                                      |               |         |
| 32     | /range_front                | acquisition_system                                      |               |         |
| 33     | /range_front_left           | acquisition_system                                      |               |         |
| 34     | /range_front_right          | acquisition_system                                      |               |         |
| 35     | /range_left                 | acquisition_system                                      |               |         |
| 36     | /range_left_left            | acquisition_system                                      |               |         |
| 37     | /range_left_right           | acquisition_system                                      |               |         |
| 38     | /range_right                | acquisition_system                                      |               |         |
| 39     | /range_right_left           | acquisition_system                                      |               |         |
| 40     | /range_right_right          | acquisition_system                                      |               |         |
| 41     | /robot_description          |  robot_state_publisher_node                                     |               |         |
| 43     | /rtcm                       | mencionado no git de XSENS IMU sensor |               |         |
| 44     | /sick_tim_5xx_back/encoder  |    sick_scan_back_node                |               |         |
| 45     | /sick_tim_5xx_back/scan     |    sick_scan_back_node                                   |               |         |
| 46     | /sick_tim_5xx_front/encoder |    sick_scan_front_node                                   |               |         |
| 47     | /sick_tim_5xx_front/scan    |    sick_scan_front_node                                   |               |         |
| 48     | /status                     | xsens_mti_node                        |               |         |
| 49     | /temperature                | xsens_mti_node                        |               |         |
| 50     | /temperature_air            | acquisition_system                                      |               |         |
| 51     | /temperature_battery        | acquisition_system                                      |               |         |
| 52     | /temperature_left_motor     | acquisition_system                                      |               |         |
| 53     | /temperature_right_motor    | acquisition_system                                      |               |         |
| 54     | /tf                         | xsens_mti_node, robot_state_publisher_node,odometry_node                      |               |         |
| 55     | /tf_static                  | robot_state_publisher_node                                      |               |         |


>[!NOTE]
> _parameter_events_ and _rosout_ are standard ROS2 topics and that is why they are not in the topics table.

