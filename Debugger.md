This page will teach you how to setup a debugger for ros2.


1. Install gdb and gdbserver packages. 

2. Build your project with debug options.
```
colcon build --symlink-install --cmake-args "-DCMAKE_BUILD_TYPE=Debug"
```

3. Source your project
```
. ./install/local_setup.bash
``` 


> [!IMPORTANT]  
> The folder "$path_to_your_ros2_project/install/$package_name/lib/$package_name/$executable_name" will only be available after you build the ros2 project. However, you will have to build again
> throught the changes made in the launch files, or use --symlink-install flag in the colcon build command. 



4. You can debug using [Setup with Vscode](#setup-with-vscode) or using the [Setup with gdb terminal](#setup-with-gdb-terminal).



# Setup with Vscode

1. Download the vscode debugger extension (every language has their extensions). Should appear as a little bug in vscode:
<img width="51" height="48" alt="image" src="https://github.com/user-attachments/assets/18900d31-423b-4a70-90f8-5c2ee4a185b1" />


2. Create a folder called .vscode at the root of the place you opened vscode.
Example:
- ``` code debug ```: debug is the root folder

<img width="306" height="80" alt="image" src="https://github.com/user-attachments/assets/a08f8191-b84d-4a57-a6c4-3cd6d5523633" />


3. Create a launch.json file inside of the .vscode folder you just created.
> [!IMPORTANT]  
> The name of the file needs to be launch.json and it has be inside of the __.vscode__ folder.

4. The bellow json file has 3 configurations:

- Attach: attach the debugger to a running ros2 node.
- Launch: launch a ros2 node in debugger node with a gdbserver.
- Launch without server: launch a ros2 node in debugger node without a gdbserver. Note: this approach will not work with ros2 launch files.

```
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "(Attach) ros2 debugger",
            "type": "cppdbg",
            "request": "attach",
            "program": "program",
            "MIMode": "gdb",
            "processId": "pid",
            "useExtendedRemote": false,
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                },
                {
                    "description": "Set Disassembly Flavor to Intel",
                    "text": "-gdb-set disassembly-flavor intel",
                    "ignoreFailures": true
                }
            ]
        },
        
        {
            "name": "(Launch) ros2 debugger",
            "type": "cppdbg",
            "request": "launch",
            "program": "program",
            "args": [],
            "stopAtEntry": true,         
            "cwd": "/",
            "environment": [],
            "miDebuggerServerAddress": "localhost:3000",
            "externalConsole": false,
            "MIMode": "gdb",
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                },
                {
                    "description": "Set Disassembly Flavor to Intel",
                    "text": "-gdb-set disassembly-flavor intel",
                    "ignoreFailures": true
                }
            ]
        }, 
        {
            "name": "(Launch without server) ros2 debugger",
            "type": "cppdbg",
            "request": "launch",
            "program": "program",
            "args": [],
            "stopAtEntry": true,         
            "cwd": "/",
            "environment": [],
            "externalConsole": false,
            "MIMode": "gdb",
             "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                },
                {
                    "description": "Set Disassembly Flavor to Intel",
                    "text": "-gdb-set disassembly-flavor intel",
                    "ignoreFailures": true
                }
            ]
        }


    ]
}

```


5. Find the path of the executable you want to debug and write it the variable "program". The pattern is: __"$path_to_your_ros2_project/install/$package_name/lib/$package_name/$executable_name".__ Example: /home/ivan/Documents/MestradoComBacurau/Robo/EstudoRos/debug/install/p7/lib/p7/n7. You need to pass the full path. You can insert the value in the program variable for the 3 configurations.

- To use the attach configuration, go to [VSCode ROS2 debugger](#vscode-attach-attach-ros2-debugger).
- To use launch with server, go to [VSCode launch debugger](#vscode-launch-launch-ros2-debugger-or-launch-without-server-ros2-debugger).
- To use launch without server, go to [VSCode launch without server](#vscode-launch-without-serverlaunch-without-server-ros2-debugger).



## Vscode attach: (Attach) ros2 debugger



1. Run your ros2 project.


2. Find the $pid of the process.
```
ps -ef | grep $package_name/$name_of_executable
```
Example: ps -ef | grep p7/n7

<img width="1096" height="57" alt="image" src="https://github.com/user-attachments/assets/23d11968-f466-4118-bc78-b47b6c1b52c2" />

In this case, the $pid would be _503640_. That is, the pid of the $program_path we found earlier.

3. Change the value of "program": to "$program_path" and "processId": to $pid in the "(Attach) ros2 debugger" configuration in the launch.json file. The pattern is: __"$path_to_your_ros2_project/install/$package_name/lib/$package_name/$executable_name".__ 
Example:
- "program": "/home/ivan/Documents/MestradoComBacurau/Robo/EstudoRos/debug/install/p7/lib/p7/n7"
- "processId": "330657"


4. Click on the debugger extension, choose the attach launcher ((Attach) ros2 debugger) and click on the green play button.
<img width="493" height="326" alt="image" src="https://github.com/user-attachments/assets/031407bd-b72c-41e2-acd4-c29c8d52d9d7" /> 

> [!NOTE] 
> You can change the name parameter if you would like. 
>  "name": "(Attach) ros2 debugger" => "name": "my own name".

**------------------- Debugger is running------------------------**


## Vscode launch: (Launch) ros2 debugger

1. Change the value of "program": to "$program_path" (path to your executable) in the launch.json file. The pattern is: __"$path_to_your_ros2_project/install/$package_name/lib/$package_name/$executable_name".__ 
Example:
- "program": "/home/ivan/Documents/MestradoComBacurau/Robo/EstudoRos/debug/install/p7/lib/p7/n7"

**To launch your ros2 project with the debugger, you have 2 options: [executing a single node](#executing-single-node) or [using a ros2 launch file](#using-a-ros2-launch-file)**

### Executing single node

1.  Run you executable with the command: ``` ros2 run --prefix "gdbserver localhost:3000" pkg_name executable_name ```. Example: ros2 run --prefix "gdbserver localhost:3000" p7 n7 

2. Choose the "(Launch) ros2 debugger" configuration and click the green play button.
            <img width="500" height="204" alt="image" src="https://github.com/user-attachments/assets/7df0c6b9-790a-42e5-a97a-a66c473557f9" />

**------------------- Debugger is running------------------------**

### Using a ros2 launch file

A gdb server is needed when running a ros2 launch file. Therefore, the following changes are necessary

1. Open the ros2 launch file which contains the node you want to debug.
2. Add the parameter "prefix" with the value "gdbserver localhost:3000". Example with a python file:
```
c_node = Node (
        prefix='gdbserver localhost:3000',
        executable='n5',
        package='p5',
        namespace='/',
        output='screen',
        name='n5_de_fora',
 )
```
3.  Source your project
```
. ./install/local_setup.bash
``` 
4. Launch your ros2 project ``` ros2 launch pkg_name ros2_launcher_name ```
5. Enter the debug extension, choose the configuration "(Launch) ros2 debugger" and click on the green play button.

<img width="500" height="204" alt="image" src="https://github.com/user-attachments/assets/a6fc3020-dc73-46b9-a148-33e266e81ca6" />

**------------------- Debugger is running------------------------**

## VScode launch without server:(Launch without server) ros2 debugger

1. Change the value of "program": to "$program_path" (path to your executable) in the launch.json file. The pattern is: "$path_to_your_ros2_project/install/$package_name/lib/$package_name/$executable_name".
Example:
- "program": "/home/ivan/Documents/MestradoComBacurau/Robo/EstudoRos/debug/install/p7/lib/p7/n7"

**To launch your ros2 project without a server, you have 1 option: [Executing single node](#executing-single-node).**

### Executing single node

1. Choose the "(Launch without server) ros2 debugger" configuration and click the green play button.

<img width="500" height="204" alt="image" src="https://github.com/user-attachments/assets/686f2fad-1f1d-44b2-9cd8-ed80cc25ce4d" />
    

**------------------- Debugger is running------------------------**


# Setup With Gdb Terminal
> [!TIP]
> Good tutorials for gdb can be found in https://juraph.com/miscellaneous/ros2_and_gdb/ and https://beej.us/guide/bggdb/.



After the basic setup you have 2 options: to [launch a ros2 executable with the debugger](#gdb-terminallaunch) or to [attach the debugger to a already running process](#gdb-terminalattach).


## Gdb terminal:launch

1. Run the command:
```
gdb -tui $program_path
```
The pattern for $program_path is: "$path_to_your_ros2_project/install/$package_name/lib/$package_name/$executable_name".

Example: gdb -tui /home/ivan/Documents/MestradoComBacurau/Robo/EstudoRos/debug/install/p7/lib/p7/n7

**------------------- Debugger is running------------------------**

## Gdb terminal:attach

1. Find the $pid of the process.
```
ps -ef | grep $package_name/$name_of_executable
```
Example: ps -ef | grep p7/n7

<img width="1096" height="57" alt="image" src="https://github.com/user-attachments/assets/23d11968-f466-4118-bc78-b47b6c1b52c2" />

In this case, the $pid would be _503640_. That is, the pid of the $program_path we found earlier.


2. Attach the gdb debugger to the process. You need "sudo" to attach to a running process.
```
sudo gdb -tui --pid="$choosen_pid"
```
Example: sudo gdb -tui --pid=503640

**------------------- Debugger is running------------------------**

> [!NOTE]
> The "-tui" option is used to show to the user the code being debugged directly in the terminal window. Remove this option if you don't need to see the code.



# Troubleshooting
## Code not showing on the gdb terminal
If you do not see the code in your screen, create a breakpoint to a part of the code you know will pass by. For example: "b n7.cpp:21", creates a breakpoint at line 21 in the file n7.cpp.

<img width="1468" height="771" alt="image" src="https://github.com/user-attachments/assets/79cc39e2-194d-44ff-832c-c4fb3f96504e" />

Type c and enter.

<img width="1468" height="771" alt="image" src="https://github.com/user-attachments/assets/ac2c32bd-0af5-429e-9481-e5350ac78115" />

Type your breakpoint (example: b n7.cpp:21) and then let the code run with the "c" command.

<img width="1468" height="771" alt="image" src="https://github.com/user-attachments/assets/5c6bda58-4651-4659-a8f8-25532e08e90b" />

If you don't want this breakpoint later, remove it.
1. List breakpoints
```
info b
```
<img width="1423" height="94" alt="image" src="https://github.com/user-attachments/assets/c42bb546-6c84-43b8-a831-1b92f26b10da" />

2. Delete breakpoint
```
del $number_of_the_breakpoint
```











