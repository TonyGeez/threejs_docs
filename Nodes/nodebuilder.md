# NodeBuilder

Base class for builders which generate a shader program based
on a 3D object and its node material definition.

Constructs a new node builder.

The 3D object.

The current renderer.

A reference to a node parser.

The active stack nodes.

This array holds the node attributes of this builder
created via AttributeNode.

Reference to the array of bind groups.

This dictionary holds the bindings for each shader stage.

This dictionary maintains the binding indices per bind group.

This array holds the node attributes of this builder
created via BufferAttributeNode.

The current build stage.

The builder's cache.

The camera the 3D object is rendered with.

Default is null.

A chain of nodes.
Used to check recursive calls in node-graph.

The current clipping context.

This dictionary holds the (native) node codes of this builder.
The codes are maintained in an array for each shader stage.

The generated compute shader.

The builder's context.

Reference to the current function node.

Default is null.

A reference the current node which is the
last node in the chain of nodes.

This dictionary holds the declarations for each shader stage.

A reference to the current environment node.

Default is null.

Current code flow.
All code generated in this stack will be stored in .flow.

Nodes code from .flowNodes.

Nodes used in the primary flow of code generation.

The current TSL function(Fn) call node.

Default is null.

A reference to the current fog node.

Default is null.

The generated fragment shader.

The geometry of the 3D object.

Since the NodeBuilder#cache might be temporarily
overwritten by other caches, this member retains the reference
to the builder's own cache.

Default is this.cache.

A dictionary that assigns each node to a unique hash.

A reference to the current lights node.

Default is null.

The material of the 3D object.

A list of all nodes the builder is processing
for this 3D object.

The 3D object.

A reference to a node material observer.

Default is null.

A reference to a node parser.

The current renderer.

The scene the 3D object belongs to.

Default is null.

A list of all sequential nodes.

The current shader stage.

The current stack.
This reflects the current process in the code block hierarchy,
it is useful to know if the current process is inside a conditional for example.

List of stack nodes.
The current stack hierarchy is stored in an array.

This dictionary holds the output structs of the builder.
The structs are maintained in an array for each shader stage.

Returns the current sub-build layer.

The current sub-build TSL function(Fn).

Default is null.

The sub-build layers.

Default is [].

A tab value. Used for shader string generation.

Default is '\t'.

This dictionary holds the types of the builder.

This dictionary holds the node uniforms of the builder.
The uniforms are maintained in an array for each shader stage.

A list of all nodes which Node#updateAfter method should be executed.

A list of all nodes which Node#updateBefore method should be executed.

A list of all nodes which Node#update method should be executed.

This dictionary holds the node variables of this builder.
The variables are maintained in an array for each shader stage.
This dictionary is also used to count the number of variables
according to their type (const, vars).

This array holds the node varyings of this builder.

The generated vertex shader.

Adds the given node to the internal node chain.
This is used to check recursive calls in node-graph.

The node to add.

Adds context data to the builder's current context.

The context to add.

Adds the Node to a target flow so that it can generate code in the 'generate' process.

The shader stage.

The node to add.

Adds a code to the current code flow.

Shader code.

Adds a code flow based on the code-block hierarchy.
This is used so that code-blocks like If,Else create their variables locally if the Node
is only used inside one of these conditionals in the current shader stage.

The node to add.

Node-based code-block. Usually 'ConditionalNode'.

Add tab in the code that will be generated so that other snippets respect the current tabulation.
Typically used in codes with If,Else.

Includes a node in the current function node.

The node to include.

Add a inline-code to the current flow.

The code to add.

Optional Node, can help the system understand if the Node is part of a code-block.

Default is null.

Add a inline-code to the current flow code-block.

The node to add.

The code to add.

Current ConditionalNode

Adds a node to this builder.

The node to add.

It is used to add Nodes that will be used as FRAME and RENDER events,
and need to follow a certain sequence in the calls to work correctly.
This function should be called after 'setup()' in the 'build()' process to ensure that the child nodes are processed first.

The node to add.

Adds a stack node to the internal stack.

Adds a sub-build layer to the node builder.

The sub-build layer to add.

Central build method which controls the build for the given object.

Controls the code build of the shader stages.

Builds the given shader node.

The shader node.

Returns the native shader operator name for a given generic name.
It is a similar type of method like NodeBuilder#getMethod.

The shader node to build the function node with.

Checks the update types of nodes

For a given type this method changes the component type to the
given value. E.g. vec4 should be changed to the new component type
uint which results in uvec4.

The new component type.

Factory method for creating an instance of CubeRenderTarget with the given
dimensions and options.

The size of the cube render target.

The options of the cube render target.

Factory method for creating an instance of RenderTarget with the given
dimensions and options.

The width of the render target.

The height of the render target.

The options of the render target.

Executes the node in a specific build stage.

This function can be used to arbitrarily execute the specified build stage
outside of the standard build process. For instance, if a node's type depends
on properties created by the 'setup' stage, then flowBuildStage(node, 'setup')
can be used to execute the setup build stage and access its generated nodes
before the standard build process begins.

The node to execute.

The build stage to execute the node in.

Expected output type. For example 'vec3'.

Default is null.

Generates a code flow based on a child Node.

The node to execute.

Expected output type. For example 'vec3'.

Default is null.

Executes the node flow based on a root node to generate the final shader code.

The node to execute.

Executes a flow of code in a different stage.

Some nodes like varying() have the ability to compute code in vertex-stage and
return the value in fragment-stage even if it is being executed in an input fragment.

The shader stage.

The node to execute.

Expected output type. For example 'vec3'.

Default is null.

The property name to assign the result.

Default is null.

Generates a code flow based on a TSL function: Fn().

A function code will be generated based on the input.

Runs the node flow through all the steps of creation, 'setup', 'analyze', 'generate'.

The node to execute.

Expected output type. For example 'vec3'.

Default is null.

Formats the given shader snippet from a given type into another one. E.g.
this method might be used to convert a simple float string "1.0" into a
vec3 representation: "vec3<f32>( 1.0 )".

The shader snippet.

The source type.

The target type.

Generates the array shader string for the given type and value.

The default values.

Default is null.

Generates the array declaration string.

Generates the shader string for the given type and value.

Default is null.

Generates the struct shader string.

The default values.

Default is null.

Generates a texture sample shader string for the given texture data.

The texture.

The texture property name.

Snippet defining the texture coordinates.

Generates a texture LOD shader string for the given texture data.

The texture.

The texture property name.

Snippet defining the texture coordinates.

Snippet defining the 0-based texture array index to sample.

Snippet defining the mip level.

Returns the active stack.

Returns a node attribute for the given name and type.

The attribute's name.

The attribute's type.

Returns the attribute definitions as a shader string for the given shader stage.

The shader stage.

Returns an array holding all node attributes of this node builder.

Returns the base stack.

Returns an array of node uniform groups for the given group name and shader stage.

The group name.

The shader stage.

Returns the bind groups of the current renderer.

Returns a list bindings of all shader stages separated by groups.

Returns an instance of NodeAttribute for the given buffer attribute node.

The buffer attribute node.

The node type.

Returns the current build stage.

Returns the builder's current cache.

Returns a cache for the given node.

Whether this node refers to a shared parent cache or not.

Default is true.

Returns the closest sub-build layer for the given data.

The data to get the closest sub-build layer from.

Returns an instance of NodeCode for the given code node.

The code node.

The node type.

The shader stage.

Default is this.shaderStage.

Returns the native code definitions as a shader string for the given shader stage.

The shader stage.

Returns the component type for a given type.

Returns the component type of a given texture.

The texture.

Returns the builder's current context.

The builder maintains (cached) data for each node during the building process. This method
can be used to get these data for a specific shader stage and cache.

The node to get the data for.

The shader stage.

Default is this.shaderStage.

An optional cache.

Default is null.

Returns the drawIndex input variable as a native shader string.
Only relevant for WebGL and its WEBGL_multi_draw extension.

Returns the element type for a given type.

Gets the current flow data based on a Node.

Node that the flow was started.

The shader stage.

Returns the fragCoord input variable as a native shader string.

Returns the frontFacing input variable as a native shader string.

Returns the native shader operator name for a given generic name.
It is a similar type of method like NodeBuilder#getMethod.

The operator name to resolve.

Returns the hash of this node builder.

Contextually returns either the vertex stage instance index builtin
or the linearized index of an compute invocation within a grid of workgroups.

Returns the integer type pendant for the given type.

Returns the native shader method name for a given generic name. E.g.
the method name textureDimensions matches the WGSL name but must be
resolved to textureSize in GLSL.

The method name to resolve.

Returns a node for the given hash, see NodeBuilder#setHashNode.

The hash of the node.

Returns the properties for the given node and shader stage.

Properties are typically used within a build stage to reference a node's
child node or nodes manually assigned to the properties in a separate build stage.
A typical usage pattern for defining nodes manually would be assigning dependency nodes
to the current node's properties in the setup stage and building those properties in the generate stage.

The node to get the properties for.

The shader stage.

Default is 'any'.

Returns a uniform representation which is later used for UBO generation and rendering.

The uniform node.

The requested type.

Returns the output struct name which is required by
OutputStructNode.

Returns an instance of StructType for the given output struct node.

The output struct node.

The output struct types.

Returns for the given node and shader stage the property name for the shader.

The shader stage.

Returns the current shader stage.

Gets a context used in shader construction that can be shared across different materials.
This is necessary since the renderer cache can reuse shaders generated in one material and use them in another.

Returns a signature with the engine's current revision.

Returns an instance of StructType for the given output struct node.

The output struct node.

The output struct types.

The name of the struct.

Default is null.

The shader stage.

Default is this.shaderStage.

Returns an instance of StructType for the given struct name and shader stage
or null if not found.

The name of the struct.

The shader stage.

Default is this.shaderStage.

Returns the output node of a sub-build layer.

The node to get the output from.

Returns the sub-build property name for the given property and node.

The property name.

Default is ''.

The node to get the sub-build from.

Default is null.

Returns the native snippet for a ternary operation. E.g. GLSL would output
a ternary op as cond ? x : y whereas WGSL would output it as select(y, x, cond)

The condition determining which expression gets resolved.

The expression to resolve to if the condition is true.

The expression to resolve to if the condition is false.

It might be necessary to convert certain data types to different ones
so this method can be used to hide the conversion.

Returns the type for a given typed array.

The typed array.

Returns the type for a given buffer attribute.

The buffer attribute.

Returns the data type for the given the length and component type.

The length.

The component type.

Default is 'float'.

Returns the length for the given data type.

The data type.

Returns an instance of NodeUniform for the given uniform node.

The uniform node.

The uniform type.

The shader stage.

Default is this.shaderStage.

The name of the uniform.

Default is null.

Returns the uniform definitions as a shader string for the given shader stage.

The shader stage.

Returns a single variable definition as a shader string for the given variable type and name.

The variable's type.

The variable's name.

The array length.

Default is null.

Returns an instance of NodeVar for the given variable node.

The variable node.

The variable's name.

Default is null.

The variable's type.

Default is node.getNodeType( this ).

The shader stage.

Default is this.shaderStage.

Whether the variable is read-only or not.

Default is false.

Returns the variable definitions as a shader string for the given shader stage.

The shader stage.

Returns an instance of NodeVarying for the given varying node.

The varying node.

The varying's name.

Default is null.

The varying's type.

Default is node.getNodeType( this ).

The interpolation type of the varying.

Default is null.

The interpolation sampling type of the varying.

Default is null.

Returns the varying definitions as a shader string for the given shader stage.

The shader stage.

Returns the vector type for a given matrix type.

The matrix type.

Returns the vector type for a given type.

Returns the vertexIndex input variable as a native shader string.

Whether the given attribute name is defined in the geometry or not.

The attribute name.

Whether the given node is included in the internal array of nodes or not.

The node to test.

Calling this method increases the usage count for the given node by one.

The node to increase the usage count for.

Whether the requested feature is available or not.

The requested feature.

Returns whether a Node or its flow is deterministic, useful for use in const.

The varying node.

Whether the given texture is filtered or not.

The texture to check.

Whether to flip texture data along its vertical axis or not. WebGL needs
this method evaluate to true, WebGPU to false.

Returns the type is an integer type.

Whether the given type is a matrix type or not.

The type to check.

Whether the material is opaque or not.

Whether the given type is a reference type or not.

The type to check.

Whether the given type is a vector type or not.

The type to check.

Checks if the given texture requires a manual conversion to the working color space.

The texture to check.

Registers a node declaration in the current shader stage.

The node to be registered.

Removes the active stack from the internal stack.

The stack node to remove.

Removes the given node from the internal node chain.

The node to remove.

Removes a tab.

Removes the last stack node from the internal stack.

Removes the last sub-build layer from the node builder.

Adds an active stack to the internal stack.

The stack node to add.

Sets the current build stage.

The build stage to set.

Sets builder's cache.

The cache to set.

Sets builder's context.

The context to set.

The builder maintains each node in a hash-based dictionary.
This method sets the given node (value) with the given hash (key) into this dictionary.

The node to add.

The hash of the node.

Sets the current shader stage.

The shader stage to set.

Sorts the bind groups and updates NodeBuilder#bindingsIndexes.

src/nodes/core/NodeBuilder.js

