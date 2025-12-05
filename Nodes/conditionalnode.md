# ConditionalNode

EventDispatcher → Node →

Represents a logical if/else statement. Can be used as an alternative
to the If()/Else() syntax.

The corresponding TSL select() looks like so:

The select() method is called in a chaining fashion on a condition. The parameter nodes of select()
determine the outcome of the entire statement.

Constructs a new conditional node.

The node that defines the condition.

The node that is evaluate when the condition ends up true.

The node that is evaluate when the condition ends up false.

Default is null.

The node that defines the condition.

The node that is evaluate when the condition ends up false.

Default is null.

The node that is evaluate when the condition ends up true.

This method is overwritten since the node type is inferred from the if/else
nodes.

The current node builder.

src/nodes/math/ConditionalNode.js

```javascript
velocity = position.greaterThanEqual( limit ).select( velocity.negate(), velocity );
```

