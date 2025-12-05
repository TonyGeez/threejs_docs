# XRManager

EventDispatcher →

The XR manager is built on top of the WebXR Device API to
manage XR sessions with WebGPURenderer.

XR is currently only supported with a WebGL 2 backend.

Constructs a new XR manager.

The renderer.

Enables multiview if the device supports it.

Default is false.

Whether the XR session uses layers.

Default is false.

Whether the XR camera should automatically be updated or not.

Default is true.

This flag globally enables XR rendering.

Default is false.

Whether the XR device is currently presenting or not.

Default is false.

This method can be used in XR applications to create a cylindrical layer that presents a separate
rendered scene.

The radius of the cylinder in world units.

The central angle of the cylinder in radians.

The aspect ratio.

The position/translation of the layer plane in world units.

The orientation of the layer plane expressed as a quaternion.

The width of the layer's render target in pixels.

The height of the layer's render target in pixels.

A callback function that renders the layer. Similar to code in
the default animation loop, this method can be used to update/transform 3D object in the layer's scene.

Allows to configure the layer's render target.

Default is {}.

This method can be used in XR applications to create a quadratic layer that presents a separate
rendered scene.

The width of the layer plane in world units.

The height of the layer plane in world units.

The position/translation of the layer plane in world units.

The orientation of the layer plane expressed as a quaternion.

The width of the layer's render target in pixels.

The height of the layer's render target in pixels.

A callback function that renders the layer. Similar to code in
the default animation loop, this method can be used to update/transform 3D object in the layer's scene.

Allows to configure the layer's render target.

Default is {}.

Returns the current XR binding.

Creates a new binding if needed and the browser is
capable of doing so.

Returns the XR camera.

Returns an instance of THREE.Group that represents the transformation
of a XR controller in target ray space. The requested controller is defined
by the given index.

The index of the XR controller.

Returns an instance of THREE.Group that represents the transformation
of a XR controller in grip space. The requested controller is defined
by the given index.

The index of the XR controller.

Returns the environment blend mode from the current XR session.

Returns the foveation value.

Returns the current XR frame.

Returns the framebuffer scale factor.

Returns an instance of THREE.Group that represents the transformation
of a XR controller in hand space. The requested controller is defined
by the given index.

The index of the XR controller.

Returns the XR reference space.

Returns the reference space type.

Returns the current XR session.

Renders the XR layers that have been previously added to the scene.

This method is usually called in your animation loop before rendering
the actual scene via renderer.render( scene, camera );.

Sets the foveation value.

A number in the range [0,1] where 0 means no foveation (full resolution)
and 1 means maximum foveation (the edges render at lower resolution).

Sets the framebuffer scale factor.

This method can not be used during a XR session.

The framebuffer scale factor.

Sets a custom XR reference space.

The XR reference space.

Sets the reference space type.

This method can not be used during a XR session.

The reference space type.

After a XR session has been requested usually with one of the *Button modules, it
is injected into the renderer with this method. This method triggers the start of
the actual XR rendering.

The XR session to set.

This method is called by the renderer per frame and updates the XR camera
and it sub cameras based on the given camera. The given camera is the "user"
camera created on application level and used for non-XR rendering.

The camera.

Returns true if the engine renders to a multiview target.

src/renderers/common/XRManager.js

