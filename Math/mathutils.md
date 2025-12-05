# MathUtils

A collection of math utility functions.

Returns the smallest power of two that is greater than or equal to the given number.

The value to find a POT for.

Clamps the given value between min and max.

The value to clamp.

The min value.

The max value.

Smoothly interpolate a number from x to y in  a spring-like manner using a delta
time to maintain frame rate independent movement. For details, see
Frame rate independent damping using lerp.

The current point.

The target point.

A higher lambda value will make the movement more sudden,
and a lower value will make the movement more gradual.

Delta time in seconds.

Converts degrees to radians.

A value in degrees.

Denormalizes the given value according to the given typed array.

The value to denormalize.

The typed array that defines the data type of the value.

Computes the Euclidean modulo of the given parameters that
is ( ( n % m ) + m ) % m.

The first parameter.

The second parameter.

Returns the largest power of two that is less than or equal to the given number.

The value to find a POT for.

Generate a UUID
(universally unique identifier).

Returns the percentage in the closed interval [0, 1] of the given value
between the start and end point.

The start point

The end point.

A value between start and end.

Returns true if the given number is a power of two.

The value to check.

Returns a value linearly interpolated from two known points based on the given interval -
t = 0 will return x and t = 1 will return y.

The start point

The end point.

The interpolation factor in the closed interval [0, 1].

Performs a linear mapping from range <a1, a2> to range <b1, b2>
for the given value.

The value to be mapped.

Minimum value for range A.

Maximum value for range A.

Minimum value for range B.

Maximum value for range B.

Normalizes the given value according to the given typed array.

The float value in the range [0,1] to normalize.

The typed array that defines the data type of the value.

Returns a value that alternates between 0 and the given length parameter.

The value to pingpong.

The positive value the function will pingpong to.

Default is 1.

Converts radians to degrees.

A value in radians.

Returns a random float from <low, high> interval.

The lower value boundary.

The upper value boundary

Returns a random integer from <-range/2, range/2> interval.

Defines the value range.

Returns a random integer from <low, high> interval.

The lower value boundary.

The upper value boundary

Returns a deterministic pseudo-random float in the interval [0, 1].

The integer seed.

Sets the given quaternion from the Intrinsic Proper Euler Angles
defined by the given angles and order.

Rotations are applied to the axes in the order specified by order:
rotation by angle a is applied first, then by angle b, then by angle c.

The quaternion to set.

The rotation applied to the first axis, in radians.

The rotation applied to the second axis, in radians.

The rotation applied to the third axis, in radians.

A string specifying the axes order.

A variation on smoothstep
that has zero 1st and 2nd order derivatives at x=0 and x=1.

The value to evaluate based on its position between min and max.

The min value. Any x value below min will be 0.

The max value. Any x value above max will be 1.

Returns a value in the range [0,1] that represents the percentage that x has
moved between min and max, but smoothed or slowed down the closer x is to
the min and max.

See Smoothstep for more details.

The value to evaluate based on its position between min and max.

The min value. Any x value below min will be 0.

The max value. Any x value above max will be 1.

src/math/MathUtils.js

