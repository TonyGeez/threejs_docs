# LineDashedMaterial

EventDispatcher → Material → LineBasicMaterial →

A material for rendering line primitives.

Materials define the appearance of renderable 3D objects.

Constructs a new line dashed material.

An object with one or more properties
defining the material's appearance. Any property of the material
(including any property from inherited materials) can be passed
in here. Color values can be passed any type of value accepted
by Color#set.

The size of the dash. This is both the gap with the stroke.

Default is 3.

The size of the gap.

Default is 1.

This flag can be used for type testing.

Default is true.

The scale of the dashed part of a line.

Default is 1.

src/materials/LineDashedMaterial.js

```javascript
const material = new THREE.LineDashedMaterial( {
	color: 0xffffff,
	scale: 1,
	dashSize: 3,
	gapSize: 1,
} );
```

