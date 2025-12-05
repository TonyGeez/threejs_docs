# Info

This renderer module provides a series of statistical information
about the GPU memory and the rendering process. Useful for debugging
and monitoring.

Constructs a new info component.

Whether frame related metrics should automatically
be resetted or not. This property should be set to false
by apps which manage their own animation loop. They must
then call renderer.info.reset() once per frame manually.

Default is true.

The number of render calls since the
app has been started.

Default is 0.

Compute related metrics.

The number of compute calls since the app has been started.

The number of compute calls of the current frame.

The timestamp of the frame when using renderer.computeAsync().

The current frame ID. This ID is managed
by NodeFrame.

Default is 0.

Memory related metrics.

The number of active geometries.

The number of active textures.

Render related metrics.

The number of render calls since the app has been started.

The number of render calls of the current frame.

The number of draw calls of the current frame.

The number of rendered triangle primitives of the current frame.

The number of rendered point primitives of the current frame.

The number of rendered line primitives of the current frame.

The timestamp of the frame.

Performs a complete reset of the object.

Resets frame related metrics.

This method should be executed per draw call and updates the corresponding metrics.

The 3D object that is going to be rendered.

The vertex or index count.

The instance count.

src/renderers/common/Info.js

