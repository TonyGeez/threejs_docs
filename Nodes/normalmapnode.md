# NormalMapNode

EventDispatcher → Node → TempNode →

This class can be used for applying normals maps to materials.

Constructs a new normal map node.

Represents the normal map data.

Controls the intensity of the effect.

Default is null.

Represents the normal map data.

The normal map type.

Default is TangentSpaceNormalMap.

Controls the intensity of the effect.

Default is null.

src/nodes/display/NormalMapNode.js

```javascript
material.normalNode = normalMap( texture( normalTex ) );
```

