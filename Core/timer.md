# Timer

This class is an alternative to Clock with a different API design and behavior.
The goal is to avoid the conceptual flaws that became apparent in Clock over time.

Constructs a new timer.

Connect the timer to the given document.Calling this method is not mandatory to
use the timer but enables the usage of the Page Visibility API to avoid large time
delta values.

The document.

Disconnects the timer from the DOM and also disables the usage of the Page Visibility API.

Can be used to free all internal resources. Usually called when
the timer instance isn't required anymore.

Returns the time delta in seconds.

Returns the elapsed time in seconds.

Returns the timescale.

Resets the time computation for the current simulation step.

Sets the given timescale which scale the time delta computation
in update().

The timescale to set.

Updates the internal state of the timer. This method should be called
once per simulation step and before you perform queries against the timer
(e.g. via getDelta()).

The current time in milliseconds. Can be obtained
from the requestAnimationFrame callback argument. If not provided, the current
time will be determined with performance.now.

src/core/Timer.js

```javascript
const timer = new Timer();
timer.connect( document ); // use Page Visibility API
```

- Timer has an update() method that updates its internal state. That makes it possible to
call getDelta() and getElapsed() multiple times per simulation step without getting different values.
- The class can make use of the Page Visibility API to avoid large time delta values when the app
is inactive (e.g. tab switched or browser hidden).

