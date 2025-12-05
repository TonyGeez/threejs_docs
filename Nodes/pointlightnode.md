# PointLightNode

EventDispatcher → Node → LightingNode → AnalyticLightNode →

Module for representing point lights as nodes.

Constructs a new point light node.

The point light source.

Default is null.

Uniform node representing the cutoff distance.

Uniform node representing the decay exponent.

Overwritten to setup point light specific shadow.

Overwritten to updated point light specific uniforms.

A reference to the current node frame.

src/nodes/lighting/PointLightNode.js

