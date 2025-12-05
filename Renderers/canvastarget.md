# CanvasTarget

EventDispatcher →

CanvasTarget is a class that represents the final output destination of the renderer.

Constructs a new CanvasTarget.

The canvas element to render to.

The color texture of the default framebuffer.

The depth texture of the default framebuffer.

A reference to the canvas element the renderer is drawing to.
This value of this property will automatically be created by
the renderer.

Frees the GPU-related resources allocated by this instance. Call this
method whenever this instance is no longer used in your app.

Returns the drawing buffer size in physical pixels. This method honors the pixel ratio.

The method writes the result in this target object.

Returns the pixel ratio.

Returns the scissor rectangle.

The method writes the result in this target object.

Returns the scissor test value.

Returns the renderer's size in logical pixels. This method does not honor the pixel ratio.

The method writes the result in this target object.

Returns the viewport definition.

The method writes the result in this target object.

This method allows to define the drawing buffer size by specifying
width, height and pixel ratio all at once. The size of the drawing
buffer is computed with this formula:

The width in logical pixels.

The height in logical pixels.

The pixel ratio.

Sets the given pixel ratio and resizes the canvas if necessary.

The pixel ratio.

Default is 1.

Defines the scissor rectangle.

The horizontal coordinate for the lower left corner of the box in logical pixel unit.
Instead of passing four arguments, the method also works with a single four-dimensional vector.

The vertical coordinate for the lower left corner of the box in logical pixel unit.

The width of the scissor box in logical pixel unit.

The height of the scissor box in logical pixel unit.

Defines the scissor test.

Whether the scissor test should be enabled or not.

Sets the size of the renderer.

The width in logical pixels.

The height in logical pixels.

Whether to update the style attribute of the canvas or not.

Default is true.

Defines the viewport.

The horizontal coordinate for the lower left corner of the viewport origin in logical pixel unit.

The vertical coordinate for the lower left corner of the viewport origin  in logical pixel unit.

The width of the viewport in logical pixel unit.

The height of the viewport in logical pixel unit.

The minimum depth value of the viewport. WebGPU only.

Default is 0.

The maximum depth value of the viewport. WebGPU only.

Default is 1.

src/renderers/common/CanvasTarget.js

```javascript
size.x = width * pixelRatio;
size.y = height * pixelRatio;
```

- RenderTarget#event:dispose

