This page will teach you how to setup a debugger for ros2.


1. Build your project with debug options. Skip this if you have already built and wants to attach debugger to a running process.
```
colcon build colcon build --cmake-args "-DCMAKE_BUILD_TYPE=Debug"
```

2. Source your project
```
. ./install/local_setup.bash
```


3. Find the path of the executable you want to debug. The pattern is: __"$path_to_your_ros2_project/install/$package_name/lib/$package_name/$executable_name".__ Example: /home/ivan/Documents/MestradoComBacurau/Robo/EstudoRos/debug/install/p7/lib/p7/n7. You need to pass the full path.


You can debug using [gdb directly on terminal](#manual-setup-using-gdb-directly-on-terminal) or using the [vscode interface](#manual-setup-using-gdb-with-vscode-interface).



## Manual setup using gdb directly on terminal
> [!TIP]
> Good tutorials for gdb can be found in https://juraph.com/miscellaneous/ros2_and_gdb/ and https://beej.us/guide/bggdb/.



After the basic setup you have 2 options: to [launch a ros2 executable with the debugger](#gdb-terminallaunch) or to [attach the debugger to a already running process](#gdb-terminalattach).


### Gdb terminal:launch

4. Run the command:
```
gdb -tui $program_path
```
Example: gdb -tui /home/ivan/Documents/MestradoComBacurau/Robo/EstudoRos/debug/install/p7/lib/p7/n7

### Gdb terminal:attach

4. Find the $pid of the process.
```
ps -ef | grep $name_of_executable
```
Example: ps -ef | grep n7

<img width="1086" height="78" alt="image" src="https://github.com/user-attachments/assets/81d171ff-2fa2-42ce-87ba-20ec4cee3f35" />

In this case, the $pid would be _403412_. That is, the pid of the $program_path we found earlier.


5. Attach the gdb debugger to the process. You need "sudo" to attach to a running process.
```
sudo gdb -tui --pid="$choosen_pid"
```
Example: sudo gdb -tui --pid=403412


> [!NOTE]
> The "-tui" option is used to show to the user the code being debugged directly in the terminal window. Remove this option if you don't need to see the code.


## Manual setup using gdb with vscode interface
4. Download the vscode debugger extension (every language has their extensions). Should appear as a little bug in vscode:
<img width="51" height="48" alt="image" src="https://github.com/user-attachments/assets/18900d31-423b-4a70-90f8-5c2ee4a185b1" />


4. Create a folder called .vscode at the root of the place you opened vscode.
Example:
- ``` code debug ```: debug is the root folder

<img width="306" height="80" alt="image" src="https://github.com/user-attachments/assets/a08f8191-b84d-4a57-a6c4-3cd6d5523633" />


5. Create a launch.json file and use the complete or minimal version. The complete version has additional commands to make it prettier.
> [!IMPORTANT]  
> The name of the file needs to be launch.json and it has be inside of the __.vscode__ folder.

Complete version:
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
        }


    ]
}

```

Minimal version:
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
            "useExtendedRemote": false
        },
        
        {
            "name": "(Launch) ros2 debugger",
            "type": "cppdbg",
            "request": "launch",
            "program": "program",
            "stopAtEntry": true,         
            "cwd": "/",
            "miDebuggerServerAddress": "localhost:3000",
            "externalConsole": false,
            "MIMode": "gdb"
        }
    ]
}

```

### Vscode attach
6. Find the $pid of the process.
```
ps -ef | grep $name_of_executable
```
Example: ps -ef | grep n7

<img width="1086" height="78" alt="image" src="https://github.com/user-attachments/assets/81d171ff-2fa2-42ce-87ba-20ec4cee3f35" /> 

7. Change the value of "program": to "$program_path" and "processId": to $pid in the launch.json file.
Example:
- "program": "/home/ivan/Documents/MestradoComBacurau/Robo/EstudoRos/debug/install/p7/lib/p7/n7"
- "processId": "330657"


8. Click on the debugger extension.
9. Choose the attach launcher ((Attach) ros2 debugger).

> [!NOTE] 
> You can change the name parameter if you would like. 
>  "name": "(Attach) ros2 debugger" => "name": "my own name".
10. Click on the green play button.
<img width="493" height="326" alt="image" src="https://github.com/user-attachments/assets/031407bd-b72c-41e2-acd4-c29c8d52d9d7" />

### Vscode launch


## Troubleshooting
### Code not showing on the gdb terminal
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






