You need to do 3 things to run the ros2 project.
1. Access the robot: this page.
2. Setup a docker container inside the robot and clone this repository inside of it: [Setting up docker](#Setting-up-docker).
3. Run the code inside the docker container: [How to run the code](#How-to-run-the-code)


## SSH

### First time users
The ssh access was setup using tailscale. The link [https://tailscale.com/kb/1017/install](https://tailscale.com/kb/1017/install) explains how the setup was done. Basically, a Tailscale network (known as a tailnet) was created and then other devices were added. This allows only permitted devices to access the computer using ssh.

Follow this steps for your first access:
1. Access Taiscale website to check how to create an account and download Tailscale.
2. You have to connect you computer to Tailscale, in linux terminal this is 

```
tailscale up
tailscale login
```
The command might change, so if you have any questions, just check the Tailscale documentation.

3. Ask someone with access to the email robo.lma.unicamp@gmail.com to send you an tailscale invite.

> [!NOTE]
> For the one sending the invite, you have to login to tailscale using the robot account and then share the access. In the website, find the page where it shows all your machines, find the robot machine (for example: lma-amr) and share its access.

4. After accepting the invite, you can access the machine with ``ssh``.
### Accessing via terminal

1. In a linux terminal type the following command:
```bash
ssh lma@ip_shown_on_tailscale
```

Example:
```bash
ssh lma@92.145.85.61
```

### Accessing via Vscode 
1- Install and enable _Remote explorer_ in Vscode extensions 

<img width="664" height="168" alt="image" src="https://github.com/user-attachments/assets/1b14df09-c1df-4172-a874-550597ec976e" />


2- Click on the _Remote explorer_ extension

<img width="52" height="99" alt="image" src="https://github.com/user-attachments/assets/cce767b3-faf4-4685-a3d3-192a400cb852" />

3- Click to add a new ssh connection


<img width="444" height="82" alt="image" src="https://github.com/user-attachments/assets/0edc7f7e-ed9e-4425-88d2-24760fd52b5e" />

<img width="444" height="82" alt="image" src="https://github.com/user-attachments/assets/6f016f13-767e-40b5-8458-2ed8d75362ca" />


4- Type: 
```bash
ssh lma@ip_shown_on_tailscale
```
Example:
```bash
ssh lma@92.145.85.61
```

## Anydesk

The user can access the robot using Anydesk, allowing the user to use a graphical interface.

1. Type the anydesk address of the laptop connected to the robot and then click connect.

<img width="446" height="163" alt="image" src="https://github.com/user-attachments/assets/eec4b360-9616-4070-8611-e5bbe8287bc6" />


> [!WARNING]
> Every type of access (ssh or Anydesk) needs the laptop's password. At this point in time, the ip, anydesk address and laptop password will not be written here, as this is sensible information. Future discussions might overturn this decision. 




