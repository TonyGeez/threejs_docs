# Bone

EventDispatcher → Object3D →

A bone which is part of a Skeleton. The skeleton in turn is used by
the SkinnedMesh.

Constructs a new bone.

This flag can be used for type testing.

Default is true.

src/objects/Bone.js

```javascript
const root = new THREE.Bone();
const child = new THREE.Bone();
root.add( child );
child.position.y = 5;
```

