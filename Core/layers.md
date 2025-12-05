# Layers

A layers object assigns an 3D object to 1 or more of 32
layers numbered 0 to 31 - internally the layers are stored as a
bit mask], and by default all 3D objects are a member of layer 0.

This can be used to control visibility - an object must share a layer with
a camera to be visible when that camera's view is
rendered.

All classes that inherit from Object3D have an layers property which
is an instance of this class.

Constructs a new layers instance, with membership
initially set to layer 0.

A bit mask storing which of the 32 layers this layers object is currently
a member of.

Removes membership of the given layer.

The layer to enable.

Removes the membership from all layers.

Adds membership of the given layer.

The layer to enable.

Adds membership to all layers.

Returns true if the given layer is enabled.

The layer to test.

Sets membership to the given layer, and remove membership all other layers.

The layer to set.

Returns true if this and the given layers object have at least one
layer in common.

The layers to test.

Toggles the membership of the given layer.

The layer to toggle.

src/core/Layers.js

