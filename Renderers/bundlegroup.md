# BundleGroup

EventDispatcher → Object3D → Group →

A specialized group which enables applications access to the
Render Bundle API of WebGPU. The group with all its descendant nodes
are considered as one render bundle and processed as such by
the renderer.

This module is only fully supported by WebGPURenderer with a WebGPU backend.
With a WebGL backend, the group can technically be rendered but without
any performance improvements.

Constructs a new bundle group.

This flag can be used for type testing.

Default is true.

Set this property to true when the bundle group has changed.

Default is false.

Whether the bundle is static or not. When set to true, the structure
is assumed to be static and does not change. E.g. no new objects are
added to the group

If a change is required, an update can still be forced by setting the
needsUpdate flag to true.

Default is true.

This property is only relevant for detecting types
during serialization/deserialization. It should always
match the class name.

Default is 'BundleGroup'.

The bundle group's version.

Default is 0.

src/renderers/common/BundleGroup.js

