# AnalyticLightNode

EventDispatcher → Node → LightingNode →

Base class for analytic light nodes.

Constructs a new analytic light node.

The light source.

Default is null.

This property is used to retain a reference to the original value of AnalyticLightNode#colorNode.
The final color node is represented by a different node when using shadows.

Default is null.

The light's color value.

The light's color node. Points to colorNode of the light source, if set. Otherwise
it creates a uniform node based on AnalyticLightNode#color.

This flag can be used for type testing.

Default is true.

The light source.

Default is null.

Represents the light's shadow color.

Default is null.

Represents the light's shadow.

Default is null.

Overwritten since analytic light nodes are updated
once per frame.

Default is 'frame'.

Returns a node representing a direction vector which points from the current
position in view space to the light's position in view space.

The builder object used for setting up the light.

Unlike most other nodes, lighting nodes do not return a output node in Node#setup.
The main purpose of lighting nodes is to configure the current LightingModel and/or
invocate the respective interface methods.

The current node builder.

Sets up the direct lighting for the analytic light node.

The builder object used for setting up the light.

Sets up the direct rect area lighting for the analytic light node.

The builder object used for setting up the light.

Setups the shadow for this light. This method is only executed if the light
cast shadows and the current build object receives shadows. It incorporates
shadows into the lighting computation.

The current node builder.

Setups the shadow node for this light. The method exists so concrete light classes
can setup different types of shadow nodes.

The update method is used to update light uniforms per frame.
Potentially overwritten in concrete light nodes to update light
specific uniforms.

A reference to the current node frame.

src/nodes/lighting/AnalyticLightNode.js

