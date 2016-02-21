This small instroduction to c++ is based on the work of Jorge Almeida.
Check his pdf for additional information.

Some interesting links:

[http://www.cplusplus.com/doc/tutorial/](http://www.cplusplus.com/doc/tutorial/)

[https://class.coursera.org/cplusplus4c-002/lecture](https://class.coursera.org/cplusplus4c-002/lecture)

We will use c++ functionalities to create code for our game. Later on we will plug in the ROS stuff to this code skeleton.

first lets create a file:

    cd ~/catkin_ws/src/rws2016/rws2016_moliveira/player_moliveira/src
    touch player_moliveira_node.cpp

and paste the following inside the file:

    #include <iostream>
    
    int main()
    {
        std::cout << "Hello world" << std::endl;   
        
        return 1;                                                      
    }

Compiling with _catkin_make_ and executing with _rosrun_

# Namespaces

# Function overload

Can also have operator overload (we will not go into that)