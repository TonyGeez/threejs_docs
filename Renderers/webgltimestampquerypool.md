# WebGLTimestampQueryPool

TimestampQueryPool →

Manages a pool of WebGL timestamp queries for performance measurement.
Handles creation, execution, and resolution of timer queries using WebGL extensions.

Creates a new WebGL timestamp query pool.

The WebGL context.

The type identifier for this query pool.

Maximum number of queries this pool can hold.

Default is 2048.

Allocates a pair of queries for a given render context.

A unique identifier for the render context.

Begins a timestamp query for the specified render context.

A unique identifier for the render context.

Releases all resources held by this query pool.
This includes deleting all query objects and clearing internal state.

Ends the active timestamp query for the specified render context.

A unique identifier for the render context.

Asynchronously resolves all completed queries and returns the total duration.

Resolves a single query, checking for completion and disjoint operation.

The query object to resolve.

src/renderers/webgl-fallback/utils/WebGLTimestampQueryPool.js

