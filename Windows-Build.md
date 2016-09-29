This document describes how to build open_iA and required libraries with Visual Studio 2015.

## Prerequisites
* [Visual Studio 2015](https://www.visualstudio.com/downloads/download-visual-studio-vs) (Community Edition is sufficient)
* [CMake](http://www.cmake.org/cmake/resources/software.html) (>= 3.1.x required for VS2015 generator)
* [git](https://git-scm.com/download/win)
* OpenCL SDK - depending on your graphics card, choose the appropriate one, e.g. AMD (http://developer.amd.com/tools-and-sdks/opencl-zone/amd-accelerated-parallel-processing-app-sdk/), Intel (https://software.intel.com/en-us/intel-opencl) or Nvidia (https://developer.nvidia.com/cuda-downloads - yes, the CUDA SDK, even though you only need the OpenCL headers from it)

## Qt

Two options can be used:
* Pre-built binaries (recommended)
* Building from source

### Pre-built binaries
[Pre-built binaries](https://www.qt.io/download-open-source/#section-2) are available directly from the Qt project.
Make sure to use the 64-bit VS 2015 binaries, e.g. [version 5.6.0](http://download.qt.io/official_releases/qt/5.6/5.6.0/qt-opensource-windows-x86-msvc2015_64-5.6.0.exe).

### Building from Source
System Requirements:
* [Perl](http://www.activestate.com/activeperl/downloads) (>=5.14)
* [Python](https://www.python.org/downloads/) (>=2.6.x, since recently can also be Python >= 3.x)
* Make sure perl and python binary folders are in your PATH
* make sure the Git\cmd folder occurs in PATH after perl folder.

Two options are availble for getting the source:
* Use source in [single zip file](https://www.qt.io/download-open-source/#section-2) (recommended)
* Use git sources (release branchh from `git clone https://code.qt.io/qt/qt5.git`)


Here we will only describe source zip build:
* Extract files to some directory (<Qt-src-dir>, e.g. `C:\Tools\qt\src-5.6.0`)
* Delete the qtwebengine" folders to not build them (as well as "qtwebkit" and "qtwebkit-examples" in versions < 5.6, they are NOT required).
* Set `QMAKESPEC` environment variable in system settings, `QMAKESPEC=win32-msvc2015`
* Create a new bin directory (<Qt-bin-dir>, e.g. `C:\Tools\qt\bin-vs2015-5.6.0`)
* Start->All Programs->Visual Studio 2015->Visual Studio Tools->Windows Desktop Command Prompts->VS2015 x64 Native Tools Command Prompt
* Change Directory to <Qt-bin-dir>: `cd <Qt-bin-dir>`
* Run `<Qt-src-dir>\configure -developer-build -opensource -confirm-license -nomake examples -nomake tests -opengl desktop -mp`.
* If there are problems, the tool should tell you which dependencies are missing; fix them and re-run configure as in step above until no more errors occur.
* Run `nmake`
* If no errors occured, Qt is built and ready to use
* To gain disk space after the build is finished, you can delete the intermediate build files. In a bash shell (e.g. the git bash), type:
```
$ cd <Qt-bin-dir>
$ find . -type d -and -name '.obj' | xargs rm -r
$ rm qtbase/qmake/*.obj
$ find . -type d -name '.pch' | xargs rm -r
```

### Qt VS Addin

To enable expansion of Qt types in Visual Studio debugger, you might want to install the latest Qt VS addin from here: https://visualstudiogallery.msdn.microsoft.com/c89ff880-8509-47a4-a262-e4fa07168408

For versions 2010 and 2013 of Visual Studio 2015, use the Visual Studio Addin from here: https://download.qt.io/official_releases/vsaddin/.

When trying to add a self-built out-of-source-build via Qt5 -> Qt Options in Visual Studio, you will get the message "This qt version uses an unsupported makefile generator (used: , supported MSVC.NET, MSBUILD)".
To fix this:
* Locate the "win32-msvc2015" folder, located in <qt-src-folder>/qtbase/mkspecs/
* Copy it to <qt-bin-folder>/qtbase/mkspecs/
* Edit the file <qt-bin-folder>/qtbase/mkspecs/win32-msvc2015/qmake.conf
* Insert the following line at the end:
```
MAKEFILE_GENERATOR = MSBUILD
```

### Troubleshooting
* To clean and start the build anew:
  * there would be `nmake clean` - but I don't recommend it, it's very slow and doesn't seem to clean out everything
  * instead, if you do an out-of-source-build, as recommended above: simply delete the <qt-bin-dir>!

* QtWebkit (Qt < 5.6), QtWebEngine: The QtWeb* Modules are very big, needs lots of time to build and are not necessarily needed for open_iA to run. Therefore best skip this module and use your time for productive coding. Exclude them from build (as mentioned above).


* If building from git source and there are problems with init-repository (e.g. if it's interrupted):
  * remove the subdirectory causing the problems (in my case e.g. qtqa).
  * Then run again: `perl init-repository -f`
  * Quick way of cleaning (especially useful for in-source-builds):
    * In the command line or git bash, enter:
    * `git submodule foreach --recursive "git clean -dfx"`
    * This will remove everything which is not in the git repository, and it's much faster than nmake distclean)


## VTK
You again have two options:
* Use git sources (`git clone http://vtk.org/VTK.git`, typically you will want to use the "release" branch) 
* Use latest source zip from [http://www.vtk.org/VTK/resources/software.html VTK Downloads] (recommended and described here)

When using downloaded source zip:
* Extract zip to an arbitrary location <vtk-src-dir> (e.g. C:\Tools\vtk\src-7.0.0)
* Run CMake
* Specify source directory <vtk-src-dir>, and an arbitrary <vtk-bin-dir> (e.g. C:\Tools\vtk\bin-vs2015-7.0.0)
* When asked, specify "Visual Studio 14 2015 Win64" as generator, leave "Use default native compilers" checked
* Turn on advanced mode
* Press "Configure"
* CMake options that need to be enabled:
  * BUILD_SHARED_LIBS
  * VTK_Group_Rendering
  * VTK_USE_64BIT_IDS
  * Module_vtkGUISupportQt
  * Module_vtkGUISupportQtOpenGL
  * Module_vtkRenderingQt
  * Module_vtkViewsQt
* To remove legacy code and warnings, you can set VTK_LEGACY_SILENT and/or VTK_LEGACY_REMOVE.
* Cmake options that need to be disabled:
  * BUILD_TESTING
  * BUILD_EXAMPLES
  * Set VTK_RENDERING_BACKEND to "OpenGL2" when compiling version 2016.06, to "OpenGL" if you are building the current develop branch or a newer version (open\_iA 2016.06 source code supports only the new "OpenGL2" backend, but the rendering of multiple volumes does not seem to be properly implemented yet in this new backend; the volume added last will complete occlude any other volumes in the same area; therefore, support for the old OpenGL backend has been added again and will be supported in parallel in the foreseeable future).
* Run Configure again
* Set VTK_Qt_VERSION to 5
* If asked for Qt5 directories, enter, e.g. for Widgets: `<Qt-bin-dir>/qtbase/lib/cmake/Qt5Widgets`
* If cmake fails with some message about GlU32, gl32 or some other OpenGL related library (e.g.:):
  * `Failed to find "glu32" in "".`
  * Add a new variable "CMAKE_LIBRARY_PATH", and make it point to the Windows SDK 8.1 library dir, e.g.:
  * `CMAKE_LIBRARY_PATH=C:\Program Files (x86)\Windows Kits\8.1\Lib\winv6.3\um\x64`
  * Restart CMake, then the error should be gone
* When Configure runs through without errors, Generate
* Open vtk.sln in <vtk-bin-dir> in VS 2015, and build desired configuration(s) (for example Debug)

## ITK
You again have two options:
* Use git sources (`git clone http://itk.org/ITK.git`, typically you will want to use the "release" branch)
* Use latest source zip from [http://www.itk.org/ITK/resources/software.html ITK Downloads](recommended and described here)

When using downloaded source zip:
* Extract to an arbitrary location <itk-src-dir> (e.g. C:\Tools\itk\src-4.9.0)
* Run CMake
* Specify source directory <itk-src-dir>, and an arbitrary <itk-bin-dir> (e.g. C:\Tools\itk\bin-vs2015-4.9.0)
* Press "Configure"
* When asked, specify "Visual Studio 14 2015 Win64" as generator, leave "Use default native compilers" checked
* Cmake options that need to be enabled:
  * BUILD_SHARED_LIBS 
  * ITK_USE_64BITS_IDS
  * ITK_USE_GPU
  * Module_ITKReview
  * Module_ITKVtkGlue
  * In case you have enabled Module_SCIFIO, note that including this module might have side effects, such as getting an error message when loading files in open\_iA if SCIFIO_PATH environment variable is not set to point to the jar files required by it, see the CMake warning open\_iA generates when building with ITK with SCIFIO enabled.
* Cmake options that need to be disabled:
  * BUILD_TESTING
  * BUILD_EXAMPLES
* Configure. Depending on your system, it will result in an error regarding missing VTK or OpenCL.
  * For VTK:
    * Set VTK_DIR to your <vtk-bin-dir>
    * Configure again. It should run through without errors regarding VTK
  * For OpenCL:
    * Set OPENCL_INCLUDE_DIRS to the "include" subdirectory of the OpenCL SDK installation directory
    * Set OPENCL_LIBRARIES to the "OpenCL.lib" situated inside the "lib" subfolder of the OpenCL SDK installation directory (choose the one from the x86_64 / x64 subfolder).
    * Configure again. It should run through without errors regarding OpenCL
* Generate
* Open itk.sln in <itk-bin-dir> in VS 2015, and build desired configuration(s) (for example Debug).

## RTK
*Optional* - required for RTKReconstruction module only

Again, you have two options; 
* Use git sources (`git clone https://github.com/SimonRit/RTK.git`, typically you will want to use the "release" branch)
* Use the latest source zip from [http://www.openrtk.org/ RTK Downloads] (recommended and described here)

When using downloaded source zip:
* Extract to an arbitrary location <rtk-src-dir> (e.g. C:\Tools\rtk\src-1.2.0)
* Run CMake
* Specify source directory <rtk-src-dir>, and an arbitrary <rtk-bin-dir> (e.g. C:\Tools\rtk\bin-vs2015-1.2.0)
* Configure
* When asked, specify "Visual Studio 14 2015 Win64" as generator, leave "Use default native compilers" checked
* Configure will result in an error regarding missing ITK; set ITK_DIR to your <itk-bin-dir>
* Cmake options that need to be enabled:
  * BUILD_SHARED_LIBS
  * RTK_USE_OPENCL
* Cmake options that need to be disabled:
  * BUILD_APPLICATIONS
  * BUILD_EXAMPLES
  * BUILD_TESTING
* Configure
* Generate
* Open rtk.sln in <rtk-bin-dir> in VS 2015, and build desired configuration(s) (for example Debug).


## Eigen
*Optional* - only a soft requirement for SegmentationRandomWalker module; it works without Eigen, using vtk's vnl math libraries, but will be a bit faster with it.

* Download latest version from http://eigen.tuxfamily.org
* At the time of writing, eigen 3.2.8 is current (http://bitbucket.org/eigen/eigen/get/3.2.4.tar.bz2), the module was tested to work with this  version
* Extract the contents to a directory, e.g. C:\Tools\eigen-3.2.8
* This is a header-only library; there is no need to build it
* During open_iA build, set EIGEN3_INCLUDE_DIR to this directory


## open_iA
* Clone from source (https://github.com/3dct/open_iA.git) into an arbitrary source directory <open_iA-src-dir>, e.g. C:\Tools\open_iA\src
* Run CMake
* Specify source directory <open_iA-src-dir>, and an arbitrary <open_iA-bin-dir> (e.g. C:\Tools\open_iA\bin-vs2015)
* Press "Configure"
* When asked, specify "Visual Studio 14 2015 Win64" as generator, leave "Use default native compilers" checked
* Enable those from the Module_* that you wish to have available in the solution
* Set ITK_DIR to <itk-bin-dir>
* Set VTK_DIR to <vtk-bin-dir>
* Set open_iA_QT_Version to 5
* Set Qt5..._DIR variables to correct subpaths in <qt-bin-dir> (e.g. Qt5XML_DIR to C:/TOOLS/qt/bin-vs2015-5.6.0/qtbase/lib/cmake/Qt5Xml)
* If available set EIGEN3_INCLUDE_DIR
* Enable OPENCL_USE_PLATFORM_*<YOUR_PLATFORM>*, e.g. OPENCL_USE_PLATFORM_AMD
* Configure. It should run through without errors
* Generate
* Open "open_iA.sln" in <open_iA-bin-dir> in VS 2015, and build desired configuration(s) (for example Debug)


## Troubleshooting

* uic.exe fails with error 0xc00000135:
  * probably uic.exe fails to find icu dlls. try to start it from explorer and see error message
  * Note: Only webkit (and maybe webengine?) uses ICU. So this is an indicator that you have built those. You might want to consider doing a new build without them.
  * solution: add ICU library to path, or build again without QtWebKit
  * see also http://stackoverflow.com/questions/15953310/what-does-set-path-path-mean-in-a-windows-shell-script-and-how-can

* When running open_iA: "This application failed to start because it could not find or load the Qt platform plugin 'windows'. Reinstalling the application may fix this problem."
  * Qt related problem which might occour if open_iA was not built on the same machine (e.g. copied from another workstation)
  * Solution: 
    * create new folder where open_iA.exe is located named 'platforms'
    * copy qwindows.dll and qwindowsd.dll from <Qt-bin-dir>/qtbase/plugins/platforms into this folder
