# FunctionNode

EventDispatcher → Node → CodeNode →

This class represents a native shader function. It can be used to implement
certain aspects of a node material with native shader code. There are two predefined
TSL functions for easier usage.

A basic example with one include looks like so:

Constructs a new function node.

The native code.

Default is ''.

An array of includes.

Default is [].

The used language.

Default is ''.

Returns the inputs of this function node.

The current node builder.

Returns the type of a member of this function node.

The current node builder.

The name of the member.

Returns the node function for this function node.

The current node builder.

Returns the type of this function node.

The current node builder.

src/nodes/code/FunctionNode.js

```javascript
const desaturateWGSLFn = wgslFn( `
	fn desaturate( color:vec3<f32> ) -> vec3<f32> {
		let lum = vec3<f32>( 0.299, 0.587, 0.114 );
		return vec3<f32>( dot( lum, color ) );
	}`
);
const someWGSLFn = wgslFn( `
	fn someFn( color:vec3<f32> ) -> vec3<f32> {
		return desaturate( color );
	}
`, [ desaturateWGSLFn ] );
material.colorNode = someWGSLFn( { color: texture( map ) } );
```

- wgslFn: Creates a WGSL function node.
- glslFn: Creates a GLSL function node.

