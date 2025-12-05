# WebXRManager

EventDispatcher →

This class represents an abstraction of the WebXR Device API and is
internally used by WebGLRenderer. WebXRManager also provides a public
interface that allows users to enable/disable XR and perform XR related
tasks like for instance retrieving controllers.

Whether the manager's XR camera should be automatically updated or not.

Default is true.

This flag notifies the renderer to be ready for XR rendering. Set it to true
if you are going to use XR in your app.

Default is false.

Whether XR presentation is active or not.

Default is false.

Returns the current base layer.

This is an XRProjectionLayer when the targeted XR device supports the
WebXR Layers API, or an XRWebGLLayer otherwise.

Returns the current XR binding.

Creates a new binding if needed and the browser is
capable of doing so.

Returns an instance of ArrayCamera which represents the XR camera
of the active XR session. For each view it holds a separate camera object.

The camera's fov is currently not used and does not reflect the fov of
the XR camera. If you need the fov on app level, you have to compute in
manually from the XR camera's projection matrices.

Retrieves an opaque texture from the view-aligned XRCamera.
Only available during the current animation loop.

The camera to query.

Returns a group representing the target ray space of the XR controller.
Use this space for visualizing 3D objects that support the user in pointing
tasks like UI interaction.

The index of the controller.

Returns a group representing the grip space of the XR controller.
Use this space for visualizing 3D objects that support the user in pointing
tasks like UI interaction.

Note: If you want to show something in the user's hand AND offer a
pointing ray at the same time, you'll want to attached the handheld object
to the group returned by getControllerGrip() and the ray to the
group returned by getController(). The idea is to have two
different groups in two different coordinate spaces for the same WebXR
controller.

The index of the controller.

Returns the depth sensing mesh.

See WebXRDepthSensing#getMesh.

Returns the current depth texture computed via depth sensing.

See WebXRDepthSensing#getDepthTexture.

Returns the environment blend mode from the current XR session.

Returns the amount of foveation used by the XR compositor for the projection layer.

Returns the current XR frame.

Returns a group representing the hand space of the XR controller.
Use this space for visualizing 3D objects that support the user in pointing
tasks like UI interaction.

The index of the controller.

Returns the XR reference space.

Returns the current XR session.

Returns true if depth sensing is supported.

Sets the foveation value.

A number in the range [0,1] where 0 means no foveation (full resolution)
and 1 means maximum foveation (the edges render at lower resolution).

Sets the framebuffer scale factor.

This method can not be used during a XR session.

The framebuffer scale factor.

Sets a custom XR reference space.

The XR reference space.

Sets the reference space type. Can be used to configure a spatial relationship with the user's physical
environment. Depending on how the user moves in 3D space, setting an appropriate reference space can
improve tracking. Default is local-floor. Valid values can be found here
https://developer.mozilla.org/en-US/docs/Web/API/XRReferenceSpace#reference_space_types.

This method can not be used during a XR session.

The reference space type.

After a XR session has been requested usually with one of the *Button modules, it
is injected into the renderer with this method. This method triggers the start of
the actual XR rendering.

The XR session to set.

Updates the state of the XR camera. Use this method on app level if you
set cameraAutoUpdate to false. The method requires the non-XR
camera of the scene as a parameter. The passed in camera's transformation
is automatically adjusted to the position of the XR camera when calling
this method.

The camera.

src/renderers/webxr/WebXRManager.js

