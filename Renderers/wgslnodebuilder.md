# WGSLNodeBuilder

NodeBuilder →

A node builder targeting WGSL.

This module generates WGSL shader code from node materials and also
generates the respective bindings and vertex buffer definitions. These
data are later used by the renderer to create render and compute pipelines
for render objects.

Constructs a new WGSL node builder renderer.

The 3D object.

The renderer.

A dictionary that holds for each shader stage a Map of builtins.

A dictionary that holds for each shader stage a Set of directives.

A map for managing scope arrays. Only relevant for when using
WorkgroupInfoNode in context of compute shaders.

A dictionary that holds for each shader stage ('vertex', 'fragment', 'compute')
another dictionary which manages UBOs per group ('render','frame','object').

Controls the code build of the shader stages.

Builds the given shader node.

The shader node.

Enables the 'clip_distances' directive.

Enables the given directive for the given shader stage.

The directive name.

The shader stage to enable the directive for.

Default is this.shaderStage.

Enables the 'dual_source_blending' directive.

Enables hardware clipping.

The clipping plane count.

Enables the 'f16' directive.

Enables the 'subgroups' directive.

Enables the 'subgroups-f16' directive.

Generates the array declaration string.

Generates the WGSL snippet for a manual filtered texture.

The texture.

The name of the texture uniform in the shader.

A WGSL snippet that represents texture coordinates used for sampling.

A WGSL snippet that represents the offset that will be applied to the unnormalized texture coordinate before sampling the texture.

A WGSL snippet that represents the mip level, with level 0 containing a full size version of the texture.

Default is '0u'.

Generates the WGSL snippet for sampling/loading the given texture.

The texture.

The name of the texture uniform in the shader.

A WGSL snippet that represents texture coordinates used for sampling.

A WGSL snippet that represents 0-based texture array index to sample.

A WGSL snippet that represents the offset that will be applied to the unnormalized texture coordinate before sampling the texture.

The shader stage this code snippet is generated for.

Default is this.shaderStage.

Generates the WGSL snippet when sampling textures with a bias to the mip level.

The texture.

The name of the texture uniform in the shader.

A WGSL snippet that represents texture coordinates used for sampling.

A WGSL snippet that represents the bias to apply to the mip level before sampling.

A WGSL snippet that represents 0-based texture array index to sample.

A WGSL snippet that represents the offset that will be applied to the unnormalized texture coordinate before sampling the texture.

The shader stage this code snippet is generated for.

Default is this.shaderStage.

Generates the WGSL snippet for sampling a depth texture and comparing the sampled depth values
against a reference value.

The texture.

The name of the texture uniform in the shader.

A WGSL snippet that represents texture coordinates used for sampling.

A WGSL snippet that represents the reference value.

A WGSL snippet that represents 0-based texture array index to sample.

A WGSL snippet that represents the offset that will be applied to the unnormalized texture coordinate before sampling the texture.

The shader stage this code snippet is generated for.

Default is this.shaderStage.

Generates a WGSL variable that holds the texture dimension of the given texture.
It also returns information about the number of layers (elements) of an arrayed
texture as well as the cube face count of cube textures.

The texture to generate the function for.

The name of the video texture uniform in the shader.

A WGSL snippet that represents the mip level, with level 0 containing a full size version of the texture.

Generates the WGSL snippet for sampling/loading the given texture using explicit gradients.

The texture.

The name of the texture uniform in the shader.

A WGSL snippet that represents texture coordinates used for sampling.

An array holding both gradient WGSL snippets.

A WGSL snippet that represents 0-based texture array index to sample.

A WGSL snippet that represents the offset that will be applied to the unnormalized texture coordinate before sampling the texture.

The shader stage this code snippet is generated for.

Default is this.shaderStage.

Generates the WGSL snippet when sampling textures with explicit mip level.

The texture.

The name of the texture uniform in the shader.

A WGSL snippet that represents texture coordinates used for sampling.

A WGSL snippet that represents the mip level, with level 0 containing a full size version of the texture.

A WGSL snippet that represents 0-based texture array index to sample.

A WGSL snippet that represents the offset that will be applied to the unnormalized texture coordinate before sampling the texture.

The shader stage this code snippet is generated for.

Default is this.shaderStage.

Generates the WGSL snippet that reads a single texel from a texture without sampling or filtering.

The texture.

The name of the texture uniform in the shader.

A WGSL snippet that represents texture coordinates used for sampling.

A WGSL snippet that represents the mip level, with level 0 containing a full size version of the texture.

A WGSL snippet that represents 0-based texture array index to sample.

A WGSL snippet that represents the offset that will be applied to the unnormalized texture coordinate before sampling the texture.

Generates the WGSL snippet for a texture lookup with explicit level-of-detail.
Since it's a lookup, no sampling or filtering is applied.

The texture.

The name of the texture uniform in the shader.

A WGSL snippet that represents texture coordinates used for sampling.

A WGSL snippet that represents 0-based texture array index to sample.

A WGSL snippet that represents the offset that will be applied to the unnormalized texture coordinate before sampling the texture.

A WGSL snippet that represents the mip level, with level 0 containing a full size version of the texture.

Default is '0u'.

Generates the WGSL snippet that writes a single texel to a texture.

The texture.

The name of the texture uniform in the shader.

A WGSL snippet that represents texture coordinates used for sampling.

A WGSL snippet that represents 0-based texture array index to sample.

A WGSL snippet that represent the new texel value.

Generates a wrap function used in context of textures.

The texture to generate the function for.

Returns the shader attributes of the given shader stage as a WGSL string.

The shader stage.

Returns the bitcast method name for a given input and outputType.

The output type to bitcast to.

This method should be used whenever builtins are required in nodes.
The internal builtins data structure will make sure builtins are
defined in the WGSL source.

The builtin name.

The property name.

The node data type.

The shader stage this code snippet is generated for.

Default is this.shaderStage.

Returns the builtins of the given shader stage as a WGSL string.

The shader stage.

Returns the clip distances builtin.

Returns the directives of the given shader stage as a WGSL string.

The shader stage.

Overwritten as a NOP since this method is intended for the WebGL 2 backend.

Returns the frag coord builtin.

Returns the frag depth builtin.

Returns the front facing builtin.

Returns the native shader operator name for a given generic name.

The operator name to resolve.

Contextually returns either the vertex stage instance index builtin
or the linearized index of an compute invocation within a grid of workgroups.

Returns a builtin representing the index of a compute invocation within the scope of a workgroup load.

Returns a builtin representing the index of a compute invocation within the scope of a subgroup.

Returns the native shader method name for a given generic name.

The method name to resolve.

An optional output.

Default is null.

Returns the node access for the given node and shader stage.

The storage node.

The shader stage.

Returns the output struct name.

Returns a WGSL snippet that represents the property name of the given node.

The shader stage this code snippet is generated for.

Default is this.shaderStage.

This method should be used when a new scoped buffer is used in context of
compute shaders. It adds the array to the internal data structure which is
later used to generate the respective WGSL.

The array name.

The buffer type.

The buffer count.

Returns the scoped arrays of the given shader stage as a WGSL string.

The shader stage.

Returns A WGSL snippet representing the storage access.

The storage node.

The shader stage.

Returns the members of the given struct type node as a WGSL string.

The struct type node.

Returns the structs of the given shader stage as a WGSL string.

The shader stage.

Returns a builtin representing the index of a compute invocation's subgroup within its workgroup.

Returns a builtin representing the size of a subgroup within the current shader.

Returns the native snippet for a ternary operation.

The condition determining which expression gets resolved.

The expression to resolve to if the condition is true.

The expression to resolve to if the condition is false.

Returns the WGSL type of the given node data type.

The node data type.

This method is one of the more important ones since it's responsible
for generating a matching binding instance for the given uniform node.

These bindings are later used in the renderer to create bind groups
and layouts.

The uniform node.

The node data type.

The shader stage.

An optional uniform name.

Default is null.

Returns the uniforms of the given shader stage as a WGSL string.

The shader stage.

Returns a WGSL string representing a variable.

The variable's type.

The variable's name.

The array length.

Default is null.

Returns the variables of the given shader stage as a WGSL string.

The shader stage.

Returns the varyings of the given shader stage as a WGSL string.

The shader stage.

Returns the vertex index builtin.

Returns true if the given builtin is defined in the given shader stage.

The builtin name.

The shader stage this code snippet is generated for.

Default is this.shaderStage.

Whether the requested feature is available or not.

The requested feature.

Whether to flip texture data along its vertical axis or not.

Returns true if the sampled values of the given texture should be compared against a reference value.

The texture.

Returns true if the given texture is unfilterable.

The texture.

src/renderers/webgpu/nodes/WGSLNodeBuilder.js

