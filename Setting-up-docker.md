1. Clone the docker repository.

```
git clone git@github.com:bacurau/lma_amr_ros2_docker_environment.git
```

2. Navigate to it.
```
cd lma_amr_ros2_docker_environment/
```
3. If docker draft is not merged to main, change branch to docker draft.

``` 
git switch docker_draft
 ``` 

4. Clone this repository with its submodules.
```
 git clone --recurse-submodules -b sensors_submodules git@github.com:bacurau/lma_amr_ros2_source.git persistent 
```

To properly set up and build the docker, please follow the instructions at https://github.com/bacurau/lma_amr_ros2_docker_environment.

> [!NOTE]
> The instructions might be in a branch called docker_draft.
