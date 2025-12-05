# ReflectorNode

EventDispatcher → Node → InputNode → UniformNode → TextureNode →

This node can be used to implement mirror-like flat reflective surfaces.

Constructs a new reflector node.

An object holding configuration parameters.

Default is {}.

The 3D object the reflector is linked to.

Default is new Object3D().

The resolution scale.

Default is 1.

Whether mipmaps should be generated or not.

Default is false.

Whether reflectors can render other reflector nodes or not.

Default is true.

Whether depth data should be generated or not.

Default is false.

Anti-Aliasing samples of the internal render-target.

The default texture node.

The reflector base node.

A reference to the internal reflector node.

A reference to 3D object the reflector is linked to.

Frees internal resources. Should be called when the node is no longer in use.

Returns a node representing the mirror's depth. That can be used
to implement more advanced reflection effects like distance attenuation.

src/nodes/utils/ReflectorNode.js

```javascript
const groundReflector = reflector();
material.colorNode = groundReflector;
const plane = new Mesh( geometry, material );
plane.add( groundReflector.target );
```

