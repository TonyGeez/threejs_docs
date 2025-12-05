# SpriteMaterial

EventDispatcher → Material →

A material for rendering instances of Sprite.

Constructs a new sprite material.

An object with one or more properties
defining the material's appearance. Any property of the material
(including any property from inherited materials) can be passed
in here. Color values can be passed any type of value accepted
by Color#set.

The alpha map is a grayscale texture that controls the opacity across the
surface (black: fully transparent; white: fully opaque).

Only the color of the texture is used, ignoring the alpha channel if one
exists. For RGB and RGBA textures, the renderer will use the green channel
when sampling this texture due to the extra bit of precision provided for
green in DXT-compressed and uncompressed RGB 565 formats. Luminance-only and
luminance/alpha textures will also still work as expected.

Default is null.

Color of the material.

Default is (1,1,1).

Whether the material is affected by fog or not.

Default is true.

This flag can be used for type testing.

Default is true.

The color map. May optionally include an alpha channel, typically combined
with Material#transparent or Material#alphaTest. The texture map
color is modulated by the diffuse color.

Default is null.

The rotation of the sprite in radians.

Default is 0.

Specifies whether size of the sprite is attenuated by the camera depth (perspective camera only).

Default is true.

Overwritten since sprite materials are transparent
by default.

Default is true.

src/materials/SpriteMaterial.js

```javascript
const map = new THREE.TextureLoader().load( 'textures/sprite.png' );
const material = new THREE.SpriteMaterial( { map: map, color: 0xffffff } );
const sprite = new THREE.Sprite( material );
sprite.scale.set(200, 200, 1)
scene.add( sprite );
```

