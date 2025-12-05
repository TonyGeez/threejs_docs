# PositionalAudio

EventDispatcher → Object3D → Audio →

Represents a positional audio object.

Constructs a positional audio.

The global audio listener.

The panner node represents the location, direction, and behavior of an audio
source in 3D space.

Returns the current distance model.

Returns the current max distance.

Returns the current reference distance.

Returns the current rolloff factor.

Sets the directional cone in which the audio can be listened.

An angle, in degrees, of a cone inside of which there will be no volume reduction.

An angle, in degrees, of a cone outside of which the volume will be reduced by a constant value, defined by the coneOuterGain parameter.

The amount of volume reduction outside the cone defined by the coneOuterAngle. When set to 0, no sound can be heard.

Defines which algorithm to use to reduce the volume of the audio source
as it moves away from the listener.

Read the spec
for more details.

The distance model to set.

Defines the maximum distance between the audio source and the listener,
after which the volume is not reduced any further.

This value is used only by the linear distance model.

The max distance.

Defines the reference distance for reducing volume as the audio source moves
further from the listener – i.e. the distance at which the volume reduction
starts taking effect.

The reference distance to set.

Defines how quickly the volume is reduced as the source moves away from the listener.

The rolloff factor.

src/audio/PositionalAudio.js

```javascript
// create an AudioListener and add it to the camera
const listener = new THREE.AudioListener();
camera.add( listener );
// create the PositionalAudio object (passing in the listener)
const sound = new THREE.PositionalAudio( listener );
// load a sound and set it as the PositionalAudio object's buffer
const audioLoader = new THREE.AudioLoader();
audioLoader.load( 'sounds/song.ogg', function( buffer ) {
	sound.setBuffer( buffer );
	sound.setRefDistance( 20 );
	sound.play();
});
// create an object for the sound to play from
const sphere = new THREE.SphereGeometry( 20, 32, 16 );
const material = new THREE.MeshPhongMaterial( { color: 0xff2200 } );
const mesh = new THREE.Mesh( sphere, material );
scene.add( mesh );
// finally add the sound to the mesh
mesh.add( sound );
```

