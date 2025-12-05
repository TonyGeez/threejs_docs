# WebGLCubeRenderTarget

EventDispatcher → RenderTarget → WebGLRenderTarget →

A cube render target used in context of WebGLRenderer.

Constructs a new cube render target.

The size of the render target.

Default is 1.

The configuration object.

This flag can be used for type testing.

Default is true.

Overwritten with a different texture type.

Clears this cube render target.

The renderer.

Whether the color buffer should be cleared or not.

Default is true.

Whether the depth buffer should be cleared or not.

Default is true.

Whether the stencil buffer should be cleared or not.

Default is true.

Converts the given equirectangular texture to a cube map.

The renderer.

The equirectangular texture.

src/renderers/WebGLCubeRenderTarget.js

