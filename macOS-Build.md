Up to [Build Environment](Building-open_iA).

The easiest way to set up a working build environment for open_iA in an *automated fashion* is through [our superbuild](https://github.com/3dct/open_iA-superbuild).
As we haven't had the chance yet to test our superbuild on macOS, we would be glad to [hear your feedback](https://github.com/3dct/open_iA-superbuild/issues), if you try it!

We have tested *manually* building open\_iA on macOS 10.13 (High Sierra) as well as 10.14 (Mojave). Please refer to the [Linux build instructions](https://github.com/3dct/open_iA/wiki/Linux-Build) as they should apply here as well, except for:
- Selection of clang and XCode as toolchain
- For the VTK build, you need to choose the "OpenGL" backend (**Note**: this restricts you to VTK versions <= 8.1.2, later versions *only* provide the OpenGL2 backend), since macOS is not very good in its support for OpenGL, and thus the newer "OpenGL2" mode is not working: The compilation will succeed, but open\_iA will crash as soon as you try to load a dataset, when it tries to open an OpenGL context in a version that is not supported by macOS.
- We recommend using the pre-built binaries from the Qt project.