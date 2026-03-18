This page will teach you how to setup a debugger for ros2.


# Manual setup with gdb terminal

1. Build your project with debug options.
```
colcon build colcon build --cmake-args "-DCMAKE_BUILD_TYPE=Debug"
```

2. Source your project
```
. ./install/local_setup.bash
```

3. Find the path of the executable you want to debug. The pattern is: __"$path_to_your_ros2_project/install/$package_name/lib/$package_name/$executable_name".__
Example: /home/ivan/Documents/MestradoComBacurau/Robo/EstudoRos/debug/install/p7/lib/p7/n7

3. Run the command:
```
gdb -tui program_path
```
Example: gdb -tui /home/ivan/MyProject/



