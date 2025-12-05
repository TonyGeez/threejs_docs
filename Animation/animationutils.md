# AnimationUtils

A class with various methods to assist with animations.

Converts an array to a specific type

The array to convert.

The constructor of a type array.

Used for parsing AOS keyframe formats.

A list of JSON keyframes.

This array will be filled with keyframe times by this method.

This array will be filled with keyframe values by this method.

The name of the property to use.

Returns an array by which times and values can be sorted.

The keyframe time values.

Returns true if the given object is a typed array.

The object to check.

Converts the keyframes of the given animation clip to an additive format.

The clip to make additive.

The reference frame.

Default is 0.

The reference clip.

Default is targetClip.

Default is 30.

Sorts the given array by the previously computed order via getKeyframeOrder().

The values to sort.

The stride.

The sort order.

Creates a new clip, containing only the segment of the original clip between the given frames.

The values to sort.

The name of the clip.

The start frame.

The end frame.

Default is 30.

src/animation/AnimationUtils.js

