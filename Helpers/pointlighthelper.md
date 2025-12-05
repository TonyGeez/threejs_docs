# PointLightHelper

EventDispatcher → Object3D → Mesh →

This displays a helper object consisting of a spherical mesh for
visualizing an instance of PointLight.

Constructs a new point light helper.

The light to be visualized.

The size of the sphere helper.

Default is 1.

The helper's color. If not set, the helper will take
the color of the light.

The color parameter passed in the constructor.
If not set, the helper will take the color of the light.

The light being visualized.

Frees the GPU-related resources allocated by this instance. Call this
method whenever this instance is no longer used in your app.

Updates the helper to match the position of the
light being visualized.

src/helpers/PointLightHelper.js

```javascript
const pointLight = new THREE.PointLight( 0xff0000, 1, 100 );
pointLight.position.set( 10, 10, 10 );
scene.add( pointLight );
const sphereSize = 1;
const pointLightHelper = new THREE.PointLightHelper( pointLight, sphereSize );
scene.add( pointLightHelper );
```

