# Node

EventDispatcher →

Base class for all nodes.

Constructs a new node.

The node type.

Default is null.

Whether this node is global or not. This property is relevant for the internal
node caching system. All nodes which should be declared just once should
set this flag to true (a typical example is AttributeNode).

Default is false.

This flag can be used for type testing.

Default is true.

The name of the node.

Default is ''.

Set this property to true when the node should be regenerated.

Default is false.

The node type. This represents the result type of the node (e.g. float or vec3).

Default is null.

Create a list of parents for this node during the build process.

Default is false.

The type of the class. The value is usually the constructor name.

The update type of the node's Node#updateAfter method. Possible values are listed in NodeUpdateType.

Default is 'none'.

The update type of the node's Node#updateBefore method. Possible values are listed in NodeUpdateType.

Default is 'none'.

The update type of the node's Node#update method. Possible values are listed in NodeUpdateType.

Default is 'none'.

The UUID of the node.

The version of the node. The version automatically is increased when Node#needsUpdate is set to true.

Default is 0.

Represents the analyze stage which is the second step of the build process, see Node#build method.
This stage analyzes the node hierarchy and ensures descendent nodes are built.

The current node builder.

The target output node.

Default is null.

This method performs the build of a node. The behavior and return value depend on the current build stage:

The current node builder.

Can be used to define the output type.

Default is null.

Generate a custom cache key for this node.

Deserializes the node from the given JSON.

The JSON object.

Calling this method dispatches the dispose event. This event can be used
to register event listeners for clean up tasks.

Represents the generate stage which is the third step of the build process, see Node#build method.
This state builds the output node and returns the resulting shader string.

The current node builder.

Can be used to define the output type.

Returns the number of elements in the node array.

The current node builder.

Returns the cache key for this node.

When set to true, a recomputation of the cache key is forced.

Default is false.

A set of nodes to ignore during the computation of the cache key.

Default is null.

Generator function that can be used to iterate over the child nodes.

Certain types are composed of multiple elements. For example a vec3
is composed of three float values. This method returns the type of
these elements.

The current node builder.

Returns the hash of the node which is used to identify the node. By default it's
the Node#uuid however derived node classes might have to overwrite this method
depending on their implementation.

The current node builder.

Returns the node member type for the given name.

The current node builder.

The name of the member.

Returns the node's type.

The current node builder.

Returns the references to this node which is by default this.

Returns the child nodes as a JSON object.

This method is used during the build process of a node and ensures
equal nodes are not built multiple times but just once. For example if
attribute( 'uv' ) is used multiple times by the user, the build
process makes sure to process just the first node.

The current node builder.

Returns the update type of Node#updateAfter.

Returns the update type of Node#updateBefore.

Returns the update type of Node#update.

By default this method returns the value of the Node#global flag. This method
can be overwritten in derived classes if an analytical way is required to determine the
global cache referring to the current shader-stage.

The current node builder.

Convenient method for defining Node#update. Similar to Node#onUpdate, but
this method automatically sets the update type to FRAME.

The update method.

Convenient method for defining Node#update. Similar to Node#onUpdate, but
this method automatically sets the update type to OBJECT.

The update method.

Convenient method for defining Node#updateReference.

The update method.

Convenient method for defining Node#update. Similar to Node#onUpdate, but
this method automatically sets the update type to RENDER.

The update method.

Convenient method for defining Node#update.

The update method.

The update type.

Serializes the node to JSON.

The output JSON object.

Represents the setup stage which is the first step of the build process, see Node#build method.
This method is often overwritten in derived modules to prepare the node which is used as a node's output/result.
If an output node is prepared, then it must be returned in the return statement of the derived module's setup function.

The current node builder.

Serializes the node into the three.js JSON Object/Scene format.

An optional JSON object that already holds serialized data from other scene objects.

Can be used to traverse through the node's hierarchy.

A callback that is executed per node.

The method can be implemented to update the node's internal state when it is used to render an object.
The Node#updateType property defines how often the update is executed.

A reference to the current node frame.

The method can be implemented to update the node's internal state after it was used to render an object.
The Node#updateAfterType property defines how often the update is executed.

A reference to the current node frame.

The method can be implemented to update the node's internal state before it is used to render an object.
The Node#updateBeforeType property defines how often the update is executed.

A reference to the current node frame.

Nodes might refer to other objects like materials. This method allows to dynamically update the reference
to such objects based on a given state (e.g. the current node frame or builder).

This method can be invocated in different contexts so state can refer to any object type.

src/nodes/core/Node.js

- setup: Prepares the node and its children for the build process. This process can also create new nodes. Returns the node itself or a variant.
- analyze: Analyzes the node hierarchy for optimizations in the code generation stage. Returns null.
- generate: Generates the shader code for the node. Returns the generated shader string.

