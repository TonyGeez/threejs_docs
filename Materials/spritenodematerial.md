# SpriteNodeMaterial

EventDispatcher → Material → NodeMaterial →

Node material version of SpriteMaterial.

Constructs a new sprite node material.

The configuration parameter.

This flag can be used for type testing.

Default is true.

This property makes it possible to define the position of the sprite with a
node. That can be useful when the material is used with instanced rendering
and node data are defined with an instanced attribute node:

Another possibility is to compute the instanced data with a compute shader:

Default is null.

The rotation of sprite materials is by default inferred from the rotation,
property. This node property allows to overwrite the default and define
the rotation with a node instead.

If you don't want to overwrite the rotation but modify the existing
value instead, use materialRotation.

Default is null.

This node property provides an additional way to scale sprites next to
Object3D.scale. The scale transformation based in Object3D.scale
is multiplied with the scale value of this node in the vertex shader.

Default is null.

Whether to use size attenuation or not.

Default is true.

In Sprites, the transparent property is enabled by default.

Default is true.

Setups the position node in view space. This method implements
the sprite specific vertex shader.

The current node builder.

src/materials/nodes/SpriteNodeMaterial.js

```javascript
const positionAttribute = new InstancedBufferAttribute( new Float32Array( positions ), 3 );
material.positionNode = instancedBufferAttribute( positionAttribute );
```

```javascript
const positionBuffer = instancedArray( particleCount, 'vec3' );
particleMaterial.positionNode = positionBuffer.toAttribute();
```

