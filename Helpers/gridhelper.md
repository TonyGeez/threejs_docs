# GridHelper

EventDispatcher → Object3D → Line → LineSegments →

The helper is an object to define grids. Grids are two-dimensional
arrays of lines.

Constructs a new grid helper.

The size of the grid.

Default is 10.

The number of divisions across the grid.

Default is 10.

The color of the center line.

Default is 0x444444.

The color of the lines of the grid.

Default is 0x888888.

Frees the GPU-related resources allocated by this instance. Call this
method whenever this instance is no longer used in your app.

src/helpers/GridHelper.js

```javascript
const size = 10;
const divisions = 10;
const gridHelper = new THREE.GridHelper( size, divisions );
scene.add( gridHelper );
```

