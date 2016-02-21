Instructions for the Ros Workshop 2016.
Miguel Oliveira, Vitor Santos.
February / March 2016.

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

pakcage name should be rws2016_<f><lastname>, if you are called **f**irstname **lastname**. _std_msgs rospy roscpp_ are other ros packages from which our package depends. Other may be added later, but its better to always put these from the start.

# Sync your git repo

Now that we have created a new ros package inside the repo, we should synchronize our local copy of the repo with the master version.

    cd ~/catkin_ws/src/rws2016/player_moliveira
    git status

`mike@T1700:~/catkin_ws/src/rws2016/rws2016_moliveira$ git status`
`On branch master`
`Your branch is up-to-date with 'origin/master'.`

`Untracked files:`
  `(use "git add <file>..." to include in what will be committed)`

	`player_moliveira/`

`nothing added to commit but untracked files present (use "git add" to track)`
`mike@T1700:~/catkin_ws/src/rws2016/rws2016_moliveira$`

    git add player_moliveira

    