# Welcome to the lma_amr_ros2_source wiki!

This repository provides an overview of the code structure for the Autonomous Mobile Robot (AMR) developed in the Laboratory of Autonomous Mobility. In portuguese, _Laboratório de Mobilidade Autônoma_ (LMA).

There are 3 repositories in total for this project.

* https://github.com/bacurau/lma_amr_ros2_source: has the ros2 code and it's the repository of the wiki you are currently reading.
* https://github.com/bacurau/lma_amr_ros2_embedded: has the embedded code related to the stm32 board.
* https://github.com/bacurau/lma_amr_ros2_docker_environment#: has the code for the docker implementation. Enabling easier replication of the robot system in another computer. 
 
> [!IMPORTANT]  
> Clone the lma_amr_ros2_source repository as a submodule inside of lma_amr_ros2_docker_environment, the full explanation can be found in the lma_amr_ros2_docker_environment repository.


## What is this project?
We are developing a slow autonomous mobile vehicle using ros2.


## How it is being developed
 
A branch called core was created with the basic elements of the software. In this case, the sub modules responsible for creating a bridge between the sensors drivers and ros2 and **basic functionalities to be determined**. See the image below.

![core](https://github.com/user-attachments/assets/c0f7b126-b67a-4b52-b9b0-9d7bbd95c2b3)

The idea is to have a branch with only the most basic functionalities and build everything else on top of it.
This can be made clear looking at the picture of _Source_, in which all new branchs depend on some way or another of the _core_.
 
![source](https://github.com/user-attachments/assets/70a33136-507f-4b85-a6b0-b846f967949b)


## How to navigate this wiki

To proper understand how to use this project you should read the following pages in order:

[1- How to access the robot](https://github.com/bacurau/lma_amr_ros2_source/wiki/1%E2%80%90-How-to-access-the-robot)

[2‐ Accessing docker](https://github.com/bacurau/lma_amr_ros2_source/wiki/2%E2%80%90-Accessing-docker)

[3‐ How to run the code](https://github.com/bacurau/lma_amr_ros2_source/wiki/3%E2%80%90-How-to-run-the-code)

[4‐ How to add new things](https://github.com/bacurau/lma_amr_ros2_source/wiki/4%E2%80%90-How-to-add-new-things)


