# PointsNodeMaterial

EventDispatcher → Material → NodeMaterial → SpriteNodeMaterial →

Node material version of PointsMaterial.

This material can be used in two ways:

Constructs a new points node material.

The configuration parameter.

Whether alpha to coverage should be used or not.

Default is true.

This flag can be used for type testing.

Default is true.

This node property provides an additional way to set the point size.

Note that WebGPU only supports point primitives with 1 pixel size. Consequently,
this node has no effect when the material is used with Points and a WebGPU
backend. If an application wants to render points with a size larger than 1 pixel,
the material should be used with Sprite and instancing.

Default is null.

src/materials/nodes/PointsNodeMaterial.js

```javascript
const instancedPoints = new THREE.Sprite( new THREE.PointsNodeMaterial( { positionNode: instancedBufferAttribute( positionAttribute ) } ) );
```

```javascript
const pointCloud = new THREE.Points( geometry, new THREE.PointsNodeMaterial() );
```

- By rendering point primitives with Points. Since WebGPU only supports point primitives
with a pixel size of 1, it's not possible to define a size.

- By rendering point primitives with Sprites. In this case, size is honored,
see PointsNodeMaterial#sizeNode.

