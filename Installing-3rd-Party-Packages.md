Desktop-ROS comes with many packages by default, but we may need to install some extra packages. ROS has their own management system which packages some of the most popular libraries that are used, such as Qt and OpenCV and allows us to download them via apt-get.

# Installing via apt-get

All you need to do is find out what ROS names the package, for example OpenCV is packaged as vision-opencv. The `apt-get` package name is ros-indigo-vision-opencv. This can be download through apt-get normally. Replace the second term (indigo) with whatever ROS distribution you happen to be using (Jade, Kinetic etc...).

`sudo apt-get install ros-indigo-vision-opencv`

# Installing Packages as part of the current project

The main AUVic project contains a script called [package-setup.sh](https://github.com/asinha94/RedHerring/blob/master/configuration/package-setup.sh) which automatically installs packages listed in [ros-packages.list](https://github.com/asinha94/RedHerring/blob/master/configuration/ros-packages.list).The script automatically adds the ros-indigo part so omit it.

If there are any new packages that need to be installed as part of the project, add them to the [ros-packages.list](https://github.com/asinha94/RedHerring/blob/master/configuration/ros-packages.list) file.

# Installing Packages from Source

Setup your library as a catking package, using the CMakeLists.txt to specify the targets of the libraries compilation and exported headers. Then they can be imported by any package using the catkin tools.

# Using 3rd Party Libraries 

...soon 