# TimestampQueryPool

Abstract base class of a timestamp query pool.

Creates a new timestamp query pool.

Maximum number of queries this pool can hold.

Default is 256.

How many queries allocated so far.

Default is 0.

Stores all timestamp frames.

Whether the pool has been disposed or not.

Default is false.

Default is 0.

Maximum number of queries this pool can hold.

Default is 256.

Default is false.

Tracks offsets for different contexts.

Stores the latest timestamp for each render context.

Whether to track timestamps or not.

Default is true.

Allocate queries for a specific uid.

A unique identifier for the render context.

The current frame identifier.

Dispose of the query pool.

Returns the timestamp for a given render context.

A unique identifier for the render context.

Returns all timestamp frames.

Returns whether a timestamp is available for a given render context.

A unique identifier for the render context.

Resolve all timestamps and return data (or process them).

src/renderers/common/TimestampQueryPool.js

