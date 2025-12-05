# AtomicFunctionNode

EventDispatcher → Node →

AtomicFunctionNode represents any function that can operate on atomic variable types
within a shader. In an atomic function, any modification to an atomic variable will
occur as an indivisible step with a defined order relative to other modifications.
Accordingly, even if multiple atomic functions are modifying an atomic variable at once
atomic operations will not interfere with each other.

This node can only be used with a WebGPU backend.

Constructs a new atomic function node.

The signature of the atomic function to construct.

An atomic variable or element of an atomic buffer.

The value that mutates the atomic variable.

The signature of the atomic function to construct.

Creates a list of the parents for this node for detecting if the node needs to return a value.

Default is true.

An atomic variable or element of an atomic buffer.

A value that modifies the atomic variable.

Overwrites the default implementation to return the type of
the pointer node.

The current node builder.

Overwritten since the node type is inferred from the input type.

The current node builder.

src/nodes/gpgpu/AtomicFunctionNode.js

