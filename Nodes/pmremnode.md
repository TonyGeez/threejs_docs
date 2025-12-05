# PMREMNode

EventDispatcher → Node → TempNode →

This node represents a PMREM which is a special type of preprocessed
environment map intended for PBR materials.

Constructs a new function overloading node.

The input texture.

The uv node.

Default is null.

The level node.

Default is null.

The level node.

The updateBeforeType is set to NodeUpdateType.RENDER.

Default is 'render'.

The uv node.

The node's texture value.

Uses the given PMREM texture to update internal values.

The PMREM texture.

src/nodes/pmrem/PMREMNode.js

```javascript
const material = new MeshStandardNodeMaterial();
material.envNode = pmremTexture( envMap );
```

