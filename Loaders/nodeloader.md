# NodeLoader

A loader for loading node objects in the three.js JSON Object/Scene format.

Constructs a new node loader.

A reference to a loading manager.

Represents a dictionary of node types.

Represents a dictionary of textures.

Creates a node object from the given type.

The node type.

Loads the node definitions from the given URL.

The path/URL of the file to be loaded.

Will be called when load completes.

Will be called while load progresses.

Will be called when errors are thrown during the loading process.

Parses the node from the given JSON.

The JSON definition

The node type.

The node UUID.

The node dependencies.

The meta data.

Parse the node dependencies for the loaded node.

The JSON definition

Defines the dictionary of node types.

The node library defined as <classname,class>.

Defines the dictionary of textures.

The texture library defines as <uuid,texture>.

src/loaders/nodes/NodeLoader.js

