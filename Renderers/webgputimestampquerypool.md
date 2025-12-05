# WebGPUTimestampQueryPool

TimestampQueryPool →

Manages a pool of WebGPU timestamp queries for performance measurement.
Extends the base TimestampQueryPool to provide WebGPU-specific implementation.

Creates a new WebGPU timestamp query pool.

The WebGPU device to create queries on.

The type identifier for this query pool.

Maximum number of queries this pool can hold.

Default is 2048.

Allocates a pair of queries for a given render context.

A unique identifier for the render context.

Dispose of the query pool.

Asynchronously resolves all pending queries and returns the total duration.
If there's already a pending resolve operation, returns that promise instead.

src/renderers/webgpu/utils/WebGPUTimestampQueryPool.js

