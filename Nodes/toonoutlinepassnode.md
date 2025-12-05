# ToonOutlinePassNode

EventDispatcher → Node → TempNode → PassNode →

Represents a render pass for producing a toon outline effect on compatible objects.
Only 3D objects with materials of type MeshToonMaterial and MeshToonNodeMaterial
will receive the outline.

Constructs a new outline pass node.

A reference to the scene.

A reference to the camera.

Defines the outline's color.

Defines the outline's thickness.

Defines the outline's alpha.

Defines the outline's alpha.

Defines the outline's color.

The name of this pass.

Default is 'Outline Pass'.

Defines the outline's thickness.

src/nodes/display/ToonOutlinePassNode.js

```javascript
const postProcessing = new PostProcessing( renderer );
const scenePass = toonOutlinePass( scene, camera );
postProcessing.outputNode = scenePass;
```

