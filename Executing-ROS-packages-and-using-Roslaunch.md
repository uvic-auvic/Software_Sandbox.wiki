# Using Rosrun

Open a terminal window, making sure the ROS setup.bash is sourced and enter `roscore`. The `roscore` is the communication core which coordinates between the various ROS node processes and starts the parameter server.

In a separate terminal window, with the `setup.bash` script sourced, use the rosrun command to start your ros node. 

`rosrun package_name executable_name`

rosrun takes a variable number of arguments. The first argument is the package name where the executable resides. the second is the executable name, given in the [CMakeLists.txt](https://github.com/uvic-auvic/Software_Sandbox/wiki/Organising-ROS-Packages-and-CMakeLists#cmakeliststxt-contents). A number of arguments can be further added, which will be passed to the ROS node as command-line arguments. 

For each process, you will need to open a new terminal window, which makes rosrun undesirable, especially for an autonomous system.

# Roslaunch

Roslaunch is an alternative to manually setting up a roscore and executing the packages you want through the shell.
Instead we will be using launchfiles, which are markup files. Launchfiles allow us to specify which packages we want to to start, as well as failure conditions, such as whether the system should shutdown in case of node failure.
Each package (or executable) has it's own launchfile, which is responsible for providing default parameters into the node at runtime.

```
<launch>
  <!--Set an argument that we might want to use-->
  <arg name="argName" default="defaultValue"/>
  
  <node name="AnyName" pkg="pkgName" type="executableName" required="true">
  </node>
  
</launch>
```

- The node tag is how we specifiy which executable we want to run.
- The required property on the end of the node is optional, which will default to false if not present. If it is set to true, then the entire roscore and all other running nodes will shutdown in the event that this node shutsdowns, sucessfully or unsucessfully.

To launch this launchfile, sure the setup.bash is sourced, then execute with the roslaunch command.

```
roslaunch filename.launch
```

Take a more detailed look [here](https://github.com/uvic-auvic/Software_Sandbox/tree/master/ros/src/launchfiles) at the  way we use launchfiles to launch our project.
