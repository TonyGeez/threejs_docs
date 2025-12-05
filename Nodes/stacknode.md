# StackNode

EventDispatcher → Node →

Stack is a helper for Nodes that need to produce stack-based code instead of continuous flow.
They are usually needed in cases like If, Else.

Constructs a new stack node.

The parent stack node.

Default is null.

This flag can be used for type testing.

Default is true.

List of nodes.

The output node.

Default is null.

The parent stack node.

Default is null.

Represents a case statement in TSL. The TSL version accepts an arbitrary numbers of values.
The last parameter must be the callback method that should be executed in the true case.

The values of the Case() statement as well as the callback method.

Represents the default code block of a Switch/Case statement.

TSL code which is executed in the else case.

Represent an else statement in TSL.

TSL code which is executed in the else case.

Represent an elseif statement in TSL.

Represents the condition.

TSL code which is executed if the condition evaluates to true.

Represent an if statement in TSL.

Represents the condition.

TSL code which is executed if the condition evaluates to true.

Represents a switch statement in TSL.

Represents the expression.

TSL code which is executed if the condition evaluates to true.

Adds a node to this stack.

The node to add.

src/nodes/core/StackNode.js

