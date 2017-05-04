# ROS Version

We are using ROS Indigo. This version of ROS only works on Ubuntu 14.04 (or variants) so make sure you are using this OS.

# Installing ROS with the pre-written script

Follow the instructions in the current software project repository and execute the [setup.sh](https://raw.githubusercontent.com/uvic-auvic/RedHerring/master/configuration/setup.sh) script. This will install a few other applications along with ROS (Gazebo and Blender).

# Installing ROS from the Command-Line

First add the apt-get source for ROS to your computer

`sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'`

Add the key to the package manager

``sudo sh -c 'echo "deb http://packages.osrfoundation.org/gazebo/ubuntu-stable `lsb_release -cs` main" > /etc/apt/sources.list.d/gazebo-stable.list'``

`sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116`

`wget http://packages.osrfoundation.org/gazebo.key -O - | sudo apt-key add -`

Update our package manager and install

`sudo apt-get update`

`sudo apt-get install -y ros-indigo-desktop-full `

Install ROS

`sudo rosdep init`

`rosdep update`

`sudo apt-get install -y python-rosinstall`

# External Links

http://wiki.ros.org/indigo/Installation/Ubuntu