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

# Classes, constructor and public atributes

Create a class _Player_, with a constructor which receives as argument an _std::string_.

<pre style='color:#000000;background:#ffffff;'><span style='color:#004a43; '>#</span><span style='color:#004a43; '>include </span><span style='color:#800000; '>&lt;</span><span style='color:#40015a; '>iostream</span><span style='color:#800000; '>></span><span style='color:#004a43; '>                                                                                     </span>

<span style='color:#800000; font-weight:bold; '>class</span> Player
<span style='color:#800080; '>{</span>
<span style='color:#e34adc; '>&#xa0;&#xa0;&#xa0;&#xa0;</span><span style='color:#800000; font-weight:bold; '>public</span><span style='color:#e34adc; '>:</span>

    Player<span style='color:#808030; '>(</span><span style='color:#666616; '>std</span><span style='color:#800080; '>::</span><span style='color:#603000; '>string</span> name<span style='color:#808030; '>)</span>
    <span style='color:#800080; '>{</span>
        <span style='color:#800000; font-weight:bold; '>this</span><span style='color:#808030; '>-</span><span style='color:#808030; '>></span>name <span style='color:#808030; '>=</span> name<span style='color:#800080; '>;</span>
    <span style='color:#800080; '>}</span>


    <span style='color:#666616; '>std</span><span style='color:#800080; '>::</span><span style='color:#603000; '>string</span> name<span style='color:#800080; '>;</span>

<span style='color:#e34adc; '>&#xa0;&#xa0;&#xa0;&#xa0;</span><span style='color:#800000; font-weight:bold; '>private</span><span style='color:#e34adc; '>:</span>

<span style='color:#800080; '>}</span><span style='color:#800080; '>;</span>

<span style='color:#800000; font-weight:bold; '>int</span> <span style='color:#400000; '>main</span><span style='color:#808030; '>(</span><span style='color:#808030; '>)</span>
<span style='color:#800080; '>{</span>

    <span style='color:#666616; '>std</span><span style='color:#800080; '>::</span><span style='color:#603000; '>string</span> player_name <span style='color:#808030; '>=</span> <span style='color:#800000; '>"</span><span style='color:#0000e6; '>moliveira</span><span style='color:#800000; '>"</span><span style='color:#800080; '>;</span>
    <span style='color:#696969; '>//Creating an instance of class Player</span>
    Player player<span style='color:#808030; '>(</span>player_name<span style='color:#808030; '>)</span><span style='color:#800080; '>;</span>

    <span style='color:#666616; '>std</span><span style='color:#800080; '>::</span><span style='color:#603000; '>cout</span> <span style='color:#808030; '>&lt;</span><span style='color:#808030; '>&lt;</span> <span style='color:#800000; '>"</span><span style='color:#0000e6; '>Created an instance of class player with public name </span><span style='color:#800000; '>"</span> <span style='color:#808030; '>&lt;</span><span style='color:#808030; '>&lt;</span> player<span style='color:#808030; '>.</span>name <span style='color:#808030; '>&lt;</span><span style='color:#808030; '>&lt;</span> <span style='color:#666616; '>std</span><span style='color:#800080; '>::</span><span style='color:#603000; '>endl</span><span style='color:#800080; '>;</span>
<span style='color:#800080; '>}</span>
</pre>

# Namespaces

# Function overload

Can also have operator overload (we will not go into that)