# LoopNode

EventDispatcher → Node →

This module offers a variety of ways to implement loops in TSL. In it's basic form it's:

However, it is also possible to define a start and end ranges, data types and loop conditions:

Nested loops can be defined in a compacted form:

Loops that should run backwards can be defined like so:

It is possible to execute with boolean values, similar to the while syntax.

The module also provides Break() and Continue() TSL expression for loop control.

Constructs a new loop node.

Depending on the loop type, array holds different parameterization values for the loop.

Returns properties about this node.

The current node builder.

Returns a loop variable name based on an index. The pattern is
0 = i, 1= j, 2= k and so on.

src/nodes/utils/LoopNode.js

```javascript
Loop( { start: int( 0 ), end: int( 10 ), type: 'int', condition: '<' }, ( { i } ) => {
} );
```

```javascript
Loop( 10, 5, ( { i, j } ) => {
} );
```

```javascript
Loop( { start: 10 }, () => {} );
```

```javascript
const value = float( 0 ).toVar();
Loop( value.lessThan( 10 ), () => {
	value.addAssign( 1 );
} );
```

```javascript
Loop( count, ( { i } ) => {
} );
```

