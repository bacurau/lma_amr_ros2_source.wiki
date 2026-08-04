**This page is dedicated to explaining how to download marvelmind software, how to setup the beacons and modem and how to place everything. You should test marvelmind with its dashboard before trying the ros2 driver.**

## Downloading the dashboard

1. Access the [download page](https://marvelmind.com/download/) and dowload the latest marvelmind [program](https://marvelmind.com/pics/marvelmind_SW.zip). If the link is not working, just search marvelmind and go to dowload pages.

2. Navigate to the dashboard folder. ``marvelmind_SW/01_Dashboard/02_linux``


3. Read and execute the instructions in ``dashboard_linux_manual_v2019_05_14.pdf and '!_Readme_dashboard_linux.txt'``. The name of the file might change.

> [!WARNING]
> You should the instructions present in your download. If they are absent, you can use the following pdf and txt files as a reference, but the instructions might have changed with new versions.

[dashboard_linux_manual_v2019_05_14.pdf](https://github.com/user-attachments/files/30705550/dashboard_linux_manual_v2019_05_14.pdf)

[!_Readme_dashboard_linux.txt](https://github.com/user-attachments/files/30705553/_Readme_dashboard_linux.txt)

4- Navigate to your processor correct folder. Example: ``marvelmind_SW/01_Dashboard/02_linux/x86/``

5- Execute the marvelmind dashboard. ``./dashboard_x86``

<img width="1915" height="1048" alt="image" src="https://github.com/user-attachments/assets/1ba16cfe-f251-42a0-adcd-2ff477525eb4" />


## Update beacons and modem firmware

The firmware might be outdated. You will need to update the firmware in each beacon and modem.
1. Plug the beacon or modem on your pc.
2. Turn on the beacons and allow hex programming.

<img width="98" height="119" alt="image" src="https://github.com/user-attachments/assets/5d2a5749-9233-4540-b372-a0540172b96f" />

3. Run the dashboard. ``path_to_dashboard/dashboard_x86 ``
4. Open the firmware option and click the upload firmware
<img width="589" height="60" alt="image" src="https://github.com/user-attachments/assets/0a2c3c2e-495b-419c-91f7-66cf4e675328" />


5. Choose the correct file. We are using NIA architecture. 
 - Modem: ``marvelmind_SW/02_Modem_hw51/Modem_hw51_915_NIA.hex``. 
 - Beacon: ``marvelmind_SW/04_Super_Beacon/Super_Beacon_1_2_3_915_NIA.hex``. 

> [!NOTE]
> It usually opens the correct folder for the object you have plugged in (beacon or modem) and then you just choose the right file.

## Setup of beacons and modem

1. Charge the beacons and portable chargers. The battery in some of them is dead, so you will need a portable charger attached to it.
2. Turn on the beacons and allow hex programming.

<img width="98" height="119" alt="image" src="https://github.com/user-attachments/assets/5d2a5749-9233-4540-b372-a0540172b96f" />



