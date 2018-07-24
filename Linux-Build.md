This describes how to build open_iA and how to install/build the prerequisites on Linux.
A leading `$` in code-formatted parts denotes commands to be executed on the shell (don't type the '$' character).

# Prerequisites
* Gnu C++ Compiler >= 5.3
* git
* CMake (>= 3.0)
* Build Tool (e.g. make or ninja)
* OpenCL SDK
* Qt, VTK, ITK (installation/build described below)
* optional: ASTRA Toolbox, eigen, HDF5 (also described below), an IDE such as Eclipse CDT

For the libraries below, we usually try to support the latest versions. If those don't work for you, check [[our list of supported operating systems, library versions and tools|Compatibility]]!

## Gnu C++

Under Ubuntu, install g++ via `$ sudo apt-get install g++`

## Build Tool

Either make or ninja are required:
* `$ sudo apt-get install make` OR
* `$ sudo apt-get install ninja`

## git
Install the git version control software. On Ubuntu, this can be achieved by executing the following command in a terminal: `$ sudo apt-get install git`

## CMake
You need the CMake build tool. On Ubuntu, this can be achieved by executing the following command in a terminal: `$ sudo apt-get install cmake-qt-gui`
**Note:** On ubuntu 14.04, you need install it from a custom ppa to get a version >= 3 which open_iA requires. See http://askubuntu.com/a/610352

## OpenCL SDK
This is required for some GPU-accelerated filters in ITK and open\_iA.
You have several options:
* Install distribution-provided packages (recommended). On Ubuntu, this can be achieved by executing the following command in a terminal: `$ sudo apt-get install ocl-icd-opencl-dev opencl-headers`
* Alternatively, you can install either:
  * [Nvidia CUDA Toolkit](https://developer.nvidia.com/cuda-downloads)
  * [AMD APP SDK](http://developer.amd.com/amd-accelerated-parallel-processing-app-sdk/)
  * [Intel OpenCL SDK](https://software.intel.com/en-us/intel-opencl)

## Qt
We recommend to install the version included in the distribution's repository.
* On Ubuntu 17.10, execute:
  `$ sudo apt-get install qtbase5-dev libqt5x11extras5-dev qttools5-dev qt5-default libxt-dev`
* On Arch/Manjaro, you have to execute:
  `$ sudo pacman -S qt5-base qt5-x11extras qt5-tools`

If you want to build Qt yourself, see [[Qt build from source]] for our recommended build procedure.

## VTK
* Find latest release archive tar.gz (e.g. 8.1.1: https://www.vtk.org/files/release/8.1/VTK-8.1.1.tar.gz)
* Download archive to `/workspace/vtk` and open terminal there (we use the version 8.1.1 here, adapt that to the actual version you are using)
* Extract: `$ tar xf VTK-8.1.1.tar.gz`
* `$ mv VTK-8.1.1 src-8.1.1`
* Remove archive: `$ rm VTK-8.1.1.tar.gz`
* Open CMake GUI and set:
  * Generator: "[any] Unix Makefiles" (choose your preferred IDE under [any], or choose the one without prefix for just-command-line builds), and leave "Use default native compilers" checked
  * Source: `/workspace/vtk/src-8.1.1`
  * Binaries: `/workspace/vtk/bin-8.1.1`
  * Make sure that the option "Advanced" is ticked
  * Click on the "Configure" button. A window will pop up. Please then chose the build system you want to use (typically this will be "Eclipse CDT4 - Unix Makefiles"), then press "Finish" button.
  * Make sure the following CMake options are enabled:
    * BUILD_SHARED_LIBS
    * VTK_LEGACY_REMOVE (do not set this flag on VTK > 8, as open_iA currently still requires QVTKWidget(2))
    * VTK_LEGACY_SILENT (do not set this flag on VTK 8.1.x, as this causes build errors)
    * Module_vtkGUISupportQt
    * Module_vtkGUISupportQtOpenGL
    * Module_vtkRenderingQt
    * Module_vtkViewsQt
  * Set VTK_RENDERING_BACKEND "OpenGL".
  * Press "Configure" again.
    * Set VTK_Qt_VERSION to 5
    * set QT_QMAKE_EXECUTABLE to `/workspace/qt/bin-5.6.1/qtbase/bin/qmake`
  * Configure again
  * Make sure the Qt directory have been recognized properly; if not (error in red font in log or set accordingly, e.g. Qt5_DIR `/workspace/qt/bin-5.6.1/qtbase/lib/cmake/Qt5`, and configure again 
  * Generate. There should be no more errors.
* Open a command line and go to /workspace/vtk/bin-8.1.1
* Build: `make -j 8`

## ITK
* Note: We use ITK version 4.13.0 here, adapt that to the actual version you are using!
* Find latest 4.x release archive tar.gz or tar.xz from itk.org (for 4.13.0: https://netix.dl.sourceforge.net/project/itk/itk/4.13/InsightToolkit-4.13.0.tar.xz)
* Download archive to `/workspace/itk` and open terminal there
* Extract: `$ tar xf InsightToolkit-4.13.0.tar.xz`
* `$ mv InsightToolkit-4.13.0 src-4.13.0`
* Remove archive: `$ rm InsightToolkit-4.13.0.tar.xz`
* For versions before 4.12 make sure to check our [[ITK build fixes]] page.
* Open CMake GUI and set:
  * Source: `/workspace/itk/src-4.13.0`
  * Binaries: `/workspace/itk/bin-4.13.0`
  *  Click on the "Configure" button. A window will pop up. Please then chose the build system you want to use (typically this will be "Eclipse CDT4 - Unix Makefiles"), then press "Finish" button.
  * After the first configure run, set the following configuration:
  * Enable:
    * BUILD_SHARED_LIBS
    * ITK_USE_GPU
    * ITK_USE_64BITS_IDS
    * Module_ITKReview
    * Module_ITKVtkGlue
  * In case you have enabled Module_SCIFIO, note that including this module might have side effects, such as getting an error message when loading files in open\_iA if SCIFIO_PATH environment variable is not set to point to the jar files required by it, see the CMake warning open\_iA generates when building with ITK with SCIFIO enabled.
  * Configure
  * OpenCL will probably be missed. In that case, add a reference to your OpenCL SDK via OPENCL_INCLUDE_DIRS and OPENCL_LIBRARIES (in _LIBRARIES, reference libOpenCL.so)
  * Configure again, either VTK will be found automatically or you have to set the VTK_DIR:
  * set VTK_DIR: `/workspace/vtk/bin-8.1.1`
  * Generate. There should be no more errors.
* Open a command line and go to /workspace/itk/bin-4.13.0
* Build: `make -j 8`

## eigen
* Only used in SegmentationRandomWalker module, and optional there
* Download the latest version from http://eigen.tuxfamily.org (e.g. 3.2.8, http://bitbucket.org/eigen/eigen/get/3.2.8.tar.bz2) to `/workspace/`.
  **Note:** For some reason, the 3.3.x branch of eigen doesn't seem to work on Linux at the moment.and open a command line there; for the time being best stick to the 3.2.x branch
* Open a command line in the `/workspace` folder.
* Extract: `$ tar xf eigen-eigen-07105f7124f9.tar.bz2`
* `$ mv eigen-eigen-bdd17ee3b1b3 eigen-3.2.8`
* `$ rm eigen-eigen-07105f7124f9.tar.bz2`
* No build is required, eigen is a header-only library.

## HDF5
*Optional* - required if you want to be able to read arbitrary HDF5 files (open\_iA >= 2017.11).
* Go to the [HDF5 group download page](https://confluence.hdfgroup.org/display/support/Downloads), click on the latest 1.10.x release there in the "Looking for a specific release?" section (e.g. 1.10.2), there download respective CMake source bundle (e.g. CMake-hdf5-1.10.2.tar.gz).
* Follow the [CMake build instructions](https://confluence.hdfgroup.org/display/support/Building+HDF5+with+CMake); before executing the build_unix.sh, edit HDF5config.cmake and add this line: `SET (STATIC_ONLY OFF)`
* After the build and test has finished, extract the created file "HDF5-1.10.x-Linux.tar.gz" to a location of your choice; if you want to shorten the path, only the content of the 1.10.x directory under HDF_Group/HDF5 is required.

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
* Follow the [build instructions for python on the ASTRA Toolbox homepage](http://www.astra-toolbox.com/docs/install.html#for-python). In the `configure` step, use the following command instead of the one shown there: `./configure --with-cuda=/usr/local/cuda --with-install-type=module`

# Build open_iA
* Create a folder for open_iA, e.g. `/workspace/open_iA`
* Open a terminal window in that folder
* Clone the open_iA project into the src subfolder: `$ git clone https://github.com/3dct/open_iA.git src`
* You will have to decide which version you want to build. In case you want to build the latest stable release, then you can stay on the default branch (master). In case you want to build the latest development version (potentially containing some new features and/or bugfixes, but potentially also less stable than master), you can check out the `develop` branch: `git checkout develop`
* Open CMake GUI and set:
  * Source: `/workspace/open_iA/src`
  * Binaries: `/workspace/open_iA/bin`
  * Then click on the "Configure" button. A window will pop up. Please then chose the build system you want to use (typically this will be "Eclipse CDT4 - Unix Makefiles"), then press "Finish" button.
  * After the first configure run, there will be errors. Set the following configuration:
  * Set ITK_DIR: /workspace/ITK/bin-4.13.0`
  * CMAKE_EXE_LINKER_FLAGS: add `-fopenmp` (to enable OpenMP)
  * CMAKE_CXX_FLAGS: add `-std=c++11`
  * In case you want to enable HDF5 support, set HDF5_DIR to the HDF_Group/HDF5/1.10.x/share/cmake subdirectory of where you extracted the HDF5 build files.
  * Enable the modules you'd like to build (Module_ prefix options)
  * Configure
  * In case you're building any Module_GPU_* module, OpenCL will probably be missed. In that case, add a reference to your OpenCL SDK via OPENCL_INCLUDE_DIRS and OPENCL_LIBRARIES (in _LIBRARIES, reference libOpenCL.so)
  * Set CMAKE_BUILD_TYPE to Release or Debug according to your needs. (default value is "Debug").
  * Generate. There should be no more errors.
* Go back to the command line, and enter the bin directory: `$ cd /workspace/open_iA/bin`
* Build: `$ make -j 8`

# Troubleshooting
**Problem:** The open_iA build fails with "[...]dreamcaster.h:25:30: fatal error: ui_dream_caster4.h: File or directory not found"
Workaround: Run cmake once more