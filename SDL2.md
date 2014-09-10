## Overview

Simple DirectMedia Layer (SDL) is a free, open source library that simplifies cross-platform development. In this course, we will use SDL 2.0.

> Most tutorials and articles on the Web deal with SDL 1.2. There are significant differences between SDL 1.2 and 2.0, so keep this in mind.

While you develop your code, decide on code style conventions and adhere to them consistently.  See [Google C++ Style Guide](http://google-styleguide.googlecode.com/svn/trunk/cppguide.html) for an example of documented code conventions.  You don't need to document your conventions, but your code must show that you are following reasonable and logical conventions.

## Step 1: Setup and Test Development Environment

To test that SDL is set up correctly in your development environment,
and to learn about the message box feature, 
try to build and run the following trivial program.

~~~
// main.cpp
#include "SDL.h"

int main(int argc, char * argv[]) {
    SDL_ShowSimpleMessageBox(
        SDL_MESSAGEBOX_INFORMATION,
        "Hello Program",
        "Hello SDL",
        NULL);
    return 0;
}
~~~

On mac, the following command builds main.cpp and then, if there are no errors, launches it.

    c++ `sdl2-config --libs --cflags` -framework OpenGL *.cpp &amp;&amp; ./a.out

You can also look at [more detailed instructions from last year](http://csusbdt.github.io/441-2014/sdl.html).

## Step 2: Create an Application Window and Process Events

Develop your program so that it creates an application window and enters into an event processing loop.  The application should terminate when the user closes the application window.

## Step 3: Add Shader-based Code to Render a Rectangle

See [OpenGL Tutorial](http://open.gl/).
