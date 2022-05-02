Up to [Build Environment](Building-open_iA).

The easiest way to set up a working build environment for open_iA in an *automated fashion* is through using [our superbuild](https://github.com/3dct/open_iA-superbuild).
In contrast, this document provides detailed instructions on how to *manually* set up a build environment for open\_iA on Windows with Visual Studio. 

## Prerequisites
* [Visual Studio](https://www.visualstudio.com) (Community Edition is sufficient, see below on version guidance)
* Windows SDK (e.g. [8.1](https://developer.microsoft.com/en-us/windows/downloads/windows-8-1-sdk) (typically installed already by the Visual Studio installer!)
* [CMake](http://www.cmake.org/cmake/resources/software.html) (>= 3.14.x required for latest sources)
* [git](https://git-scm.com/download/win)
* OpenCL, Qt, ITK, VTK (installation/build described below)
* optional (also described below): ASTRA Toolbox + CUDA, eigen, HDF5, OpenVR, onnx runtime

For these libraries, we usually try to support the latest versions. If those don't work for you, check [[our compatibility list|Compatibility]]!

## Visual Studio
### Which version should I pick?
open\_iA should compile fine under Visual Studio 2019 and 2019. Older versions are not actively used anymore and might therefore fail in compiling newer developments which start to use newer C++ (14, 17, 20, ...) features. The version of Visual Studio to choose is also very important to consider in case you want to use any module requiring CUDA (AstraReconstruction and AI, currently):

- First, make sure to choose a version of Visual Studio supported by the CUDA toolkit version
  you are using. For example, NVidia CUDA SDK 9.2 is only compatible with [Visual Studio 2017
  version 15.6.x](https://docs.microsoft.com/en-us/visualstudio/productinfo/installing-an-earlier-release-of-vs2017),
  but not with Visual Studio 2017 version 15.7.x or later! Unfortunately, there does not seem to be a
  table listing the compatibility of CUDA SDKs and Visual Studio versions; the [NVIDIA support
  pages](https://docs.nvidia.com/cuda/cuda-installation-guide-microsoft-windows/index.html)
  only include information on the latest CUDA version. Later CUDA versions seem to have somewhat relaxed
  these restrictions, but we still recommend to carefully check any requirements.

- In case you are thinking about building the **ASTRAReconstruction** module, consider that
  the official source code releases are tailored for Visual Studio 2019 and CUDA 10.2. You
  can of course adapt them to another Visual Studio / CUDA version (and the
  [open_iA superbuild](https://github.com/3dct/open_iA-superbuild) already contains adaptive
  patches that do this, but they might not work in all situations).
 
- In case you are building the **AI module** with CUDA backend, you will want to make sure that
  the CUDA and cuDNN library versions you are using are compatible with the one that the onnx runtime was built
  against, see [its requirement table](https://onnxruntime.ai/docs/execution-providers/CUDA-ExecutionProvider.html#requirements).

Long story short: If you want to build all modules, it is currently recommended to use
Visual Studio 2019 with CUDA 10.2, cuDNN 8.0.3, and onnx runtime 1.6.0.

### Installation

Make sure that the "Desktop Development with C++" workload is selected for installation.

## Qt
Typically you will want to use the pre-built binaries, see below. Only in very rare cases (when you're e.g. building with a Visual Studio version unsupported by Qt) you need to [[build Qt from source|Qt build from source]].

### Pre-built binaries
Pre-built binaries are available directly from [the Qt project download site](https://www.qt.io/download-open-source/#section-2). You can use either the online or the offline installer.
**Note:** Starting with version 5.9, Qt provides only the online and offline installer programs, which both offer multiple builds of Qt for installation. In the install wizard, make sure to check **only** the box for the fitting build for the Visual Studio version you are using. If you don't uncheck the myriad other available builds (mingw, android, etc.), you will end up with an unnecessarily huge Qt installation folder. In our example case used throughout this guide, this is Visual Studio 2015, 64 bit (named "msvc2015 64-bit" in the installer); for open_iA, you don't need to install anything else.

### Qt VS Addin
To enable expansion of Qt types in Visual Studio debugger, you might want to install the latest Qt VS addin from here: https://visualstudiogallery.msdn.microsoft.com/c89ff880-8509-47a4-a262-e4fa07168408
For Visual Studio 2019, the Qt addin directly available in its extension menu works just fine.

For versions 2010 and 2013 of Visual Studio, use the Qt Addin from here: https://download.qt.io/official_releases/vsaddin/.

## VTK
See [[Build Instructions VTK]].

## OpenCL
*Optional* - only required for the GPU-accelerated versions of some filters in ITK (which are used in open\_iA if available), as well as for the [[DreamCaster]] module. See [[Build Instructions OpenCL]].

## ITK
See [[Build Instructions ITK]].


## Eigen
*Optional* - only a soft requirement for SegmentationRandomWalker module; it works without Eigen, using vtk's vnl math libraries, but will be a bit faster with it.

* Download latest version from the [Eigen page](http://eigen.tuxfamily.org).
* Extract the contents to a directory, e.g. C:\Tools\eigen-3.3.4
* This is a header-only library; there is no need to build it.
* During open\_iA build, set EIGEN3_INCLUDE_DIR to this directory (eigen extracts its own subfolder, e.g. `eigen-eigen-5a0156e40feb` for version 3.3.4; you can of course rename this folder, just make sure the directory you use as EIGEN3_INCLUDE_DIR is the topmost one from the zip file that contains a `README.md`).

## HDF5
*Optional* - required if you want to be able to read arbitrary HDF5 files (open\_iA >= 2017.11).

* In the following we only list the essential build steps. For more detailed information, please refer to the [HDF5 group's support page on CMake build instructions](https://confluence.hdfgroup.org/display/support/Building+HDF5+with+CMake)
* Prerequisites: [NSIS (Nullsoft Scriptable Installer System)](http://nsis.sourceforge.net) must be installed.
* Go to the [HDF5 group download page](https://confluence.hdfgroup.org/display/support/Downloads), click on the latest 1.10.x release there in the "Looking for a specific release?" section (e.g. 1.10.2), there download respective CMake source bundle (e.g. CMake-hdf5-1.10.2.zip).
* Unpack this zip file into a directory of your choice.
* Find the build script for your operating system and build environment. On Windows, for Visual Studio 2015 64 bit, this is build-VS2015-64.bat
* Uncomment two lines in HDF5options.cmake; change

    `#set (ADD_BUILD_OPTIONS "${ADD_BUILD_OPTIONS} -DBUILD_SHARED_LIBS:BOOL=OFF")`
  to 

    `set (ADD_BUILD_OPTIONS "${ADD_BUILD_OPTIONS} -DBUILD_SHARED_LIBS:BOOL=OFF")`

  as well as

    `#set(ADD_BUILD_OPTIONS "${ADD_BUILD_OPTIONS} -DBUILD_TESTING:BOOL=OFF")`
  to

    `set(ADD_BUILD_OPTIONS "${ADD_BUILD_OPTIONS} -DBUILD_TESTING:BOOL=OFF")`

  Note that for versions prior to 2018.12, HDF5 was linked dynamically; there you should not uncomment the `SHARED_LIBS` line; you might want to add `STATIC_ONLY=NO` to the build options in build script. The line will then probably read like this: `ctest -S HDF5config.cmake,BUILD_GENERATOR=VS201564,STATIC_ONLY=NO -C Release -V -O hdf5.log`
* Execute the build script, the library will be built
* Find the generated installer. This is an executable file, e.g. HDF5-1.10.1-win64.exe
* Run the installer
* Note down the location where you install the library, you later have to add the 'cmake/hdf5' subdirectory of the install location as 'HDF5_DIR' during CMake-Configuration of open_iA

## ASTRA Toolbox
*Optional* - only required if you want to build and use the ASTRA Toolbox and its reconstruction methods from within open\_iA.

Building this library requires several other libraries:
* NVidia CUDA SDK (install the version for your Windows version from https://developer.nvidia.com/cuda-downloads)
* boost (e.g. 1.64.0: https://dl.bintray.com/boostorg/release/1.64.0/source/boost_1_64_0.zip) 
  * To build, first execute  `bootstrap.bat`
  * Then, to build boost (with VS 2015) in 64 bit, open a Visual Studio 2015 command line ("VS2015 x64 Native Tools Command Prompt")
  * In that command prompt, execute this command:
	`b2 -j8 toolset=msvc-14.0 address-model=64 architecture=x86 link=static threading=multi runtime-link=shared --build-type=complete stage`
  * (Optional:) To verify that the built libs are 64 bit: 
    * In the command prompt opened before, use this command: `dumpbin /headers stage/lib/boost-xyz.lib | findstr machine` 
    * Make sure you replace "boost-xyz.lib" with the actual name of one of the .lib files in the stage/lib directory (e.g. libboost_chrono-vc140-mt-1_64.lib for version 1.64 of boost and version 2015 of visual studio)
    * There should be some output (if there's none, the path to the .lib is probably not correct)
    * If there is output, and it shows "8664 machine (x64)" at least once, then the boost libraries were successfully built for 64 bit
  * see also: https://stackoverflow.com/a/43950508/671366 / https://stackoverflow.com/a/35223257/671366

* Download the latest version of the astra source code for windows from http://astra-toolbox.com (e.g. 1.8, http://astra-toolbox.com/files/astra-1.8/astra-1.8.zip) and extract to C:\Tools\astra
* Follow the [build instructions on the ASTRA Toolbox homepage](http://astra-toolbox.com/docs/install.html#windows-from-source-using-visual-studio-2015), except that in Visual Studio, only build the astra_vc14 project.

**Note:** To properly run with larger datasets, currently the GPU timeout has to be increased. See e.g. https://stackoverflow.com/a/17187135/671366 for details. In short, add a DWORD key named `TdrDelay` in the registry under `HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\GraphicsDrivers`, and enter some numeric value, which is the new timeout in seconds (default is 2, try e.g. 30 or 60). You'll have to restart your Windows for this change to be effective.

## OpenVR
*Optional* - only required if you want to build the VR module.

- Download and install Steam from https://store.steampowered.com/
- Start Steam, login or create account
- In the "Library", there should be an entry "SteamVR" in the list on the left -> Install
- You'll also require the [OpenVR SDK](https://github.com/ValveSoftware/openvr/releases) for the [VTK Build](Build-Instructions-VTK) and the open_iA build (see below).

## onnx runtime
* Optional* - only required if you want to build the AI module.

- Download and extract an [onnx runtime release](https://github.com/microsoft/onnxruntime/releases) (**Note:** Currently, we recommend choosing the version with CUDA backend (packages with "gpu" in the name), since DirectML support seems limited to cutting-edge Windows versions.
- Make sure that you use a matching CUDA and Visual Studio version (see [Which version of Visual Studio should I pick?](#which-visual-studio-version-should-i-pick) above).

## open\_iA
* Clone from source (https://github.com/3dct/open_iA.git) into an arbitrary source directory open\_iA-src-dir, e.g. C:\Tools\open\_iA\src. Make sure that the full path you choose for vtk-src-dir (and vtk-bin-dir, below) is not too long, otherwise you might see errors regarding the command line for moc being to long (see also troubleshooting below).
* Run CMake
* Specify source directory open\_iA-src-dir, and an arbitrary open\_iA-bin-dir (e.g. C:\Tools\open\_iA\bin-vs2015)
* Press "Configure".
* When asked, specify "Visual Studio 14 2015 Win64" as generator, leave "Use default native compilers" checked. You will receive an error that CMake couldn't find ITK.
* Set ITK_DIR to itk-bin-dir
* Press "Configure" again.
* You might receive an error message that Qt5_DIR couldn't be determined. In that case, set the `Qt5_DIR` variable to the `version/buildtype/lib/cmake/Qt5` sub-directory of the Qt installation folder (with Qt 5.9.x and the Visual Studio 2015 64 bit build installed, this would be Qt-installation-dir/5.9/msvc2015_64/lib/cmake )
* If you want to be able to load HDF5 files, set HDF5_DIR to the 'cmake' subdirectory of where you installed the HDF5 library (see the section on HDF5 above).
* Press "Configure". It should run through without errors.
* Enable any modules you want to build (the Module_xyz flags). These Modules contain the [[Filters]] and [[Tools]] that make up much of the functionality of open\_iA. In case you want to build all modules, set the `openiA_BUILD_ALL_MODULES` flag (see the [Build Options](Build-Options-open_iA)).
  * If you enable the Random Walker segmentation module (Module_SegmentationRandomWalker), and want to improve performance, set `EIGEN3_INCLUDE_DIR` to the place where you extracted the archive downloadable from the [Eigen library homepage](http://eigen.tuxfamily.org); see also the section on Eigen above.
  * If you enable the ASTRA Toolbox module (Module_AstraReconstruction flag), you have to set the `ASTRA_TOOLBOX_DIR` to the base directory of your ASTRA Toolbox build.
  * If you enable the VR module, or if VTK was build with `VTK_MODULE_ENABLE_VTK_RenderingOpenVR` (VTK >= 9) or `Module_vtkRenderingOpenVR` (VTK < 9):
    * For VTK < 9: Set `OPENVR_ROOT_DIR` to where you extracted the OpenVR SDK, e.g. C:/Tools/openvr-1.3.22
    * For VTK >= 9: Set `OpenVR_INCLUDE_DIR` and `OpenVR_LIBRARY` (See [[Build Instructions VTK]] for details).
* Press "Configure". it should run through without errors.
* Press "Generate".
* Open "open\_iA.sln" in open\_iA-bin-dir in VS 2015, and build the desired configuration(s) (for example Debug).

## Additional open_iA build options
See [[Build Options open_iA]].

## Troubleshooting

* If you get an error that some vtk or itk lib is not found, check the project properties. If they contain the referenced lib without a path (in the project properties, under Linker->Input->Additional Dependencies), then the respective lib bin directory has become corrupted. You will have to remove it and start the build for that library and all depending libraries from scratch (i.e. if it happens for VTK, rebuild VTK and ITK).

* In case CMake or the build report some problem with any path or file specified in the CMake interface - Make sure to use correct slashes in all file/folder paths you enter in CMake - CMake expects forwards slashes ("/") instead of backslashes in path names.

* During the vtk/itk/open_iA build process, you get an error for `moc.exe`, which looks something like this: `AutoMoc : error : moc process failed for`
  * This is due to a too long path name in one or all of the vtk/itk/open_iA binary or source directories.
  * The only currently known workaround is to use shorter folder names for the source and binary directories.

* During the vtk build, CMake might fail with some message about GlU32, gl32 or some other OpenGL related library (e.g.:):
  * `Failed to find "glu32" in "".`
  * Add a new variable "CMAKE_LIBRARY_PATH", and make it point to the Windows SDK 8.1 library dir, e.g.:
  * `CMAKE_LIBRARY_PATH=C:\Program Files (x86)\Windows Kits\8.1\Lib\winv6.3\um\x64`
  * Restart CMake, then the error should be gone

* During a build in Visual Studio, uic.exe fails with error 0xc00000135:
  * Probably uic.exe fails to find icu dlls. try to start it from explorer and see error message
  * Note: Only webkit (and maybe webengine?) uses ICU. So this is an indicator that you have built those. You might want to consider doing a new build without them.
  * Solution: add ICU library to path, or build again without QtWebKit
  * See also http://stackoverflow.com/questions/15953310/what-does-set-path-path-mean-in-a-windows-shell-script-and-how-can

* When running open\_iA, you get one of the following error messages: "Procedure entry point ... was not found in the DLL ... " or "This program can't start because some-dll-file is missing from your computer..."
  * In case this happens when you run open_iA.exe directly from the explorer / from the command line: open\_iA must be deployed first before it can be run directly. You have two options:
      * Use cpack to easily create an installer package. See the section [Creating an installer package](https://github.com/3dct/open_iA/wiki/Building-open_iA#creating-an-installer-package) for information on how to deploy open\_iA.
      * You could copy the Qt/VTK/ITK dll files mentioned in the error message from their respective binary directories (make sure you choose the appropriate configurations) to the same folder as open\_iA.exe.
  * In case this happens when starting open\_iA from Visual Studio: The problem is that CMake should create a configuration file for Visual Studio that specifies the paths of all required libraries in the first successful configure run, but apparently this has failed here. Solution:
    * If the open\_iA solution is opened in Visual Studio, close it.
    * Go to open\_iA-bin-dir, remove the file `ALL_BUILD.vcxproj.user`
    * Go to the subdirectory "gui" of the open\_iA-bin-dir folder, and remove the file `open_iA.vcxproj.user`
    * Go to the subdirectory "cmd" of the open\_iA-bin-dir folder, and remove the file `open_iA_cmd.vcxproj.user`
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
  * Solution: (**note:** see point above before trying this!)
    * Create new folder where open\_iA.exe is located named 'platforms'
    * Copy qwindows.dll and qwindowsd.dll from Qt-installation-dir/qtbase/plugins/platforms into this folder

* In case of a `fatal error C1090: PDB API call failed, error code '3'` error in ITK build, see [our ITK page](https://github.com/3dct/open_iA/wiki/Build-Instructions-ITK#building).