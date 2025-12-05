# Interpolant

Abstract base class of interpolants over parametric samples.

The parameter domain is one dimensional, typically the time or a path
along a curve defined by the data.

The sample values can have any dimensionality and derived classes may
apply special interpretations to the data.

This class provides the interval seek in a Template Method, deferring
the actual interpolation to derived classes.

Time complexity is O(1) for linear access crossing at most two points
and O(log N) for random access, where N is the number of positions.

References: http://www.oodesign.com/template-method-pattern.html

Constructs a new interpolant.

The parameter positions hold the interpolation factors.

The sample values.

The sample size

The result buffer.

The default settings object.

The parameter positions.

The result buffer.

The sample values.

The interpolation settings.

Default is null.

The value size.

Copies a sample value to the result buffer.

An index into the sample value buffer.

Evaluate the interpolant at position t.

The interpolation factor.

Returns the interpolation settings.

Copies a sample value to the result buffer.

An index into the sample value buffer.

The previous interpolation factor.

The current interpolation factor.

The next interpolation factor.

Optional method that is executed when the interval has changed.

An index into the sample value buffer.

The previous interpolation factor.

The current interpolation factor.

src/math/Interpolant.js

