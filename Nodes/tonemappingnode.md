# ToneMappingNode

EventDispatcher → Node → TempNode →

This node represents a tone mapping operation.

Constructs a new tone mapping node.

The tone mapping type.

The tone mapping exposure.

The color node to process.

Default is null.

Represents the color to process.

Default is null.

The tone mapping exposure.

Default is null.

Overwrites the default customCacheKey() implementation by including the tone
mapping type into the cache key.

Gets the tone mapping type.

Sets the tone mapping type.

The tone mapping type.

src/nodes/display/ToneMappingNode.js

