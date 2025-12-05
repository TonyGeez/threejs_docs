# Audio

EventDispatcher → Object3D →

Represents a non-positional ( global ) audio object.

This and related audio modules make use of the Web Audio API.

Constructs a new audio.

The global audio listener.

Whether to start playback automatically or not.

Default is false.

A reference to an audio buffer.

Defined via Audio#setBuffer.

Default is null.

The audio context.

Modify pitch, measured in cents. +/- 100 is a semitone.
+/- 1200 is an octave.

Defined via Audio#setDetune.

Default is 0.

Overrides the default duration of the audio.

Default is undefined.

Can be used to apply a variety of low-order filters to create
more complex sound effects e.g. via BiquadFilterNode.

The property is automatically set by Audio#setFilters.

The gain node used for volume control.

Indicates whether the audio playback can be controlled
with method like Audio#play or Audio#pause.

This flag will be automatically set when audio sources are
defined.

Default is true.

Indicates whether the audio is playing or not.

This flag will be automatically set when using Audio#play,
Audio#pause, Audio#stop.

Default is false.

The global audio listener.

Whether the audio should loop or not.

Defined via Audio#setLoop.

Default is false.

Defines where in the audio buffer the replay should
stop, in seconds.

Default is 0.

Defines where in the audio buffer the replay should
start, in seconds.

Default is 0.

An offset to the time within the audio buffer the playback
should begin, in seconds.

Default is 0.

The playback speed.

Defined via Audio#setPlaybackRate.

Default is 1.

Holds a reference to the current audio source.

The property is automatically by one of the set*() methods.

Default is null.

Defines the source type.

The property is automatically by one of the set*() methods.

Default is 'empty'.

Connects to the audio source. This is used internally on
initialisation and when setting / removing filters.

Disconnects to the audio source. This is used internally on
initialisation and when setting / removing filters.

Returns the detuning of oscillation in cents.

Returns the first filter in the list of filters.

Returns the current set filters.

Returns the loop flag.

Can only be used with compatible audio sources that allow playback control.

Returns the output audio node.

Returns the current playback rate.

Returns the volume.

Automatically called when playback finished.

Pauses the playback of the audio.

Can only be used with compatible audio sources that allow playback control.

Starts the playback of the audio.

Can only be used with compatible audio sources that allow playback control.

The delay, in seconds, at which the audio should start playing.

Default is 0.

Sets the given audio buffer as the source of this instance.

Audio#sourceType is set to buffer and Audio#hasPlaybackControl to true.

The audio buffer.

Defines the detuning of oscillation in cents.

The detuning of oscillation in cents.

Applies a single filter node to the audio.

The filter to set.

Sets an array of filters and connects them with the audio source.

A list of filters.

Sets the loop flag.

Can only be used with compatible audio sources that allow playback control.

Whether the audio should loop or not.

Sets the loop end value which defines where in the audio buffer the replay should
stop, in seconds.

The loop end value.

Sets the loop start value which defines where in the audio buffer the replay should
start, in seconds.

The loop start value.

Sets the given media element as the source of this instance.

Audio#sourceType is set to mediaNode and Audio#hasPlaybackControl to false.

The media element.

Sets the given media stream as the source of this instance.

Audio#sourceType is set to mediaStreamNode and Audio#hasPlaybackControl to false.

The media stream.

Sets the given audio node as the source of this instance.

Audio#sourceType is set to audioNode and Audio#hasPlaybackControl to false.

The audio node like an instance of OscillatorNode.

Sets the playback rate.

Can only be used with compatible audio sources that allow playback control.

The playback rate to set.

Sets the volume.

The volume to set.

Stops the playback of the audio.

Can only be used with compatible audio sources that allow playback control.

The delay, in seconds, at which the audio should stop playing.

Default is 0.

src/audio/Audio.js

```javascript
// create an AudioListener and add it to the camera
const listener = new THREE.AudioListener();
camera.add( listener );
// create a global audio source
const sound = new THREE.Audio( listener );
// load a sound and set it as the Audio object's buffer
const audioLoader = new THREE.AudioLoader();
audioLoader.load( 'sounds/ambient.ogg', function( buffer ) {
	sound.setBuffer( buffer );
	sound.setLoop( true );
	sound.setVolume( 0.5 );
	sound.play();
});
```

