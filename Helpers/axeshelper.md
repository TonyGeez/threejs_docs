# AxesHelper

EventDispatcher → Object3D → Line → LineSegments →

An axis object to visualize the 3 axes in a simple way.
The X axis is red. The Y axis is green. The Z axis is blue.

Constructs a new axes helper.

Size of the lines representing the axes.

Default is 1.

Frees the GPU-related resources allocated by this instance. Call this
method whenever this instance is no longer used in your app.

Defines the colors of the axes helper.

The color for the x axis.

The color for the y axis.

The color for the z axis.

src/helpers/AxesHelper.js

```javascript
const axesHelper = new THREE.AxesHelper( 5 );
scene.add( axesHelper );
```

