# Contents of a ROS Package

The the ROS package contains a `CMakeLists.txt` and a `package.xml`. The CMakeLists is a text file which the `catkin_make` tool will use to generate CMake files. `cmake` will then generate makefiles, which will be used by `make` to compile the source code in executable binaries.

The package.xml is a manifest file used to record the structure and details surrounding your project.

Within the package directory it is common to have a `src` and `include` directory in order to separate the actual project source code from the boilerplate ROS management scripts.

# CMakeLists.txt Contents

-`cmake_minimum_required(...)` is the version of cmake used. Don't modify this
- `project(...)` is the name of the project
- `set(CMAKE_CXX_FLAGS "std=c++11")`. This will ensure that `make` will compile with C++11. Add this if it is not present
- `find_package(catkin REQUIRED COMPONENTS ...)` are the packages which are required to be present
- `catkin_package(LIBRARIES ... CATKIN DEPENDS ...)` are used if other packages want to use some of the packages code
- `include_directories(${catkin_INCLUDE_DIRS} ...)` are the directories that should be included when the project is built
- `add_executable(exec_name src/file1.cpp src/file2.cpp include/file3.h)` is what actually will build the executable file. Add all the relevant source and header files here.
- `target_link_libraries(exec_name ${catkin_LIBRARIES} ${some_LIBRARIES})` is how we specify which libraries (from find_package) need to be dynamically linked with the executable.

# Package.xml Contents

Everything is containted within the `<package>` tags. The `<name>`,`<version>`,`<description>`,`<maintainer>`,`<license>` tags contain boilerplate project information and are mandatory.

The next 3 tags are mandatory as well and are specific to your project.
- `<buildtool_depend>` is the buildtool we will be using. Leave this as is
- `<build_depend>` are the packages that your project needs in order to compile.
- `<run_depend>` are the packages that your project needs at runtime

# External Links

http://wiki.ros.org/catkin/CMakeLists.txt