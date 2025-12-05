# WebGPURenderer

This renderer is the new alternative of WebGLRenderer. WebGPURenderer has the ability
to target different backends. By default, the renderer tries to use a WebGPU backend if the
browser supports WebGPU. If not, WebGPURenderer falls backs to a WebGL 2 backend.

Constructs a new WebGPU renderer.

The configuration parameter.

This flag can be used for type testing.

Default is true.

The generic default value is overwritten with the
standard node library for type mapping.

WebGPURenderer options.

Whether logarithmic depth buffer is enabled or not.

Default is false.

Whether the default framebuffer (which represents the final contents of the canvas) should be transparent or opaque.

Default is true.

Whether the default framebuffer should have a depth buffer or not.

Default is true.

Whether the default framebuffer should have a stencil buffer or not.

Default is false.

Whether MSAA as the default anti-aliasing should be enabled or not.

Default is false.

When antialias is true, 4 samples are used by default. Set this parameter to any other integer value than 0 to overwrite the default.

Default is 0.

If set to true, the renderer uses a WebGL 2 backend no matter if WebGPU is supported or not.

Default is false.

If set to true, the renderer will use multiview during WebXR rendering if supported.

Default is false.

Texture type for output to canvas. By default, device's preferred format is used; other formats may incur overhead.

Defines the type of color buffers. The default HalfFloatType is recommend for best
quality. To save memory and bandwidth, UnsignedByteType might be used. This will reduce rendering quality though.

Default is HalfFloatType.

src/renderers/webgpu/WebGPURenderer.js

