# ShadowNode

EventDispatcher → Node → ShadowBaseNode →

Represents the default shadow implementation for lighting nodes.

Constructs a new shadow node.

The shadow casting light.

An optional light shadow.

Default is null.

This index can be used when overriding setupRenderTarget with a RenderTarget Array to specify the depth layer.

Default is true.

This flag can be used for type testing.

Default is true.

The light shadow which defines the properties light's
shadow.

Default is null.

A reference to the shadow map which is a render target.

Default is null.

Only relevant for VSM shadows. Node material which
is used to render the second VSM pass.

Default is null.

Only relevant for VSM shadows. Node material which
is used to render the first VSM pass.

Default is null.

Only relevant for VSM shadows. Render target for the
second VSM render pass.

Default is null.

Only relevant for VSM shadows. Render target for the
first VSM render pass.

Default is null.

Frees the internal resources of this shadow node.

Returns the shadow filtering function for the given shadow type.

The shadow type.

Renders the shadow. The logic of this function could be included
into ShadowNode#updateShadow however more specialized shadow
nodes might require a custom shadow map rendering. By having a
dedicated method, it's easier to overwrite the default behavior.

A reference to the current node frame.

The implementation performs the setup of the output node. An output is only
produces if shadow mapping is globally enabled in the renderer.

A reference to the current node builder.

Setups the shadow output node.

A reference to the current node builder.

Setups the shadow coordinates.

A reference to the current node builder.

A node representing the shadow position.

Setups the shadow filtering.

A reference to the current node builder.

A configuration object that defines the shadow filtering.

This function defines the filtering type of the shadow map e.g. PCF.

A reference to the shadow map's texture data.

Shadow coordinates which are used to sample from the shadow map.

The light shadow.

The implementation performs the update of the shadow map if necessary.

A reference to the current node frame.

Updates the shadow.

A reference to the current node frame.

For VSM additional render passes are required.

A reference to the current renderer.

src/nodes/lighting/ShadowNode.js

