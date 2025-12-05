# OrthographicCamera

EventDispatcher → Object3D → Camera →

Camera that uses orthographic projection.

In this projection mode, an object's size in the rendered image stays
constant regardless of its distance from the camera. This can be useful
for rendering 2D scenes and UI elements, amongst other things.

Constructs a new orthographic camera.

The left plane of the camera's frustum.

Default is -1.

The right plane of the camera's frustum.

Default is 1.

The top plane of the camera's frustum.

Default is 1.

The bottom plane of the camera's frustum.

Default is -1.

The camera's near plane.

Default is 0.1.

The camera's far plane.

Default is 2000.

The bottom plane of the camera's frustum.

Default is -1.

The camera's far plane. Must be greater than the
current value of OrthographicCamera#near.

Default is 2000.

This flag can be used for type testing.

Default is true.

The left plane of the camera's frustum.

Default is -1.

The camera's near plane. The valid range is greater than 0
and less than the current value of OrthographicCamera#far.

Note that, unlike for the PerspectiveCamera, 0 is a
valid value for an orthographic camera's near plane.

Default is 0.1.

The right plane of the camera's frustum.

Default is 1.

The top plane of the camera's frustum.

Default is 1.

Represents the frustum window specification. This property should not be edited
directly but via PerspectiveCamera#setViewOffset and PerspectiveCamera#clearViewOffset.

Default is null.

The zoom factor of the camera.

Default is 1.

Removes the view offset from the projection matrix.

Sets an offset in a larger frustum. This is useful for multi-window or
multi-monitor/multi-machine setups.

The full width of multiview setup.

The full height of multiview setup.

The horizontal offset of the subcamera.

The vertical offset of the subcamera.

The width of subcamera.

The height of subcamera.

Updates the camera's projection matrix. Must be called after any change of
camera properties.

src/cameras/OrthographicCamera.js

```javascript
const camera = new THREE.OrthographicCamera( width / - 2, width / 2, height / 2, height / - 2, 1, 1000 );
scene.add( camera );
```

- PerspectiveCamera#setViewOffset

