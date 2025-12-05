# PropertyMixer

Buffered scene graph property that allows weighted accumulation; used internally.

Constructs a new property mixer.

The property binding.

The keyframe track type name.

The keyframe track value size.

The property binding.

Default is 0.

Default is 0.

Default is 0.

Default is 0.

The keyframe track value size.

Accumulates data in the incoming region into accu<i>.

The accumulation index.

The weight.

Accumulates data in the incoming region into add.

The weight.

Applies the state of accu<i> to the binding when accus differ.

The accumulation index.

Applies the state previously taken via PropertyMixer#saveOriginalState to the binding.

Remembers the state of the bound property and copy it to both accus.

src/animation/PropertyMixer.js

