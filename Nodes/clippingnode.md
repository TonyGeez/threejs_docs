# ClippingNode

EventDispatcher → Node →

This node is used in NodeMaterial to setup the clipping
which can happen hardware-accelerated (if supported) and optionally
use alpha-to-coverage for anti-aliasing clipped edges.

Constructs a new clipping node.

The node's scope. Similar to other nodes,
the selected scope influences the behavior of the node and what type of code is generated.

Default is 'default'.

The node's scope. Similar to other nodes, the selected scope influences
the behavior of the node and what type of code is generated.

Setups the node depending on the selected scope.

The current node builder.

Setups alpha to coverage.

The intersection planes.

The union planes.

Setups the default clipping.

The intersection planes.

The union planes.

Setups hardware clipping.

The union planes.

The current node builder.

src/nodes/accessors/ClippingNode.js

