# PointShadowNode

EventDispatcher → Node → ShadowBaseNode → ShadowNode →

Represents the shadow implementation for point light nodes.

Constructs a new point shadow node.

The shadow casting point light.

An optional point light shadow.

Default is null.

Overwrites the default implementation to return point light shadow specific
filtering functions.

The shadow type.

Overwrites the default implementation with point light specific
rendering code.

A reference to the current node frame.

Overwrites the default implementation so the unaltered shadow position is used.

A reference to the current node builder.

A node representing the shadow position.

Overwrites the default implementation to only use point light specific
shadow filter functions.

A reference to the current node builder.

A configuration object that defines the shadow filtering.

This function defines the filtering type of the shadow map e.g. PCF.

A reference to the shadow map's texture.

A reference to the shadow map's texture data.

Shadow coordinates which are used to sample from the shadow map.

The light shadow.

src/nodes/lighting/PointShadowNode.js

