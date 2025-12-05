# VelocityNode

EventDispatcher → Node → TempNode →

A node for representing motion or velocity vectors. Foundation
for advanced post processing effects like motion blur or TRAA.

The node keeps track of the model, view and projection matrices
of the previous frame and uses them to compute offsets in NDC space.
These offsets represent the final velocity.

Constructs a new vertex color node.

Uniform node representing the previous view matrix.

Default is null.

Uniform node representing the previous model matrix in world space.

Default is null.

Uniform node representing the previous projection matrix.

Default is null.

The current projection matrix.

Default is null.

Overwritten since velocity nodes save data after the update.

Default is 'object'.

Overwritten since velocity nodes are updated per object.

Default is 'object'.

Sets the given projection matrix.

The projection matrix to set.

Implements the velocity computation based on the previous and current vertex data.

A reference to the current node builder.

Updates velocity specific uniforms.

A reference to the current node frame.

Overwritten to updated velocity specific uniforms.

A reference to the current node frame.

src/nodes/accessors/VelocityNode.js

