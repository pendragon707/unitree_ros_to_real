# Docker with ros1 noetic for unitree

Build
```bash
. /opt/ros/noetic/setup.bash
cd catkin_ws
catkin_make
source devel/setup.bash
```

Before you run expamle program, please run 

```bash
roslaunch unitree_legged_real real.launch ctrl_level:=highlevel
```

or
```bash
roslaunch unitree_legged_real real.launch ctrl_level:=lowlevel
```

It depends which control mode you want to use.

Then, if you want to run high-level control mode, you can run example_walk node 
```bash
rosrun unitree_legged_real example_walk
```

If you want to run low-level control mode, you can run example_position program node 
```bash
rosrun unitree_legged_real example_position
```
