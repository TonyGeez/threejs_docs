# PhysicalLightingModel

LightingModel →

Represents the lighting model for a PBR material.

Constructs a new physical lighting model.

Whether clearcoat is supported or not.

Default is false.

Whether sheen is supported or not.

Default is false.

Whether iridescence is supported or not.

Default is false.

Whether anisotropy is supported or not.

Default is false.

Whether transmission is supported or not.

Default is false.

Whether dispersion is supported or not.

Default is false.

Whether anisotropy is supported or not.

Default is false.

Whether clearcoat is supported or not.

Default is false.

The clear coat radiance.

Default is null.

The clear coat specular direct.

Default is null.

The clear coat specular indirect.

Default is null.

Whether dispersion is supported or not.

Default is false.

Whether iridescence is supported or not.

Default is false.

The iridescence F0.

Default is null.

The iridescence Fresnel.

Default is null.

Whether sheen is supported or not.

Default is false.

The sheen specular direct.

Default is null.

The sheen specular indirect.

Default is null.

Whether transmission is supported or not.

Default is false.

Implements the ambient occlusion term.

The current node builder.

Implements the direct light.

The light data.

The current node builder.

This method is intended for implementing the direct light term for
rect area light nodes.

The input data.

The current node builder.

Used for final lighting accumulations depending on the requested features.

The current node builder.

Implements the indirect lighting.

The current node builder.

Implements the indirect diffuse term.

The current node builder.

Implements the indirect specular term.

The current node builder.

Depending on what features are requested, the method prepares certain node variables
which are later used for lighting computations.

The current node builder.

src/nodes/functions/PhysicalLightingModel.js

