The best way to set up a working build environment for open_iA *should* be the [open_iA superbuild](https://github.com/3dct/open_iA-superbuild) (*should*, because we haven't yet been able to test it - we would be glad to hear your feedback, if you try it!).

We have tested "manually" building open\_iA on macOS 10.13 (High Sierra) as well as 10.14 (Mojave). Please refer to the [Linux build instructions](https://github.com/3dct/open_iA/wiki/Linux-Build) as they should apply here as well, except for:
- Selection of clang and XCode as toolcoain
- For the VTK build, you need to choose the "OpenGL" backend, since macOS is not very good in its support for OpenGL, and thus the newer "OpenGL2" mode is not working: The compilation will succeed, but open\_iA will crash as soon as you try to load a dataset, when it tries to open an OpenGL context in a version that is not supported by macOS.
- We recommend using the pre-built binaries from the Qt project.