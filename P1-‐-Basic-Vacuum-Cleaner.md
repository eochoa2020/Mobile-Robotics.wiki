# Goal
The purpose of this assignment is to program a vacuum cleaner using the laser. We will need to implement a navigation algorithm so that the robot can clean the largest possible surface.

# Implementation
The heart of the program consists of an infinite loop with a state machine where the robot's decision-making takes place. It consists of 4 states: move forward, move backward, turn and spiral.


<img src="https://github.com/eochoa2020/Mobile-Robotics/blob/main/p1/states.jpg" width="600"/> <br>

**MOVE FORWARD**

In thus state the robot recieves the laser data while moving forward. If the robot detects an obstacle nearby, it switches to the next state ```move backward```.  

**MOVE BACKWARD**

In this state, when the robot encounters an obstacle, it moves away from it for a certain period of time. Then changes to the ```turn``` state.

**TURN**

The turning behavior is quite simple: if the robot detects an obstacle to the left, it turns to the right, and vice versa. In case the object is centered, the turning direction is selected randomly. The turning time is also chosen randomly. Once that time has elapsed, it switches to the ```move forward``` state or in case the robot has a large area without any obstacles, it transitions to the ```spiral``` state.

**SPIRAL**

We enter this state if there are no obstacles nearby but I also included a certain probability to enter this state because if I didn't include this condition, it would spiral too frequently, which is not practical.

On the other hand, to perform this movement I've kept the angular velocity constant while gradually increasing the linear velocity.
In this state, the robot also checks if it has an obstacle nearby to change to the ```turn``` state if that's the case.

# Execution
First, I tried running the code without the spiral state to see the result. It covers a decent amount of surface but this method is too slow.


![](https://github.com/eochoa2020/Mobile-Robotics/blob/main/p1/sinSPIRAL.png)


Using the spiral method covers more surface area in less time, making it an effective navigation algorithm.
However, programming a vacuum cleaner without having a map is not very efficient because it doesn't clean the entire surface properly. Moreover, this method is non-deterministic, as random turns can result in widely varying cleaning times for the same area.
With a self-localization method, a better outcome could be achieved, cleaning the entire surface in an excellent amount of time.


Here's a 3 minutes video demonstration of the final code: [link](https://youtu.be/-qHZvrkvipE?si=nYqTF8QncwTQujaL)

Next I have a video where instead of switching to the spiral state after the turn, I do it on the move forward state so that when the robot is moving, it occasionally spirals if there is no obstacle nearby. However many times it would spiral over itself, meaning it would clean the same area multiple times, so I decided not to implement it this way. [Video](https://youtu.be/PiO8hAKwViQ?si=pKWNY_ZfoqMy8Akj)