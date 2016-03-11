# Download other player's code

To use the other players code, we need to:

1. git clone all the reps
2. git pull all the reps (periodically)

There is a script in the repository rws2016_moliveira that does this automatically.

That means you have to git clone rws2016_moliveira mannualy

```
cd ~/catkin_ws/src/rws2016
git clone https://github.com/miguelriemoliveira/rws2016_moliveira.git
``` 

and then just call the script

```
cd ~/catkin_ws/src/rws2016/rws3026_moliveira
./pull_all.py clone
``` 

Will clone the reps from everyone

```
cd ~/catkin_ws/src/rws2016/rws3026_moliveira
./pull_all.py
``` 

Will pull all the reps

To compile, you know

```
cd ~/catkin_ws
catkin_make
``` 

# Change your node name

This is important because we will use a function that looks into the name. Before it was like this

```
ros::init(argc, argv, "player_moliveira_node");
```

and now it should be

```
ros::init(argc, argv, "moliveira");
```


# Initialize teams from rosparams

Ros parameters are variables that are shared by several ros nodes. Parameters are used mainly for initialization purposes.

Parameters can be written / read using the command line, can be loaded form a file, created by a ros node, etc.

Check [http://wiki.ros.org/rosparam](http://wiki.ros.org/rosparam) for details

In our case we will use the file 

~/catkin_ws/src/rws2016_moliveira/referee/params.default.yaml

contains all the parameters required for the game (created from the [link](https://github.com/miguelriemoliveira/rws2016_moliveira/wiki/List-of-players-and-teams) on the 7th March).

we will use a ros package that contains a library with a single function.

The package is called rws2016_libs

In the package.xml, you should add

```xml
<build_depend>rws2016_msgs</build_depend>
<build_depend>rws2016_libs</build_depend>                                                                        
<run_depend>rws2016_msgs</run_depend>
<run_depend>rws2016_libs</run_depend>
```

and in the CMakeLists.txt you should add

```CMakeLists
find_package(catkin REQUIRED COMPONENTS
   roscpp
   rospy
   std_msgs
   tf
   rws2016_libs
   rws2016_msgs
 )      
```

In the code, add the following

```cpp
#include <rws2016_libs/team_info.h>

    /**
       * @brief MyPlayer extends class Player, i.e., there are additional things I can do with MyPlayer and not with an  y Player, e.g., to order a movement.
       */                                                                                                              
      class MyPlayer: public Player
      {
          public: 
  
              /**
               * @brief The transform publisher object
               */
              tf::TransformBroadcaster br;
  
              /**
               * @brief The teams
               */
              boost::shared_ptr<Team> my_team;
              boost::shared_ptr<Team> hunter_team;
              boost::shared_ptr<Team> prey_team;
  
              /**
               * @brief Constructor
               *
               * @param name player name
               * @param team team name
               */
              MyPlayer(string name, string team): Player(name)
          {
              setTeamName(team);
  
              //Initialize teams
              vector<string> myTeam_names;
              vector<string> myHunters_names;
              vector<string> myPreys_names;
              string myTeamId;
              string myHuntersId;
              string myPreysId;
           ros::NodeHandle node;
              team_info(node, myTeam_names, myHunters_names, myPreys_names, myTeamId, myHuntersId, myPreysId);
  
              my_team = (boost::shared_ptr<Team>) new Team(myTeamId, myTeam_names);
              hunter_team = (boost::shared_ptr<Team>) new Team(myHuntersId, myHunters_names);
              prey_team = (boost::shared_ptr<Team>) new Team(myPreysId, myPreys_names);
  
              //Initialize position according to team
              tf::Transform t;
              srand((unsigned)time(NULL)); // To start the player in a random location
              double X=((((double)rand()/(double)RAND_MAX) ) * 2 -1) * 5 ;
              double Y=((((double)rand()/(double)RAND_MAX) ) * 2 -1) * 5 ;
              t.setOrigin( tf::Vector3(X, Y, 0.0) );
              tf::Quaternion q; q.setRPY(0, 0, 0);
              t.setRotation(q);
              br.sendTransform(tf::StampedTransform(t, ros::Time::now(), "/map", name));
          }


```

Now we can use this to _fully_ initialize our MyPlayer class


# Start hunting ... or fleeing?

Using the information of distance and angle, make an (intelligent) decision for the next movement.

# Subscribe to _GameMove_ message 

A custom message is created in the _rws2016_msgs_ package called _GameMove_ (you do not need to do this)

```cpp
Header header
float32 cheetah
float32 dog
float32 cat
float32 turtle
```

Before starting the game, each player will choose an animal. This choice may be hard coded in your player node.

The referee node will continuously publish messages of type _GameMove_ on topic _/game_move_, every time attributing to the four animals random values between 0 and 1.

Upon receiving a _/game_move_ message (and only at this time), the player may move.

Player movements have the following rules / constraints

1. A player cannot turn less than -pi/60 or more than pi/60 (already coded on [session 2](https://github.com/miguelriemoliveira/rws2016_moliveira/wiki/Session-2:-creating-a-ROS-agent)).

2. A player cannot displace more that the value of his chosen animal (to be implemented)

Receive a custom message which triggers a movement and provides the _delta_ for three different profiles.