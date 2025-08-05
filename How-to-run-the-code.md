# Description of how to run the code

## For first time users

When running the code for the first time, the IMU sub module can return the following error: _No MTi device found_. This happens because your user does not have permission to read and write in the IMU port.
The documentation for the sub module explains how to fix it (<https://github.com/xsenssupport/Xsens_MTi_ROS_Driver_and_Ntrip_Client/tree/main>), but we will repeat this information here.

Most common solution:

1. Check if your user is in the dialout group. This command shows all groups the user belongs to.

```bash
groups $USER
```

> [!NOTE]
> The variable $USER can be empty, so you should run the command `echo $USER` in the terminal
> to check if the variable is not empty.

     
2. If not, add your user to it.

```bash
sudo usermod -G dialout -a $USER
```

3. Reboot your computer

```bash
sudo reboot
```

## Executing the code

> [!WARNING]
> You should be inside a docker container before building and running the code. See [2- Accessing docker](https://github.com/bacurau/lma_amr_ros2_source/wiki/2%E2%80%90-Accessing-docker).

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

This image shows a simplified version of the sequence you should have followed.
<img width="1668" height="509" alt="image" src="https://github.com/user-attachments/assets/3f13c144-4876-424b-8060-3adf2ad9903d" />



### Troubleshooting: ST-LINK Not Found in STM32CubeIDE

If you encounter the following error when attempting to flash firmware using **STM32CubeIDE**:

```text
No ST-LINK detected. Please connect an ST-LINK and restart the debug session.
```

This issue is most commonly caused by the **`stlink-tools`** package not being installed on your system.

#### Solution

Make sure the `stlink-tools` package is installed. This package provides the necessary drivers and command-line utilities for STM32 ST-LINK programmers.

##### On Debian/Ubuntu-based systems

```bash
sudo apt install stlink-tools
```

After installing the package, restart the computer and try flashing the firmware again.
