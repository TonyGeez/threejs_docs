# PerspectiveCamera

EventDispatcher → Object3D → Camera →

Camera that uses perspective projection.

This projection mode is designed to mimic the way the human eye sees. It
is the most common projection mode used for rendering a 3D scene.

Constructs a new perspective camera.

The vertical field of view.

Default is 50.

The aspect ratio.

Default is 1.

The camera's near plane.

Default is 0.1.

The camera's far plane.

Default is 2000.

The aspect ratio, usually the canvas width / canvas height.

Default is 1.

The camera's far plane. Must be greater than the
current value of PerspectiveCamera#near.

Default is 2000.

Film size used for the larger axis. Default is 35 (millimeters). This
parameter does not influence the projection matrix unless PerspectiveCamera#filmOffset
is set to a nonzero value.

Default is 35.

Horizontal off-center offset in the same unit as PerspectiveCamera#filmGauge.

Default is 0.

Object distance used for stereoscopy and depth-of-field effects. This
parameter does not influence the projection matrix unless a
StereoCamera is being used.

Default is 10.

The vertical field of view, from bottom to top of view,
in degrees.

Default is 50.

This flag can be used for type testing.

Default is true.

The camera's near plane. The valid range is greater than 0
and less than the current value of PerspectiveCamera#far.

Note that, unlike for the OrthographicCamera, 0 is not a
valid value for a perspective camera's near plane.

Default is 0.1.

Represents the frustum window specification. This property should not be edited
directly but via PerspectiveCamera#setViewOffset and PerspectiveCamera#clearViewOffset.

Default is null.

The zoom factor of the camera.

Default is 1.

Removes the view offset from the projection matrix.

Returns the current vertical field of view angle in degrees considering PerspectiveCamera#zoom.

Returns the height of the image on the film. If PerspectiveCamera#aspect is greater than or
equal to one (landscape format), the result equals PerspectiveCamera#filmGauge.

Returns the width of the image on the film. If PerspectiveCamera#aspect is greater than or
equal to one (landscape format), the result equals PerspectiveCamera#filmGauge.

Returns the focal length from the current PerspectiveCamera#fov and
PerspectiveCamera#filmGauge.

Computes the 2D bounds of the camera's viewable rectangle at a given distance along the viewing direction.
Sets minTarget and maxTarget to the coordinates of the lower-left and upper-right corners of the view rectangle.

The viewing distance.

The lower-left corner of the view rectangle is written into this vector.

The upper-right corner of the view rectangle is written into this vector.

Computes the width and height of the camera's viewable rectangle at a given distance along the viewing direction.

The viewing distance.

The target vector that is used to store result where x is width and y is height.

Sets the FOV by focal length in respect to the current PerspectiveCamera#filmGauge.

The default film gauge is 35, so that the focal length can be specified for
a 35mm (full frame) camera.

Values for focal length and film gauge must have the same unit.

Sets an offset in a larger frustum. This is useful for multi-window or
multi-monitor/multi-machine setups.

For example, if you have 3x2 monitors and each monitor is 1920x1080 and
the monitors are in grid like this

then for each monitor you would call it like this:

Note there is no reason monitors have to be the same size or in a grid.

The full width of multiview setup.

The full height of multiview setup.

The horizontal offset of the subcamera.

The vertical offset of the subcamera.

The width of subcamera.

The height of subcamera.

Updates the camera's projection matrix. Must be called after any change of
camera properties.

src/cameras/PerspectiveCamera.js

```javascript
const camera = new THREE.PerspectiveCamera( 45, width / height, 1, 1000 );
scene.add( camera );
```

```javascript
+---+---+---+
  | A | B | C |
  +---+---+---+
  | D | E | F |
  +---+---+---+
```

```javascript
const w = 1920;
const h = 1080;
const fullWidth = w * 3;
const fullHeight = h * 2;
// --A--
camera.setViewOffset( fullWidth, fullHeight, w * 0, h * 0, w, h );
// --B--
camera.setViewOffset( fullWidth, fullHeight, w * 1, h * 0, w, h );
// --C--
camera.setViewOffset( fullWidth, fullHeight, w * 2, h * 0, w, h );
// --D--
camera.setViewOffset( fullWidth, fullHeight, w * 0, h * 1, w, h );
// --E--
camera.setViewOffset( fullWidth, fullHeight, w * 1, h * 1, w, h );
// --F--
camera.setViewOffset( fullWidth, fullHeight, w * 2, h * 1, w, h );
```

