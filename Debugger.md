This page will teach you how to setup a debugger for ros2.


## Manual setup using gdb directly on terminal
> [!TIP]
> Good tutorials for gdb can be found in https://juraph.com/miscellaneous/ros2_and_gdb/ and https://beej.us/guide/bggdb/.



1. Build your project with debug options. Skip this if you have already built and wants to attach debugger to a running process.
```
colcon build colcon build --cmake-args "-DCMAKE_BUILD_TYPE=Debug"
```

2. Source your project
```
. ./install/local_setup.bash
```

3. Find the path of the executable you want to debug. The pattern is: __"$path_to_your_ros2_project/install/$package_name/lib/$package_name/$executable_name".__ Example: /home/ivan/Documents/MestradoComBacurau/Robo/EstudoRos/debug/install/p7/lib/p7/n7


**After the basic setup you have 2 options: to launch a ros2 executable with the debugger or to attach the debugger to a already running process. **


## Launch executable with debugger

4. Run the command:
```
gdb -tui $program_path
```
Example: gdb -tui /home/ivan/Documents/MestradoComBacurau/Robo/EstudoRos/debug/install/p7/lib/p7/n7

## Attach debugger to running process (a ros2 executable/node)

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







