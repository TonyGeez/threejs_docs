# NodeMaterialObserver

This class is used by WebGPURenderer as management component.
It's primary purpose is to determine whether render objects require a
refresh right before they are going to be rendered or not.

Constructs a new node material observer.

The node builder.

Whether the node builder's 3D object is animated or not.

Whether the material uses node objects or not.

A list of all possible material uniforms

Holds the current render ID from the node frame.

Default is 0.

A node material can be used by more than one render object so the
monitor must maintain a list of render objects.

Returns true if the node builder's material uses
node properties.

The current node builder.

Returns true if the given render object has not changed its state.

The render object.

The current material lights.

Returns true if the given render object is verified for the first time of this observer.

The render object.

Returns an attribute data structure holding the attributes versions for
monitoring.

The geometry attributes.

Returns the lights for the given lights node and render ID.

The lights node.

The render ID.

Returns the lights data for the given material lights.

The material lights.

Returns a material data structure holding the material property values for
monitoring.

The material.

Returns monitoring data for the given render object.

The render object.

Checks if the given render object requires a refresh.

The render object.

The current node frame.

Returns true if the current rendering produces motion vectors.

The renderer.

src/materials/nodes/manager/NodeMaterialObserver.js

