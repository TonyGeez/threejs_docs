# AnimationObjectGroup

A group of objects that receives a shared animation state.

Limitation:

Constructs a new animation group.

An arbitrary number of 3D objects that share the same animation state.

This flag can be used for type testing.

Default is true.

The UUID of the 3D object.

Adds an arbitrary number of objects to this animation group.

The 3D objects to add.

Removes an arbitrary number of objects to this animation group

The 3D objects to remove.

Deallocates all memory resources for the passed 3D objects of this animation group.

The 3D objects to uncache.

src/animation/AnimationObjectGroup.js

- Add objects you would otherwise pass as 'root' to the
constructor or the .clipAction method of AnimationMixer.
- Instead pass this object as 'root'.
- You can also add and remove objects later when the mixer is running.

- Objects of this class appear as one object to the mixer,
so cache control of the individual objects must be done on the group.

- The animated properties must be compatible among the all objects in the group.
- A single property can either be controlled through a target group or directly, but not both.

