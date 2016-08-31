This describes how to build open_iA on Ubuntu Linux.
A leading `$` in code-formatted parts denotes commands to be executed on the shell (don't type the '$' character).

# Prerequisites
* git
* cmake (>= 3.0)
* OpenCL SDK
* Qt (> 5.0)
* VTK (>= 6.0)
* ITK (>= 4.5)

## git
* Open a terminal and type: `$ sudo apt-get install git`

## CMake
* Open a terminal and type: `$ sudo apt-get install cmake-qt-gui`
* Note: On ubuntu 14.04, you need install it from a custom ppa to get recent versions, see http://askubuntu.com/a/610352

## OpenCL SDK
* either Nvidia GPU Computing SDK or AMD OpenCL SDK
* install e.g. into `/opt/AMDAPP`

## Qt
* Install build dependencies: `$ sudo apt-get build-dep qt5-default`
* Find latest 5.x release archive (note: 5.7.0 doesn't seem to work at the moment for vtk; the vtk build complains about missing QtUiPlugin) - from https://download.qt.io/official_releases/qt/ (e.g. http://download.qt.io/official_releases/qt/5.6/5.6.1-1/single/qt-everywhere-opensource-src-5.6.1-1.tar.xz for release 5.6.1-1)
* Download archive to e.g. `/workspace/qt` and open terminal there (we use the version 5.6.1 here, adapt that to the actual version you are using)
* Extract: `$ tar xf qt-everywhere-opensource-src-5.6.1-1.tar.xz`
* `$ mv qt-everywhere-opensource-src-5.6.1 src-5.6.1`
* Remove archive: `$ rm qt-everywhere-opensource-src-5.6.1-1.tar.xz`
* `$ cd src-5.6.1`
* We don't need webengine: `$ rm -r qtwebengine`
* Create separate bin directory for out-of-source build: `$ cd .. && mkdir bin-5.6.1 && cd bin-5.6.1`
* Configure: `$ ../src-5.6.1/configure -developer-build -opensource -confirm-license -nomake examples -nomake tests`
* Build: `$ make` (to build in parallel on e.g. 8 cores, use `make -j 8` instead)
* Optionally, to conserve disk space, you can delete some intermediate build files:
	* `$ find . -type d -and -name '.obj' | xargs rm -r`
	* `$ rm qtbase/qmake/*.o`
	* `$ find qtbase/config.tests/ -name '*.o' -delete`
	* `$ find . -type d -name '.pch' | xargs rm -r`
	* That should shrink down the binary directory from ~7.6GB to 1.2GB while still retaining all files needed when using this build for open\_iA. The only downside here is that future builds would be a full build again (but if you e.g. reconfigure it is recommended to build into a new or cleaned out directory anyway).

## VTK
* Find latest release archive tar.gz (e.g. 7.0.0: http://www.vtk.org/files/release/7.0/VTK-7.0.0.tar.gz)
* Download archive to `/workspace/vtk` and open terminal there (we use the version 7.0.0 here, adapt that to the actual version you are using)
* Extract: `$ tar xf VTK-7.0.0.tar.gz`
* `$ mv VTK-7.0.0 src-7.0.0`
* Remove archive: `$ rm VTK-7.0.0.tar.gz`
* Open CMake GUI and set:
	* Generator: "[any] Unix Makefiles" (choose your preferred IDE under [any], or choose the one without prefix for just-command-line builds), and leave "Use default native compilers" checked
	* Source: `/workspace/vtk/src-7.0.0`
	* Binaries: `/workspace/vtk/bin-7.0.0`
	* Make sure that the option "Advanced" is ticked
	* Then click on the "Configure" button. A window will pop up. Please then chose the build system you want to use (typically this will be "Eclipse CDT4 - Unix Makefiles"), then press "Finish" button.
	* After the first configure run, set the following configuration:
	* Enable:
		- VTK_Group_Rendering
		- VTK_USE_64BIT_IDS
		- Module_vtkGUISupportQt
		- Module_vtkGUISupportQtOpenGL
		- Module_vtkRenderingQt
		- Module_vtkViewsQt
	* Add `-std=c++11` to CMAKE_CXX_FLAGS
	* Set VTK_RENDERING_BACKEND to "OpenGL2" when compiling version 2016.06, to "OpenGL" if you are building the current develop branch or a newer version (open\_iA 2016.06 source code supports only the new "OpenGL2" backend, but the rendering of multiple volumes does not seem to be properly implemented yet in this new backend; the volume added last will complete occlude any other volumes in the same area; therefore, support for the old OpenGL backend has been added again and will be supported in parallel in the foreseeable future).
	* Press "Configure" again.
		* Set VTK_Qt_VERSION to 5
		* set QT_QMAKE_EXECUTABLE to `/workspace/qt/bin-5.6.1/qtbase/bin/qmake`
	* Configure again
	* Make sure the Qt directory have been recognized properly; if not (error in red font in log or set accordingly, e.g. Qt5_DIR `/workspace/qt/bin-5.6.1/qtbase/lib/cmake/Qt5`, and configure again 
	* Generate. There should be no more errors.
* Open a command line and go to /workspace/vtk/bin-7.0.0
* Build: `make -j 8`

## ITK
* Find latest 4.x release archive tar.gz or tar.xz from itk.org (e.g. 4.10.0: http://downloads.sourceforge.net/project/itk/itk/4.10/InsightToolkit-4.10.0.tar.xz?r=&ts=1466499315)
* Download archive to `/workspace/itk` and open terminal there (we use the version 4.10.0 here, adapt that to the actual version you are using)
* Extract: `$ tar xf InsightToolkit-4.10.0.tar.xz`
* `$ mv InsightToolkit-4.10.0 src-4.10.0`
* Remove archive: `$ rm InsightToolkit-4.10.0.tar.xz`
* [itk < 4.10.0 only: ] fix VCL compilation for C++11: Edit file Modules/ThirdParty/VNL/src/vxl/vcl/vcl_config_compiler.h.in (see http://641blog.blogspot.co.at/2012/05/problems-with-itk-vxl-and-g-461.html)
	* Locate line `//#define VCL_CAN_STATIC_CONST_INIT_INT 0 /* not allowed */` and uncomment
	* Locate line `//#define VCL_CAN_STATIC_CONST_INIT_FLOAT 0 /* not allowed */` and uncomment
* Open CMake GUI and set:
	* Source: `/workspace/itk/src-4.10.0`
	* Binaries: `/workspace/itk/bin-4.10.0`
	* Click on the "Configure" button. A window will pop up. Please then chose the build system you want to use (typically this will be "Eclipse CDT4 - Unix Makefiles"), then press "Finish" button.
	* After the first configure run, set the following configuration:
	* Enable:
		- BUILD_SHARED_LIBS
		- ITK_USE_GPU
		- ITK_USE_64BITS_IDS
		- Module_ITKReview
		- Module_ITKVtkGlue
		- VCL_INCLUDE_CXX_0X
	* Disable:
		- BUILD_EXAMPLES
		- BUILD_TESTING
	* Add `-std=c++11` to CMAKE_CXX_FLAGS
	* In case you have enabled Module_SCIFIO, note that including this module might have side effects, such as getting an error message when loading files in open\_iA if SCIFIO_PATH environment variable is not set to point to the jar files required by it, see the CMake warning open\_iA generates when building with ITK with SCIFIO enabled.
	* Configure, OpenCL will probably be missed
	* add reference to your OpenCL SDK via OPENCL_INCLUDE_DIRS and OPENCL_LIBRARIES (in _LIBRARIES, reference libOpenCL.so)
	* Configure again, either VTK will be found automatically or you have to set the VTK_DIR:
	* set VTK_DIR: `/workspace/vtk/bin-7.0.0`
	* Generate. There should be no more errors.
* Open a command line and go to /workspace/itk/bin-4.10.0
* Build: `make -j 8`

## fftw
* Download latest version from fftw.org (e.g. 3.3.4, http://www.fftw.org/fftw-3.3.4.tar.gz) to `/workspace`, open command line there
* Extract: `$ tar xf fftw-3.3.4.tar.gz`
* Remove archive `$ rm fftw-3.3.4.tar.gz`
* Enter directory: `$ cd fftw-3.3.4`
* Configure: `$ ./configure`
* Build: `$ make`

## RTK
* download from www.openrtk.org (e.g. [v1.2.0](https://github.com/SimonRit/RTK/archive/v1.2.0.zip) to `/workspace/rtk/`, open command line there
* Extract: `$ unzip v1.2.0.zip`
* `$ mv RTK-1.2.0 src-1.2.0`
* Remove archive: `$ rm RTK-1.2.0.zip`
* Open CMake GUI and set:
	* Source: `/workspace/rtk/src-1.2.0`
	* Binaries: `/workspace/rtk/bin-1.2.0`
	* Click on the "Configure" button. A window will pop up. Please then chose the build system you want to use (typically this will be "Eclipse CDT4 - Unix Makefiles"), then press "Finish" button.
	* There will be errors. Set the following settings:
	* set ITK_DIR to `/workspace/itk/bin-4.10.0`
	* Enable:
		- BUILD_SHARED_LIBS
	* Disable:
		- BUILD_APPLICATIONS
		- BUILD_EXAMPLES
		- RTK_USE_CUDA
		- RTK_USE_OPENCL
	* Add `-std=c++11` to CMAKE_CXX_FLAGS
	* Generate. There should be no more errors.
* Open a command line and navigate to the binary directory: `$ cd /workspace/rtk/bin-1.0`
* Build: `$ make -j 8`

## eigen
* (Optional, and only required for SegmentationRandomWalker module)
* Download latest version from http://eigen.tuxfamily.org (e.g. 3.2.8, http://bitbucket.org/eigen/eigen/get/3.2.8.tar.bz2) to `/workspace/` open command line there
* Extract: `$ tar xf eigen-eigen-07105f7124f9.tar.bz2`
* `$ mv eigen-eigen-bdd17ee3b1b3 eigen-3.2.8`
* No build is required, eigen is a header-only library

# Build open_iA

* Open a terminal window, type: `$ cd /workspace/open_iA`
* Clone the open_iA project: `$ git clone https://github.com/3dct/open_iA.git`
* Open CMake GUI and set:
	* Source: `/workspace/open_iA/src`
	* Binaries: `/workspace/open_iA/bin`
	* Make sure that the option "Advanced" is ticked
	* Then click on the "Configure" button. A window will pop up. Please then chose the build system you want to use (typically this will be "Eclipse CDT4 - Unix Makefiles"), then press "Finish" button.
	* After the first configure run, there will be errors. Set the following configuration:
	* Set ITKDir: /workspace/ITK/bin-4.10.0`
	* CMAKE_EXE_LINKER_FLAGS: add `-fopenmp` (to enable OpenMP)
	* CMAKE_CXX_FLAGS: add `-std=c++11`
	* Set CMAKE_BUILD_TYPE to Release or Debug according to your needs. (default value is "Debug").
	* Generate. There should be no more errors.
* Go back to the command line, and enter the bin directory: `$ cd /workspace/open_iA/bin`
* Build: `$ make -j 8`