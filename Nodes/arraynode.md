# ArrayNode

EventDispatcher → Node → TempNode →

ArrayNode represents a collection of nodes, typically created using the array function.

Constructs a new array node.

The data type of the elements.

Size of the array.

Array default values.

Default is null.

Array size.

This flag can be used for type testing.

Default is true.

Array default values.

This method builds the output node and returns the resulting array as a shader string.

The current node builder.

Returns the number of elements in the node array.

The current node builder.

Returns the node's type.

The current node builder.

Returns the node's type.

The current node builder.

src/nodes/core/ArrayNode.js

```javascript
const colors = array( [
	vec3( 1, 0, 0 ),
	vec3( 0, 1, 0 ),
	vec3( 0, 0, 1 )
] );
const redColor = tintColors.element( 0 );
```

