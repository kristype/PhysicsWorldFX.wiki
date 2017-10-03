## About the framework and environment


### Coordinate system
The framework uses the JavaFX coordinate system, where point (0, 0) is top left in the coordinate system.
This means that the Y coordinate is flipped when comparing it to normal coordinate systems. 
So given a vector (0, -1) will point in the up direction, and a vector (0, 1) will point in the down direction.
The X coordinates are the same as a normal coordinate system where (-1, 0) is left and (1, 0) is right.


### Convex polygons and coordinate order
All polygons defined in this framework must be convex. For a polygon to be convex, all of its interior angles must be less than 180 degrees.


Example of a Convex and Concave shape:

![ConvexConcave](https://user-images.githubusercontent.com/1080738/31048041-9bb37690-a615-11e7-9020-1b265dfe80f7.png)


Polygons defined must have their coordinates defined in a counterclockwise order.
Example of a triangle:


    <?import java.lang.Double?>

    <PhysicsPolygon>
        <points>
            <!-- Point1: X:0, Y:20 -->
            <Double fx:value="0.0" />
            <Double fx:value="20.0" />

            <!-- Point2: X:20, Y:20 -->
            <Double fx:value="20.0" />
            <Double fx:value="20.0" />

            <!-- Point3: X:10, Y:0 -->
            <Double fx:value="10.0" />
            <Double fx:value="0.0" />
        </points>
    </PhysicsPolygon>

## Setting up a world

In order to use the framework you need a root element of type PhysicsWorld which holds the Physics nodes.
The PhysicsWorld has the following custom properties:
* _GravityX_: The force of gravity on the X axis
* _GravityY_: The force of gravity on the Y axis
* _PhysicsScale_: This value determines how many pixels one meter is in the physics world


The physics world also has events:
* _PhysicsStep_: This event fires after every physics calculation. The framework runs at 60 steps per second, so this event will fire 60 times each second.
* _BeginCollision_: This event will fire when two physics nodes collide, and contains which two physics nodes collided with each other
* _EndCollision_: This event will fire when two physics nodes separates from a collision, and contains which two physics nodes which separated from each other. This method is useful when you want to transfer forces to the object that collided with, before doing custom logic.


The physics world also has a function to finish the game/level:
* _finishLevel(boolean completed, int endState)_ invoking this function will raise an event on the PhysicsGame class that can be handled. Depending on the completed state, PhysicsGame will either raise LevelComplete or LevelFailed.

## PhysicsNodes
_PhysicsCircle_, this is a circle shape

_PhysicsRectangle_, this is a rectangle shape

_PhysicsPolygon_, this is a polygon shape that is set up with points

_PhysicsPolyline_, this is a polyline shape that is set up with points

_GeometricComposition_, this is a node that holds many shapes and combines them into one physical object. The geometric parameters set on this node overrides the geometric parameters set on the child nodes.


### Geometric parameters
All PhysicsNodes have geometric parameters, see documentation in the code for what each property does.


* Active
* Allow Sleep
* Angular Dampening
* Angular Velocity
* Awake
* Bullet
* Fixed Rotation
* Gravity scale
* Linear Dampening
* Linear Velocity X
* Linear Velocity Y
* Simulation Type

### Physics parameters
All PhysicsNodes except GeometricComposition have physics parameters, see documentation in the code for what each property does.


* Collision Filter Category
* Collision Filter Group
* Collision Filter Mask
* Density
* Friction
* Restitution
* Sensor