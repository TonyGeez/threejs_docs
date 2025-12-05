# SkinnedMesh

EventDispatcher → Object3D → Mesh →

A mesh that has a Skeleton that can then be used to animate the
vertices of the geometry with skinning/skeleton animation.

Next to a valid skeleton, the skinned mesh requires skin indices and weights
as buffer attributes in its geometry. These attribute define which bones affect a single
vertex to a certain extend.

Typically skinned meshes are not created manually but loaders like GLTFLoader
or FBXLoader import respective models.

Constructs a new skinned mesh.

The mesh geometry.

The mesh material.

The base matrix that is used for the bound bone transforms.

The base matrix that is used for resetting the bound bone transforms.

AttachedBindMode means the skinned mesh shares the same world space as the skeleton.
This is not true when using DetachedBindMode which is useful when sharing a skeleton
across multiple skinned meshes.

Default is AttachedBindMode.

The bounding box of the skinned mesh. Can be computed via SkinnedMesh#computeBoundingBox.

Default is null.

The bounding sphere of the skinned mesh. Can be computed via SkinnedMesh#computeBoundingSphere.

Default is null.

This flag can be used for type testing.

Default is true.

Applies the bone transform associated with the given index to the given
vertex position. Returns the updated vector.

The vertex index.

The target object that is used to store the method's result.
the skinned mesh's world matrix will be used instead.

Binds the given skeleton to the skinned mesh.

The skeleton to bind.

The bind matrix. If no bind matrix is provided,
the skinned mesh's world matrix will be used instead.

Computes the bounding box of the skinned mesh, and updates SkinnedMesh#boundingBox.
The bounding box is not automatically computed by the engine; this method must be called by your app.
If the skinned mesh is animated, the bounding box should be recomputed per frame in order to reflect
the current animation state.

Computes the bounding sphere of the skinned mesh, and updates SkinnedMesh#boundingSphere.
The bounding sphere is automatically computed by the engine once when it is needed, e.g., for ray casting
and view frustum culling. If the skinned mesh is animated, the bounding sphere should be recomputed
per frame in order to reflect the current animation state.

Normalizes the skin weights which are defined as a buffer attribute
in the skinned mesh's geometry.

This method sets the skinned mesh in the rest pose).

src/objects/SkinnedMesh.js

