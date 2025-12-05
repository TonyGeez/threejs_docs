# FrustumArray

FrustumArray is used to determine if an object is visible in at least one camera
from an array of cameras. This is particularly useful for multi-view renderers.

Constructs a new frustum array.

The coordinate system to use.

Default is WebGLCoordinateSystem.

Returns a new frustum array with copied values from this instance.

Returns true if the given point lies within any frustum
from the camera array.

The point to test.

An object with a cameras property containing an array of cameras.

Returns true if the given bounding box is intersecting any frustum
from the camera array.

The bounding box to test.

An object with a cameras property containing an array of cameras.

Returns true if the 3D object's bounding sphere is intersecting any frustum
from the camera array.

The 3D object to test.

An object with a cameras property containing an array of cameras.

Returns true if the given bounding sphere is intersecting any frustum
from the camera array.

The bounding sphere to test.

An object with a cameras property containing an array of cameras.

Returns true if the given sprite is intersecting any frustum
from the camera array.

The sprite to test.

An object with a cameras property containing an array of cameras.

src/math/FrustumArray.js

