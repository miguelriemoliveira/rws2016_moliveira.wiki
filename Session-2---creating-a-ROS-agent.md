# ROS Tutorials

First of all, make sure you completed the tutorials in the [prerequisites](https://github.com/miguelriemoliveira/rws2016_moliveira/wiki/Prerequisites) . You may skip the python tutorials.

# Select your team

Add you repository to the [list of players](https://github.com/miguelriemoliveira/rws2016_moliveira/wiki/List-of-players-and-teams), and pick a team. You should be able to edit the wiki so go ahead and add your player.

# Moving your player around (the c way)

Adapting the example from [here](http://wiki.ros.org/tf/Tutorials/Writing%20a%20tf%20broadcaster%20(C%2B%2B)) extend the class MyPlayer with a method called **move**, which broadcasts a transform with the new position of the player.

Note: use your name to define a local reference frame (e.g. _/moliveira_), and the global reference frame call it _/map_

You must add / uncomment the following lines to your CMakeLists.txt file

```cmake
find_package(catkin REQUIRED COMPONENTS
  roscpp
  rospy
  std_msgs
  tf
)

## System dependencies are found with CMake's conventions
find_package(Boost REQUIRED COMPONENTS system)
```

and you must link your node against the catking libraries

```cmake
target_link_libraries(player_moliveira_node
  ${catkin_LIBRARIES}
)
```
