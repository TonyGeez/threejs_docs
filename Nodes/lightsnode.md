# LightsNode

EventDispatcher → Node →

This node represents the scene's lighting and manages the lighting model's life cycle
for the current build 3D object. It is responsible for computing the total outgoing
light in a given lighting context.

Constructs a new lights node.

LightsNode sets this property to true by default.

Default is true.

Whether the scene has lights or not.

A node representing the outgoing light.

A node representing the total diffuse light.

A node representing the total specular light.

Overwrites the default Node#customCacheKey implementation by including
light data into the cache key.

Computes a hash value for identifying the current light nodes setup.

A reference to the current node builder.

Returns an array of the scene's lights.

Configures this node with an array of lights.

An array of lights.

The implementation makes sure that for each light in the scene
there is a corresponding light node. By building the light nodes
and evaluating the lighting model the outgoing light is computed.

A reference to the current node builder.

Sets up a direct light in the lighting model.

The builder object containing the context and stack.

The light node.

The light object containing color and direction properties.

Setups the internal lights by building all respective
light nodes.

A reference to the current node builder.

An array of lighting nodes.

Creates lighting nodes for each scene light. This makes it possible to further
process lights in the node system.

A reference to the current node builder.

src/nodes/lighting/LightsNode.js

