# ArrayCamera

EventDispatcher → Object3D → Camera → PerspectiveCamera →

This type of camera can be used in order to efficiently render a scene with a
predefined set of cameras. This is an important performance aspect for
rendering VR scenes.

An instance of ArrayCamera always has an array of sub cameras. It's mandatory
to define for each sub camera the viewport property which determines the
part of the viewport that is rendered with this camera.

Constructs a new array camera.

An array of perspective sub cameras.

Default is [].

An array of perspective sub cameras.

This flag can be used for type testing.

Default is true.

Whether this camera is used with multiview rendering or not.

Default is false.

src/cameras/ArrayCamera.js

