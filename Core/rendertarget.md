# RenderTarget

EventDispatcher →

A render target is a buffer where the video card draws pixels for a scene
that is being rendered in the background. It is used in different effects,
such as applying postprocessing to a rendered image before displaying it
on the screen.

Constructs a new render target.

The width of the render target.

Default is 1.

The height of the render target.

Default is 1.

The configuration object.

The depth of the render target.

Default is 1.

Whether to allocate a depth buffer or not.

Default is true.

Instead of saving the depth in a renderbuffer, a texture
can be used instead which is useful for further processing
e.g. in context of post-processing.

Default is null.

The height of the render target.

Default is 1.

This flag can be used for type testing.

Default is true.

Whether to this target is used in multiview rendering.

Default is false.

Whether to resolve the depth buffer or not.

Default is true.

Whether to resolve the stencil buffer or not.

Default is true.

The number of MSAA samples.

A value of 0 disables MSAA.

Default is 0.

A rectangular area inside the render target's viewport. Fragments that are
outside the area will be discarded.

Default is (0,0,width,height).

Indicates whether the scissor test should be enabled when rendering into
this render target or not.

Default is false.

Whether to allocate a stencil buffer or not.

Default is false.

The texture representing the default color attachment.

An array of textures. Each color attachment is represented as a separate texture.
Has at least a single entry for the default color attachment.

A rectangular area representing the render target's viewport.

Default is (0,0,width,height).

The width of the render target.

Default is 1.

Returns a new render target with copied values from this instance.

Copies the settings of the given render target. This is a structural copy so
no resources are shared between render targets after the copy. That includes
all MRT textures and the depth texture.

The render target to copy.

Frees the GPU-related resources allocated by this instance. Call this
method whenever this instance is no longer used in your app.

Sets the size of this render target.

The height.

Default is 1.

Render target options.

Whether to generate mipmaps or not.

Default is false.

The mag filter.

Default is LinearFilter.

The min filter.

Default is LinearFilter.

The texture format.

Default is RGBAFormat.

The texture type.

Default is UnsignedByteType.

The texture's internal format.

Default is null.

The texture's uv wrapping mode.

Default is ClampToEdgeWrapping.

The texture's uv wrapping mode.

Default is ClampToEdgeWrapping.

The texture's anisotropy value.

Default is 1.

The texture's color space.

Default is NoColorSpace.

Whether to allocate a depth buffer or not.

Default is true.

Whether to allocate a stencil buffer or not.

Default is false.

Whether to resolve the depth buffer or not.

Default is true.

Whether  to resolve the stencil buffer or not.

Default is true.

Reference to a depth texture.

Default is null.

The MSAA samples count.

Default is 0.

Defines the number of color attachments . Must be at least 1.

Default is 1.

The texture depth.

Default is 1.

Whether this target is used for multiview rendering.

Default is false.

src/core/RenderTarget.js

- RenderTarget#event:dispose

