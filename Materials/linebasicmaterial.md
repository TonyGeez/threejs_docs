# LineBasicMaterial

EventDispatcher → Material →

A material for rendering line primitives.

Materials define the appearance of renderable 3D objects.

Constructs a new line basic material.

An object with one or more properties
defining the material's appearance. Any property of the material
(including any property from inherited materials) can be passed
in here. Color values can be passed any type of value accepted
by Color#set.

Color of the material.

Default is (1,1,1).

Whether the material is affected by fog or not.

Default is true.

This flag can be used for type testing.

Default is true.

Defines appearance of line ends.

Can only be used with SVGRenderer.

Default is 'round'.

Defines appearance of line joints.

Can only be used with SVGRenderer.

Default is 'round'.

Controls line thickness or lines.

Can only be used with SVGRenderer. WebGL and WebGPU
ignore this setting and always render line primitives with a
width of one pixel.

Default is 1.

Sets the color of the lines using data from a texture. The texture map
color is modulated by the diffuse color.

Default is null.

src/materials/LineBasicMaterial.js

```javascript
const material = new THREE.LineBasicMaterial( { color: 0xffffff } );
```

