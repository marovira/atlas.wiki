# Atlas Changelog

## v1.3
### Features
* Adds wrappers for OpenGL VAOs and VBOs.
* Adds an FPS counter for animation driven scenes.


## Fixes
* Scene switching now works correctly.
* Primitives use the new VAO and VBO classes.

## v1.2
### Features
* Introduces the primitives module. This offers a set of polygonal primitives that are generated for faster OpenGL development.
* Adds new header for math module that allows conversions between cylindrical, spherical, and cartesian coordinates.

### Fixes
* Fixes an intermittent crash in Windows caused by the Log function.
* Removes error messages from Shader. It now returns true/false if shader compilation/linking succeeds/fails. 

## v1.1.1
### Fixes
* Fixes missing GLEW header for OSX.
* Fixes checks for clang compiler in build system.

## v1.1
### Features
* Unifies all platforms with GLEW instead of separate GL headers for OSX.
* Adds scene switching with time freezing.
* Creates OpenGL 3.2 context in all platforms.
* Adds a new function to clear all GL errors without logging them.
* Adds a new function to reset geometries after transforming them.
* Changes the interface for the mouseDown callbacks inside scenes. The application will now automatically forward the position of the mouse when it is clicked.
* Separates the build system into a more modular design.

### Fixes
* Forces GLFW to not build tests or examples.
* Supress OSX errors for Texture class by conditionally removing it from build.
* Fixes display issues on retina displays where images are rendered on the bottom left of the screen.


## Notes
### v1.1
* The created contexts do not have the forward compatibility bit set except in OSX. So for all other platforms, fixed function pipeline is still available.
