# MorphNode

EventDispatcher → Node →

This node implements the vertex transformation shader logic which is required
for morph target animation.

Constructs a new morph node.

The mesh holding the morph targets.

The mesh holding the morph targets.

A uniform node which represents the morph base influence value.

The update type overwritten since morph nodes are updated per object.

Setups the morph node by assigning the transformed vertex data to predefined node variables.

The current node builder.

Updates the state of the morphed mesh by updating the base influence.

The current node frame.

src/nodes/accessors/MorphNode.js

