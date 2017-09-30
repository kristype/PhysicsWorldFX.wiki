# Documentation and examples

## About the framework and environment

### Coordinate system
The framework uses the JavaFX coordinate system, where point (0, 0) is top left in the coordinate system.
This means that the Y coordinate is flipped when comparing it to normal coordinate systems. 
So given a vector (0, -1) will point in the up direction, and a vector (0, 1) will point in the down direction.
The X coordinates are the same as a normal coordinate system where (-1, 0) is left and (1, 0) is right.

### Convex polygons
All polygons defined in this framework must be convex. For a polygon to be convex, all of its interior angles must be less than 180 degrees.
Example of a Convex and Concave shape:
![ConvexConcave](https://user-images.githubusercontent.com/1080738/31048041-9bb37690-a615-11e7-9020-1b265dfe80f7.png)

## Setting up a world
In order to use the framework you need a root element of type PhysicsWorld which holds the Physics nodes.
The PhysicsWorld has the following custom properties:
* GravityX: The force of gravity on the X axis
* GravityY: The force of gravity on the Y axis
* PhysicsScale: This value determines how many pixels one meter is in the physics world

The physics world also has events:
* PhysicsStep: This event fires after every physics calculation. The framework runs at 60 steps per second, so this event will fire 60 times each second.
* BeginCollision: This event will fire when two physics nodes collide, and contains which two physics nodes collided with each other
* EndCollision: This event will fire when two physics nodes separates from a collision, and contains which two physics nodes which separated from each other. This method is useful when you want to transfer forces to the object that collided with, before doing custom logic.

The physics world also has a function to finish the game/level:
* finishLevel(boolean completed, int endState) invoking this function will raise an event on the PhysicsGame class that can be handled. Depending on the completed state, PhysicsGame will either raise LevelComplete or LevelFailed.