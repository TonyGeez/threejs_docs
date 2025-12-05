# BufferGeometry

EventDispatcher →

A representation of mesh, line, or point geometry. Includes vertex
positions, face indices, normals, colors, UVs, and custom attributes
within buffers, reducing the cost of passing all this data to the GPU.

Constructs a new geometry.

This dictionary has as id the name of the attribute to be set and as value
the buffer attribute to set it to. Rather than accessing this property directly,
use setAttribute() and getAttribute() to access attributes of this geometry.

Bounding box for the geometry which can be calculated with computeBoundingBox().

Default is null.

Bounding sphere for the geometry which can be calculated with computeBoundingSphere().

Default is null.

Determines the part of the geometry to render. This should not be set directly,
instead use setDrawRange().

Split the geometry into groups, each of which will be rendered in a
separate draw call. This allows an array of materials to be used with the geometry.

Use addGroup() and clearGroups() to edit groups, rather than modifying this array directly.

Every vertex and index must belong to exactly one group — groups must not share vertices or
indices, and must not leave vertices or indices unused.

The ID of the geometry.

Allows for vertices to be re-used across multiple triangles; this is
called using "indexed triangles". Each triangle is associated with the
indices of three vertices. This attribute therefore stores the index of
each vertex for each triangular face. If this attribute is not set, the
renderer assumes that each three contiguous positions represent a single triangle.

Default is null.

A (storage) buffer attribute which was generated with a compute shader and
now defines indirect draw calls.

Can only be used with WebGPURenderer and a WebGPU backend.

Default is null.

This flag can be used for type testing.

Default is true.

This dictionary holds the morph targets of the geometry.

Note: Once the geometry has been rendered, the morph attribute data cannot
be changed. You will have to call `dispose()?, and create a new geometry instance.

Used to control the morph target behavior; when set to true, the morph
target data is treated as relative offsets, rather than as absolute
positions/normals.

Default is false.

The name of the geometry.

An object that can be used to store custom data about the geometry.
It should not hold references to functions as these will not be cloned.

The UUID of the geometry.

Adds a group to this geometry.

The first element in this draw call. That is the first
vertex for non-indexed geometry, otherwise the first triangle index.

Specifies how many vertices (or indices) are part of this group.

The material array index to use.

Default is 0.

Applies the given 4x4 transformation matrix to the geometry.

The matrix to apply.

Applies the rotation represented by the Quaternion to the geometry.

The Quaternion to apply.

Center the geometry based on its bounding box.

Clears all groups.

Returns a new geometry with copied values from this instance.

Computes the bounding box of the geometry, and updates the boundingBox member.
The bounding box is not computed by the engine; it must be computed by your app.
You may need to recompute the bounding box if the geometry vertices are modified.

Computes the bounding sphere of the geometry, and updates the boundingSphere member.
The engine automatically computes the bounding sphere when it is needed, e.g., for ray casting or view frustum culling.
You may need to recompute the bounding sphere if the geometry vertices are modified.

Calculates and adds a tangent attribute to this geometry.

The computation is only supported for indexed geometries and if position, normal, and uv attributes
are defined. When using a tangent space normal map, prefer the MikkTSpace algorithm provided by
BufferGeometryUtils#computeMikkTSpaceTangents instead.

Computes vertex normals for the given vertex data. For indexed geometries, the method sets
each vertex normal to be the average of the face normals of the faces that share that vertex.
For non-indexed geometries, vertices are not shared, and the method sets each vertex normal
to be the same as the face normal.

Copies the values of the given geometry to this instance.

The geometry to copy.

Deletes the attribute for the given name.

The attribute name to delete.

Frees the GPU-related resources allocated by this instance. Call this
method whenever this instance is no longer used in your app.

Returns the buffer attribute for the given name.

The attribute name.

Returns the index of this geometry.

Returns the indirect attribute of this geometry.

Returns true if this geometry has an attribute for the given name.

The attribute name.

Rotates the geometry to face a point in 3D space. This is typically done as a one time
operation, and not during a loop. Use Object3D#lookAt for typical
real-time mesh rotation.

The target point.

Ensures every normal vector in a geometry will have a magnitude of 1. This will
correct lighting on the geometry surfaces.

Rotates the geometry about the X axis. This is typically done as a one time
operation, and not during a loop. Use Object3D#rotation for typical
real-time mesh rotation.

The angle in radians.

Rotates the geometry about the Y axis. This is typically done as a one time
operation, and not during a loop. Use Object3D#rotation for typical
real-time mesh rotation.

The angle in radians.

Rotates the geometry about the Z axis. This is typically done as a one time
operation, and not during a loop. Use Object3D#rotation for typical
real-time mesh rotation.

The angle in radians.

Scales the geometry. This is typically done as a one time
operation, and not during a loop. Use Object3D#scale for typical
real-time mesh rotation.

The x scale.

The y scale.

The z scale.

Sets the given attribute for the given name.

The attribute name.

The attribute to set.

Sets the draw range for this geometry.

The first vertex for non-indexed geometry, otherwise the first triangle index.

For non-indexed BufferGeometry, count is the number of vertices to render.
For indexed BufferGeometry, count is the number of indices to render.

Defines a geometry by creating a position attribute based on the given array of points. The array
can hold 2D or 3D vectors. When using two-dimensional data, the z coordinate for all vertices is
set to 0.

If the method is used with an existing position attribute, the vertex data are overwritten with the
data from the array. The length of the array must match the vertex count.

The points.

Sets the given index to this geometry.

The index to set.

Sets the given indirect attribute to this geometry.

The attribute holding indirect draw calls.

Serializes the geometry into JSON.

Return a new non-index version of this indexed geometry. If the geometry
is already non-indexed, the method is a NOOP.

Translates the geometry. This is typically done as a one time
operation, and not during a loop. Use Object3D#position for typical
real-time mesh rotation.

The x offset.

The y offset.

The z offset.

src/core/BufferGeometry.js

```javascript
const geometry = new THREE.BufferGeometry();
// create a simple square shape. We duplicate the top left and bottom right
// vertices because each vertex needs to appear once per triangle.
const vertices = new Float32Array( [
	-1.0, -1.0,  1.0, // v0
	 1.0, -1.0,  1.0, // v1
	 1.0,  1.0,  1.0, // v2
	 1.0,  1.0,  1.0, // v3
	-1.0,  1.0,  1.0, // v4
	-1.0, -1.0,  1.0  // v5
] );
// itemSize = 3 because there are 3 values (components) per vertex
geometry.setAttribute( 'position', new THREE.BufferAttribute( vertices, 3 ) );
const material = new THREE.MeshBasicMaterial( { color: 0xff0000 } );
const mesh = new THREE.Mesh( geometry, material );
```

- BufferGeometry#event:dispose

