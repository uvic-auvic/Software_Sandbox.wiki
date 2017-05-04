# ROS Workspaces

Every project is placed into it's own workspace, with multiple package within each workspace. An entire workspace can be built (compiled) from source using the catkin commands.

```
workspace
  ---package
  ---package
  ---package
```

# Creating a workspace

Ensure the ROS setup.bash file is sourced, or added to your .bashrc or .bash_aliases.
 
```
mkdir -p workspace_name/src
cd workspace_name/src
catkin_init_workspace
```

# Creating a Package

To create a package we use the catkin tools.

```
cd workspace_name/src
catkin_create_pkg your_package std_msgs roscpp rospy
```

# Building/Compiling a workspace

```
cd workspace_name/src
catkin_make
```

# External Links

http://wiki.ros.org/catkin/Tutorials/create_a_workspace

http://wiki.ros.org/ROS/Tutorials/CreatingPackage