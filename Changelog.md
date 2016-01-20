# Atlas Changelog

## v1.1
* Separates the build system into a more modular design.
* Forces GLFW to not build tests or examples.
* Unifies all platforms with GLEW instead of separate GL headers for OSX.
* Supress OSX errors for Texture class by conditionally removing it from build.
* Adds scene switching with time freezing.
* Fixes display issues on retina displays where images are rendered on the bottom left of the screen.
* Creates OpenGL 3.2 context in all platforms.
* Adds a new function to clear all GL errors without logging them.
* Adds a new function to reset geometries after transforming them.
* Changes the interface for the mouseDown callbacks inside scenes. The application will now automatically forward the position of the mouse when it is clicked.

## Notes
### v1.1
* The created contexts do not have the forward compatibility bit set except in OSX. So for all other platforms, fixed function pipeline is still available.
