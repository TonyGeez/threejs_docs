# SpotLightNode

EventDispatcher → Node → LightingNode → AnalyticLightNode →

Module for representing spot lights as nodes.

Constructs a new spot light node.

The spot light source.

Default is null.

Uniform node representing the light color.

Uniform node representing the cone cosine.

Uniform node representing the cutoff distance.

Uniform node representing the decay exponent.

Uniform node representing the penumbra cosine.

Computes the spot attenuation for the given angle.

The node builder.

The angle to compute the spot attenuation for.

Overwritten to updated spot light specific uniforms.

A reference to the current node frame.

src/nodes/lighting/SpotLightNode.js

