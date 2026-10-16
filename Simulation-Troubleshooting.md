### No transform from [back_caster_wheel_link] to [odom_frame] or [front_caster_wheel_link] to [odom_frame]

When using gazebo simulation with ros2, the tf tree is created by a ros2 node called robot_state_publisher.
This node can receive an sdf or an urdf file. We are passing a sdf file. The same file is used to create the robot in gazebo simulation.

However, the robot_state_publisher can not create a tf for the the ball joint type, used in simulation, causing an error in rviz2 when visualizing the robot model. But, we do not need this transform, and this does not stop the robot from moving.

Example:

```
   <joint name="front_caster_wheel_wheel" type="ball">
```

<img width="1009" height="383" alt="image" src="https://github.com/user-attachments/assets/8124eccd-c582-4be4-9351-ad05fe34707b" />

### Robot moves in simulation but not in rviz2

The most likely cause is the incorrect index of joint_states used in odometry. For example, in the case below, the odometry will only work if we use joint_state_msg->position[2] and joint_state_msg->position[3].

``` 
ros2 topic echo /joint_states 
```
Result:
```
header:
  stamp:
    sec: 20
    nanosec: 43000000
  frame_id: ''
name:
- front_caster_wheel_wheel
- back_caster_wheel_wheel
- left_wheel_joint
- right_wheel_joint
- front_lidar_joint
- back_lidar_joint
- imu_joint
position:
- -7.485171135708057e-08
- -1.0650049556170988e-07
- 9.02641588479517e-19
- 7.055468003535677e-19
- 0.0
- 0.0
- 0.0
velocity:
- 2.902459279033593e-16
- -5.378646094401434e-09
- 8.823187450658545e-19
- 3.3470978433174457e-19
- 0.0
- 0.0
- 0.0
effort:
- 0.0
- 0.0
- 0.0
- 0.0
- 0.0
- 0.0
- 0.0
---


```




