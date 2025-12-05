# WebGLRenderer

This renderer uses WebGL 2 to display scenes.

WebGL 1 is not supported since r163.

Constructs a new WebGL renderer.

The configuration parameter.

Whether the renderer should automatically clear its output before rendering a frame or not.

Default is true.

If WebGLRenderer#autoClear set to true, whether the renderer should clear
the color buffer or not.

Default is true.

If WebGLRenderer#autoClear set to true, whether the renderer should clear
the depth buffer or not.

Default is true.

If WebGLRenderer#autoClear set to true, whether the renderer should clear
the stencil buffer or not.

Default is true.

Holds details about the capabilities of the current rendering context.

User-defined clipping planes specified in world space. These planes apply globally.
Points in space whose dot product with the plane is negative are cut away.

Defines the coordinate system of the renderer.

In WebGLRenderer, the value is always WebGLCoordinateSystem.

Default is WebGLCoordinateSystem.

A object with debug configuration settings.

A canvas where the renderer draws its output.This is automatically created by the renderer
in the constructor (if not provided already); you just need to add it to your page like so:

Provides methods for retrieving and testing WebGL extensions.

Holds a series of statistical information about the GPU memory
and the rendering process. Useful for debugging and monitoring.

By default these data are reset at each render call but when having
multiple render passes per frame (e.g. when using post processing) it can
be preferred to reset with a custom pattern. First, set autoReset to
false.

Call reset() whenever you have finished to render a single frame.

This flag can be used for type testing.

Default is true.

Whether the renderer respects object-level clipping planes or not.

Default is false.

Defines the output color space of the renderer.

Default is SRGBColorSpace.

Used to track properties of other objects like native WebGL objects.

Manages the render lists of the renderer.

Interface for managing shadows.

Whether the renderer should sort objects or not.

Note: Sorting is used to attempt to properly render objects that have some
degree of transparency. By definition, sorting objects may not work in all
cases. Depending on the needs of application, it may be necessary to turn
off sorting and use other methods to deal with transparency rendering e.g.
manually determining each object's rendering order.

Default is true.

Interface for managing the WebGL state.

The tone mapping technique of the renderer.

Default is NoToneMapping.

Exposure level of tone mapping.

Default is 1.

The normalized resolution scale for the transmission render target, measured in percentage
of viewport dimensions. Lowering this value can result in significant performance improvements
when using MeshPhysicalMaterial#transmission.

Default is 1.

A reference to the XR manager.

Tells the renderer to clear its color, depth or stencil drawing buffer(s).
This method initializes the buffers to the current clear color values.

Whether the color buffer should be cleared or not.

Default is true.

Whether the depth buffer should be cleared or not.

Default is true.

Whether the stencil buffer should be cleared or not.

Default is true.

Clears the color buffer. Equivalent to calling renderer.clear( true, false, false ).

Clears the depth buffer. Equivalent to calling renderer.clear( false, true, false ).

Clears the stencil buffer. Equivalent to calling renderer.clear( false, false, true ).

Compiles all materials in the scene with the camera. This is useful to precompile shaders
before the first rendering. If you want to add a 3D object to an existing scene, use the third
optional parameter for applying the target scene.

Note that the (target) scene's lighting and environment must be configured before calling this method.

The scene or another type of 3D object to precompile.

The camera.

The target scene.

Default is null.

Asynchronous version of WebGLRenderer#compile.

This method makes use of the KHR_parallel_shader_compile WebGL extension. Hence,
it is recommended to use this version of compile() whenever possible.

The scene or another type of 3D object to precompile.

The camera.

The target scene.

Default is null.

Copies pixels from the current bound framebuffer into the given texture.

The texture.

The start position of the copy operation.

Default is null.

The mip level. The default represents the base mip.

Default is 0.

Copies data of the given source texture into a destination texture.

When using render target textures as srcTexture and dstTexture, you must make sure both render targets are initialized
WebGLRenderer#initRenderTarget.

The source texture.

The destination texture.

A bounding box which describes the source region. Can be two or three-dimensional.

Default is null.

A vector that represents the origin of the destination region. Can be two or three-dimensional.

Default is null.

The source mipmap level to copy.

Default is 0.

The destination mipmap level.

Default is null.

Frees the GPU-related resources allocated by this instance. Call this
method whenever this instance is no longer used in your app.

Simulates a loss of the WebGL context. This requires support for the WEBGL_lose_context extension.

Simulates a restore of the WebGL context. This requires support for the WEBGL_lose_context extension.

Returns the active cube face.

Returns the active mipmap level.

Returns the clear alpha. Ranges within [0,1].

Returns the clear color.

The method writes the result in this target object.

Returns the rendering context.

Returns the rendering context attributes.

Returns the current viewport definition.

The method writes the result in this target object.

Returns the drawing buffer size in physical pixels. This method honors the pixel ratio.

The method writes the result in this target object.

Returns the pixel ratio.

Returns the active render target.

Returns the scissor region.

The method writes the result in this target object.

Returns true if the scissor test is enabled.

Returns the renderer's size in logical pixels. This method does not honor the pixel ratio.

The method writes the result in this target object.

Returns the viewport definition.

The method writes the result in this target object.

Initializes the given WebGLRenderTarget memory. Useful for initializing a render target so data
can be copied into it using WebGLRenderer#copyTextureToTexture before it has been
rendered to.

The render target.

Initializes the given texture. Useful for preloading a texture rather than waiting until first
render (which can cause noticeable lags due to decode and GPU upload overhead).

The texture.

Reads the pixel data from the given render target into the given buffer.

The render target to read from.

The x coordinate of the copy region's origin.

The y coordinate of the copy region's origin.

The width of the copy region.

The height of the copy region.

The result buffer.

The active cube face index.

The texture index of an MRT render target.

Default is 0.

Asynchronous, non-blocking version of WebGLRenderer#readRenderTargetPixels.

It is recommended to use this version of readRenderTargetPixels() whenever possible.

The render target to read from.

The x coordinate of the copy region's origin.

The y coordinate of the copy region's origin.

The width of the copy region.

The height of the copy region.

The result buffer.

The active cube face index.

The texture index of an MRT render target.

Default is 0.

Renders the given scene (or other type of 3D object) using the given camera.

The render is done to a previously specified render target set by calling WebGLRenderer#setRenderTarget
or to the canvas as usual.

By default render buffers are cleared before rendering but you can prevent
this by setting the property autoClear to false. If you want to prevent
only certain buffers being cleared you can autoClearColor, autoClearDepth
or autoClearStencil to false. To force a clear, use WebGLRenderer#clear.

The scene to render.

The camera.

Can be used to reset the internal WebGL state. This method is mostly
relevant for applications which share a single WebGL context across
multiple WebGL libraries.

Applications are advised to always define the animation loop
with this method and not manually with requestAnimationFrame()
for best compatibility.

The application's animation loop.

Sets the clear alpha.

The clear alpha.

Sets the clear color and alpha.

The clear color.

The clear alpha.

Default is 1.

This method allows to define the drawing buffer size by specifying
width, height and pixel ratio all at once. The size of the drawing
buffer is computed with this formula:

The width in logical pixels.

The height in logical pixels.

The pixel ratio.

Sets a custom opaque sort function for the render lists. Pass null
to use the default painterSortStable function.

The opaque sort function.

Sets the given pixel ratio and resizes the canvas if necessary.

The pixel ratio.

Sets the active rendertarget.

The render target to set. When null is given,
the canvas is set as the active render target instead.

The active cube face when using a cube render target.
Indicates the z layer to render in to when using 3D or array render targets.

Default is 0.

The active mipmap level.

Default is 0.

Sets the scissor region to render from (x, y) to (x + width, y + height).

The horizontal coordinate for the lower left corner of the scissor region origin in logical pixel unit.
Or alternatively a four-component vector specifying all the parameters of the scissor region.

The vertical coordinate for the lower left corner of the scissor region origin  in logical pixel unit.

The width of the scissor region in logical pixel unit.

The height of the scissor region in logical pixel unit.

Enable or disable the scissor test. When this is enabled, only the pixels
within the defined scissor area will be affected by further renderer
actions.

Whether the scissor test is enabled or not.

Resizes the output canvas to (width, height) with device pixel ratio taken
into account, and also sets the viewport to fit that size, starting in (0,
0). Setting updateStyle to false prevents any style changes to the output canvas.

The width in logical pixels.

The height in logical pixels.

Whether to update the style attribute of the canvas or not.

Default is true.

Sets a custom transparent sort function for the render lists. Pass null
to use the default reversePainterSortStable function.

The opaque sort function.

Sets the viewport to render from (x, y) to (x + width, y + height).

The horizontal coordinate for the lower left corner of the viewport origin in logical pixel unit.
Or alternatively a four-component vector specifying all the parameters of the viewport.

The vertical coordinate for the lower left corner of the viewport origin  in logical pixel unit.

The width of the viewport in logical pixel unit.

The height of the viewport in logical pixel unit.

WebGLRenderer Capabilities.

Returns the maximum available anisotropy.

Returns the maximum available precision for vertex and fragment shaders.

true if logarithmicDepthBuffer was set to true in the constructor.

The number of shader attributes that can be used by the vertex shader.

Maximum height * width of cube map textures that a shader can use.

The number of uniforms that can be used by a fragment shader.

Maximum number of samples in context of Multisample anti-aliasing (MSAA).

The maximum number of textures that can be used by a shader.

Maximum height * width of a texture that a shader use.

The number of varying vectors that can used by shaders.

The number of textures that can be used in a vertex shader.

The maximum number of uniforms that can be used in a vertex shader.

The shader precision currently being used by the renderer.

true if reversedDepthBuffer was set to true in the constructor
and the rendering context supports EXT_clip_control.

true if vertex textures can be used.

WebGLRenderer Info

Whether to automatically reset the info by the renderer or not.

Default is true.

Information about allocated objects.

Information about rendered objects.

An array WebGLPrograms used for rendering.

Resets the info object for the next frame.

WebGLRenderer Info Memory

The number of active geometries.

The number of active textures.

WebGLRenderer Info Render

The frame ID.

The number of draw calls per frame.

The number of rendered triangles primitives per frame.

The number of rendered points primitives per frame.

The number of rendered lines primitives per frame.

WebGLRenderer options.

A canvas element where the renderer draws its output. If not passed in here, a new canvas element will be created by the renderer.

Default is null.

Can be used to attach an existing rendering context to this renderer.

Default is null.

The default shader precision. Uses highp if supported by the device.

Default is 'highp'.

Controls the default clear alpha value. When set totrue, the value is 0. Otherwise it's 1.

Default is false.

Whether the renderer will assume colors have premultiplied alpha or not.

Default is true.

Whether to use the default MSAA or not.

Default is false.

Whether the drawing buffer has a stencil buffer of at least 8 bits or not.

Default is false.

Whether to preserve the buffer until manually cleared or overwritten.

Default is false.

Provides a hint to the user agent indicating what configuration of GPU is suitable for this WebGL context.

Default is 'default'.

Whether the renderer creation will fail upon low performance is detected.

Default is false.

Whether the drawing buffer has a depth buffer of at least 16 bits.

Default is true.

Whether to use a logarithmic depth buffer. It may be necessary to use this if dealing with huge differences in scale in a single scene.
Note that this setting uses gl_FragDepth if available which disables the Early Fragment Test optimization and can cause a decrease in performance.

Default is false.

Whether to use a reverse depth buffer. Requires the EXT_clip_control extension.
This is a more faster and accurate version than logarithmic depth buffer.

Default is false.

WebGLRenderer Shadow Map.

If set to true, use shadow maps in the scene.

Default is false.

Enables automatic updates to the shadows in the scene.
If you do not require dynamic lighting / shadows, you may set this to false.

Default is true.

When set to true, shadow maps in the scene
will be updated in the next render call.

Default is false.

Defines the shadow map type.

Default is PCFShadowMap.

src/renderers/WebGLRenderer.js

```javascript
document.body.appendChild( renderer.domElement );
```

```javascript
renderer.info.autoReset = false;
```

```javascript
renderer.info.reset();
```

```javascript
size.x = width * pixelRatio;
size.y = height * pixelRatio;
```

- checkShaderErrors: If it is true, defines whether material shader programs are
checked for errors during compilation and linkage process. It may be useful to disable
this check in production for performance gain. It is strongly recommended to keep these
checks enabled during development. If the shader does not compile and link - it will not
work and associated material will not render.
- onShaderError(gl, program, glVertexShader,glFragmentShader): A callback function that
can be used for custom error reporting. The callback receives the WebGL context, an instance
of WebGLProgram as well two instances of WebGLShader representing the vertex and fragment shader.
Assigning a custom function disables the default error reporting.

- get(extensionName:string): Used to check whether a WebGL extension is supported
and return the extension object if available.
- has(extensionName:string): returns true if the extension is supported.

