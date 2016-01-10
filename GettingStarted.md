# Getting Started with Atlas
This provides a simple tutorial on how to start a new project using Atlas. See [here]() for integrating it to an existing project.

## Dependencies
As stated in the main page of the repository, Atlas has the following two dependencies:

1. CMake (you can download it [here](https://cmake.org/download/)),
2. GLEW for Windows and Linux (see [here](http://glew.sourceforge.net/)).

Doxygen (available [here](http://www.stack.nl/~dimitri/doxygen/download.html)) is required to build the documentation, but it is not necessary to run Atlas.

## Simple Example: Two Triangles
For this tutorial, we will show how to create an application that renders two blue triangles to the screen using OpenGL. The final image should loke like this:

![](https://github.com/marovira/atlas/wiki/images/simple-gl.png)

### Getting Atlas
The first step is to get a copy of the framework. This can be accomplished by either cloning the repository or downloading a zip. We will clone Atlas to the desktop.
>Note for Windows users: you can follow along using the MinGW command line provided when you install Git.

Before we clone, let us set up our project directory.
Open a terminal and enter the following:

~~~{.sh}
cd ~/Desktop
mkdir tutorial01
cd tutorial01
mkdir lib
~~~

Now, lets clone Atlas:

~~~{.sh}
git clone https://github.com/marovira/atlas.git
~~~

Once it finishes downloading we need to create our master CMake file. In the `tutorial01` directory, create a new file and call it `CMakeLists.txt`. Now open it with your favourite editor and enter the following:

~~~{.CMake}
# Give our project a name. This must be done exactly once.
project(Tutorial01)

# Tell CMake to look into the Atlas directory
add_subdirectory("./lib/atlas")

# Set the include paths for Atlas and our project.
include_directories("${ATLAS_INCLUDE_DIRS}")

# Create our executable
add_executable(tutorial01 main.cpp SimpleGLScene.cpp SimpleGLScene.hpp)

# Link Atlas
target_link_libraries(tutorial01 ${ATLAS_LIBRARIES})
~~~

Without getting into too many details pertaining the CMake syntax, let us look at what this file is doing. The first line simply tells CMake the name of our project. As stated, this must be done once per project. The next line tells CMake to go through the Atlas executable and perform all of the required tasks. Since we are including Atlas in our project, by the time CMake returns from the `add_subdirectory` call, two variables will now be accessible: `ATLAS_INCLUDE_DIRS` and `ATLAS_LIBRARIES`.
The following line tells CMake our include paths. Finally, we create our executable by passing in our source files. The last line tells CMake to link our executable with Atlas.

Now we have to create our source files. In the same directory, create the following files:

* main.cpp,
* SimpleGLScene.hpp,
* SimpleGLScene.cpp.

Once created, add the following to each file using your preferred text editor:

**main.cpp**
~~~{.cpp}
#include <atlas/utils/Application.hpp>
#include "SimpleGLScene.hpp"

int main()
{
    APPLICATION.createWindow(400, 400, "Tutorial01");
    APPLICATION.addScene(new SimpleGLScene);
    APPLICATION.runApplication();

    return 0;
}
~~~

**SimpleGLScene.hpp**
~~~{.cpp}
#pragma once

#include <atlas/utils/Scene.hpp>
#include <atlas/gl/Shader.hpp>

class SimpleGLScene : public atlas::utils::Scene
{
public:
    SimpleGLScene();
    ~SimpleGLScene();

    void renderScene() override;

private:
    GLuint mVao;
    GLuint mBuffer;
    atlas::gl::Shader mShader;
};
~~~

**SimpleGLScene.cpp**
~~~{.cpp}
#include "SimpleGLScene.hpp"
#include "ShaderPaths.hpp"

#include <vector>

SimpleGLScene::SimpleGLScene()
{
    USING_ATLAS_GL_NS;

    // Generate and bind the vertex arrays.
    glGenVertexArrays(1, &mVao);
    glBindVertexArray(mVao);

    GLfloat vertices[6][2] = {
        { -0.90f, -0.90f }, // First triangle.
        {  0.85f, -0.90f },
        { -0.90f,  0.85f },
        {  0.90f, -0.85f }, // Second triangle.
        {  0.90f,  0.90f },
        { -0.85f,  0.90f }
    };

    glGenBuffers(1, &mBuffer);
    glBindBuffer(GL_ARRAY_BUFFER, mBuffer);
    glBufferData(GL_ARRAY_BUFFER, sizeof(vertices), vertices, GL_STATIC_DRAW);

    std::string shaderDir = generated::ShaderPaths::getShaderDirectory();

    std::vector<ShaderInfo> shaders
    {
        ShaderInfo{ GL_VERTEX_SHADER, shaderDir + "triangle.vs.glsl" },
        ShaderInfo{ GL_FRAGMENT_SHADER, shaderDir + "triangle.fs.glsl" }
    };

    mShader.compileShaders(shaders);
    mShader.linkShaders();

    glVertexAttribPointer(0, 2, GL_FLOAT, GL_FALSE, 0, (void*)0);
    glEnableVertexAttribArray(0);

    mShader.disableShaders();
}

SimpleGLScene::~SimpleGLScene()
{
    glDeleteVertexArrays(1, &mVao);
    glDeleteBuffers(1, &mBuffer);
}

void SimpleGLScene::renderScene()
{
    glClear(GL_COLOR_BUFFER_BIT);

    mShader.enableShaders();

    glBindVertexArray(mVao);
    glDrawArrays(GL_TRIANGLES, 0, 6);
    glFlush();

    mShader.disableShaders();
}
~~~