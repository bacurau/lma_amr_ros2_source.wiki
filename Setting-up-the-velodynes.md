1. Connect the power and Ethernet (RJ-45) cables to the Velodyne devices.
   If there is more than one cable near the Velodyne, don’t worry, we'll use Wireshark to verify that it’s connected correctly.
2. Install Wireshark
3. Launch Wireshark from the terminal with superuser permissions ``` sudo wireshark ```.
4. You should see something like this on your screen.

<img width="1223" height="416" alt="Screenshot from 2026-04-09 11-30-12" src="https://github.com/user-attachments/assets/656d6a08-0d4c-42f7-8360-4062173a97b7" />




5. Double-click the Ethernet interface; in this case, it is enp2s0, but there are other names, such as eth0.



<img width="1529" height=“797” alt="Screenshot from 2026-04-09 11:34:16" src="https://github.com/user-attachments/assets/d7104720-8544-438e-bf4c-a286eb7093f6" />

6. We have 2 Velodynes. To verify that the first Velodyne is sending data, add the filter
     ``` eth.src_resolved ~ "velodyne_38" ```


<img width="975" height="536" alt="Screenshot from 2026-04-09 11-03-55" src="https://github.com/user-attachments/assets/fb647911-f6fd-4920-b01e-d2c60a28f3d3" />


7. To verify that the second Velodyne is sending data, modify the filter to
     ```eth.src_resolved ~ “velodyne_10”```


<img width="975" height="574" alt="Screenshot from 2026-04-09 11-18-07" src="https://github.com/user-attachments/assets/3821a059-e57f-418a-8fe7-980fa593e394" />


> [!NOTE]
> This link is about filters https://www.wireshark.org/docs/wsug_html_chunked/ChWorkBuildDisplayFilterSection.html, but a lot of information is missing.



8. Go to http://192.200.253.204/ and http://192.200.253.202/ to view the Velodyne interface, which allows you to change certain settings.



<img width="975" height="574" alt="Screenshot from 2026-04-09 11-20-05" src="https://github.com/user-attachments/assets/c53f2d6a-86b9-4002-9f31-3286f2d0e4a2" />

> [!IMPORTANT]
> DO NOT USE DHCP IN THE CONFIGURATION, it will break the communication.

9. At this point, you should be able to see the packages arriving at wireshark and the velodyne web interface. However, the firewall ufw might block these packages. This means your ros2 program won't be able to access them. First, check if ufw is active and what rules are being applied.

```
sudo ufw status verbose
```
<img width="949" height="98" alt="image" src="https://github.com/user-attachments/assets/f5adae5d-2af6-4b9b-b5f2-39de289bc474" />


> [!IMPORTANT]
> Your IPs and ports might be different, please check your setup in the velodyne interface.

Now, add 2 rules to your ufw:

  9.1. Allows enp2s0 (ethernet cable) communication from the ipv4: 192.200.253.202 and port 2368 to the ip 192.200.253.14 and port 2369 with udp.

```
 sudo ufw allow in on enp2s0 from 192.200.253.202 port 2368 to 192.200.253.14 port 2369 proto udp
```
  9.2. Allows enp2s0 (ethernet cable) communication from the ipv4: 192.200.253.204 and port 2368 to the ip 192.200.253.14 and port 2370 with udp.
```
sudo ufw allow in on enp2s0 from 192.200.253.204 port 2368 to 192.200.253.14 port 2370 proto udp
```

<img width="942" height="200" alt="image" src="https://github.com/user-attachments/assets/9548a962-52e7-4e30-94df-6edcddc103f4" />
 

> [!NOTE]
> If none of these rules work, you can deactivate the firewall with ``` ufw disable ``` to see if it works. This is not recommended. However, 
> if it works, check if the IPV4s match the correct ones (the IPV4s values might have changed) and check if some added rule is not blocking 
> this traffic.
> To reactivate the firewall: ``` ufw enable ```.

> [!NOTE]
> To delete a rule, check their numbers with ```sudo ufw status numbered ``` and then ``` sudo ufw delete $RULE_NUMBER ```.
> Example: ``` sudo ufw delete 1 ```.


## Troubleshooting: Wireshark Filters

If no data appeared after applying the filters, try the filter  ```eth.src_resolved ~ "velodyne"```. 
If none of the filters work, there can be 2 problems: 

1. ethernet or power cables are not properly connected to the velodyne. Try to disconnect and connect the ethernet cable. Try switching the pluged cables as well. The ethernet cable, pluged to the velodyne, might not be pluged to the switch. 
2. Ip was not configured properly. Go to [Troubleshooting: Fixing Ethernet configuration](#troubleshooting-fixing-ethernet-configuration) 



## Troubleshooting: Fixing Ethernet configuration
It is possible that the connection to Velodyne was not established automatically. 

In the wireshark program, you might see the message "Who has 192.200.253.14? Tell 192.200.253.204". This means that the sensor (ip:192.200.253.204) is looking for the ip:192.200.253.14 address to communicate with. The second ip (192.200.253.14) should be the computer ethernet ip. 
To resolve this, simply change your computer’s Ethernet settings.

<img width="813" height="530" alt="Screenshot from 2026-04-09 10-55-40" src="https://github.com/user-attachments/assets/50b7807c-7b25-4f54-b985-4b8fe1da1dfe" />

<img width="813" height="530" alt="Screenshot from 2026-04-09 10-58-49" src="https://github.com/user-attachments/assets/ceac2668-b239-4171-b6e3-e1311b0257f6" />

> [!IMPORTANT]
> DO NOT USE DHCP IN THE CONFIGURATION, it will break the communication.

