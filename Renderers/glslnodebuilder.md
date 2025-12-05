# GLSLNodeBuilder

NodeBuilder →

A node builder targeting GLSL.

This module generates GLSL shader code from node materials and also
generates the respective bindings and vertex buffer definitions. These
data are later used by the renderer to create render and compute pipelines
for render objects.

Constructs a new GLSL node builder renderer.

The 3D object.

The renderer.

A dictionary that holds for each shader stage an Array of used builtins.

A dictionary that holds for each shader stage a Map of used extensions.

An array that holds objects defining the varying and attribute data in
context of Transform Feedback.

A dictionary holds for each shader stage ('vertex', 'fragment', 'compute')
another dictionary which manages UBOs per group ('render','frame','object').

Controls the code build of the shader stages.

Builds the given shader node.

The shader node.

Enables the given extension.

The extension name.

The extension behavior.

The shader stage.

Default is this.shaderStage.

Enables hardware clipping.

The clipping plane count.

Enables multiview.

Setups the Pixel Buffer Object (PBO) for the given storage
buffer node.

The storage array element node.

Generates the GLSL snippet for sampling/loading the given texture.

The texture.

The name of the texture uniform in the shader.

A GLSL snippet that represents texture coordinates used for sampling.

A GLSL snippet that represents the 0-based texture array index to sample.

A GLSL snippet that represents the offset that will be applied to the unnormalized texture coordinate before sampling the texture.

Generates the GLSL snippet when sampling textures with a bias to the mip level.

The texture.

The name of the texture uniform in the shader.

A GLSL snippet that represents texture coordinates used for sampling.

A GLSL snippet that represents the bias to apply to the mip level before sampling.

A GLSL snippet that represents the offset that will be applied to the unnormalized texture coordinate before sampling the texture.

Generates the GLSL snippet for sampling a depth texture and comparing the sampled depth values
against a reference value.

The texture.

The name of the texture uniform in the shader.

A GLSL snippet that represents texture coordinates used for sampling.

A GLSL snippet that represents the reference value.

A GLSL snippet that represents 0-based texture array index to sample.

A GLSL snippet that represents the offset that will be applied to the unnormalized texture coordinate before sampling the texture.

The shader stage this code snippet is generated for.

Default is this.shaderStage.

Generates the GLSL snippet for sampling/loading the given texture using explicit gradients.

The texture.

The name of the texture uniform in the shader.

A GLSL snippet that represents texture coordinates used for sampling.

An array holding both gradient GLSL snippets.

A GLSL snippet that represents the offset that will be applied to the unnormalized texture coordinate before sampling the texture.

Generates the GLSL snippet when sampling textures with explicit mip level.

The texture.

The name of the texture uniform in the shader.

A GLSL snippet that represents texture coordinates used for sampling.

A GLSL snippet that represents the mip level, with level 0 containing a full size version of the texture.

A GLSL snippet that represents the offset that will be applied to the unnormalized texture coordinate before sampling the texture.

Generates the GLSL snippet that reads a single texel from a texture without sampling or filtering.

The texture.

The name of the texture uniform in the shader.

A GLSL snippet that represents texture coordinates used for sampling.

A GLSL snippet that represents the mip level, with level 0 containing a full size version of the texture.

A GLSL snippet that represents the 0-based texture array index to sample.

A GLSL snippet that represents the offset that will be applied to the unnormalized texture coordinate before sampling the texture.

Returns the shader attributes of the given shader stage as a GLSL string.

The shader stage.

Returns the bitcast method name for a given input and outputType.

The output type to bitcast to.

The input type of the.

Returns the clip distances builtin.

Returns the draw index builtin.

Returns the enabled extensions of the given shader stage as a GLSL string.

The shader stage.

Returns the frag coord builtin.

Returns the frag depth builtin.

Returns the front facing builtin.

Contextually returns either the vertex stage instance index builtin
or the linearized index of an compute invocation within a grid of workgroups.

Returns a builtin representing the index of an invocation within its workgroup.

Returns a builtin representing the index of an invocation within its subgroup.

Returns the native shader method name for a given generic name.

The method name to resolve.

Returns the output struct name. Not relevant for GLSL.

Returns a GLSL snippet that represents the property name of the given node.

The shader stage this code snippet is generated for.

Default is this.shaderStage.

Returns the members of the given struct type node as a GLSL string.

The struct type node.

Returns the structs of the given shader stage as a GLSL string.

The shader stage.

Returns a builtin representing the index of the current invocation's subgroup within its workgroup.

Returns a builtin representing the size of a subgroup within the current shader.

Returns the native snippet for a ternary operation.

The condition determining which expression gets resolved.

The expression to resolve to if the condition is true.

The expression to resolve to if the condition is false.

Returns the transforms of the given shader stage as a GLSL string.

The shader stage.

Returns the type for a given buffer attribute.

The buffer attribute.

This method is one of the more important ones since it's responsible
for generating a matching binding instance for the given uniform node.

These bindings are later used in the renderer to create bind groups
and layouts.

The uniform node.

The node data type.

The shader stage.

An optional uniform name.

Default is null.

Returns the uniforms of the given shader stage as a GLSL string.

The shader stage.

Returns the variables of the given shader stage as a GLSL string.

The shader stage.

Returns the varyings of the given shader stage as a GLSL string.

The shader stage.

Returns the vertex index builtin.

Whether the requested feature is available or not.

The requested feature.

Whether to flip texture data along its vertical axis or not.

Checks if the given texture requires a manual conversion to the working color space.

The texture to check.

Registers a transform in context of Transform Feedback.

The varying name.

The attribute node.

Setups the Pixel Buffer Object (PBO) for the given storage
buffer node.

The storage buffer node.

src/renderers/webgl-fallback/nodes/GLSLNodeBuilder.js

