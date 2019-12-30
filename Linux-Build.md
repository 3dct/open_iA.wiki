The easiest way to set up a working build environment for open_iA is through [our superbuild](https://github.com/3dct/open_iA-superbuild).

This document provides detailed instructions on how to manually set up a build environment for open_iA on Ubuntu 18.04 / 18.10. For older versions of Ubuntu you might have to adapt the names of the packages to install, for other Linux distributions you might have to use completely different commands to install packages and the package names might also differ; please consult the manuals of the respective distribution!
A leading `$` in code-formatted parts denotes commands to be executed on the shell (don't type the '$' character).

# Prerequisites

* Gnu C++ Compiler >= 5.3
* git
* CMake (>= 3.0)
* Build Tool (e.g. make or ninja)
* OpenGL
* OpenCL SDK
* Qt, VTK, ITK (installation/build described below)
* optional: ASTRA Toolbox, eigen, HDF5 (also described below), an IDE with CMake support such as QtCreator

For the libraries below, we usually try to support the latest versions. If those don't work for you, check [[our list of supported operating systems, library versions and tools|Compatibility]]!


## Gnu C++

Install via `$ sudo apt-get install g++`


## Build Tool

Either make or ninja are required:
* `$ sudo apt-get install make` OR
* `$ sudo apt-get install ninja-build`


## git

Install via `$ sudo apt-get install git`


## CMake

Install via `$ sudo apt-get install cmake-qt-gui`


## OpenGL

Install OpenGL and X11 Xt development library and headers: `$ sudo apt-get install libgl1-mesa-dev libxt-dev`


## OpenCL SDK

This is required for some GPU-accelerated filters in ITK and open\_iA.
You have several options:
* Install distribution-provided packages (recommended). Install via `$ sudo apt-get install ocl-icd-opencl-dev opencl-headers opencl-clhpp-headers`
* Alternatively, you can install either:
  * [Nvidia CUDA Toolkit](https://developer.nvidia.com/cuda-downloads)
  * [AMD APP SDK](http://developer.amd.com/amd-accelerated-parallel-processing-app-sdk/)
  * [Intel OpenCL SDK](https://software.intel.com/en-us/intel-opencl)

## Qt
We recommend to install the version included in the distribution's repository.
* Install via `$ sudo apt-get install qtbase5-dev libqt5x11extras5-dev qttools5-dev qt5-default libxt-dev libqt5opengl5-dev`

If you want to build Qt yourself, see [[Qt build from source]] for our recommended build procedure.

## VTK
* Note: We use VTK version 8.1.1 here, adapt that to the actual version you are using
* Find latest release archive tar.gz (for 8.1.1: https://www.vtk.org/files/release/8.1/VTK-8.1.1.tar.gz)
* Download archive to `/workspace/vtk` and open terminal there
* Extract: `$ tar xf VTK-8.1.1.tar.gz`
* `$ mv VTK-8.1.1 src-8.1.1`
* Remove archive: `$ rm VTK-8.1.1.tar.gz`
* Open CMake GUI and set:
  * Source: `/workspace/vtk/src-8.1.1`
  * Binaries: `/workspace/vtk/bin-8.1.1`
  * Click on the "Configure" button.
  * Say "Yes" when asked whether the build directory should be created.
  * In the dialog opening next, chose the "generator" - the build system (and IDE) you want to use: Depending on whether you installed make or ninja-build above, choose either "Unix Makefiles" or "Ninja" (or the respective option with IDE, for example, to create an eclipse CDT project with the ninja build system, choose "Eclipse CDT4 - Ninja").
  * "Use default native compilers" should be selected in the radio buttons below the geberator selection, leave it like it is.
  * Confirm the build system choice by pressing the "Finish" button.
  * Wait for the configure run to finish.
  * Make sure that the "Advanced" checkbox in CMake's main window is ticked.
  * Make sure the following CMake options in the list are enabled:
    * BUILD_SHARED_LIBS (should be enabled by default)
    * VTK_LEGACY_REMOVE - do not set this flag on VTK > 8 or when using OpenGL Backend (see below), when compiling open_iA <= 2018.05, those versions still requires QVTKWidget(2)
    * VTK_LEGACY_SILENT - do not set this flag on VTK 8.1.x, as this potentially causes build errors
    * Module_vtkGUISupportQt
    * Module_vtkGUISupportQtOpenGL
    * Module_vtkRenderingQt
    * Module_vtkViewsQt
  * If building open_iA <= 2018.05, or are working on a system with a driver only supporting old OpenGL versions (requirement for OpenGL2 is GL version 2.1 with the gpu_shader4 extension), e.g. on a VirtualBox or on a system with Intel graphics card, set VTK_RENDERING_BACKEND "OpenGL". Otherwise (e.g. if you build the latest develop branch and use drivers supporting above requirements), leave it at the default "OpenGL2" value.
  * Set `CMAKE_BUILD_TYPE` to the build type you want to create (e.g., Debug if you plan to fix problems in open_iA, Release if you plan to use it productively and run long-running operations).
  * Click "Configure" again.
  * In case there is any problem, CMake will tell you so in a red font in the log console at the bottom of its main window; the error message should also give you a hint as to what you have to do to resolve the problem.
  * Click "Configure" again when you have resolved all problems. There should be no more errors, and "Configuring done" should show at the bottom of the log.
  * Click "Generate".
* Open a command line in /workspace/vtk/bin-8.1.1
* Build VTK. If you chose the make build system, run `$ make -j 8`, for ninja run `$ ninja`

## ITK
* Note: We use ITK version 4.13.0 here, adapt that to the actual version you are using
* Find latest 4.x release archive tar.gz or tar.xz from itk.org (for 4.13.0: https://netix.dl.sourceforge.net/project/itk/itk/4.13/InsightToolkit-4.13.0.tar.xz)
* Download archive to `/workspace/itk` and open terminal there
* Extract: `$ tar xf InsightToolkit-4.13.0.tar.xz`
* `$ mv InsightToolkit-4.13.0 src-4.13.0`
* Remove archive: `$ rm InsightToolkit-4.13.0.tar.xz`
* For versions before 4.12 make sure to check our [[ITK build fixes]] page.
* Open CMake GUI and set:
  * Source: `/workspace/itk/src-4.13.0`
  * Binaries: `/workspace/itk/bin-4.13.0`
  * Click on the "Configure" button.
  * Say "Yes" when asked whether the build directory should be created.
  * In the dialog opening next, chose the "generator" - the build system (and IDE) you want to use: Depending on whether you installed make or ninja-build above, choose either "Unix Makefiles" or "Ninja" (or the respective option with IDE, for example, to create an eclipse CDT project with the ninja build system, choose "Eclipse CDT4 - Ninja").
  * "Use default native compilers" should be selected in the radio buttons below the geberator selection, leave it like it is.
  * Confirm the build system choice by pressing the "Finish" button.
  * After the first configure run, set the following settings:
  * Enable:
    * BUILD_SHARED_LIBS
    * ITK_USE_GPU (if you want to use GPU-accelerated versions of some filters)
    * ITK_USE_64BITS_IDS
    * Module_ITKReview
    * Module_ITKVtkGlue
    * Module_HigherOrderAccurateGradient (on some ITK versions this might require also enabling Module_SplitComponents)
  * Set `CMAKE_BUILD_TYPE` to the same value you used for VTK.
  * In case you have enabled Module_SCIFIO, note that including this module might have side effects, such as getting an error message when loading files in open\_iA if SCIFIO_PATH environment variable is not set to point to the jar files required by it, see the CMake warning open\_iA generates when building with ITK with SCIFIO enabled.
  * Click "Configure" again.
  * There will be an error that VTK could not be found automatically. Set the VTK_DIR to `/workspace/vtk/bin-8.1.1`
  * Click "Configure" again. There should be no more errors.
  * Click "Generate".
* Open a command line in /workspace/itk/bin-4.13.0
* Build ITK. If you chose the make build system, run `$ make -j 8`, for ninja run `$ ninja`

## eigen
* Only used in RandomWalker module, and optional there
* Download the latest version from http://eigen.tuxfamily.org (e.g. 3.2.10 from http://bitbucket.org/eigen/eigen/get/3.2.10.tar.bz2) to `/workspace/`.
  **Note:** If using ITK >= 5.0.0, use a 3.3.x version of eigen; if you use ITK <= 4.13.x, use a 3.2.x eigen version
* Open a command line in `/workspace`.
* Extract: `$ tar xf 3.2.10.tar.bz2`
* `$ mv eigen-eigen-b9cd8366d4e8 eigen-3.2.10`
* `$ rm 3.2.10.tar.bz2`
* No build is required, eigen is a header-only library.

## HDF5
*Optional* - required if you want to be able to read arbitrary HDF5 files (open\_iA >= 2017.11).
* Go to the [HDF5 group download page](https://portal.hdfgroup.org/display/support/Downloads), click on the latest 1.10.x release there in the "Looking for a specific release?" section (e.g. 1.10.4), there download respective CMake source bundle (e.g. CMake-hdf5-1.10.4.tar.gz).
* Extract the archive.
* Uncomment two lines in HDF5options.cmake; change

    `#set (ADD_BUILD_OPTIONS "${ADD_BUILD_OPTIONS} -DBUILD_SHARED_LIBS:BOOL=OFF")`

  to 

    `set (ADD_BUILD_OPTIONS "${ADD_BUILD_OPTIONS} -DBUILD_SHARED_LIBS:BOOL=OFF")`

  as well as

    `#set(ADD_BUILD_OPTIONS "${ADD_BUILD_OPTIONS} -DBUILD_TESTING:BOOL=OFF")`

  to

    `set(ADD_BUILD_OPTIONS "${ADD_BUILD_OPTIONS} -DBUILD_TESTING:BOOL=OFF")`

    Note that for versions prior to 2018.12, HDF5 was linked dynamically; if you are building such an old version, you should not uncomment the `SHARED_LIBS` line.
* Execute `build-unix.sh` to build
* For more information, see the [CMake build instructions](https://portal.hdfgroup.org/display/support/Building+HDF5+with+CMake) of the HDF5 group
* After the build has finished, run the created file "HDF5-1.10.x-Linux.sh"
* Choose a location of your choice as installation destination
* If you want to shorten the path, only the content of the 1.10.x directory under HDF_Group/HDF5 is required, you can move it to a shorter path (e.g. /workspace/hdf5-1.10.4, such that you have the directories /workspace/hdf5-1.10.4/bin, /workspace/hdf5-1.10.4/lib, etc...)
* In the open_iA build, specify HDF5_DIR as the share/cmake/hdf5 subdirectory of the install location, e.g. /workspace/hdf5-1.10.4/share/cmake/hdf5

## ASTRA Toolbox
* Only required for the AstraReconstruction module (open_iA >= 2017.08)
* Building this library requires several other libraries:
  * NVidia CUDA SDK (install from repositories, e.g. `$ sudo apt-get install nvidia-cuda-dev`, or download installer from https://developer.nvidia.com/cuda-downloads. **Note:** You will also have to make sure CUDA is set up properly, see e.g. http://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html)
  * Boost (install from repositories: `$ sudo apt-get install libboost1.58-dev`)
  * Automake/Autoconf and libtool (install with `$ sudo apt-get install automake libtool`)
* Download the latest version from http://astra-toolbox.com (e.g. 1.8, http://astra-toolbox.com/files/astra-1.8/astra-1.8.tar.bz2) to `/workspace/astra`, and open a command line there
* Extract: `$ tar xf astra-1.8.tar.bz2`
* `$ mv astra-1.8 src-1.8`
* `$ rm astra-1.8.tar.bz2`
* Follow the [build instructions for python on the ASTRA Toolbox homepage](http://www.astra-toolbox.com/docs/install.html#for-python). In the `configure` step, use the following command instead of the one shown there: `./configure --with-cuda=/usr/local/cuda[-8.0] --prefix=/workspace/astra[-versionsuffix]`

# Build open_iA
* Create a folder for open_iA, e.g. `/workspace/open_iA`
* Open a terminal window in that folder
* Clone the open_iA project into the src subfolder: `$ git clone https://github.com/3dct/open_iA.git src`
* You will have to decide which version you want to build. In case you want to build the latest stable release, then you can stay on the default branch (master). In case you want to build the latest development version (potentially containing some new features and/or bugfixes, but potentially also less stable than master), you can check out the `develop` branch: `git checkout develop`
* Open CMake GUI and set:
  * Source: `/workspace/open_iA/src`
  * Binaries: `/workspace/open_iA/bin`
  * Click on the "Configure" button.
  * Say "Yes" when asked whether the build directory should be created.
  * In the dialog opening next, chose the "generator" - the build system (and IDE) you want to use: Depending on whether you installed make or ninja-build above, choose either "Unix Makefiles" or "Ninja" (or the respective option with IDE, for example, to create an eclipse CDT project with the ninja build system, choose "Eclipse CDT4 - Ninja").
  * "Use default native compilers" should be selected in the radio buttons below the geberator selection, leave it like it is.
  * Confirm the build system choice by pressing the "Finish" button.
  * Wait for the configure run to finish.
  * There will be some errors. Set the following configuration:
  * Set `CMAKE_BUILD_TYPE` to the same value you used for VTK and ITK.
  * Set ITK_DIR: /workspace/ITK/bin-4.13.0`
  * In case you want to enable HDF5 support, set HDF5_DIR to the HDF_Group/HDF5/1.10.x/share/cmake subdirectory of where you extracted the HDF5 build files.
  * Enable the modules you want to build (by enabling any of the Module_[ModuleName] options, or by enabling openiA_BUILD_ALL_MODULES to automatically enable all modules)
  * Click "Configure" again.
  * When CMake does not report errors anymore when Configuring, click "Generate". 
* Open a command line in `/workspace/open_iA/bin`
* Build open_iA If you chose the make build system, run `$ make -j 8`, for ninja run `$ ninja`

# Troubleshooting

### ui_dreamcaster4.h not found
**Problem:** The open_iA build fails with "[...]dreamcaster.h:25:30: fatal error: ui_dream_caster4.h: File or directory not found"

**Workaround:** Run cmake once more. Note - this should be fixed in recent versions of open_iA (>= 2018.11). If you still get it, please let us know (e.g. via an issue).

### cl.hpp not found
**Problem:** The build fails with an error complaining about a missing CL/cl.hpp. This is due to open_iA currently still requiring an 1.x version of OpenCL, while newer versions of Linux come only with the 2.x headers (cl2.hpp) - substitution is unfortunately not easily possible, it would require some code rewrite.

**Workaround:** Use the OpenCL-ICD library possibly included in the package repository of your distribution, or build it from source, similar as described [on the Windows environment page](https://github.com/3dct/open_iA/wiki/Windows-Build#opencl-option-2-icd-loader). Use an older OpenCL implementation, e.g. the one included in the CUDA SDK; in CMake, specify `/usr/local/cuda/include` as `OPENCL_INCLUDE_DIRS` and `/usr/local/cuda/lib64/libOpenCL.so` as `OPENCL_LIBRARIES` (when the CUDA SDK, e.g. version 8.0, is installed in `/usr/local/cuda`).

### Linux Compilation Problems:
We mostly build open_iA on Windows; there are some issues that occur on Linux but are not an issue on Windows. These are listed here:
* Wrong case in includes. e.g. `#include <qButton>`. Linux is case-sensitive regarding files, and thus requires `#include <QButton>`
* Missing includes e.g. for `size_t` datatype. `size_t` requires `#include <cstddef>` under Linux.
* Missing `typename` keyword. Visual Studio (< 2017 15.6) does some simpler template evaluation scheme and therefore does not require the `typename` keyword for dependent types (e.g. a typedef defined inside a class defined as template, such as if you declare `typedef itk::Image<T, 3> ImageType;` and then say somewhwere `ImageType::Pointer xyz;`. Under Linux (and Visual Studio >= 2017 15.6), you need to write `typename ImageType::Pointer`.
