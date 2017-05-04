# Using Rosrun

Open a terminal window, making sure the ROS setup.bash is sourced and enter `roscore`. The `roscore` is the communication core which coordinates between the various ROS node processes and starts the parameter server.

In a separate terminal window, with the `setup.bash` script sourced, use the rosrun command to start your ros node. 

`rosrun package_name executable_name`

rosrun takes a variable number of arguments. The first argument is the package name where the executable resides. the second is the executable name, given in the [CMakeLists.txt](https://github.com/uvic-auvic/Software_Sandbox/wiki/Organising-ROS-Packages-and-CMakeLists#cmakeliststxt-contents). A number of arguments can be further added, which will be passed to the ROS node as command-line arguments. 

For each process, you will need to open a new terminal window, which makes rosrun undesirable, especially for an autonomous system.

# Using Roslaunch

# Roslaunch Files