# Group

EventDispatcher → Object3D →

This is almost identical to an Object3D. Its purpose is to
make working with groups of objects syntactically clearer.

This flag can be used for type testing.

Default is true.

src/objects/Group.js

```javascript
// Create a group and add the two cubes.
// These cubes can now be rotated / scaled etc as a group.
const group = new THREE.Group();
group.add( meshA );
group.add( meshB );
scene.add( group );
```

