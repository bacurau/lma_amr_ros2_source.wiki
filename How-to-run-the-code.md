# Description of how to run the code

## For first time users
When running the code for the first time the IMU sub module can return the following error: _No MTi device found_. This happens because your user does not have permission to read and write in the IMU port.
The documentation for the sub module explains how to fix it (https://github.com/xsenssupport/Xsens_MTi_ROS_Driver_and_Ntrip_Client/tree/main), but we will repeat this information here.

Most common solution:

1. Check if your user is in the dialout group. This command shows all groups the user belongs to.

```bash
groups $USER
```
2. If not, add your user to it.

```bash
sudo usermod -G dialout -a $USER
```
3- Reboot your computer

```bash
sudo reboot
```

## Executing the code

1. Builds the code. 
``` bash
colcon build
```

2. Does the setup so ros2 can find your packages.  
``` bash
. ./install/setup.sh 
```
3. Execute the launch file to start multiple packages.  

``` bash
ros2 launch launch_file.py  (need to put correct launch file name)
``` 





