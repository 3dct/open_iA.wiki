This describes how to build open_iA and how to install/build the prerequisites on Linux.
A leading `$` in code-formatted parts denotes commands to be executed on the shell (don't type the '$' character).

# Prerequisites
* gcc >= 5.3
* git
* CMake (>= 3.0)
* OpenCL SDK
* Qt, VTK, ITK (installation/build described below)
* optional: ASTRA Toolbox, eigen, HDF5 (also described below)

For the libraries below, we usually try to support the latest versions. If those don't work for you, check [our list of supported operating systems, library versions and tools](Compatibility)!

## git
Install the git version control software. On Ubuntu, this can be achieved by executing the following command in a terminal: `$ sudo apt-get install git`

## CMake
You need the CMake build tool. On Ubuntu, this can be achieved by executing the following command in a terminal: `$ sudo apt-get install cmake-qt-gui`
**Note:** On ubuntu 14.04, you need install it from a custom ppa to get a version >= 3 which open_iA requires. See http://askubuntu.com/a/610352

## OpenCL SDK
This is required for some GPU-accelerated filters in ITK and open\_iA.
You have several options:
- Install distribution-provided packages (recommended). On Ubuntu, this can be achieved by executing the following command in a terminal: `$ sudo apt-get install ocl-icd-opencl-dev opencl-headers`
- Alternatively, you can install either:
  - [Nvidia CUDA Toolkit](https://developer.nvidia.com/cuda-downloads)
  - [AMD APP SDK](http://developer.amd.com/amd-accelerated-parallel-processing-app-sdk/)
  - [Intel OpenCL SDK](https://software.intel.com/en-us/intel-opencl)

## Qt
You have two options:
- Install the version included in the distribution's repository (recommended).
  - On Ubuntu, execute:
  `$ sudo apt-get install qtbase5-dev libqt5x11extras5-dev qttools5-dev qt5-default`
  - On Arch/Manjaro, you have to execute:
  `$ sudo pacman -S qt5-base qt5-x11extras qt5-tools`
- Build Qt yourself.

If you want to build Qt yourself, here is our recommended build procedure:
- Install build dependencies. On Ubuntu, execute:
  - `$ sudo apt-get build-dep qt5-default`
  - `$ sudo apt-get install libxcb-xinerama0-dev`
- Find latest 5.x release archive from https://download.qt.io/official_releases/qt/ (e.g. http://download.qt.io/official_releases/qt/5.6/5.6.1-1/single/qt-everywhere-opensource-src-5.6.1-1.tar.xz for release 5.6.1-1)
- Download archive to e.g. `/workspace/qt` and open terminal there (we use the version 5.6.1 here, adapt that to the actual version you are using)
- Extract: `$ tar xf qt-everywhere-opensource-src-5.6.1-1.tar.xz`
- `$ mv qt-everywhere-opensource-src-5.6.1 src-5.6.1`
- Remove archive: `$ rm qt-everywhere-opensource-src-5.6.1-1.tar.xz`
- `$ cd src-5.6.1`
- We don't need webengine: `$ rm -r qtwebengine`
- Create separate bin directory for out-of-source build: `$ cd .. && mkdir bin-5.6.1 && cd bin-5.6.1`
- Configure: `$ ../src-5.6.1/configure -opensource -confirm-license -nomake examples -nomake tests`
- Build: `$ make` (to build in parallel on e.g. 8 cores, use `make -j 8` instead)
- Optionally, to conserve disk space, you can delete some intermediate build files:
  - `$ find . -type d -and -name '.obj' | xargs rm -r`
  - `$ rm qtbase/qmake/*.o`
  - `$ find qtbase/config.tests/ -name '*.o' -delete`
  - `$ find . -type d -name '.pch' | xargs rm -r`
  - That should shrink down the binary directory from ~7.6GB to 1.2GB while still retaining all files needed when using this build for open\_iA. The only downside here is that future builds would be a full build again (but if you e.g. reconfigure it is recommended to build into a new or cleaned out directory anyway).

## VTK
- Find latest release archive tar.gz (e.g. 8.0.0: http://www.vtk.org/files/release/8.0/VTK-8.0.0.tar.gz)
- Download archive to `/workspace/vtk` and open terminal there (we use the version 8.0.0 here, adapt that to the actual version you are using)
- Extract: `$ tar xf VTK-8.0.0.tar.gz`
- `$ mv VTK-8.0.0 src-8.0.0`
- Remove archive: `$ rm VTK-8.0.0.tar.gz`
- Open CMake GUI and set:
  - Generator: "[any] Unix Makefiles" (choose your preferred IDE under [any], or choose the one without prefix for just-command-line builds), and leave "Use default native compilers" checked
  - Source: `/workspace/vtk/src-8.0.0`
  - Binaries: `/workspace/vtk/bin-8.0.0`
  - Make sure that the option "Advanced" is ticked
  - Click on the "Configure" button. A window will pop up. Please then chose the build system you want to use (typically this will be "Eclipse CDT4 - Unix Makefiles"), then press "Finish" button.
  - CMake options that need to be enabled (compared to the default configuration): 
    - VTK_LEGACY_REMOVE
    - VTK_LEGACY_SILENT
    - Module_vtkGUISupportQt
    - Module_vtkGUISupportQtOpenGL
    - Module_vtkRenderingQt
    - Module_vtkViewsQt
  - Set VTK_RENDERING_BACKEND "OpenGL".
  - Press "Configure" again.
    - Set VTK_Qt_VERSION to 5
    - set QT_QMAKE_EXECUTABLE to `/workspace/qt/bin-5.6.1/qtbase/bin/qmake`
  - Configure again
  - Make sure the Qt directory have been recognized properly; if not (error in red font in log or set accordingly, e.g. Qt5_DIR `/workspace/qt/bin-5.6.1/qtbase/lib/cmake/Qt5`, and configure again 
  - Generate. There should be no more errors.
- Open a command line and go to /workspace/vtk/bin-8.0.0
- Build: `make -j 8`

## ITK
- Find latest 4.x release archive tar.gz or tar.xz from itk.org (e.g. 4.12.0: https://netix.dl.sourceforge.net/project/itk/itk/4.12/InsightToolkit-4.12.0.tar.xz)
- Download archive to `/workspace/itk` and open terminal there (we use the version 4.12.0 here, adapt that to the actual version you are using)
- Extract: `$ tar xf InsightToolkit-4.12.0.tar.xz`
- `$ mv InsightToolkit-4.12.0 src-4.12.0`
- Remove archive: `$ rm InsightToolkit-4.12.0.tar.xz`
- [itk < 4.10.0 only: ] fix VCL compilation for C++11: Edit file Modules/ThirdParty/VNL/src/vxl/vcl/vcl_config_compiler.h.in (see http://641blog.blogspot.co.at/2012/05/problems-with-itk-vxl-and-g-461.html)
  - Locate line `//#define VCL_CAN_STATIC_CONST_INIT_INT 0 /* not allowed */` and uncomment
  - Locate line `//#define VCL_CAN_STATIC_CONST_INIT_FLOAT 0 /* not allowed */` and uncomment
- Open CMake GUI and set:
  - Source: `/workspace/itk/src-4.12.0`
  - Binaries: `/workspace/itk/bin-4.12.0`
  - Click on the "Configure" button. A window will pop up. Please then chose the build system you want to use (typically this will be "Eclipse CDT4 - Unix Makefiles"), then press "Finish" button.
  - After the first configure run, set the following configuration:
  - Enable:
    - BUILD_SHARED_LIBS
    - ITK_USE_GPU
    - ITK_USE_64BITS_IDS
    - Module_ITKReview
    - Module_ITKVtkGlue
  - In case you have enabled Module_SCIFIO, note that including this module might have side effects, such as getting an error message when loading files in open\_iA if SCIFIO_PATH environment variable is not set to point to the jar files required by it, see the CMake warning open\_iA generates when building with ITK with SCIFIO enabled.
  - Configure
  - OpenCL will probably be missed. In that case, add a reference to your OpenCL SDK via OPENCL_INCLUDE_DIRS and OPENCL_LIBRARIES (in _LIBRARIES, reference libOpenCL.so)
  - Configure again, either VTK will be found automatically or you have to set the VTK_DIR:
  - set VTK_DIR: `/workspace/vtk/bin-8.0.0`
  - Generate. There should be no more errors.
- Open a command line and go to /workspace/itk/bin-4.12.0
- Build: `make -j 8`

## eigen
- Only used in SegmentationRandomWalker module, and optional there
- Download the latest version from http://eigen.tuxfamily.org (e.g. 3.2.8, http://bitbucket.org/eigen/eigen/get/3.2.8.tar.bz2) to `/workspace/`, and open a command line there
- Extract: `$ tar xf eigen-eigen-07105f7124f9.tar.bz2`
- `$ mv eigen-eigen-bdd17ee3b1b3 eigen-3.2.8`
- `$ rm eigen-eigen-07105f7124f9.tar.bz2`
- No build is required, eigen is a header-only library

## HDF5
* Download the CMake build files for the 1.10.x line from here: https://support.hdfgroup.org/HDF5/release/cmakebuild.html
* Follow the build instructions on that page; before executing the build_unix.sh, edit HDF5config.cmake and add this line: `SET (STATIC_ONLY OFF)`
* After the build and test has finished, extract the created file "HDF5-1.10.x-Linux.tar.gz" to a location of your choice; if you want to shorten the path, only the content of the 1.10.x directory under HDF_Group/HDF5 is required.

## ASTRA Toolbox
- Only required for the AstraReconstruction module (open_iA >= 2017.08)
- Building this library requires several other libraries:
  - NVidia CUDA SDK (install from repositories, e.g. `$ sudo apt-get install nvidia-cuda-dev`, or download installer from https://developer.nvidia.com/cuda-downloads. **Note:** You will also have to make sure CUDA is set up properly, see e.g. http://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html)
  - Boost (install from repositories: `$ sudo apt-get install libboost1.58-dev`)
  - Automake/Autoconf and libtool (install with `$ sudo apt-get install automake libtool`)
- Download the latest version from http://astra-toolbox.com (e.g. 1.8, http://astra-toolbox.com/files/astra-1.8/astra-1.8.tar.bz2) to `/workspace/astra`, and open a command line there
- Extract: `$ tar xf astra-1.8.tar.bz2`
- `$ mv astra-1.8 src-1.8`
- `$ rm astra-1.8.tar.bz2`
- Follow the [build instructions for python on the ASTRA Toolbox homepage](http://www.astra-toolbox.com/docs/install.html#for-python). In the `configure` step, use the following command instead of the one shown there: `./configure --with-cuda=/usr/local/cuda --with-install-type=module`

# Build open_iA
- Create a folder for open_iA, e.g. `/workspace/open_iA`
- Open a terminal window in that folder
- Clone the open_iA project into the src subfolder: `$ git clone https://github.com/3dct/open_iA.git src`
- Open CMake GUI and set:
  - Source: `/workspace/open_iA/src`
  - Binaries: `/workspace/open_iA/bin`
  - Make sure that the option "Advanced" is ticked
  - Then click on the "Configure" button. A window will pop up. Please then chose the build system you want to use (typically this will be "Eclipse CDT4 - Unix Makefiles"), then press "Finish" button.
  - After the first configure run, there will be errors. Set the following configuration:
  - Set ITKDir: /workspace/ITK/bin-4.12.0`
  - CMAKE_EXE_LINKER_FLAGS: add `-fopenmp` (to enable OpenMP)
  - CMAKE_CXX_FLAGS: add `-std=c++11`
  - In case you want to enable HDF5 support, set HDF5_DIR to the HDF_Group/HDF5/1.10.x/share/cmake subdirectory of where you extracted the HDF5 build files.
  - Enable the modules you'd like to build (Module_ prefix options)
  - Configure
  - In case you're building any Module_GPU_* module, OpenCL will probably be missed. In that case, add a reference to your OpenCL SDK via OPENCL_INCLUDE_DIRS and OPENCL_LIBRARIES (in _LIBRARIES, reference libOpenCL.so)
  - Set CMAKE_BUILD_TYPE to Release or Debug according to your needs. (default value is "Debug").
  - Generate. There should be no more errors.
- Go back to the command line, and enter the bin directory: `$ cd /workspace/open_iA/bin`
- Build: `$ make -j 8`

# Troubleshooting
**Problem:** The open_iA build fails with "[...]dreamcaster.h:25:30: fatal error: ui_dream_caster4.h: File or directory not found"
Workaround: Run cmake once more