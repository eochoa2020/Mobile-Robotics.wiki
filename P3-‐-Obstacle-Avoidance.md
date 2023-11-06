# Goal
The objective of this practice is to implement the logic of the VFF (Virtual Force Field) navigation algorithm in a racing car. This algorithm will guide the car to reach the finish line while avoiding obstacles.

# Implementation
To implement this algorithm, we need to obtain three force vectors: the target vector, the obstacle vector and the direction vector. 

## Target Vector
To obtain this vector we need to take into account some of the functions we are given.
First, we have the functions that help us determine the position and orientation of the robot.
```python
    HAL.getPose3d().x
    HAL.getPose3d().y
    HAL.getPose3d().yaw
```
Next, the target position in absolute coordinates.
```python
    target = GUI.map.getNextTarget()
    target.getPose().x
    target.getPose().y
```
And a function that converts absolute coordinates to relative ones: ```absolute2relative(x_abs, y_abs, robotx, roboty, robott)```.

Now we have everything we need to calculate the vector that goes from the car to the target. Finally, to prevent the vector from having an excessive magnitude when the car is far from the target, I established a magnitude limit of 3.

## Obstacle Vector
To get this vector we need the laser data to create a vector for each reading and then sum them all up to obtain a single obstacle force.
To start with, we obtain the laser data using ```HAL.getLaserData()``` and then get the distance and the angle of each reading with the function ```def laser_data_parsed()```. 

Once we have the data parsed we can vectorized it with the assistance of another function that has already been provided: ```def laser_vector(laser)```. To avoid the obstacle vector pointing opposite to the direction in which we are supposed to head we only consider the y component, so that the vector moves only horizontally (points right or left), so the x-component is set to zero. To calculate the y-component I multiply it by **10/d** because the magnitude of the repulsive vector must be inversely proportional to the distance to the obstacle, meaning that the closer the obstacle, the stronger the repulsion force: ```y = (10/d) * math.cos(a)``` d = distance, a = angle.
Now we can sum all the vectors and verify that its magnitude does not exceed the established limit, just as before but this time I set up a greater limit for the obstacle vector so it has more importance than the target vector when it comes to adding up all the forces. Also I settled a minimum magnitude so that if the magnitude of the vector is less than the minimum, it is considered that the repulsion vector is null. This helps to prevent unnecessary oscillations if there are no obstacles nearby.

## Direction Vector
This vector indicates the direction in which the car should go and is obtained simply by adding the two vectors mentioned earlier: the attraction force from the target and the repulsion force from the obstacles.
```python
    # Car direction (black line)
    car_force = [0.0, 0.0]
    car_force[0] = target_force[0] + obs_force[0]
    car_force[1] = target_force[1] + obs_force[1]
```

Now we can display all forces with the funcion ```GUI.showForces(target_force, obs_force, car_force)```

## Car's movement
For the linear speed I have chosen to use a constant because if it depended on the sum of the forces, it would exhibit rather irregular behavior as it approaches a waypoint. However, the angular velocity does depend on the direction vector because we need the car to avoid obstacles with a higher or lower speed depending on how close they are to it. I have also added a constant that I have adjusted while performing tests to achieve a better outcome, with the least possible oscillations.
```python
angular_speed = K * car_force[1]
```
# Execution
In the following video, we can observe the outcome: [Video](https://youtu.be/RKz9B0zauEY?si=NqvmkW9ZCUlR4kRn)