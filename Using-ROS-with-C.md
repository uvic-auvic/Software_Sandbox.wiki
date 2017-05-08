There are many different communication mechanisms that ROS provides, but we only use about 4 of them.

# Node-to-Node via Publishers/Subscribers

Topics are a construct of ROS, which can be likened to billboards. Someone is responsible for positing information on there (a publisher) and in return someone will read it (a subscriber). This is best used for a continuous data stream, like a video-feed.

[Read an example here](https://github.com/uvic-auvic/Software_Sandbox/tree/master/ros/src/topic)

# Node-to-Node via Service/Clients

Service calls are similar to topics except that the the service is responsible for some kind of action, such as adjusting the proportional gain of a PID loop. The client is the part of the code which requests for the service to perform said action.

[Read an example here](https://github.com/uvic-auvic/Software_Sandbox/tree/master/ros/src/services)

# ROS Msg and Srv files

Ros Messages are text files which will generate C++ source code. This source code contains a boilerplate data class which can be used to send data from one ROS node to another.

[Read an example here](https://github.com/uvic-auvic/Software_Sandbox/tree/master/ros/src/msg)

# Parameter Server

The parameter server allows parameters to be passed in before each ROS node starts and also for parameters to be shared between nodes.

Take a look at a sample piece of code [here](https://github.com/uvic-auvic/Software_Sandbox/tree/master/ros/src/launchfile/publisher.cpp) which makes use of the Parameter server. It might also be helpful to take a look at the [Roslaunch section too](https://github.com/uvic-auvic/Software_Sandbox/wiki/Executing-ROS-packages-and-using-Roslaunch), particularly the bit on launchfiles.

# Node-to-Node across machines

ROS provides a mechanism for accessing topics and making service calls across machines, connected over a network. As long as each machine has a unique IP address, your ROS nodes on one machine will be able to communicate with ROS nodes on another machine.

On each machine that is running, execute [this script](https://github.com/uvic-auvic/RedHerring/blob/master/ros/env.sh). If your machine is not the host then you need to pass the IP of the ROS master as an argument to the script.

```
# Executing as a local process, no arguments
. ./env.sh

# Executing as a remote process, add the ROS master IP
. ./env.sh 192.168.0.20 # or whatever the IP is
```

It is also possible to enable a launchfile to remotely execute a node on another machine. For this to work the username/password of the remote machine will have to be hardcoded into the launchfile 