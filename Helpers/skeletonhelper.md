# SkeletonHelper

EventDispatcher → Object3D → Line → LineSegments →

A helper object to assist with visualizing a Skeleton.

Constructs a new skeleton helper.

Usually an instance of SkinnedMesh. However, any 3D object
can be used if it represents a hierarchy of bones (see Bone).

The list of bones that the helper visualizes.

This flag can be used for type testing.

Default is true.

The object being visualized.

Frees the GPU-related resources allocated by this instance. Call this
method whenever this instance is no longer used in your app.

Defines the colors of the helper.

The first line color for each bone.

The second line color for each bone.

src/helpers/SkeletonHelper.js

```javascript
const helper = new THREE.SkeletonHelper( skinnedMesh );
scene.add( helper );
```

