# SpriteSheetUVNode

EventDispatcher → Node →

Can be used to compute texture coordinates for animated sprite sheets.

Constructs a new sprite sheet uv node.

The node that defines the number of sprites in the x and y direction (e.g 6x6).

The uv node.

Default is uv().

The node that defines the current frame/sprite.

Default is float().

The node that defines the number of sprites in the x and y direction (e.g 6x6).

The node that defines the current frame/sprite.

The uv node.

src/nodes/utils/SpriteSheetUVNode.js

```javascript
const uvNode = spritesheetUV( vec2( 6, 6 ), uv(), time.mul( animationSpeed ) );
material.colorNode = texture( spriteSheet, uvNode );
```

