# InspectorNode

EventDispatcher → Node →

InspectorNode is a wrapper node that allows inspection of node values during rendering.
It can be used to debug or analyze node outputs in the rendering pipeline.

Creates an InspectorNode.

The node to inspect.

Optional name for the inspector node.

Default is ''.

Optional callback to modify the node during setup.

Default is null.

Returns the type of the node.

Returns the name of the inspector node.

Returns the type of the wrapped node.

The node builder.

Sets up the inspector node.

The node builder.

Updates the inspector node, allowing inspection of the wrapped node.

A reference to the current node frame.

src/nodes/core/InspectorNode.js

