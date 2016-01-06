### Android Drawables
Pros
* very basic (probably the easiest to learn)
* good option for static graphics and predefined animation
* could be useful for non-games type apps

Cons
* difficult to do more complex animation

### Android Canvas
Pros
* fairly simple, more flexible than using Android Drawables only
* closer to how "typical" games a developed (draw itself in a game loop)

Cons
* have to be responsible for drawing itself (like most games do anyway.. so no biggie)

### libgdx (a Java games development framework)
Pros
* high-level graphics API with possibly some useful goodness
* single API to target Android as well as iOS, Windows, Linux, Mac, Javascript etc..
* OpenGL ES bindings

Cons
* Slight overkill for a simple 2D board-game
* If render using OpenGL ES binding, those elements would not have UI element ID (makes automated difficult/impossible).

### OpenGL ES (graphics library for rendering vector graphics)
Pros
* high performance, low-level api that is close to hardware

Cons
* Steep learning curve, even steeper when using it with NDK (C++)
* Overkill for a simple 2D board-game
* Elements rendered using OpenGL will not have a UI element ID, which means it may not be possible to test it automagically using Appium (and possibly other UI testing framework - TBC).
