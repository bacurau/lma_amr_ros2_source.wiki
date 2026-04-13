1. Connect the power and Ethernet (RJ-45) cables to the Velodyne devices.
   If there is more than one cable near the Velodyne, don’t worry, we'll use Wireshark to verify that it’s connected correctly.
2. Install Wireshark
3. Launch Wireshark from the terminal with superuser permissions ``` sudo wireshark ```.
4. You should see something like this on your screen.

<img width="1223" height="416" alt="Screenshot from 2026-04-09 11-30-12" src="https://github.com/user-attachments/assets/656d6a08-0d4c-42f7-8360-4062173a97b7" />




5. Double-click the Ethernet interface; in this case, it is enp2s0, but there are other names, such as eth0.



<img width="1529" height=“797” alt="Screenshot from 2026-04-09 11:34:16" src="https://github.com/user-attachments/assets/d7104720-8544-438e-bf4c-a286eb7093f6" />


> [!IMPORTANT]
> You will apply 2 filters to view the data from the Velodynes. If they do not appear, try the filter  ```eth.src_resolved ~ "velodyne"```. 
> If none of the filters work, there can be 2 problems: 
> 1- ethernet or power cables are not properly connected to the velodyne. Try to disconnect and connect the ethernet cable. Try switching the pluged cables as well. The ethernet cable, pluged to the velodyne, might not be pluged to the switch.
> 2- Ip was not configured properly. Go to [Fixing Ethernet Configuration](#fixing-ethernet-configuration) 


6. We have 2 Velodynes. To verify that the first Velodyne is sending data, add the filter
     ``` eth.src_resolved ~ "velodyne_38" ```


<img width="975" height="536" alt="Screenshot from 2026-04-09 11-03-55" src="https://github.com/user-attachments/assets/fb647911-f6fd-4920-b01e-d2c60a28f3d3" />


7. To verify that the second Velodyne is sending data, modify the filter to
     ```eth.src_resolved ~ “velodyne_10”```


<img width="975" height="574" alt="Screenshot from 2026-04-09 11-18-07" src="https://github.com/user-attachments/assets/3821a059-e57f-418a-8fe7-980fa593e394" />


> [!NOTE]
> This link is about filter https://www.wireshark.org/docs/wsug_html_chunked/ChWorkBuildDisplayFilterSection.html, but a lot of information is missing.



8. Go to http://192.200.253.204/ and http://192.200.253.202/ to view the Velodyne interface, which allows you to change certain settings.



<img width="975" height="574" alt="Screenshot from 2026-04-09 11-20-05" src="https://github.com/user-attachments/assets/c53f2d6a-86b9-4002-9f31-3286f2d0e4a2" />

> [!IMPORTANT]
> DO NOT USE DHCP IN THE CONFIGURATION, it will break the communication.



## Fixing Ethernet configuration
It is possible that the connection to Velodyne was not established automatically. 

In the wireshark program, you might see the message "Who has 192.200.253.14? Tell 192.200.253.204". This means that the sensor (ip:192.200.253.204) is looking for the ip:192.200.253.14 address to communicate with. The second ip (192.200.253.14) should be the computer ethernet ip. 
To resolve this, simply change your computer’s Ethernet settings.

<img width="813" height="530" alt="Screenshot from 2026-04-09 10-55-40" src="https://github.com/user-attachments/assets/50b7807c-7b25-4f54-b985-4b8fe1da1dfe" />

<img width="813" height="530" alt="Screenshot from 2026-04-09 10-58-49" src="https://github.com/user-attachments/assets/ceac2668-b239-4171-b6e3-e1311b0257f6" />

> [!IMPORTANT]
> DO NOT USE DHCP IN THE CONFIGURATION, it will break the communication.

