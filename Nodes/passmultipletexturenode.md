# PassMultipleTextureNode

EventDispatcher → Node → InputNode → UniformNode → TextureNode → PassTextureNode →

An extension of PassTextureNode which allows to manage more than one
internal texture. Relevant for the getPreviousTexture() related API.

Constructs a new pass texture node.

The pass node.

The output texture name.

Whether previous frame data should be used or not.

Default is false.

Whether previous frame data should be used or not.

The output texture name.

Updates the texture reference of this node.

src/nodes/display/PassNode.js

