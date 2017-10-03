# Usability test tasks
Using the available documentation and examples perform these tasks.

## Creating a non-movable rectangle
Add a rectangle at the bottom that covers the width of the world and is 10px high.
The rectangle should not be able to move.

## Create a falling triangle
Add a triangle in the middle of the world and make it fall onto the non-movable square when the application starts. Use a gravity value of -1200.

## Make a geometrical composition
Add a geometrical composition in the middle of the world and use the triangle and a new rectangle as the geometrical composition children. 

## Apply a force to the center of mass of the geometrical composition
When space is pressed, apply a force in the v=(0, -1) direction with a force of 1500.
Use the physics step eventhandler and check if space is pressed, then apply the force.

When left is pressed, apply a force in the v=(1, 0) direction with a force of 500.
When right is pressed, apply a force in the v=(-1, 0) direction with a force of 500.

## Add a rectangle with a style class
Add a rectangle at the bottom right corner of the world. Add a style class to the rectangle named “endblock”. The square should should not be able to move.

## End game on collision with endblock
When the geometrical composition collides with the rectangle containing the style class “endblock”, stop the game/simulation. The PhysicsWorld class has a method to end the game, and the PhysicsGame class has events that are raised when PhysicsWorld finishes the game/level.
