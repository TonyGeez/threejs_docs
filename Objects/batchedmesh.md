# BatchedMesh

EventDispatcher → Object3D → Mesh →

A special version of a mesh with multi draw batch rendering support. Use
this class if you have to render a large number of objects with the same
material but with different geometries or world transformations. The usage of
BatchedMesh will help you to reduce the number of draw calls and thus improve the overall
rendering performance in your application.

Constructs a new batched mesh.

The maximum number of individual instances planned to be added and rendered.

The maximum number of vertices to be used by all unique geometries.

The maximum number of indices to be used by all unique geometries

Default is maxVertexCount*2.

The mesh material.

The bounding box of the batched mesh. Can be computed via BatchedMesh#computeBoundingBox.

Default is null.

The bounding sphere of the batched mesh. Can be computed via BatchedMesh#computeBoundingSphere.

Default is null.

Takes a sort a function that is run before render. The function takes a list of instances to
sort and a camera. The objects in the list include a "z" field to perform a depth-ordered
sort with.

Default is null.

The instance count.

This flag can be used for type testing.

Default is true.

The maximum number of individual instances that can be stored in the batch.

When set ot true, the individual objects of a batch are frustum culled.

Default is true.

When set to true, the individual objects of a batch are sorted to improve overdraw-related artifacts.
If the material is marked as "transparent" objects are rendered back to front and if not then they are
rendered front to back.

Default is true.

The number of unused indices.

The number of unused vertices.

Adds the given geometry to the batch and returns the associated
geometry id referring to it to be used in other functions.

The geometry to add.

Optional parameter specifying the amount of
vertex buffer space to reserve for the added geometry. This is necessary if it is planned
to set a new geometry at this index at a later time that is larger than the original geometry.
Defaults to the length of the given geometry vertex buffer.

Default is -1.

Optional parameter specifying the amount of index
buffer space to reserve for the added geometry. This is necessary if it is planned to set a
new geometry at this index at a later time that is larger than the original geometry. Defaults to
the length of the given geometry index buffer.

Default is -1.

Adds a new instance to the batch using the geometry of the given ID and returns
a new id referring to the new instance to be used by other functions.

The ID of a previously added geometry via BatchedMesh#addGeometry.

Computes the bounding box, updating BatchedMesh#boundingBox.
Bounding boxes aren't computed by default. They need to be explicitly computed,
otherwise they are null.

Computes the bounding sphere, updating BatchedMesh#boundingSphere.
Bounding spheres aren't computed by default. They need to be explicitly computed,
otherwise they are null.

Deletes the geometry defined by the given ID from this batch. Any instances referencing
this geometry will also be removed as a side effect.

The ID of the geometry to remove from the batch.

Deletes an existing instance from the batch using the given ID.

The ID of the instance to remove from the batch.

Frees the GPU-related resources allocated by this instance. Call this
method whenever this instance is no longer used in your app.

Returns the bounding box for the given geometry.

The ID of the geometry to return the bounding box for.

The target object that is used to store the method's result.

Returns the bounding sphere for the given geometry.

The ID of the geometry to return the bounding sphere for.

The target object that is used to store the method's result.

Returns the color of the defined instance.

The ID of an instance to get the color of.

The target object that is used to store the method's result.

Returns the geometry ID of the defined instance.

The ID of an instance to get the geometry ID of.

Get the range representing the subset of triangles related to the attached geometry,
indicating the starting offset and count, or null if invalid.

The id of the geometry to get the range of.

The target object that is used to store the method's result.

Returns the local transformation matrix of the defined instance.

The ID of an instance to get the matrix of.

The target object that is used to store the method's result.

Returns the visibility state of the defined instance.

The ID of an instance to get the visibility state of.

Repacks the sub geometries in [name] to remove any unused space remaining from
previously deleted geometry, freeing up space to add new geometry.

The ID of the instance to remove from the batch.

Sets the given color to the defined instance.

The ID of an instance to set the color of.

The color to set the instance to.

Takes a sort a function that is run before render. The function takes a list of instances to
sort and a camera. The objects in the list include a "z" field to perform a depth-ordered sort with.

The custom sort function.

Replaces the geometry at the given ID with the provided geometry. Throws an error if there
is not enough space reserved for geometry. Calling this will change all instances that are
rendering that geometry.

The ID of the geometry that should be replaced with the given geometry.

The new geometry.

Sets the geometry ID of the instance at the given index.

The ID of the instance to set the geometry ID of.

The geometry ID to be use by the instance.

Resizes the available space in the batch's vertex and index buffer attributes to the provided sizes.
If the provided arguments shrink the geometry buffers but there is not enough unused space at the
end of the geometry attributes then an error is thrown.

The maximum number of vertices to be used by all unique geometries to resize to.

The maximum number of indices to be used by all unique geometries to resize to.

Resizes the necessary buffers to support the provided number of instances.
If the provided arguments shrink the number of instances but there are not enough
unused Ids at the end of the list then an error is thrown.

The max number of individual instances that can be added and rendered by the batch.

Sets the given local transformation matrix to the defined instance.
Negatively scaled matrices are not supported.

The ID of an instance to set the matrix of.

A 4x4 matrix representing the local transformation of a single instance.

Sets the visibility of the instance.

The id of the instance to set the visibility of.

Whether the instance is visible or not.

Validates the geometry defined by the given ID.

The geometry to validate.

Validates the instance defined by the given ID.

The instance to validate.

src/objects/BatchedMesh.js

```javascript
const box = new THREE.BoxGeometry( 1, 1, 1 );
const sphere = new THREE.SphereGeometry( 1, 12, 12 );
const material = new THREE.MeshBasicMaterial( { color: 0x00ff00 } );
// initialize and add geometries into the batched mesh
const batchedMesh = new BatchedMesh( 10, 5000, 10000, material );
const boxGeometryId = batchedMesh.addGeometry( box );
const sphereGeometryId = batchedMesh.addGeometry( sphere );
// create instances of those geometries
const boxInstancedId1 = batchedMesh.addInstance( boxGeometryId );
const boxInstancedId2 = batchedMesh.addInstance( boxGeometryId );
const sphereInstancedId1 = batchedMesh.addInstance( sphereGeometryId );
const sphereInstancedId2 = batchedMesh.addInstance( sphereGeometryId );
// position the geometries
batchedMesh.setMatrixAt( boxInstancedId1, boxMatrix1 );
batchedMesh.setMatrixAt( boxInstancedId2, boxMatrix2 );
batchedMesh.setMatrixAt( sphereInstancedId1, sphereMatrix1 );
batchedMesh.setMatrixAt( sphereInstancedId2, sphereMatrix2 );
scene.add( batchedMesh );
```

