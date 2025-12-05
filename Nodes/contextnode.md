# ContextNode

EventDispatcher → Node →

This node can be used as a context management component for another node.
NodeBuilder performs its node building process in a specific context and
this node allows the modify the context. A typical use case is to overwrite getUV() e.g.:

Constructs a new context node.

The node whose context should be modified.

The modified context data.

Default is {}.

This flag can be used for type testing.

Default is true.

The node whose context should be modified.

The modified context data.

Default is {}.

This method is overwritten to ensure it returns the member type of ContextNode#node.

The current node builder.

The member name.

This method is overwritten to ensure it returns the type of ContextNode#node.

The current node builder.

This method is overwritten to ensure it returns the reference to ContextNode#node.

src/nodes/core/ContextNode.js

```javascript
node.context( { getUV: () => customCoord } );
```

