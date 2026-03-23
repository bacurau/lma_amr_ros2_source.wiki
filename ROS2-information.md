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


To get the node list, run the commands 

1. 
``` 
export ROS_DOMAIN_ID=25
```
2.
``` 
ros2 node list 
``` 


## Topics Table

| Number | Topic    | Type          | Publisher(s)           | Subscriber(s)            | Details                |
|:-----------------:|:-----------------------------:|:-------------:|:------------------------:|:--------------------------:|:----------------------:|
|1|/Sick_Cloud_Back|sensor_msgs/msg/PointCloud2|/sick_scan_back_node|/sick_scan_back_node, /sick_scan_back_node||
|2|/Sick_Cloud_Front|sensor_msgs/msg/PointCloud2|/sick_scan_front_node|/sick_scan_front_node, /sick_scan_front_node||
|3|/battery_state|sensor_msgs/msg/BatteryState|/acquisition_system|||
|4|/clock|rosgraph_msgs/msg/Clock|/acquisition_system|||
|5|/cmd_vel|geometry_msgs/msg/Twist||/acquisition_system||
|6|/diagnostic_array|diagnostic_msgs/msg/DiagnosticArray|/acquisition_system|||
|7|/diagnostics|diagnostic_msgs/msg/DiagnosticArray|/sick_scan_back_node, /sick_scan_front_node|||
|8|/fake_imu_sick|sensor_msgs/msg/Imu|/sick_scan_back_node, /sick_scan_front_node||The sick scan driver creates a phantom imu topic. This happens in the file sick_scan_xd/driver/src/sick_scan_common.cpp at the line "imuScan_pub_ = rosAdvertise<ros_sensor_msgs::Imu>(nh, imu_topic, 100);". Advertise is a ros1 method, so the mistake might originate from this. In sick_back and sick_front launch, two parameters were added <param name="imu_enable" type="bool" value="False" /> and <param name="imu_topic" type="string" value="fake_imu_sick"/>. The imu_enable does nothing currently, but it is supposed to be the correct approach to deactivating this topic. This phantom imu topic was renamed to avoid name collision with another existing topic.|
|9|/filter/euler|geometry_msgs/msg/Vector3Stamped|/xsens_mti_node|||
|10|/filter/free_acceleration|geometry_msgs/msg/Vector3Stamped|/xsens_mti_node|||
|11|/filter/positionlla|geometry_msgs/msg/Vector3Stamped|/xsens_mti_node|||
|12|/filter/quaternion|geometry_msgs/msg/QuaternionStamped|/xsens_mti_node|||
|13|/filter/twist|geometry_msgs/msg/TwistStamped|/xsens_mti_node|||
|14|/filter/velocity|geometry_msgs/msg/Vector3Stamped|/xsens_mti_node|||
|15|/gnss|sensor_msgs/msg/NavSatFix|/xsens_mti_node|||
|16|/gnss_pose|geometry_msgs/msg/PoseStamped|/xsens_mti_node|||
|17|/imu|sensor_msgs/msg/Imu|/acquisition_system|||
|18|/imu/acceleration|geometry_msgs/msg/Vector3Stamped|/xsens_mti_node|||
|19|/imu/angular_velocity|geometry_msgs/msg/Vector3Stamped|/xsens_mti_node|||
|20|/imu/data|sensor_msgs/msg/Imu|/xsens_mti_node|||
|21|/imu/mag|sensor_msgs/msg/MagneticField|/xsens_mti_node|||
|22|/imu/time_ref|sensor_msgs/msg/TimeReference|/xsens_mti_node|||
|23|/imu/utctime|sensor_msgs/msg/TimeReference|/xsens_mti_node|||
|24|/joint_states|sensor_msgs/msg/JointState|/acquisition_system|/robot_state_publisher_node||
|25|/nmea|nmea_msgs/msg/Sentence|/xsens_mti_node|||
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
|52|/tf|tf2_msgs/msg/TFMessage|/robot_state_publisher_node|||
|53|/tf_static|tf2_msgs/msg/TFMessage|/robot_state_publisher_node|||

The table (without the details part) is generated by the file _info_ros2.c_.


>[!NOTE]
> _parameter_events_ and _rosout_ are standard ROS2 topics and that is why they are not in the topics table.

## Graphs
These graphs show the publisher and subscriber relationships of the topics and nodes of the system.
First, the whole system is presented and then smaller parts are shown for better visualization.
Currently, the system is not interconnected, that means the high level sensors are not connected to the rest of the system.  

To generate these graphs:
1. Edit launch file (amr_launch/launch/amr_launch.py) according to the graph you want to generate. 
2. Run the project. Access the page [How to Run the Code](How-to-run-the-code) if you do not know how to run the code.
3. 
```
ros2 run rqt_graph rqt_graph
```
4. Click to hide debug and params and show "Nodes/Topics active".
<img width="510" height="127" alt="image" src="https://github.com/user-attachments/assets/44358b99-97ab-4bf9-bfb1-9de40bc50ac6" />



### Whole system
No change to launch file is needed.

![system-cropped](https://github.com/user-attachments/assets/8a15265d-9881-4de6-b620-387279263a4b)


### High level sensors
1. Comment these lines in the launch file:

    main_launch_description.add_action(robot_state_publisher_node)
    main_launch_description.add_action(stm32_launch_file)
    main_launch_description.add_action(localization_launch_file)

![high_level_sensors-cropped](https://github.com/user-attachments/assets/2738a365-b33d-4d3b-9479-0ed434fa703a)



### Acquisition system, robot state publisher and odometry
1. Comment this line in the launch file:

    main_launch_description.add_action(sensors_launch_file)


![acquisition_system_and_robot_state_publishe_and_odometry-cropped](https://github.com/user-attachments/assets/7cadaa0f-291d-4614-96df-0709d3d2f250)


