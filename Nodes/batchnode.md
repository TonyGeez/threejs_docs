# BatchNode

EventDispatcher → Node →

This node implements the vertex shader logic which is required
when rendering 3D objects via batching. BatchNode must be used
with instances of BatchedMesh.

Constructs a new batch node.

A reference to batched mesh.

A reference to batched mesh.

The batching index node.

Default is null.

Setups the internal buffers and nodes and assigns the transformed vertex data
to predefined node variables for accumulation. That follows the same patterns
like with morph and skinning nodes.

The current node builder.

src/nodes/accessors/BatchNode.js

