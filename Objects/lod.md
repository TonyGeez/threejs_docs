# LOD

EventDispatcher → Object3D →

A component for providing a basic Level of Detail (LOD) mechanism.

Every LOD level is associated with an object, and rendering can be switched
between them at the distances specified. Typically you would create, say,
three meshes, one for far away (low detail), one for mid range (medium
detail) and one for close up (high detail).

Constructs a new LOD.

Whether the LOD object is updated automatically by the renderer per frame
or not. If set to false, you have to call LOD#update in the
render loop by yourself.

Default is true.

This flag can be used for type testing.

Default is true.

This array holds the LOD levels.

Adds a mesh that will display at a certain distance and greater. Typically
the further away the distance, the lower the detail on the mesh.

The 3D object to display at this level.

The distance at which to display this level of detail.

Default is 0.

Threshold used to avoid flickering at LOD boundaries, as a fraction of distance.

Default is 0.

Returns the currently active LOD level index.

Returns a reference to the first 3D object that is greater than
the given distance.

The LOD distance.

Computes intersection points between a casted ray and this LOD.

The raycaster.

The target array that holds the intersection points.

Removes an existing level, based on the distance from the camera.
Returns true when the level has been removed. Otherwise false.

Distance of the level to remove.

Updates the LOD by computing which LOD level should be visible according
to the current distance of the given camera.

The camera the scene is rendered with.

src/objects/LOD.js

```javascript
const lod = new THREE.LOD();
const material = new THREE.MeshBasicMaterial( { color: 0xffff00 } );
//Create spheres with 3 levels of detail and create new LOD levels for them
for( let i = 0; i < 3; i++ ) {
	const geometry = new THREE.IcosahedronGeometry( 10, 3 - i );
	const mesh = new THREE.Mesh( geometry, material );
	lod.addLevel( mesh, i * 75 );
}
scene.add( lod );
```

