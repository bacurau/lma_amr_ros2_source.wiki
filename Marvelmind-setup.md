
**This page is dedicated to explaining how to download marvelmind software, how to setup the beacons and modem and how to place everything. You should test marvelmind with its dashboard**

## Downloading the dashboard

1. Access the [download page](https://marvelmind.com/download/) and dowload the latest marvelmind [program](https://marvelmind.com/pics/marvelmind_SW.zip). If the link is not working, just search for marvelming in google and go to the download pages.

2. Navigate to the dashboard folder. ``marvelmind_SW/01_Dashboard/02_linux``


3. Read and execute the instructions in ``dashboard_linux_manual_v2019_05_14.pdf and '!_Readme_dashboard_linux.txt'``. The name of the file might change.

> [!WARNING]
> You should read the instructions present in your download. If they are absent, you can use the following pdf and txt files as a reference, but the instructions might have changed with new versions.

[dashboard_linux_manual_v2019_05_14.pdf](https://github.com/user-attachments/files/30705550/dashboard_linux_manual_v2019_05_14.pdf)

[!_Readme_dashboard_linux.txt](https://github.com/user-attachments/files/30705553/_Readme_dashboard_linux.txt)

4. Navigate to your processor correct folder. Example: ``marvelmind_SW/01_Dashboard/02_linux/x86/``

5. Give execution permission `` chmod +x ./dashboard_x86``.

6. Execute the marvelmind dashboard. ``./dashboard_x86``.

<img width="957" height="524" alt="image" src="https://github.com/user-attachments/assets/1ba16cfe-f251-42a0-adcd-2ff477525eb4" />

> [!NOTE]
> Your dashboard might not look the same, and that is ok.

## Update beacons and modem firmware and configure them correctly

The firmware might be outdated. You will need to update the firmware in each beacon and modem.
1. Plug the beacon or modem on your pc.
2. Turn on the beacons and allow hex programming.

<img width="98" height="119" alt="image" src="https://github.com/user-attachments/assets/5d2a5749-9233-4540-b372-a0540172b96f" />

3. Run the dashboard. ``path_to_dashboard/dashboard_x86 ``
4. Open the firmware option and click in upload firmware.
<img width="589" height="60" alt="image" src="https://github.com/user-attachments/assets/0a2c3c2e-495b-419c-91f7-66cf4e675328" />

5. Choose the correct file. We are using NIA architecture.
 - Modem: ``marvelmind_SW/02_Modem_hw51/Modem_hw51_915_NIA.hex``.
 - Beacon: ``marvelmind_SW/04_Super_Beacon/Super_Beacon_1_2_3_915_NIA.hex``.

> [!NOTE]
> It usually opens the correct folder for the object you have plugged in (beacon or modem) and then you just choose the right file.

> [!WARNING]
> The dashboard might not recognize the device, close the dashboard, disconnect the device, plug it back on and reopen the dashboard.
> This can take a couple of tries. 

6. Click to update the firmware.
7. **For the beacons only from this step forward.** Choose a unique device address for each beacon


<img width="440" height="431" alt="device_adrress_marvelmind" src="https://github.com/user-attachments/assets/a0684e90-4ec3-4996-ba36-6179ef38c0fc" />

8. Choose 1 beacon to be a mobile one.

<img width="422" height="152" alt="image" src="https://github.com/user-attachments/assets/bde8f412-0ed1-441b-a91c-3ce9f612f7fa" />

You should see on the bottom left corner something like this.
<img width="107" height="21" alt="image" src="https://github.com/user-attachments/assets/7f659655-6ffd-4489-85a6-d5867495e867" />

9. All the other beacons are fixed. 

<img width="420" height="144" alt="image" src="https://github.com/user-attachments/assets/57833ffd-4ed7-4ee1-a3e5-058bb5644e84" />

<img width="185" height="73" alt="image" src="https://github.com/user-attachments/assets/3aa7ef4e-b097-4631-8ade-a6f2e609cbb9" />

> [!NOTE]
> For mobile beacons the name is Hedge$device_address-d.
> For fixed beacons the name is Beacon$device_address-d.

10. Click to write changes or write all.

<img width="428" height="101" alt="image" src="https://github.com/user-attachments/assets/fec8be81-cdbe-4897-a1fa-dd04b327c43f" />

## Placing the beacons and modem.

Now that you have download the dashboard, updated the firmware and setup the beacons and modem, you can place them in the real world. You need to charge the beacons and the battery in some of them is dead, so you will need a portable charger as well.

 This manual presents multiple options of placement, but i would suggest trying 01b for starters, even though is 2d.
[Marvelmind_Robotics_ENG_placement_manual.pdf](https://github.com/user-attachments/files/30709019/Marvelmind_Robotics_ENG_placement_manual.pdf)



## Tips

1. Take a duck tape and glue the marvelmind in high positions.
2. You can use 2 mobile beacons to get yaw orientation. The marvelmind manual has a section on "Paired Beacons", access the link [marvelmind_navigation_system_manual.pdf](https://github.com/user-attachments/files/30709132/marvelmind_navigation_system_manual.pdf).



## Other information can be found at

- [architectures_comparison.pdf](https://github.com/user-attachments/files/30709128/architectures_comparison.pdf)
- [marvelmind_navigation_system_manual.pdf](https://github.com/user-attachments/files/30709132/marvelmind_navigation_system_manual.pdf)

# Troubleshooting

- **./dashboard_x86: error while loading shared libraries: libgdk-x11-2.0.so.0: cannot open shared object file: No such file or directory**.

    **Solution** which has worked in a ubuntu 24 system:
    ```
    sudo apt install libgtk2.0-0
    ```
- If you are having issues with adding your user to dialout group, give temporary permissions with chmod (https://superuser.com/questions/295591/what-is-the-meaning-of-chmod-666). **Your device port might be different.**
```
chmod 0666 /dev/ttyACM0
```

