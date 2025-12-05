# LightingModel

Abstract class for implementing lighting models. The module defines
multiple methods that concrete lighting models can implement. These
methods are executed at different points during the light evaluation
process.

This method is intended for implementing the ambient occlusion term.
Unlike other methods, this method must be called manually by the lighting
model in its indirect term.

The current node builder.

This method is intended for implementing the direct light term and
executed during the build process of directional, point and spot light nodes.

The light data.

The current node builder.

This method is intended for implementing the direct light term for
rect area light nodes.

The light data.

The current node builder.

This method is intended for executing final tasks like final updates
to the outgoing light.

The current node builder.

This method is intended for implementing the indirect light term.

The current node builder.

This method is intended for setting up lighting model and context data
which are later used in the evaluation process.

The current node builder.

src/nodes/core/LightingModel.js

