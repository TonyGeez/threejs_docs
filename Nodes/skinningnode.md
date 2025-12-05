# SkinningNode

EventDispatcher → Node →

This node implements the vertex transformation shader logic which is required
for skinning/skeletal animation.

Constructs a new skinning node.

The skinned mesh.

The bind matrix inverse node.

The bind matrix node.

The bind matrices as a uniform buffer node.

The current vertex position in local space.

The previous bind matrices as a uniform buffer node.
Required for computing motion vectors.

Default is null.

The skin index attribute.

The skin weight attribute.

The skinned mesh.

The result of vertex position in local space.

The update type overwritten since skinning nodes are updated per object.

Generates the code snippet of the skinning node.

The current node builder.

The current output.

Computes the transformed/skinned vertex position of the previous frame.

The current node builder.

Transforms the given vertex normal via skinning.

The bone matrices

Default is this.boneMatricesNode.

The vertex normal in local space.

Default is normalLocal.

Transforms the given vertex position via skinning.

The bone matrices

Default is this.boneMatricesNode.

The vertex position in local space.

Default is this.positionNode.

Returns true if bone matrices from the previous frame are required. Relevant
when computing motion vectors with VelocityNode.

The current node builder.

Setups the skinning node by assigning the transformed vertex data to predefined node variables.

The current node builder.

Updates the state of the skinned mesh by updating the skeleton once per frame.

The current node frame.

src/nodes/accessors/SkinningNode.js

