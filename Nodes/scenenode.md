# SceneNode

EventDispatcher → Node →

This module allows access to a collection of scene properties. The following predefined TSL objects
are available for easier use:

Constructs a new scene node.

The scope defines the type of scene property that is accessed.

A reference to the scene.

Default is null.

A reference to the scene that is going to be accessed.

Default is null.

The scope defines the type of scene property that is accessed.

Depending on the scope, the method returns a different type of node that represents
the respective scene property.

The current node builder.

src/nodes/accessors/SceneNode.js

- backgroundBlurriness: A node that represents the scene's background blurriness.
- backgroundIntensity: A node that represents the scene's background intensity.
- backgroundRotation: A node that represents the scene's background rotation.

