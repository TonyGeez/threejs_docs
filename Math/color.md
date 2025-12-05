# Color

A Color instance is represented by RGB components in the linear working
color space, which defaults to LinearSRGBColorSpace. Inputs
conventionally using SRGBColorSpace (such as hexadecimals and CSS
strings) are converted to the working color space automatically.

Source color spaces may be specified explicitly, to ensure correct conversions.

If THREE.ColorManagement is disabled, no conversions occur. For details,
see Color management. Iterating through a Color instance will yield
its components (r, g, b) in the corresponding order. A Color can be initialised
in any of the following ways:

Constructs a new color.

Note that standard method of specifying color in three.js is with a hexadecimal triplet,
and that method is used throughout the rest of the documentation.

The red component of the color. If g and b are
not provided, it can be hexadecimal triplet, a CSS-style string or another Color instance.

The green component.

The blue component.

The blue component.

Default is 1.

The green component.

Default is 1.

This flag can be used for type testing.

Default is true.

The red component.

Default is 1.

A dictionary with X11 color names.

Note that multiple words such as Dark Orange become the string 'darkorange'.

Adds the RGB values of the given color to the RGB values of this color.

The color to add.

Adds the RGB values of the given colors and stores the result in this instance.

The first color.

The second color.

Adds the given scalar value to the RGB values of this color.

The scalar to add.

Transforms this color with the given 3x3 matrix.

The matrix.

Returns a new color with copied values from this instance.

Converts this color from LinearSRGBColorSpace to SRGBColorSpace.

Converts this color from SRGBColorSpace to LinearSRGBColorSpace.

Copies the values of the given color to this instance.

The color to copy.

Copies the given color into this color, and then converts this color from
LinearSRGBColorSpace to SRGBColorSpace.

The color to copy/convert.

Copies the given color into this color, and then converts this color from
SRGBColorSpace to LinearSRGBColorSpace.

The color to copy/convert.

Returns true if this color is equal with the given one.

The color to test for equality.

Sets this color's RGB components from the given array.

An array holding the RGB values.

The offset into the array.

Default is 0.

Sets the components of this color from the given buffer attribute.

The buffer attribute holding color data.

The index into the attribute.

Converts the colors RGB values into the HSL format and stores them into the
given target object.

The target object that is used to store the method's result.

The color space.

Default is ColorManagement.workingColorSpace.

Returns the hexadecimal value of this color.

The color space.

Default is SRGBColorSpace.

Returns the hexadecimal value of this color as a string (for example, 'FFFFFF').

The color space.

Default is SRGBColorSpace.

Returns the RGB values of this color and stores them into the given target object.

The target color that is used to store the method's result.

The color space.

Default is ColorManagement.workingColorSpace.

Returns the value of this color as a CSS style string. Example: rgb(255,0,0).

The color space.

Default is SRGBColorSpace.

Linearly interpolates this color's RGB values toward the RGB values of the
given color. The alpha argument can be thought of as the ratio between
the two colors, where 0.0 is this color and 1.0 is the first argument.

The color to converge on.

The interpolation factor in the closed interval [0,1].

Linearly interpolates between the given colors and stores the result in this instance.
The alpha argument can be thought of as the ratio between the two colors, where 0.0
is the first and 1.0 is the second color.

The first color.

The second color.

The interpolation factor in the closed interval [0,1].

Linearly interpolates this color's HSL values toward the HSL values of the
given color. It differs from Color#lerp by not interpolating straight
from one color to the other, but instead going through all the hues in between
those two colors. The alpha argument can be thought of as the ratio between
the two colors, where 0.0 is this color and 1.0 is the first argument.

The color to converge on.

The interpolation factor in the closed interval [0,1].

Multiplies the RGB values of the given color with the RGB values of this color.

The color to multiply.

Multiplies the given scalar value with the RGB values of this color.

The scalar to multiply.

Adds the given HSL values to this color's values.
Internally, this converts the color's RGB values to HSL, adds HSL
and then converts the color back to RGB.

Hue value between 0.0 and 1.0.

Saturation value between 0.0 and 1.0.

Lightness value between 0.0 and 1.0.

Sets the colors's components from the given values.

The red component of the color. If g and b are
not provided, it can be hexadecimal triplet, a CSS-style string or another Color instance.

The green component.

The blue component.

Sets this color from a color name. Faster than Color#setStyle if
you don't need the other CSS-style formats.

For convenience, the list of names is exposed in Color.NAMES as a hash.

The color name.

The color space.

Default is SRGBColorSpace.

Sets the color's RGB components from the given 3D vector.

The vector to set.

Sets this color from RGB values.

Hue value between 0.0 and 1.0.

Saturation value between 0.0 and 1.0.

Lightness value between 0.0 and 1.0.

The color space.

Default is ColorManagement.workingColorSpace.

Sets this color from a hexadecimal value.

The hexadecimal value.

The color space.

Default is SRGBColorSpace.

Sets this color from RGB values.

Red channel value between 0.0 and 1.0.

Green channel value between 0.0 and 1.0.

Blue channel value between 0.0 and 1.0.

The color space.

Default is ColorManagement.workingColorSpace.

Sets the colors's components to the given scalar value.

The scalar value.

Sets this color from a CSS-style string. For example, rgb(250, 0,0),
rgb(100%, 0%, 0%), hsl(0, 100%, 50%), #ff0000, #f00, or red ( or
any X11 color name -
all 140 color names are supported).

Color as a CSS-style string.

The color space.

Default is SRGBColorSpace.

Subtracts the RGB values of the given color from the RGB values of this color.

The color to subtract.

Writes the RGB components of this color to the given array. If no array is provided,
the method returns a new instance.

The target array holding the color components.

Default is [].

Index of the first element in the array.

Default is 0.

This methods defines the serialization result of this class. Returns the color
as a hexadecimal value.

src/math/Color.js

```javascript
// assumed already LinearSRGBColorSpace; no conversion
const color = new THREE.Color().setRGB( 0.5, 0.5, 0.5 );
// converted explicitly from SRGBColorSpace to LinearSRGBColorSpace
const color = new THREE.Color().setRGB( 0.5, 0.5, 0.5, SRGBColorSpace );
```

```javascript
//empty constructor - will default white
const color1 = new THREE.Color();
//Hexadecimal color (recommended)
const color2 = new THREE.Color( 0xff0000 );
//RGB string
const color3 = new THREE.Color("rgb(255, 0, 0)");
const color4 = new THREE.Color("rgb(100%, 0%, 0%)");
//X11 color name - all 140 color names are supported.
//Note the lack of CamelCase in the name
const color5 = new THREE.Color( 'skyblue' );
//HSL string
const color6 = new THREE.Color("hsl(0, 100%, 50%)");
//Separate RGB values between 0 and 1
const color7 = new THREE.Color( 1, 0, 0 );
```

```javascript
// converted automatically from SRGBColorSpace to LinearSRGBColorSpace
const color = new THREE.Color().setHex( 0x112233 );
```

```javascript
Color.NAMES.aliceblue // returns 0xF0F8FF
```

