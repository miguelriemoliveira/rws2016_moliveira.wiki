# Introduction

Instructions for the Ros Workshop 2016.
Miguel Oliveira, Vitor Santos.
February / March 2016.

In this workshop each participant will develop his own software module. Each module represents a player which will play according to the code written by the participant.

Check [here](https://github.com/miguelriemoliveira/rws2016_moliveira/wiki/Game-descritpion) for a description of the game 

# What we will learn to use from ROS



# Prerequisites

You must first make sure you have all the [prerequisites](https://github.com/miguelriemoliveira/rws2016_moliveira/wiki/Prerequisites) completed.

# Create a folder for the workshop

In you catkin workspace, create a folder which will contain all the code for the workshop

    mkdir ~/catkin_ws/src/rws2016

# Create a git hub repository and clone
Go to

    https://github.com/

and sign in. Create your first repository, naming of the repository should be: 

    rws2016_rws2016_<f><lastname>

if you are called **f**irstname **lastname**. 
In my case, Miguel Oliveira, I created the repository rws2016_moliveira.

Now you can clone the repo (check in your github page the url of your repo)
   
    cd ~/catkin_ws/src/rws2016
    git clone https://github.com/miguelriemoliveira/rws2016_moliveira.git

# Create a ROS package inside the repo

    cd ~/catkin_ws/src/rws2016/rws2016_moliveira
    catkin_create_pkg player_moliveira std_msgs rospy roscpp

pakcage name should be rws2016_flastname, if you are called **f**irstname **lastname**. _std_msgs rospy roscpp_ are other ros packages from which our package depends. Other may be added later, but its better to always put these from the start.

# Sync your git repo

Now that we have created a new ros package inside the repo, we should synchronize our local copy of the repo with the master version.

    cd ~/catkin_ws/src/rws2016/player_moliveira
    git status
    git add player_moliveira
    git status
    git commit -m "Added a ros package"
    git push

    