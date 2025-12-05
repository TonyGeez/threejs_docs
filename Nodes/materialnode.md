# MaterialNode

EventDispatcher → Node →

This class should simplify the node access to material properties.
It internal uses reference nodes to make sure  changes to material
properties are automatically reflected to predefined TSL objects
like e.g. materialColor.

Constructs a new material node.

The scope defines what kind of material property is referred by the node.

The scope defines what material property is referred by the node.

Returns a cached reference node for the given property and type.

The name of the material property.

The uniform type of the property.

Returns a color-typed material reference node for the given property name.

The name of the material property.

Returns a float-typed material reference node for the given property name.

The name of the material property.

Returns a texture-typed material reference node for the given property name.

The name of the material property.

The node setup is done depending on the selected scope. Multiple material properties
might be grouped into a single node composition if they logically belong together.

The current node builder.

src/nodes/accessors/MaterialNode.js

