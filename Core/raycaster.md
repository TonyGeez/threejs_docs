# Raycaster

This class is designed to assist with raycasting. Raycasting is used for
mouse picking (working out what objects in the 3d space the mouse is over)
amongst other things.

Constructs a new raycaster.

The origin vector where the ray casts from.

The (normalized) direction vector that gives direction to the ray.

All results returned are further away than near. Near can't be negative.

Default is 0.

All results returned are closer than far. Far can't be lower than near.

Default is Infinity.

The camera to use when raycasting against view-dependent objects such as
billboarded objects like sprites. This field can be set manually or
is set when calling setFromCamera().

Default is null.

All results returned are further away than near. Near can't be negative.

Default is Infinity.

Allows to selectively ignore 3D objects when performing intersection tests.
The following code example ensures that only 3D objects on layer 1 will be
honored by raycaster.

All results returned are further away than near. Near can't be negative.

Default is 0.

A parameter object that configures the raycasting. It has the structure:

Where threshold is the precision of the raycaster when intersecting objects, in world units.

The ray used for raycasting.

Checks all intersection between the ray and the object with or without the
descendants. Intersections are returned sorted by distance, closest first.

Raycaster delegates to the raycast() method of the passed 3D object, when
evaluating whether the ray intersects the object or not. This allows meshes to respond
differently to ray casting than lines or points.

Note that for meshes, faces must be pointed towards the origin of the ray in order
to be detected; intersections of the ray passing through the back of a face will not
be detected. To raycast against both faces of an object, you'll want to set  Material#side
to THREE.DoubleSide.

The 3D object to check for intersection with the ray.

If set to true, it also checks all descendants.
Otherwise it only checks intersection with the object.

Default is true.

The target array that holds the result of the method.

Default is [].

Checks all intersection between the ray and the objects with or without
the descendants. Intersections are returned sorted by distance, closest first.

The 3D objects to check for intersection with the ray.

If set to true, it also checks all descendants.
Otherwise it only checks intersection with the object.

Default is true.

The target array that holds the result of the method.

Default is [].

Updates the ray with a new origin and direction by copying the values from the arguments.

The origin vector where the ray casts from.

The (normalized) direction vector that gives direction to the ray.

Uses the given coordinates and camera to compute a new origin and direction for the internal ray.

2D coordinates of the mouse, in normalized device coordinates (NDC).
X and Y components should be between -1 and 1.

The camera from which the ray should originate.

Uses the given WebXR controller to compute a new origin and direction for the internal ray.

The controller to copy the position and direction from.

The intersection point of a raycaster intersection test.

The distance from the ray's origin to the intersection point.

Some 3D objects e.g. Points provide the distance of the
intersection to the nearest point on the ray. For other objects it will be undefined.

The intersection point, in world coordinates.

The face that has been intersected.

The face index.

The 3D object that has been intersected.

U,V coordinates at point of intersection.

Second set of U,V coordinates at point of intersection.

Interpolated normal vector at point of intersection.

The index number of the instance where the ray
intersects the InstancedMesh.

src/core/Raycaster.js

```javascript
raycaster.layers.set( 1 );
object.layers.enable( 1 );
```

```javascript
{
	Mesh: {},
	Line: { threshold: 1 },
	LOD: {},
	Points: { threshold: 1 },
	Sprite: {}
}
```

