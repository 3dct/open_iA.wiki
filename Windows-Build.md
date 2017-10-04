This document describes how to build open\_iA and required libraries under Windows with Visual Studio.

### Which Visual Studio version should I pick?

This guide refers to Visual Studio version 2015, even though the open\_iA core and most modules will also build with Visual Studio 2013 and 2017. Under Visual Studio 2017, you will however require the Windows 8.1 SDK and Visual Studio 2015 to be installed anyway, as in our experience, CMake cannot create a configuration for Windows 10 SDK yet. Also, the CUDA framework required by the AstraReconstruction module does not support Visual Studio 2017 yet. And since we do not explicitly test Visual Studio 2013 anymore, it might be that some C++11 or C++14 language feature that we are using isn't supported by that version.

**At the moment, we therefore highly recommend using Visual Studio 2015.** In case you want to or have to use another version, make sure you replace any reference to Visual Studio 2015 in this guide with the appropriate reference for the version that you actually are using; and prepare having to do manual corrections!

## Prerequisites
* [Visual Studio 2015](https://www.visualstudio.com/de/vs/older-downloads) (Community Edition is sufficient)
* [Windows 8.1 SDK](https://developer.microsoft.com/en-us/windows/downloads/windows-8-1-sdk) (typically installed already by the Visual Studio installer!)
* [CMake](http://www.cmake.org/cmake/resources/software.html) (>= 3.1.x required for VS2015 generator)
* [git](https://git-scm.com/download/win)
* OpenCL SDK - choose any OpenCL/GPU development kit, e.g. from AMD (http://developer.amd.com/tools-and-sdks/opencl-zone/amd-accelerated-parallel-processing-app-sdk/), Intel (https://software.intel.com/en-us/intel-opencl) or Nvidia CUDA SDK (https://developer.nvidia.com/cuda-downloads). You will only need the OpenCL headers and library, so the CLHPP from Khronos (https://github.com/KhronosGroup/OpenCL-CLHPP) should also be enough, but you would have to build that yourself.
* Qt, ITK, VTK (installation/build described below)
* optional: ASTRA Toolbox, eigen, HDF5 (also described below)

For the libraries below, we usually try to support the latest versions. If those don't work for you, check [our list of supported operating systems, library versions and tools](Compatibility)!

## Qt

Two options can be used:
* Pre-built binaries (recommended)
* Building from source

### Pre-built binaries
Pre-built binaries are available directly from [the Qt project download site](https://www.qt.io/download-open-source/#section-2). You can use either the online or the offline installer.
**Note:**
* For Qt releases up to 5.8, there are separate installers for each build; in case you use one of those, make sure you pick the one fitting for the Visual Studio version you are developing under; in our example case used throughout this guide, this is Visual Studio 2015, 64 bit - you should download and install the file qt-opensource-windows-x86-msvc2013_64-x.y.z.exe (with x.y.z being the Qt version you chose).
* Starting with version 5.9, Qt provides only the online and offline installer programs, which both offer multiple builds of Qt for installation. In the install wizard, make sure to check the box for the fitting build for the Visual Studio version you are using; in our example case used throughout this guide, this is Visual Studio 2015, 64 bit (named "msvc2015 64-bit" in the installer); for open_iA, you don't need to install anything else (meaning you can uncheck all other checkboxes, unless you need these options for something else).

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
* Extract files to some directory (Qt-src-dir, e.g. `C:\Tools\qt\src-5.6.0`)
* Delete the qtwebengine" folders to not build them (as well as "qtwebkit" and "qtwebkit-examples" in versions < 5.6, they are NOT required).
* Set `QMAKESPEC` environment variable in system settings, `QMAKESPEC=win32-msvc2015`
* Create a new bin directory (Qt-bin-dir, e.g. `C:\Tools\qt\bin-vs2015-5.6.0`)
* Start->All Programs->Visual Studio 2015->Visual Studio Tools->Windows Desktop Command Prompts->VS2015 x64 Native Tools Command Prompt
* Change Directory to Qt-bin-dir, e.g. `cd C:\Tools\qt\bin-vs2015-5.6.0`
* Run `Qt-src-dir\configure -opensource -confirm-license -nomake examples -nomake tests -opengl desktop -mp`.
* If there are problems, the tool should tell you which dependencies are missing; fix them and re-run configure as in step above until no more errors occur.
* Run `nmake`
* If no errors occured, Qt is built and ready to use
* To gain disk space after the build is finished, you can delete the intermediate build files. In a bash shell (e.g. the git bash), type:
```
$ cd Qt-bin-dir
$ find . -type d -and -name '.obj' | xargs rm -r
$ rm qtbase/qmake/*.obj
$ find . -type d -name '.pch' | xargs rm -r
```

### Qt VS Addin

To enable expansion of Qt types in Visual Studio debugger, you might want to install the latest Qt VS addin from here: https://visualstudiogallery.msdn.microsoft.com/c89ff880-8509-47a4-a262-e4fa07168408

For versions 2010 and 2013 of Visual Studio 2015, use the Visual Studio Addin from here: https://download.qt.io/official_releases/vsaddin/.

When trying to add a self-built out-of-source-build via Qt5 -> Qt Options in Visual Studio, you will get the message "This qt version uses an unsupported makefile generator (used: , supported MSVC.NET, MSBUILD)".
To fix this:
* Locate the "win32-msvc2015" folder, located in Qt-src-dir/qtbase/mkspecs/
* Copy it to Qt-bin-dir/qtbase/mkspecs/
* Edit the file Qt-bin-dir/qtbase/mkspecs/win32-msvc2015/qmake.conf
* Insert the following line at the end:
```
MAKEFILE_GENERATOR = MSBUILD
```

### Troubleshooting
* To clean and start the build anew:
  * there would be `nmake clean` - but I don't recommend it, it's very slow and doesn't seem to clean out everything
  * instead, if you do an out-of-source-build, as recommended above: simply delete the Qt-bin-dir!

* QtWebkit (Qt < 5.6), QtWebEngine: The QtWeb* Modules are very big, needs lots of time to build and are not necessarily needed for open\_iA to run. Therefore best skip this module and use your time for productive coding. Exclude them from build (as mentioned above).

* If building from git source and there are problems with init-repository (e.g. if it's interrupted):
  * remove the subdirectory causing the problems (in my case e.g. qtqa).
  * Then run again: `perl init-repository -f`
  * Quick way of cleaning (especially useful for in-source-builds):
    * In the command line or git bash, enter:
    * `git submodule foreach --recursive "git clean -dfx"`
    * This will remove everything which is not in the git repository, and it's much faster than nmake distclean)


## VTK
You have two options for how to retrieve the source:
* Use git sources (`git clone http://vtk.org/VTK.git`, typically you will want to use the "release" branch) 
* Use latest source zip from [http://www.vtk.org/VTK/resources/software.html VTK Downloads] (recommended and described here)

When using downloaded source zip:
* Extract zip to an arbitrary location vtk-src-dir (e.g. C:\Tools\vtk\src-7.0.0). Make sure that the full path you choose for vtk-src-dir (and vtk-bin-dir, below) is not too long, otherwise you might see errors regarding the command line for moc being to long (see also troubleshooting below).
* Run CMake
* Turn on advanced mode
* Specify source directory vtk-src-dir, and an arbitrary vtk-bin-dir (e.g. C:\Tools\vtk\bin-vs2015-7.0.0)
* Press "Configure"
* When asked, specify "Visual Studio 14 2015 Win64" as generator, leave "Use default native compilers" checked
* CMake options that need to be enabled (compared to the default configuration in VTK 7/8):
  * VTK_LEGACY_REMOVE
  * VTK_LEGACY_SILENT
  * Module_vtkGUISupportQt
  * Module_vtkGUISupportQtOpenGL
  * Module_vtkRenderingQt
  * Module_vtkViewsQt
* Set VTK_RENDERING_BACKEND to "OpenGL"
* Press "Configure" again. You will probably receive Qt-related errors regarding version 4 of Qt not being found or a wrong version of Qt having been found.
* Set VTK_Qt_VERSION to 5
* Press "Configure" again.
* If CMake couldn't determine your Qt 5 installation path, you will receive a corresponding error message. In that case, set `Qt5..._DIR` variables to the respective subpaths in Qt-bin-dir (e.g. `Qt5XML_DIR` to `C:/TOOLS/qt/bin-vs2015-5.6.0/qtbase/lib/cmake/Qt5Xml`).
* If cmake fails with some message about GlU32, gl32 or some other OpenGL related library (e.g.:):
  * `Failed to find "glu32" in "".`
  * Add a new variable "CMAKE_LIBRARY_PATH", and make it point to the Windows SDK 8.1 library dir, e.g.:
  * `CMAKE_LIBRARY_PATH=C:\Program Files (x86)\Windows Kits\8.1\Lib\winv6.3\um\x64`
  * Restart CMake, then the error should be gone
* When Configure runs through without errors, Generate
* Open vtk.sln in vtk-bin-dir in VS 2015, and build desired configuration(s) (for example Debug)

## ITK
You have two options for how to retrieve the source:
* Use git sources (`git clone http://itk.org/ITK.git`, typically you will want to use the "release" branch)
* Use latest source zip from [http://www.itk.org/ITK/resources/software.html ITK Downloads](recommended and described here)

When using downloaded source zip:
* Extract to an arbitrary location itk-src-dir (e.g. C:\Tools\itk\src-4.9.0). Make sure that the full path you choose for itk-src-dir (and itk-bin-dir, below) is not too long, otherwise you might see errors regarding the command line for moc being to long (see also troubleshooting below).
* Run CMake
* Specify source directory itk-src-dir, and an arbitrary itk-bin-dir (e.g. C:\Tools\itk\bin-vs2015-4.9.0)
* Press "Configure"
* When asked, specify "Visual Studio 14 2015 Win64" as generator, leave "Use default native compilers" checked
* Cmake options that need to be enabled (compared to the default configuration in ITK 4.12):
  * BUILD_SHARED_LIBS 
  * ITK_USE_GPU
  * Module_ITKReview
  * Module_ITKVtkGlue
  * In case you have enabled Module_SCIFIO, note that including this module might have side effects, such as getting an error message when loading files in open\_iA if SCIFIO_PATH environment variable is not set to point to the jar files required by it; see also the CMake warning open\_iA generates when building with ITK with SCIFIO enabled. Note that you do not need this flag to be enabled for open\_iA; so unless you are using the ITK build also for something else and need SCIFIO there, we recommend disabling the flag.
* Press "Configure". Depending on your system, it will result in an error regarding missing VTK or OpenCL libraries.
  * For VTK:
    * Set VTK_DIR to your vtk-bin-dir (this will also determine the VTK used for open\_iA).
    * Press "Configure" again. It should run through without errors regarding VTK.
  * For OpenCL:
    * Set OPENCL_INCLUDE_DIRS to the "include" subdirectory of the OpenCL SDK installation directory.
    * Set OPENCL_LIBRARIES to the "OpenCL.lib" situated inside the "lib" subfolder of the OpenCL SDK installation directory (choose the one from the x86_64 / x64 subfolder).
    * Press "Configure" again. It should run through without errors regarding OpenCL.
* Press "Generate".
* Open itk.sln in itk-bin-dir in VS 2015, and build desired configuration(s) (for example Debug).


## Eigen
*Optional* - only a soft requirement for SegmentationRandomWalker module; it works without Eigen, using vtk's vnl math libraries, but will be a bit faster with it.

* Download latest version from http://eigen.tuxfamily.org
* At the time of writing, eigen 3.2.8 is current (http://bitbucket.org/eigen/eigen/get/3.2.4.tar.bz2), the module was tested to work with this  version
* Extract the contents to a directory, e.g. C:\Tools\eigen-3.2.8
* This is a header-only library; there is no need to build it
* During open\_iA build, set EIGEN3_INCLUDE_DIR to this directory

## HDF5
*Optional* - required if you want to be able to read arbitrary HDF5 files (open\_iA > 2017.05).

* Download and install the appropriate binary version of the 1.10.x branch for your Windows version from here: https://www.hdfgroup.org/downloads/hdf5/

## ASTRA Toolbox
*Optional* - only required if you want to build and use the ASTRA Toolbox and its reconstruction methods from within open\_iA.

You have two options:
* You can use a pre-built version (download the MATLAB version from http://astra-toolbox.com/files/astra-1.8/astra-1.8-matlab-win-x64.zip), or
* You can build the library on your own (only recommended in case you want to debug into it)

Here's a short introduction into compiling this library (in case you chose option 1 above, no need to continue):
Building this library requires several other libraries: 
* NVidia CUDA SDK (install the version for your Windows version from https://developer.nvidia.com/cuda-downloads)
* boost (e.g. 1.64.0: https://dl.bintray.com/boostorg/release/1.64.0/source/boost_1_64_0.zip) 
  * To build, first execute  `bootstrap.bat`
  * Then, to build boost (with VS 2015) in 64 bit, open a Visual Studio 2015 command line ("VS2015 x64 Native Tools Command Prompt")
  * In that command prompt, execute this command:
	`b2 -j8 toolset=msvc-14.0 address-model=64 architecture=x86 link=static threading=multi runtime-link=shared --build-type=complete stage`
  * (Optional:) To verify that the built libs are 64 bit, use this command: `dumpbin /headers stage/libs/boost-xyz.lib | findstr machine` 
    * Make sure you replace "boost-xyzlib" with the actual name of one of the .lib files in the stage/libs directory
    * There should be some output (if there's none, the path to the .lib is probably not correct)
    * If there is output, and it shows "8664 machine (x64)" at least once, then the boost libraries were successfully built for 64 bit
  * see also: https://stackoverflow.com/a/43950508/671366 / https://stackoverflow.com/a/35223257/671366

* Download the latest version of the astra source code for windows from http://astra-toolbox.com (e.g. 1.8, http://astra-toolbox.com/files/astra-1.8/astra-1.8.zip) and extract to C:\Tools\astra
* Follow the (build instructions on the ASTRA Toolbox homepage)[http://astra-toolbox.com/docs/install.html#windows-from-source-using-visual-studio-2015], except that in Visual Studio, only build the astra_vc14 project (clarification for the boost directions: you should copy the "boost" subdirectory from the boost source zip to the directory "lib/include/", and the boost libraries (.lib files you built before) to "lib/x64" instead of bin/x64.


## open\_iA
* Clone from source (https://github.com/3dct/open_iA.git) into an arbitrary source directory open\_iA-src-dir, e.g. C:\Tools\open\_iA\src. Make sure that the full path you choose for vtk-src-dir (and vtk-bin-dir, below) is not too long, otherwise you might see errors regarding the command line for moc being to long (see also troubleshooting below).
* Run CMake
* Specify source directory open\_iA-src-dir, and an arbitrary open\_iA-bin-dir (e.g. C:\Tools\open\_iA\bin-vs2015)
* Press "Configure".
* When asked, specify "Visual Studio 14 2015 Win64" as generator, leave "Use default native compilers" checked. You will receive an error that CMake couldn't find ITK.
* Set ITK_DIR to itk-bin-dir
* Press "Configure" again.
* If CMake couldn't determine your Qt installation path, you will receive a corresponding error message. In that case, set Qt5..._DIR variables to the respective subpaths in Qt-bin-dir (e.g. Qt5XML_DIR to C:/TOOLS/qt/bin-vs2015-5.6.0/qtbase/lib/cmake/Qt5Xml).
* If you want to be able to load HDF5 files, set HDF5_DIR to the directory where you installed it (see the section on HDF5 above), in case it doesn't find it automatically (you will notice whether it has been found or not in the message section in the lower part of CMake: In case it hasn't been found, it will print there: "Could NOT find HDF5 (missing: HDF5_DIR)").
* Press "Configure". It should run through without errors.
* Enable any modules you want to build (the Module_xyz flags). These Modules contain the [Filters](https://github.com/3dct/open_iA/wiki/Filters) and [Tools](https://github.com/3dct/open_iA/wiki/Tools) that make up much of the functionality of open\_iA. In case you want to build all modules, you can simply enable the MODULES_BUILD_ALL flag (note that once you have enabled that, you need to disable it again manually before you can disable other modules!)
  * If you enable the Random Walker segmentation module (Module_SegmentationRandomWalker), and want to improve performance, set EIGEN3_INCLUDE_DIR to the place where you extracted the archive downloadable from the [Eigen library homepage](http://eigen.tuxfamily.org); see also the section on Eigen above.
  * If you enable the ASTRA Toolbox module (Module_AstraReconstruction flag), you have to set the ASTRA_TOOLBOX_DIR to the base directory of your ASTRA Toolbox installation / build.
* Press "Configure". it should run through without errors.
* Press "Generate".
* Open "open\_iA.sln" in open\_iA-bin-dir in VS 2015, and build desired configuration(s) (for example Debug)


## Troubleshooting

* During the vtk/itk/open_iA build process, you get an error for `moc.exe`, which looks something like this: `AutoMoc : error : moc process failed for`
  * This is due to a too long path name in one or all of the vtk/itk/open_iA binary or source directories.
  * The only currently known workaround is to use shorter folder names for the source and binary directories.

* uic.exe fails with error 0xc00000135:
  * probably uic.exe fails to find icu dlls. try to start it from explorer and see error message
  * Note: Only webkit (and maybe webengine?) uses ICU. So this is an indicator that you have built those. You might want to consider doing a new build without them.
  * solution: add ICU library to path, or build again without QtWebKit
  * see also http://stackoverflow.com/questions/15953310/what-does-set-path-path-mean-in-a-windows-shell-script-and-how-can

* When running open\_iA, you get one of the following error messages: "Procedure entry point ... was not found in the DLL ... " or "This program can't start because some-dll-file is missing from your computer..."
  * In case this happens when you run open_iA.exe directly from the explorer / from the command line: open\_iA must be deployed first before it can be run directly. You have two options:
      * Use cpack to easily create an installer package. See our page on [Creating an installer package](https://github.com/3dct/open_iA/wiki/Building-open_iA#creating-an-installer-package) for information on how to deploy open\_iA.
      * You could copy the Qt/VTK/ITK dll files mentioned in the error message from their respective binary directories (make sure you choose the appropriate configurations) to the same folder as open\_iA.exe.
  * In case this happens when starting open\_iA from Visual Studio: The problem is that CMake should create a configuration file for Visual Studio that specifies the paths of all required libraries in the first successful configure run, but apparently this has failed here. Solution:
    * If the open\_iA solution is opened in Visual Studio, close it
    * Go to open\_iA-bin-dir, remove the file ALL_BUILD.vcxproj.user
    * Go to the subdirectory "gui" of the open\_iA-bin-dir folder, and remove the file open_iA.vcxproj.user
    * Open CMake, enter your open\_iA-bin-dir under "Where to build the binaries"
    * Press "Configure"
    * Make sure that the files you deleted in step 2 and 3 were recreated
    * Open "open\_iA.sln" in open\_iA-bin-dir in Visual Studio 2015
    * You can check whether the paths were properly set:
      * Go to the ALL_BUILD or open_iA project
      * Right click on the project, select "Properties"
      * Select "Debugging" on the left
      * Make sure the appropriate configuration (i.e. the one you tried to start before) is selected in the dropdown on top (e.g. Debug)
      * Check the "Environment" entry. There you should see an assignment to PATH, containing a semicolon-separated list of library paths, containing at least your VTK, ITK and Qt library paths.
    * open_iA should now start fine when started from Visual Studio.

* When running open\_iA, you get an error message: "This application failed to start because it could not find or load the Qt platform plugin 'windows'. Reinstalling the application may fix this problem." 
  * Qt related problem which might occour if open\_iA was not built on the same machine (e.g. copied from another)
  * Solution: (**note:** see point above before trying this!
    * create new folder where open\_iA.exe is located named 'platforms'
    * copy qwindows.dll and qwindowsd.dll from Qt-bin-dir/qtbase/plugins/platforms into this folder
