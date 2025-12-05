# Plane

A two dimensional surface that extends infinitely in 3D space, represented
in Hessian normal form
by a unit length normal vector and a constant.

Constructs a new plane.

A unit length vector defining the normal of the plane.

Default is (1,0,0).

The signed distance from the origin to the plane.

Default is 0.

The signed distance from the origin to the plane.

Default is 0.

This flag can be used for type testing.

Default is true.

A unit length vector defining the normal of the plane.

Apply a 4x4 matrix to the plane. The matrix must be an affine, homogeneous transform.

The optional normal matrix can be pre-computed like so:

The transformation matrix.

A pre-computed normal matrix.

Returns a new plane with copied values from this instance.

Returns a coplanar vector to the plane, by calculating the
projection of the normal at the origin onto the plane.

The target vector that is used to store the method's result.

Copies the values of the given plane to this instance.

The plane to copy.

Returns the signed distance from the given point to this plane.

The point to compute the distance for.

Returns the signed distance from the given sphere to this plane.

The sphere to compute the distance for.

Returns true if this plane is equal with the given one.

The plane to test for equality.

Returns the intersection point of the passed line and the plane. Returns
null if the line does not intersect. Returns the line's starting point if
the line is coplanar with the plane.

The line to compute the intersection for.

The target vector that is used to store the method's result.

Returns true if the given bounding box intersects with the plane.

The bounding box to test.

Returns true if the given line segment intersects with (passes through) the plane.

The line to test.

Returns true if the given bounding sphere intersects with the plane.

The bounding sphere to test.

Negates both the plane normal and the constant.

Normalizes the plane normal and adjusts the constant accordingly.

Projects a the given point onto the plane.

The point to project.

The target vector that is used to store the method's result.

Sets the plane components by copying the given values.

The normal.

The constant.

Sets the plane components by defining x, y, z as the
plane normal and w as the constant.

The value for the normal's x component.

The value for the normal's y component.

The value for the normal's z component.

The constant value.

Sets the plane from three coplanar points. The winding order is
assumed to be counter-clockwise, and determines the direction of
the plane normal.

The first coplanar point.

The second coplanar point.

The third coplanar point.

Sets the plane from the given normal and coplanar point (that is a point
that lies onto the plane).

The normal.

A coplanar point.

Translates the plane by the distance defined by the given offset vector.
Note that this only affects the plane constant and will not affect the normal vector.

The offset vector.

src/math/Plane.js

```javascript
const optionalNormalMatrix = new THREE.Matrix3().getNormalMatrix( matrix );
```

