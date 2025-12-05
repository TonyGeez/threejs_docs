# ScreenNode

EventDispatcher → Node →

This node provides a collection of screen related metrics.
Depending on ScreenNode#scope, the nodes can represent
resolution or viewport data as well as fragment or uv coordinates.

Constructs a new screen node.

The node's scope.

This output node.

Default is null.

This flag can be used for type testing.

Default is true.

The node represents different metric depending on which scope is selected.

This method is overwritten since the node type depends on the selected scope.

This method is overwritten since the node's update type depends on the selected scope.

ScreenNode implements Node#update to retrieve viewport and size information
from the current renderer.

A reference to the current node frame.

src/nodes/display/ScreenNode.js

- ScreenNode.COORDINATE: Window-relative coordinates of the current fragment according to WebGPU standards.
- ScreenNode.VIEWPORT: The current viewport defined as a four-dimensional vector.
- ScreenNode.SIZE: The dimensions of the current bound framebuffer.
- ScreenNode.UV: Normalized coordinates.
- ScreenNode.DPR: Device pixel ratio.

