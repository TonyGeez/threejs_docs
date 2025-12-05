# CubeRenderTarget

EventDispatcher → RenderTarget → WebGLRenderTarget → WebGLCubeRenderTarget →

This class represents a cube render target. It is a special version
of WebGLCubeRenderTarget which is compatible with WebGPURenderer.

Constructs a new cube render target.

The size of the render target.

Default is 1.

The configuration object.

This flag can be used for type testing.

Default is true.

Converts the given equirectangular texture to a cube map.

The renderer.

The equirectangular texture.

src/renderers/common/CubeRenderTarget.js

