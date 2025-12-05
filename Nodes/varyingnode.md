# VaryingNode

EventDispatcher → Node →

Class for representing shader varyings as nodes. Varyings are create from
existing nodes like the following:

Constructs a new varying node.

The node for which a varying should be created.

The name of the varying in the shader.

Default is null.

This flag is used for global cache.

Default is true.

The interpolation sampling type of varying data.

Default is null.

The interpolation type of the varying data.

Default is null.

This flag can be used for type testing.

Default is true.

The name of the varying in the shader. If no name is defined,
the node system auto-generates one.

Default is null.

The node for which a varying should be created.

Defines the interpolation type of the varying.

The interpolation type.

The interpolation sampling type

Default is null.

This method performs the setup of a varying node with the current node builder.

The current node builder.

src/nodes/core/VaryingNode.js

```javascript
const positionLocal = positionGeometry.toVarying( 'vPositionLocal' );
```

