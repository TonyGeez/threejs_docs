# ColorSpaceNode

EventDispatcher → Node → TempNode →

This node represents a color space conversion. Meaning it converts
a color value from a source to a target color space.

Constructs a new color space node.

Represents the color to convert.

The source color space.

The target color space.

Represents the color to convert.

The source color space.

The target color space.

This method resolves the constants WORKING_COLOR_SPACE and
OUTPUT_COLOR_SPACE based on the current configuration of the
color management and renderer.

The current node builder.

The color space to resolve.

src/nodes/display/ColorSpaceNode.js

