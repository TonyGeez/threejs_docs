# SphericalHarmonics3

Represents a third-order spherical harmonics (SH). Light probes use this class
to encode lighting information.

Constructs a new spherical harmonics.

An array holding the (9) SH coefficients.

This flag can be used for type testing.

Default is true.

Adds the given SH to this instance.

The SH to add.

A convenience method for performing SphericalHarmonics3#add and
SphericalHarmonics3#scale at once.

The SH to add.

The scale factor.

Returns a new spherical harmonics with copied values from this instance.

Copies the values of the given spherical harmonics to this instance.

The spherical harmonics to copy.

Returns true if this spherical harmonics is equal with the given one.

The spherical harmonics to test for equality.

Sets the SH coefficients of this instance from the given array.

An array holding the SH coefficients.

The array offset where to start copying.

Default is 0.

Returns the radiance in the direction of the given normal.

The normal vector (assumed to be unit length)

The target vector that is used to store the method's result.

Returns the irradiance (radiance convolved with cosine lobe) in the
direction of the given normal.

The normal vector (assumed to be unit length)

The target vector that is used to store the method's result.

Linear interpolates between the given SH and this instance by the given
alpha factor.

The SH to interpolate with.

The alpha factor.

Scales this SH by the given scale factor.

The scale factor.

Sets the given SH coefficients to this instance by copying
the values.

The SH coefficients.

Returns an array with the SH coefficients, or copies them into the provided
array. The coefficients are represented as numbers.

The target array.

Default is [].

The array offset where to start copying.

Default is 0.

Sets all SH coefficients to 0.

Computes the SH basis for the given normal vector.

The normal.

The target array holding the SH basis.

src/math/SphericalHarmonics3.js

- Primary reference: https://graphics.stanford.edu/papers/envmap/envmap.pdf
- Secondary reference: https://www.ppsloan.org/publications/StupidSH36.pdf

