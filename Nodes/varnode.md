# VarNode

EventDispatcher → Node →

Class for representing shader variables as nodes. Variables are created from
existing nodes like the following:

Constructs a new variable node.

The node for which a variable should be created.

The name of the variable in the shader.

Default is null.

The read-only flag.

Default is false.

VarNode sets this property to true by default.

Default is true.

This flag is used to indicate that this node is used for intent.

Default is false.

This flag can be used for type testing.

Default is true.

The name of the variable in the shader. If no name is defined,
the node system auto-generates one.

Default is null.

The node for which a variable should be created.

Add this flag to the node system to indicate that this node require parents.

Default is true.

The read-only flag.

Default is false.

Returns the intent flag of this node.

Sets the intent flag for this node.

This flag is used to indicate that this node is used for intent
and should not be built directly. Instead, it is used to indicate that
the node should be treated as a variable intent.

It's useful for assigning variables without needing creating a new variable node.

The value to set for the intent flag.

src/nodes/core/VarNode.js

```javascript
const depth = sampleDepth( uvNode ).toVar( 'depth' );
```

