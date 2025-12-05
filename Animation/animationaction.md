# AnimationAction

An instance of AnimationAction schedules the playback of an animation which is
stored in AnimationClip.

Constructs a new animation action.

The mixer that is controlled by this action.

The animation clip that holds the actual keyframes.

The root object on which this action is performed.

Default is null.

The blend mode.

Defines how the animation is blended/combined when two or more animations
are simultaneously played.

If set to true the animation will automatically be paused on its last frame.

If set to false, AnimationAction#enabled will automatically be switched
to false when the last loop of the action has finished, so that this action has
no further impact.

Note: This member has no impact if the action is interrupted (it
has only an effect if its last loop has really finished).

Default is false.

If set to false, the action is disabled so it has no impact.

When the action is re-enabled, the animation continues from its current
time (setting enabled to false doesn't reset the action).

Default is true.

The loop mode, set via AnimationAction#setLoop.

Default is LoopRepeat.

If set to true, the playback of the action is paused.

Default is false.

The number of repetitions of the performed clip over the course of this action.
Can be set via AnimationAction#setLoop.

Setting this number has no effect if AnimationAction#loop is set to
THREE:LoopOnce.

Default is Infinity.

The local time of this action (in seconds, starting with 0).

The value gets clamped or wrapped to [0,clip.duration] (according to the
loop state).

Default is Infinity.

Scaling factor for the AnimationAction#time. A value of 0 causes the
animation to pause. Negative values cause the animation to play backwards.

Default is 1.

The degree of influence of this action (in the interval [0, 1]). Values
between 0 (no impact) and 1 (full impact) can be used to blend between
several actions.

Default is 1.

Enables smooth interpolation without separate clips for start, loop and end.

Default is true.

Enables smooth interpolation without separate clips for start, loop and end.

Default is true.

Causes this action to fade in and the given action to fade out,
within the passed time interval.

The animation action to fade out.

The duration of the fade.

Whether warping should be used or not.

Default is false.

Causes this action to fade out and the given action to fade in,
within the passed time interval.

The animation action to fade in.

The duration of the fade.

Whether warping should be used or not.

Default is false.

Fades the animation in by increasing its weight gradually from 0 to 1,
within the passed time interval.

The duration of the fade.

Fades the animation out by decreasing its weight gradually from 1 to 0,
within the passed time interval.

The duration of the fade.

Returns the animation clip of this animation action.

Returns the effective time scale of this action.

Returns the effective weight of this action.

Returns the animation mixer of this animation action.

Returns the root object of this animation action.

Decelerates this animation's speed to 0 within the passed time interval.

The duration.

Returns true if the animation is running.

Returns true when AnimationAction#play has been called.

Starts the playback of the animation.

Resets the playback of the animation.

Sets the duration for a single loop of this action.

The duration to set.

Sets the effective time scale of this action.

An action has no effect and thus an effective time scale of zero when the
action is paused.

The time scale to set.

Sets the effective weight of this action.

An action has no effect and thus an effective weight of zero when the
action is disabled.

The weight to set.

Configures the loop settings for this action.

The loop mode.

The number of repetitions.

Defines the time when the animation should start.

The start time in seconds.

Stops the playback of the animation.

Stops any fading which is applied to this action.

Stops any scheduled warping which is applied to this action.

Synchronizes this action with the passed other action.

The action to sync with.

Changes the playback speed, within the passed time interval, by modifying
AnimationAction#timeScale gradually from startTimeScale to
endTimeScale.

The start time scale.

The end time scale.

The duration.

src/animation/AnimationAction.js

