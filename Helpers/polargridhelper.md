# PolarGridHelper

EventDispatcher → Object3D → Line → LineSegments →

This helper is an object to define polar grids. Grids are
two-dimensional arrays of lines.

Constructs a new polar grid helper.

The radius of the polar grid. This can be any positive number.

Default is 10.

The number of sectors the grid will be divided into. This can be any positive integer.

Default is 16.

The number of rings. This can be any positive integer.

Default is 16.

The number of line segments used for each circle. This can be any positive integer.

Default is 64.

The first color used for grid elements.

Default is 0x444444.

The second color used for grid elements.

Default is 0x888888.

Frees the GPU-related resources allocated by this instance. Call this
method whenever this instance is no longer used in your app.

src/helpers/PolarGridHelper.js

```javascript
const radius = 10;
const sectors = 16;
const rings = 8;
const divisions = 64;
const helper = new THREE.PolarGridHelper( radius, sectors, rings, divisions );
scene.add( helper );
```

