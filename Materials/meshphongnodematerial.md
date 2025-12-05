# MeshPhongNodeMaterial

EventDispatcher → Material → NodeMaterial →

Node material version of MeshPhongMaterial.

Constructs a new mesh lambert node material.

The configuration parameter.

This flag can be used for type testing.

Default is true.

Set to true because phong materials react on lights.

Default is true.

The shininess of phong materials is by default inferred from the shininess
property. This node property allows to overwrite the default
and define the shininess with a node instead.

If you don't want to overwrite the shininess but modify the existing
value instead, use materialShininess.

Default is null.

The specular color of phong materials is by default inferred from the
specular property. This node property allows to overwrite the default
and define the specular color with a node instead.

If you don't want to overwrite the specular color but modify the existing
value instead, use materialSpecular.

Default is null.

Overwritten since this type of material uses BasicEnvironmentNode
to implement the default environment mapping.

The current node builder.

Setups the lighting model.

Setups the phong specific node variables.

The current node builder.

src/materials/nodes/MeshPhongNodeMaterial.js

