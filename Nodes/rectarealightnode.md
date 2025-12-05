# RectAreaLightNode

EventDispatcher → Node → LightingNode → AnalyticLightNode →

Module for representing rect area lights as nodes.

Constructs a new rect area light node.

The rect area light source.

Default is null.

Uniform node representing the half height of the are light.

Uniform node representing the half width of the are light.

The updateType is set to NodeUpdateType.RENDER since the light
relies on viewMatrix which might vary per render call.

Default is 'render'.

Overwritten to updated rect area light specific uniforms.

A reference to the current node frame.

Used to configure the internal BRDF approximation texture data.

The BRDF approximation texture data.

src/nodes/lighting/RectAreaLightNode.js

