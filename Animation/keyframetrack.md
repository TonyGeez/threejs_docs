# KeyframeTrack

Represents s a timed sequence of keyframes, which are composed of lists of
times and related values, and which are used to animate a specific property
of an object.

Constructs a new keyframe track.

The keyframe track's name.

A list of keyframe times.

A list of keyframe values.

The interpolation type.

The default interpolation type of this keyframe track.

Default is InterpolateLinear.

The time buffer type of this keyframe track.

Default is Float32Array.constructor.

The value buffer type of this keyframe track.

Default is Float32Array.constructor.

The value type name.

Default is ''.

The track's name can refer to morph targets or bones or
possibly other values within an animated object. See PropertyBinding#parseTrackName
for the forms of strings that can be parsed for property binding.

The keyframe times.

The keyframe values.

Factory method for creating a new discrete interpolant.

The result buffer.

Factory method for creating a new linear interpolant.

The result buffer.

Factory method for creating a new smooth interpolant.

The result buffer.

Returns a new keyframe track with copied values from this instance.

Returns the current interpolation type.

Returns the value size.

Optimizes this keyframe track by removing equivalent sequential keys (which are
common in morph target sequences).

Scale all keyframe times by a factor (useful for frame - seconds conversions).

The time scale.

Defines the interpolation factor method for this keyframe track.

The interpolation type.

Moves all keyframes either forward or backward in time.

The offset to move the time values.

Removes keyframes before and after animation without changing any values within the defined time range.

Note: The method does not shift around keys to the start of the track time, because for interpolated
keys this will change their values

The start time.

The end time.

Performs minimal validation on the keyframe track. Returns true if the values
are valid.

Converts the keyframe track to JSON.

The keyframe track to serialize.

src/animation/KeyframeTrack.js

