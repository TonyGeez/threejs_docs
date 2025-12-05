# SampleNode

EventDispatcher → Node →

Class representing a node that samples a value using a provided callback function.

Creates an instance of SampleNode.

The function to be called when sampling. Should accept a UV node and return a value.

The UV node to be used in the texture sampling.

Default is null.

This flag can be used for type testing.

Default is true.

Represents the texture coordinates.

Default is null.

Returns the type of the node.

Calls the callback function with the provided UV node.

The UV node or value to be passed to the callback.

Sets up the node by sampling with the default UV accessor.

src/nodes/utils/SampleNode.js

