# PropertyBinding

This holds a reference to a real property in the scene graph; used internally.

Constructs a new property binding.

The root node.

The parsed path.

The object owns the animated property.

An object holding information about the path.

The object path to the animated property.

The root node.

Creates a getter / setter pair for the property tracked by this binding.

Unbinds the property.

Factory method for creating a property binding from the given parameters.

The root node.

The parsed path.

Searches for a node in the hierarchy of the given root object by the given
node name.

The root object.

The name of the node.

Parses the given track name (an object path to an animated property) and
returns an object with information about the path. Matches strings in the following forms:

The track name to parse.

Replaces spaces with underscores and removes unsupported characters from
node names, to ensure compatibility with parseTrackName().

Node name to be sanitized.

src/animation/PropertyBinding.js

- nodeName.property
- nodeName.property[accessor]
- nodeName.material.property[accessor]
- uuid.property[accessor]
- uuid.objectName[objectIndex].propertyName[propertyIndex]
- parentName/nodeName.property
- parentName/parentName/nodeName.property[index]
- .bone[Armature.DEF_cog].position
- scene:helium_balloon_model:helium_balloon_model.position

