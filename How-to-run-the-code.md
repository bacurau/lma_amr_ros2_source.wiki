## Executing the code

> [!WARNING]
> You should be inside a docker container before building and running the code. See [2- Accessing docker](https://github.com/bacurau/lma_amr_ros2_source/wiki/2%E2%80%90-Accessing-docker). If you are inside the docker container, you should be in the persistent folder.

1. Navigate to the scripts folder.
```bash
cd /persistent/scripts
```

> [!IMPORTANT]
> If you did not specify a branch when cloning this repository, the submodules might not have been cloned.
> To fix: navigate to /persistent (```cd /persistent```) and init the submodules  (```git submodule update --init --recursive```);

2. Execute the script.

``` bash
./main.bash
```

The docker password is ```amr```.

> [!NOTE]
> The script installs de ros2 dependencies (including micro-ROS) builds and runs the project with 
> ```ros2 launch amr_launch amr_launch.py```. The scripts are commented, so check them for more details.


3. Change the ROS2 domain id to 25 in a new terminal which will allow you to see the topics.
``` bash
export ROS_DOMAIN_ID=25
ros2 topic list # to see the current topics.
```
> [!NOTE]
> The default ROS_DOMAIN_ID is 0, but because we are using ROS_DOMAIN_ID=25, you would not be able to see the ROS2 topics in a new terminal tab.









## Summary

This image shows a simplified version of the sequence you should have followed.

<img width="1087" height="525" alt="fluxo_de_configuracao_e_execucao" src="https://github.com/user-attachments/assets/8b143ef8-d1e5-4f5a-96b0-7a740031f9e1" />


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


### Troubleshooting: _No MTi device found_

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


