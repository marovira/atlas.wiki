# Atlas Changelog

## v2.0
### Features
* Introduces STBImage as a way of loading textures and a wrapper for texture objects.
* Extends buffers to support uniform blocks.
* Adds the ability to create debug contexts (both on command and automatically for debug builds).
* Removes GLEW and replaces it with gl3w.
* Adds a new feature to the application interface: users can now pass in a list of settings for the created window.
* Updates to the latest version of all external libraries.
* Trims down the compiler definitions for Atlas.
* Removes unnecessary primitives module.
* Cleans up all headers and forward declarations.
* Removes all namespace macros, and changes buffer macros to ``constexpr`` functions.
* Implements shader include and hot reloading.
* Adds ImGUI as an external library for immediate GUI support.


### Fixes
* Fixes the linking log for shaders.
* Removes compiler warnings for STB.
* Fixes linking flags for Unix systems.
* Fixes ambiguous call to ``std::abs``.
* Atlas can now be built as "Edit and Continue" in MSVC.
* Enhances Camera interface.

## v1.4
### Features
* Adds variadic log macros. This allows syntax similar to ``printf``.
* Exposes primitives data, so that vertex, normal, and index data can be modified as required.
* Adds TinyObjLoader as a dependecy to load obj files. Also adds a wrapper class to handle this.
* Adds scroll callback for scenes.
* Users can now specify the OpenGL context that will be used for their application at startup.
* Adds a set of exceptions all linked to the logging system within Atlas.
* Adds the ability to add/delete shaders on command, and also allows users to reload shaders as required. Also, error handling is now improved.
* Fixes undefined ``va_start/_end()`` in Linux.

### Fixes
* Removes obsolete GLI header.
* Removes circular include in Buffer.
* ``compileShaders()`` now returns true on success.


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
