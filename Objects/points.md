# Points

EventDispatcher → Object3D →

A class for displaying points or point clouds.

Constructs a new point cloud.

The points geometry.

The points material.

The points geometry.

This flag can be used for type testing.

Default is true.

The line material.

Default is PointsMaterial.

A dictionary representing the morph targets in the geometry. The key is the
morph targets name, the value its attribute index. This member is undefined
by default and only set when morph targets are detected in the geometry.

Default is undefined.

An array of weights typically in the range [0,1] that specify how much of the morph
is applied. This member is undefined by default and only set when morph targets are
detected in the geometry.

Default is undefined.

Computes intersection points between a casted ray and this point cloud.

The raycaster.

The target array that holds the intersection points.

Sets the values of Points#morphTargetDictionary and Points#morphTargetInfluences
to make sure existing morph targets can influence this 3D object.

src/objects/Points.js

