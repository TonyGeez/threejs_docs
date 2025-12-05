# CubeTexture

EventDispatcher → Texture →

Creates a cube texture made up of six images.

Constructs a new cube texture.

An array holding a image for each side of a cube.

Default is [].

The texture mapping.

Default is CubeReflectionMapping.

The wrapS value.

Default is ClampToEdgeWrapping.

The wrapT value.

Default is ClampToEdgeWrapping.

The mag filter value.

Default is LinearFilter.

The min filter value.

Default is LinearMipmapLinearFilter.

The texture format.

Default is RGBAFormat.

The texture type.

Default is UnsignedByteType.

The anisotropy value.

Default is Texture.DEFAULT_ANISOTROPY.

The color space value.

Default is NoColorSpace.

If set to true, the texture is flipped along the vertical axis when
uploaded to the GPU.

Overwritten and set to false by default.

Default is false.

Alias for CubeTexture#image.

This flag can be used for type testing.

Default is true.

src/textures/CubeTexture.js

```javascript
const loader = new THREE.CubeTextureLoader();
loader.setPath( 'textures/cube/pisa/' );
const textureCube = loader.load( [
	'px.png', 'nx.png', 'py.png', 'ny.png', 'pz.png', 'nz.png'
] );
const material = new THREE.MeshBasicMaterial( { color: 0xffffff, envMap: textureCube } );
```

