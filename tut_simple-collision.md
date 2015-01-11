# Simple GUI Collisions
### TUTORIAL NOT FINISHED YET!
In this tutorial I want to show you how [StaticBody2D](https://github.com/okamstudio/godot/wiki/class_staticbody2d), [KinematicBody2D](https://github.com/okamstudio/godot/wiki/class_kinematicbody2d) and [Area2D](https://github.com/okamstudio/godot/wiki/class_area2d) interact and collide with eachother.  
You may treat this tutorial as shorter version of official [Physics & Collision (2D)](https://github.com/okamstudio/godot/wiki/tutorial_physics_2d) and [Kinematic Character (2D)](https://github.com/okamstudio/godot/wiki/tutorial_kinematic_char) tutorials.  
This tutorial isn't going to cover [RigidBody2D](https://github.com/okamstudio/godot/wiki/class_rigidbody2d) functionality.
  
----  
## Lets Begin...  
Before you will pick your CollisionObject (Kinematic/Static/Area) you must think about how you want it to behave...  
  
* Is it going to just stand and block everything like a wall?  
* Or maybe it needs to move in different directions?  
* I think I'm gonna leave it just bouncing off every wall...  
  
Depending on needed behaviour you should pick correct type. 

### StaticBody2D
The simplest node in the physics engine is the StaticBody2D, which provides a static collision. This means that other objects can collide against it, but StaticBody2D will not move by itself or generate any kind of interaction when colliding other bodies.
* is not intended to move, 
* blocks any Kinematic and Rigid Body,  
* best for making walls and similiar objects.   

### KinematicBody2D  
Kinematic bodies are special types of bodies that are meant to be user-controlled. They are not affected by the physics at all (to other types of bodies, such a character or a rigidbody, these are the same as a staticbody).  
* can move however you want to ( simple `move()` and `move_to()` functions )  
* blocks any Kinematic and Rigid body,
* collides with any Kinematic, Rigid and Static Body,
* isn't affected by gravity, impulses, etc.
* best for controlled characters.  

### Area2D  
Area2D is mostly used to check if any other body (Kinematic or Rigid) has entered or exited it's region ( CollisionShape ).  
It can also override physics (gravity etc.) for bodies inside it. It's mostly usefull for RigidBody.  

### RigidBody2D  
Physics oriented CollisionObject. Doesn't contain direct movement functions, yet it can move via applying impulses and different forces to it. Most advanced of all Collision Objects.  
NOT IMPLEMENTED IN THIS TUTORIAL  

### CollisionShape2D
[CollisionShape2D](https://github.com/okamstudio/godot/wiki/tutorial_physics_2d#shapes) is required for any CollisionObject to work (check for collisions). Every CollisionObject can have multiple Shapes which can be created either via GUI editor - as a child of CollisionObject or via code, f.e.:
````python
#create a circle
var c = CircleShape2D.new()
c.set_radius(20)

#create a box
var b = RectangleShape2D.new()
b.set_extents(Vector2(20,10))
````  
Have in mind that CollisionShape2D cannot be accessed as node via code. If you really need to get your shape you can use `get_shape( shape_index )` function, it'll return Shape2D object.  

### CollisionPolygon2D
It works the same as CollisionShape2D, but instead of picking one of shapes you can draw your own.  
To start drawing polygon select your CollisionPolygon2D node, then click pencil tool in the editor:  
  
![Drawing Polygon](http://i133.photobucket.com/albums/q50/95seba/Godot%20Tutorials/draw_poly.png)
  
  
# Make some collisions!  
I've decided that for this tutorial we don't need any extra resources (we'll use icon.png as sprites) so just create new, empty project.    
- Everything will be made in one scene. Lets start with creating a new `Node`.    
    - Our first object will be `KinematicBody2D`, add it to the Node.  
        - KinematicBody needs some `Sprite` so we can see it.
        - And `CollisionShape2D` to collide properly.  
  
To Sprite assign `icon.png` texture and create `New RectangleShape2D` for CollisionShape2D.  
  
![New RectangleShape2D](http://i133.photobucket.com/albums/q50/95seba/Godot%20Tutorials/create_newshape.png)


----  
### TUTORIAL NOT FINISHED YET!  
  
[CLICK TO DOWNLOAD DEMO](https://drive.google.com/file/d/0Bz_8S_euQkQVOGFZbFE1eTZHODg)