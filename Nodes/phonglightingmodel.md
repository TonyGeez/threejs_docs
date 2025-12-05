# PhongLightingModel

LightingModel → BasicLightingModel →

Represents the lighting model for a phong material. Used in MeshPhongNodeMaterial.

Constructs a new phong lighting model.

Whether specular is supported or not.

Default is true.

Whether specular is supported or not. Set this to false if you are
looking for a Lambert-like material meaning a material for non-shiny
surfaces, without specular highlights.

Default is true.

Implements the direct lighting. The specular portion is optional an can be controlled
with the PhongLightingModel#specular flag.

The light data.

Implements the indirect lighting.

The current node builder.

src/nodes/functions/PhongLightingModel.js

