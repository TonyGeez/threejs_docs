# MeshLambertNodeMaterial

EventDispatcher → Material → NodeMaterial →

Node material version of MeshLambertMaterial.

Constructs a new mesh lambert node material.

The configuration parameter.

This flag can be used for type testing.

Default is true.

Set to true because lambert materials react on lights.

Default is true.

Overwritten since this type of material uses BasicEnvironmentNode
to implement the default environment mapping.

The current node builder.

Setups the lighting model.

src/materials/nodes/MeshLambertNodeMaterial.js

