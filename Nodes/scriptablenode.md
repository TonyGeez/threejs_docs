# ScriptableNode

EventDispatcher → Node →

This type of node allows to implement nodes with custom scripts. The script
section is represented as an instance of CodeNode written with JavaScript.
The script itself must adhere to a specific structure.

Constructs a new scriptable node.

The code node.

Default is null.

The parameters definition.

Default is {}.

The code node.

Default is null.

This flag can be used for type testing.

Default is true.

The parameters definition.

Default is {}.

The source code of the scriptable node.

Calls a function from the script.

The function name.

A list of parameters.

Asynchronously calls a function from the script.

The function name.

A list of parameters.

Deletes all parameters from the script.

Deletes a parameter from the script.

The parameter to remove.

Frees all internal resources.

Returns default output of the script.

Returns default node output of the script.

Returns an input from the layout with the given id/name.

The id/name of the input.

Returns the layout of the script.

Gets the value of a local script variable.

The variable name.

Returns a function created from the node's script.

Overwritten since the node types is inferred from the script's output.

The current node builder

Returns an object representation of the script.

Returns a script output for the given name.

The name of the output.

Returns an output from the layout with the given id/name.

The id/name of the output.

Returns a parameter for the given name

The name of the parameter.

Returns the value of this node which is the value of
the default output.

Event listener for the refresh event.

Refreshes the script node.

An optional output.

Default is null.

Sets the reference of a local script variable.

The variable name.

The reference to set.

Defines a script output for the given name and value.

The name of the output.

The node value.

Sets a value for the given parameter name.

The parameter name.

The parameter value.

src/nodes/code/ScriptableNode.js

```javascript
ScriptableNodeResources.set( 'TSL', TSL );
const scriptableNode = scriptable( js( `
	layout = {
		outputType: 'node',
		elements: [
			{ name: 'source', inputType: 'node' },
		]
	};
	const { mul, oscSine } = TSL;
	function main() {
		const source = parameters.get( 'source' ) || float();
		return mul( source, oscSine() ) );
	}
` ) );
scriptableNode.setParameter( 'source', color( 1, 0, 0 ) );
const material = new THREE.MeshBasicNodeMaterial();
material.colorNode = scriptableNode;
```

- main(): Executed once by default and every time node.needsUpdate is set.
- layout: The layout object defines the script's interface (inputs and outputs).

