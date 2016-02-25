# ROS Tutorials

First of all, make sure you completed the tutorials in the [prerequisites](https://github.com/miguelriemoliveira/rws2016_moliveira/wiki/Prerequisites) . You may skip the python tutorials.

# Select your team

Add you repository to the [list of players](https://github.com/miguelriemoliveira/rws2016_moliveira/wiki/List-of-players-and-teams), and pick a team. You should be able to edit the wiki so go ahead and add your player.

# Getting the position of a player

Adapting the example from [here](http://wiki.ros.org/tf/Tutorials/Writing%20a%20tf%20listener%20(C%2B%2B))
we must extend the class player to have an attribute with the position of the player, and a method to get that position.

```cpp
#include <iostream>
#include <vector>
#include <boost/shared_ptr.hpp>

#include <ros/ros.h>
#include <tf/transform_listener.h>
                                                                                                                       
using namespace std;

namespace rws2016_moliveira
{

    class Player
    {
        public:

            //Constructor with the same name as the class
            Player(string name)
            {
                this->name = name;

                ros::Duration(0.5).sleep(); //To allow the listener to hear messages
            }

            int setTeamName(int team_index = 0 /*default value*/)
            {
                switch (team_index)
                {
                    case 0: 
                        return setTeamName("green"); break;
                    case 1: 
                        return setTeamName("green"); break;
                    case 2: 
                        return setTeamName("blue");  break;
                    default: 
                        cout << "wrong team index given. Cannot set team" << endl; break;
                }
            }

            //Set team name, if given a correct team name (accessor)
            int setTeamName(string team)
            {
                if (team=="red" || team=="green" || team=="blue")
                {
                    this->team = team;
                    return 1;
                }
                else
                {
                    cout << "cannot set team name to " << team << endl;
                    return 0;
                }
            }

            //Gets team name (accessor)
            string getTeamName(void) {return team;}

            tf::StampedTransform getPosition(void)
            {
                try{
                    listener.lookupTransform("/map", name, ros::Time(0), t);
                }
                catch (tf::TransformException ex){
                    ROS_ERROR("%s",ex.what());
                    ros::Duration(1.0).sleep();
                }

                return t;
            }

            string name; //A public atribute

        private:
            string team;
            tf::StampedTransform t; //The position of the player
            tf::TransformListener listener;
    };

    //Class MyPlayer extends class Player
    class MyPlayer: public Player
    {
        public: 

            tf::TransformBroadcaster br;

            MyPlayer(string name, string team): Player(name)
        {
            setTeamName(team);

            //set initial position
            //t.setOrigin( tf::Vector3(0, 0, 0) );
            //tf::Quaternion q;
            //q.setRPY(0, 0, 0);
            //t.setRotation(q);
            //tf::Transform transform;
            //br.sendTransform(tf::StampedTransform(t, ros::Time::now(), "/map", name));
        }

            int move(double x, double y, double theta)
            {
                //Get the current x,y and theta
                //Should use a method from the class Player
                // ... (your code here)

                //Increment position
                // ... (your code here)

                //br.sendTransform(tf::StampedTransform(t, ros::Time::now(), "/map", name));
            }             


           }                                                                                                          



    };

    class Team
    {
        public: 

            //Team constructor
            Team(string team, vector<string>& player_names)
            {
                name = team; 

                //Cycle all player names, and create a class player for each
                for (size_t i=0; i < player_names.size(); ++i)
                {
                    //Why? Copy constructable ...
                    boost::shared_ptr<Player> p(new Player(player_names[i]));
                    p->setTeamName(name);
                    players.push_back(p);
                }

            }

            void printTeamInfo(void)
            {
                cout << "Team " << name << " has the following players:" << endl;

                for (size_t i=0; i < players.size(); ++i)
                    cout << players[i]->name << endl;
            }

            string name;
            vector<boost::shared_ptr<Player> > players;
    };

} //end of namespace rws2016_moliveira

int main(int argc, char** argv)
{
    ros::init(argc, argv, "player_moliveira_node");
    ros::NodeHandle node;

    //Creating an instance of class MyPlayer
    rws2016_moliveira::MyPlayer my_player("moliveira", "red");

    ros::Rate loop_rate(10);
   while (ros::ok())
    {
        my_player.move(0,0,0);

        ros::spinOnce();
        loop_rate.sleep();
    }

    return 0;


}                                                                                                                      
         

```


# Moving my_player around

Adapting the example from [here](http://wiki.ros.org/tf/Tutorials/Writing%20a%20tf%20broadcaster%20(C%2B%2B)) extend the class MyPlayer with a method called **move**, which broadcasts a transform with the new position of the player.

Note: use your name to define a local reference frame (e.g. _/moliveira_), and the global reference frame call it _/map_

```cpp
#include <iostream>                                                                                                    
#include <vector>
#include <boost/shared_ptr.hpp>

#include <ros/ros.h>
#include <tf/transform_broadcaster.h>

using namespace std;

namespace rws2016_moliveira
{

    class Player
    {
        public:

            //Constructor with the same name as the class
            Player(string name) { this->name = name;}

            int setTeamName(int team_index = 0 /*default value*/)
            {
                switch (team_index)
                {
                    case 0: 
                        return setTeamName("green"); break;
                    case 1: 
                        return setTeamName("green"); break;
                    case 2: 
                        return setTeamName("blue");  break;
                    default: 
                        cout << "wrong team index given. Cannot set team" << endl; break;
                }
            }

            //Set team name, if given a correct team name (accessor)
            int setTeamName(string team)
            {
                if (team=="red" || team=="green" || team=="blue")
                {
                    this->team = team;
                    return 1;
                }
                else
                {
                    cout << "cannot set team name to " << team << endl;
                    return 0;
                }   
            }   

            //Gets team name (accessor)
            string getTeamName(void) {return team;}

            string name; //A public atribute

        private:

            string team;
    };

    //Class MyPlayer extends class Player
    class MyPlayer: public Player
    {
        public: 

        tf::TransformBroadcaster br;
        tf::Transform t;

        MyPlayer(string name, string team): Player(name)
        {
            setTeamName(team);

            //set initial position
            t.setOrigin( tf::Vector3(0, 0, 0) );
            tf::Quaternion q; q.setRPY(0, 0, 0);
            t.setRotation(q);
            br.sendTransform(tf::StampedTransform(t, ros::Time::now(), "/map", name));
        }

        int move(double x_inc, double y_inc, double theta_inc)
        {
           //Get the current x,y and theta
           // ... (your code here)
        
           //Increment position
           // ... (your code here)

           br.sendTransform(tf::StampedTransform(t, ros::Time::now(), "/map", name));
        
        }



    };

    class Team
    {
        public: 

            //Team constructor
            Team(string team, vector<string>& player_names)
            {
                name = team; 

                //Cycle all player names, and create a class player for each
                for (size_t i=0; i < player_names.size(); ++i)
                {
                    //Why? Copy constructable ...
                    boost::shared_ptr<Player> p(new Player(player_names[i]));
                    p->setTeamName(name);
                    players.push_back(p);
                }

            }

            void printTeamInfo(void)
            {
                cout << "Team " << name << " has the following players:" << endl;

                for (size_t i=0; i < players.size(); ++i)
                    cout << players[i]->name << endl;
            }

            string name;
            vector<boost::shared_ptr<Player> > players;
    };

} //end of namespace rws2016_moliveira

int main(int argc, char** argv)
{
    ros::init(argc, argv, "player_moliveira_node");
    ros::NodeHandle node;

    //Creating an instance of class MyPlayer
    rws2016_moliveira::MyPlayer my_player("moliveira", "red");        

    ros::Rate loop_rate(10);
    while (ros::ok())
    {


        my_player.move(0,0,0);

        ros::spinOnce();
        loop_rate.sleep();
    }

    return 0;


}                                                                                                      
```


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