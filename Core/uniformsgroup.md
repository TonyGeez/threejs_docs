# UniformsGroup

EventDispatcher →

A class for managing multiple uniforms in a single group. The renderer will process
such a definition as a single UBO.

Since this class can only be used in context of ShaderMaterial, it is only supported
in WebGLRenderer.

Constructs a new uniforms group.

A Float32 array buffer with the uniform values.

The byte length of the buffer with correct buffer alignment.

The ID of the 3D object.

This flag can be used for type testing.

Default is true.

This flag can be used for type testing.

Default is true.

The name of the uniforms group.

An array holding the uniforms.

An array of uniform objects.

The order of uniforms in this array must match the order of uniforms in the shader.

The buffer usage.

Default is StaticDrawUsage.

An array with the raw uniform values.

Returns a typed array that matches the given data type.

The data type.

Adds the given uniform to this uniforms group.

The uniform to add.

Adds a uniform to this group.

The uniform to add.

Returns a new uniforms group with copied values from this instance.

Copies the values of the given uniforms group to this instance.

The uniforms group to copy.

Frees the GPU-related resources allocated by this instance. Call this
method whenever this instance is no longer used in your app.

Removes the given uniform from this uniforms group.

The uniform to remove.

Removes a uniform from this group.

The uniform to remove.

Sets the name of this uniforms group.

The name to set.

Sets the usage of this uniforms group.

The usage to set.

Updates this group by updating each uniform object of
the internal uniform list. The uniform objects check if their
values has actually changed so this method only returns
true if there is a real value change.

Updates a given uniform by calling an update method matching
the uniforms type.

The uniform to update.

Updates a given Color uniform.

The Color uniform.

Updates a given Matrix3 uniform.

The Matrix3 uniform.

Updates a given Matrix4 uniform.

The Matrix4 uniform.

Updates a given Number uniform.

The Number uniform.

Updates a given Vector2 uniform.

The Vector2 uniform.

Updates a given Vector3 uniform.

The Vector3 uniform.

Updates a given Vector4 uniform.

The Vector4 uniform.

src/core/UniformsGroup.js

- Texture#event:dispose

