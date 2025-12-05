# PostProcessing

This module is responsible to manage the post processing setups in apps.
You usually create a single instance of this class and use it to define
the output of your post processing effect chain.

Note: This module can only be used with WebGPURenderer.

Constructs a new post processing management module.

A reference to the renderer.

An optional output node.

Returns the current context of the post processing stack.

Must be set to true when the output node changes.

Whether the default output tone mapping and color
space transformation should be enabled or not.

It is enabled by default by it must be disabled when
effects must be executed after tone mapping and color
space conversion. A typical example is FXAA which
requires sRGB input.

When set to false, the app must control the output
transformation with RenderOutputNode.

A node which defines the final output of the post
processing. This is usually the last node in a chain
of effect nodes.

A reference to the renderer.

Frees internal resources.

When PostProcessing is used to apply post processing effects,
the application must use this version of render() inside
its animation loop (not the one from the renderer).

When PostProcessing is used to apply post processing effects,
the application must use this version of renderAsync() inside
its animation loop (not the one from the renderer).

src/renderers/common/PostProcessing.js

```javascript
const postProcessing = new PostProcessing( renderer );
const scenePass = pass( scene, camera );
postProcessing.outputNode = scenePass;
```

```javascript
const outputPass = renderOutput( scenePass );
```

