# PropertyNode

EventDispatcher → Node →

This class represents a shader property. It can be used
to explicitly define a property and assign a value to it.

PropertyNode is used by the engine to predefined common material properties
for TSL code.

Constructs a new property node.

The type of the node.

The name of the property in the shader.

Default is null.

Whether this property is a varying or not.

Default is false.

This flag is used for global cache.

Default is true.

This flag can be used for type testing.

Default is true.

The name of the property in the shader. If no name is defined,
the node system auto-generates one.

Default is null.

Whether this property is a varying or not.

Default is false.

src/nodes/core/PropertyNode.js

```javascript
const threshold = property( 'float', 'threshold' ).assign( THRESHOLD );
```

