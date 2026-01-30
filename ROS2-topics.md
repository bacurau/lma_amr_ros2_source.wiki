| Number | Topic                       | Publisher(s)                          | Subscriber(s) | Details |
|--------|-----------------------------|---------------------------------------|---------------|---------|
| 1      | /Sick_Cloud_Back            |                                       |               |         |
| 2      | /Sick_Cloud_Front           |                                       |               |         |
| 3      | /battery_state              |                                       |               |         |
| 4      | /clock                      |                                       |               |         |
| 5      | /cmd_vel                    |                                       |               |         |
| 6      | /diagnostic_array           |                                       |               |         |
| 7      | /diagnostics                |                                       |               |         |
| 8      | /filter/euler               | XSENS IMU sensor                      |               |         |
| 9      | /filter/free_acceleration   | XSENS IMU sensor                      |               |         |
| 10     | /filter/positionlla         | XSENS IMU sensor                      |               |         |
| 11     | /filter/quaternion          | XSENS IMU sensor                      |               |         |
| 12     | /filter/twist               | XSENS IMU sensor                      |               |         |
| 13     | /filter/velocity            | XSENS IMU sensor                      |               |         |
| 14     | /gnss                       | XSENS IMU sensor                      |               |         |
| 15     | /gnss_pose                  | XSENS IMU sensor                      |               |         |
| 16     | /imu                        | ????                                  |               |         |
| 17     | /imu/acceleration           | XSENS IMU sensor                      |               |         |
| 18     | /imu/angular_velocity       | XSENS IMU sensor                      |               |         |
| 19     | /imu/data                   | XSENS IMU sensor                      |               |         |
| 20     | /imu/mag                    | XSENS IMU sensor                      |               |         |
| 21     | /imu/time_ref               | XSENS IMU sensor                      |               |         |
| 22     | /imu/utctime                | XSENS IMU sensor                      |               |         |
| 23     | /joint_states               |                                       |               |         |
| 24     | /nmea                       | XSENS IMU sensor                      |               |         |
| 25     | /odom                       |                                       |               |         |
| 26     | /odometry_ARM               |                                       |               |         |
| 27     | /parameter_events           |                                       |               |         |
| 28     | /pressure                   | XSENS IMU sensor                      |               |         |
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
| 48     | /status                     | XSENS IMU sensor                      |               |         |
| 49     | /temperature                | XSENS IMU sensor                      |               |         |
| 50     | /temperature_air            |                                       |               |         |
| 51     | /temperature_battery        |                                       |               |         |
| 52     | /temperature_left_motor     |                                       |               |         |
| 53     | /temperature_right_motor    |                                       |               |         |
| 54     | /tf                         | XSENS IMU sensor publica aqui também  |               |         |
| 55     | /tf_static                  |                                       |               |         |



> [!NOTE]
> Publishers and subscribers are ROS2 nodes, however, to facilitate your understanding, we may add another name in the following format
**node_name(additional info)**.
> For example: /xsens_mti_node(XSENS IMU sensor). /xsens_mti_node is the node created by the XSENS IMU sensor package.



## Additional info

- XSENS IMU Sensor topics: check the ROS topics table at [https://github.com/xsenssupport/Xsens_MTi_ROS_Driver_and_Ntrip_Client](https://github.com/xsenssupport/Xsens_MTi_ROS_Driver_and_Ntrip_Client).
- SICK LIDAR: check the ROS topics table at [https://github.com/SICKAG/sick_scan_xd](https://github.com/SICKAG/sick_scan_xd).

