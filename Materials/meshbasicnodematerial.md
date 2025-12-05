# MeshBasicNodeMaterial

EventDispatcher → Material → NodeMaterial →

Node material version of MeshBasicMaterial.

Constructs a new mesh basic node material.

The configuration parameter.

This flag can be used for type testing.

Default is true.

Although the basic material is by definition unlit, we set
this property to true since we use a lighting model to compute
the outgoing light of the fragment shader.

Default is true.

Overwritten since this type of material uses BasicEnvironmentNode
to implement the default environment mapping.

The current node builder.

This method must be overwritten since light maps are evaluated
with a special scaling factor for basic materials.

The current node builder.

Setups the lighting model.

Basic materials are not affected by normal and bump maps so we
return by default normalViewGeometry.

The material overwrites this method because lights is set to true but
we still want to return the diffuse color as the outgoing light.

src/materials/nodes/MeshBasicNodeMaterial.js

