# RenderOutputNode

EventDispatcher → Node → TempNode →

Normally, tone mapping and color conversion happens automatically
before outputting pixel too the default (screen) framebuffer. In certain
post processing setups this happens to late because certain effects
require e.g. sRGB input. For such scenarios, RenderOutputNode can be used
to apply tone mapping and color space conversion at an arbitrary point
in the effect chain.

When applying tone mapping and color space conversion manually with this node,
you have to set PostProcessing#outputColorTransform to false.

Constructs a new render output node.

The color node to process.

The tone mapping type.

The output color space.

The color node to process.

This flag can be used for type testing.

Default is true.

The output color space.

Gets the tone mapping type.

Sets the tone mapping type.

The tone mapping type.

src/nodes/display/RenderOutputNode.js

```javascript
const postProcessing = new PostProcessing( renderer );
postProcessing.outputColorTransform = false;
const scenePass = pass( scene, camera );
const outputPass = renderOutput( scenePass );
postProcessing.outputNode = outputPass;
```

