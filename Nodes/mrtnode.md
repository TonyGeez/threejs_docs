# MRTNode

EventDispatcher → Node → OutputStructNode →

This node can be used setup a MRT context for rendering. A typical MRT setup for
post-processing is shown below:

The MRT output is defined as a dictionary.

Constructs a new output struct node.

The MRT outputs.

This flag can be used for type testing.

Default is true.

A dictionary representing the MRT outputs. The key
is the name of the output, the value the node which produces
the output result.

Returns the output node for the given name.

The name of the output.

Returns true if the MRT node has an output with the given name.

The name of the output.

Merges the outputs of the given MRT node with the outputs of this node.

The MRT to merge.

src/nodes/core/MRTNode.js

```javascript
const mrtNode = mrt( {
  output: output,
  normal: normalView
} ) );
```

