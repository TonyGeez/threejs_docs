# PassNode

EventDispatcher → Node → TempNode →

Represents a render pass (sometimes called beauty pass) in context of post processing.
This pass produces a render for the given scene and camera and can provide multiple outputs
via MRT for further processing.

Constructs a new pass node.

The scope of the pass. The scope determines whether the node outputs color or depth.

A reference to the scene.

A reference to the camera.

Options for the internal render target.

A reference to the camera.

This flag is used for global cache.

Default is true.

This flag can be used for type testing.

Default is true.

Options for the internal render target.

The pass's render target.

A reference to the scene.

The scope of the pass. The scope determines whether the node outputs color or depth.

The updateBeforeType is set to NodeUpdateType.FRAME since the node renders the
scene once per frame in its PassNode#updateBefore method.

Default is 'frame'.

Precompiles the pass.

Note that this method must be called after the pass configuration is complete.
So calls like setMRT() and getTextureNode() must proceed the precompilation.

The renderer.

Frees internal resources. Should be called when the node is no longer in use.

Gets the current layer configuration of the pass.

Returns a linear depth node of this pass.

The output name to get the linear depth node for. In most cases the default 'depth' can be used however the parameter exists for custom depth outputs.

Default is 'depth'.

Returns the current MRT node.

Returns the texture holding the data of the previous frame for the given output name.

The output name to get the texture for.

Returns the previous texture node for the given output name.

The output name to get the previous texture node for.

Default is 'output'.

Gets the current resolution of the pass.

Gets the current resolution scale of the pass.

Returns the texture for the given output name.

The output name to get the texture for.

Returns the texture node for the given output name.

The output name to get the texture node for.

Default is 'output'.

Returns a viewZ node of this pass.

The output name to get the viewZ node for. In most cases the default 'depth' can be used however the parameter exists for custom depth outputs.

Default is 'depth'.

Sets the layer configuration that should be used when rendering the pass.

The layers object to set.

Sets the given MRT node to setup MRT for this pass.

The MRT object.

Sets the pixel ratio the pass's render target and updates the size.

The pixel ratio to set.

Sets the resolution for the pass.
The resolution is a factor that is multiplied with the renderer's width and height.

The resolution to set. A value of 1 means full resolution.

Sets the resolution scale for the pass.
The resolution scale is a factor that is multiplied with the renderer's width and height.

The resolution scale to set. A value of 1 means full resolution.

This method allows to define the pass's scissor rectangle. By default, the scissor rectangle is kept
in sync with the pass's dimensions. To reverse the process and use auto-sizing again, call the method
with null as the single argument.

The horizontal coordinate for the lower left corner of the box in logical pixel unit.
Instead of passing four arguments, the method also works with a single four-dimensional vector.

The vertical coordinate for the lower left corner of the box in logical pixel unit.

The width of the scissor box in logical pixel unit.

The height of the scissor box in logical pixel unit.

Sets the size of the pass's render target. Honors the pixel ratio.

The width to set.

The height to set.

This method allows to define the pass's viewport. By default, the viewport is kept in sync
with the pass's dimensions. To reverse the process and use auto-sizing again, call the method
with null as the single argument.

The horizontal coordinate for the lower left corner of the viewport origin in logical pixel unit.

The vertical coordinate for the lower left corner of the viewport origin  in logical pixel unit.

The width of the viewport in logical pixel unit.

The height of the viewport in logical pixel unit.

Switches current and previous textures for the given output name.

The output name.

src/nodes/display/PassNode.js

```javascript
const postProcessing = new PostProcessing( renderer );
const scenePass = pass( scene, camera );
postProcessing.outputNode = scenePass;
```

- Renderer#compileAsync

