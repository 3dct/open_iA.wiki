The easiest way to set up a working build environment for open_iA is through [our superbuild](https://github.com/3dct/open_iA-superbuild).

This document provides detailed instructions on how to manually set up a build environment for open\_iA on Windows with Visual Studio.

## Prerequisites
* [Visual Studio 2015](https://www.visualstudio.com/de/vs/older-downloads) (Community Edition is sufficient)
* Windows SDK (e.g. [8.1](https://developer.microsoft.com/en-us/windows/downloads/windows-8-1-sdk) (typically installed already by the Visual Studio installer!)
* [CMake](http://www.cmake.org/cmake/resources/software.html) (>= 3.1.x required for VS2015 generator)
* [git](https://git-scm.com/download/win)
* OpenCL, Qt, ITK, VTK (installation/build described below)
* optional: ASTRA Toolbox + CUDA, eigen, HDF5, OpenVR (also described below)

For the libraries below, we usually try to support the latest versions. If those don't work for you, check [[our list of supported operating systems, library versions and tools|Compatibility]]!

### Which Visual Studio version should I pick?
This guide refers to [Visual Studio version 2015](https://my.visualstudio.com/Downloads?q=visual%20studio%202015&wt.mc_id=o~msft~vscom~older-downloads), even though the open\_iA core and most modules will also build with Visual Studio 2013 and 2017. Since we do not explicitly test Visual Studio 2013 anymore, it might be that some C++11 or C++14 language feature that we are using isn't supported by that version.

**At the moment, we therefore recommend to use Visual Studio 2015.** In case you want to or have to use another version, make sure you replace any reference to Visual Studio 2015 in this guide with the appropriate reference for the version that you actually are using; and prepare having to do manual corrections!

**Note:** In case you are thinking about building the ASTRA module, make sure to choose a version of Visual Studio supported by the CUDA toolkit! This is currently for example not the case for the newest Visual Studio version - NVidia CUDA SDK 9.2 is only compatible with [Visual Studio 2017 version 15.6.x](https://docs.microsoft.com/en-us/visualstudio/productinfo/installing-an-earlier-release-of-vs2017), but not with the latest 15.7.x versions! 

## Qt
Typically you will want to use the pre-built binaries, see below. Only in very rare cases (when you're e.g. building with a Visual Studio version unsupported by Qt) you need to [[build Qt from source|Qt build from source]].

### Pre-built binaries
Pre-built binaries are available directly from [the Qt project download site](https://www.qt.io/download-open-source/#section-2). You can use either the online or the offline installer.
**Note:**
* For Qt releases up to 5.8, there are separate installers for each build; in case you use one of those, make sure you pick the one fitting for the Visual Studio version you are developing under; in our example case used throughout this guide, this is Visual Studio 2015, 64 bit - you should download and install the file qt-opensource-windows-x86-msvc2015_64-x.y.z.exe (with x.y.z being the Qt version you chose).
* Starting with version 5.9, Qt provides only the online and offline installer programs, which both offer multiple builds of Qt for installation. In the install wizard, make sure to check the box for the fitting build for the Visual Studio version you are using; in our example case used throughout this guide, this is Visual Studio 2015, 64 bit (named "msvc2015 64-bit" in the installer); for open_iA, you don't need to install anything else (meaning you can uncheck all other checkboxes, unless you need these options for something else).

### Qt VS Addin
To enable expansion of Qt types in Visual Studio debugger, you might want to install the latest Qt VS addin from here: https://visualstudiogallery.msdn.microsoft.com/c89ff880-8509-47a4-a262-e4fa07168408

For versions 2010 and 2013 of Visual Studio 2015, use the Visual Studio Addin from here: https://download.qt.io/official_releases/vsaddin/.

## VTK
* Download the latest release source zip from [VTK Downloads](http://www.vtk.org/VTK/resources/software.html).
* Extract zip to an arbitrary location vtk-src-dir (e.g. C:\Tools\vtk\src-8.1.1). Make sure that the full path you choose for vtk-src-dir (and vtk-bin-dir, below) is not too long, otherwise you might see errors regarding the command line for moc being to long (see also troubleshooting below).
* Run CMake
* Turn on advanced mode
* Specify source directory vtk-src-dir, and an arbitrary vtk-bin-dir (e.g. C:\Tools\vtk\bin-8.1.1)
* Press "Configure"
* When asked, specify "Visual Studio 14 2015 Win64" as generator, leave "Use default native compilers" checked
* CMake options that need to be enabled:
  * BUILD_SHARED_LIBS
  * VTK_LEGACY_REMOVE (enable this flag on VTK > 8 if you are building open_iA >= 2018.12 and OpenGL2 as VTK_RENDERING_BACKEND - older versions require QVTKWidget(2))
  * VTK_LEGACY_SILENT (only enable this flag on VTK < 8 or VTK >= 8.2, it causes problems on 8.1.x)
  * Module_vtkGUISupportQt
  * Module_vtkGUISupportQtOpenGL
  * Module_vtkRenderingOpenVR (if you plan to build the VR module; see also OpenVR section)
  * Module_vtkRenderingQt
  * Module_vtkViewsQt
* Set VTK_RENDERING_BACKEND to "OpenGL2" (for versions <= 2018.05, use OpenGL backend)
* Press "Configure" again. You will probably receive Qt-related errors regarding version 4 of Qt not being found or a wrong version of Qt having been found.
* Set VTK_Qt_VERSION to 5
* Press "Configure" again.
* You might receive an error message that Qt5_DIR couldn't be determined. In that case, set the `Qt5_DIR` variable to the `version/buildtype/lib/cmake/Qt5` sub-directory of the Qt installation folder (with Qt 5.9.x and the Visual Studio 2015 64 bit build installed, this would be Qt-installation-dir/5.9/msvc2015_64/lib/cmake )
* When Configure runs through without errors, press "Generate".
* Open vtk.sln in vtk-bin-dir in VS 2015, and build desired configuration(s) (for example Debug)

## OpenCL
For OpenCL, you have to options:

### OpenCL option 1: Vendor SDK
If you only want to build for the machine you are currently running (or similar machines with the same graphics card vendor), you can choose the OpenCL/GPU development kit from the respective hardware vendor:

* [AMD OpenCL SDK](https://github.com/GPUOpen-LibrariesAndSDKs/OCL-SDK/releases) - though it seems that AMD has somehow stopped its OpenCL support or is at least not providing any updates anymore, and isn't caring to point developers where they should go instead. Recommended: Use Option 2 below.
* Intel (https://software.intel.com/en-us/intel-opencl)
* Nvidia CUDA SDK (https://developer.nvidia.com/cuda-downloads).

Install the respective SDK.
When configuring open_iA later (see open_iA section below), you will need to point CMake to the OpenCL header files (typically an `include` subfolder of the SDK installation folder) as well as the "OpenCL.lib" library file inside the  SDK installation folder.

### OpenCL option 2: ICD Loader
The second option is slightly more complicated, but in the end you get an open_iA binary which can use existing OpenCL capabilities on any hardware. You will have to build the OpenCL ICD loader from the Khronos Group, which in short will be explained here:
- Clone or download the ICD Loader (https://github.com/KhronosGroup/OpenCL-ICD-Loader)
- Clone or download the C OpenCL headers (https://github.com/KhronosGroup/OpenCL-Headers)
  - copy the "CL" directory from this download into "inc" subdirectory of the folder where you cloned/extracted the ICD Loader
- Clone or download the C++ OpenCL headers (https://github.com/KhronosGroup/OpenCL-CLHPP)
  - These headers need to be built.
  - As prerequisite, install python and make sure it is on the PATH (i.e. when starting a command prompt and entering "python --version" followd by <ENTER>, you should get version output about python)
  - Start CMake, with the downloaded CLHPP folder as source, and some empty folder as binary folder
  - For our purposes, you can uncheck "BUILD_DOCS", "BUIDL_EXAMPLES" and "BUILD_TESTS"
  - Finish configuration and generation in CMake
  - Open generated project in build tool (e.g. Visual Studio)
  - Build the solution
  - Make sure that the include/CL subfolder of the selected binary folder contains cl.hpp as well as cl2.hpp (if it doesn't contain one of them, check the output of the build process for errors)
  - Copy the content of the include/CL subfolder of the selected binary folder into the CL folder created when copying the C OpenCL headers (i.e. in the inc/CL subfolder of the ICD-Loader source folder)
- To build the ICD Loader library:
  - Start CMake, with the downloaded ICD Loader folder as source, and some empty folder as binary folder
  - When asked for the generator, make sure to select "x64" in the "Platform" combo box.
  - For our purposes, you can uncheck "BUILD_TESTS", but make sure "BUILD_SHARED_LIBS" is checked.
  - Finish configuration and generation in CMake
  - Open generated project in build tool (e.g. Visual Studio)
  - Build the solution.

You can now use the "inc" folder in the ICD-Loader source directory as OpenCL_INCLUDE_DIRS as well as e.g. the Release/OpenCL.lib as OPENCL_LIBRARIES when building ITK and open_iA. The resulting build should be independent of which vendor's OpenCL compute capabilities are available.

## ITK
* Download the latest release source zip from [ITK Downloads](http://www.itk.org/ITK/resources/software.html)
* Extract to an arbitrary location from now on referred to as itk-src-dir (e.g. C:\Tools\itk\src-4.13.0). Make sure that the full path you choose for itk-src-dir (and itk-bin-dir, below) is not too long, otherwise you might see errors regarding the command line for moc being to long (see also troubleshooting below).
* In case you (have to) use an ITK version before 4.12, check the [[ITK build fixes]] page.
* Run CMake.
* Specify itk-src-dir as source directory, and an arbitrary itk-bin-dir (e.g. C:\Tools\itk\bin-vs2015-4.13.0)
* Press "Configure"
* When asked, specify "Visual Studio 14 2015 Win64" as generator, leave "Use default native compilers" checked
* Cmake options that need to be enabled (compared to the default configuration in ITK 4.13.0):
  * BUILD_SHARED_LIBS 
  * ITK_USE_GPU (if you want to use GPU-accelerated versions of some filters)
  * Module_ITKReview
  * Module_ITKVtkGlue
  * Module_HigherOrderAccurateGradient (on some ITK versions this might require also enabling Module_SplitComponents)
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
    * In the command prompt opened before, use this command: `dumpbin /headers stage/libs/boost-xyz.lib | findstr machine` 
    * Make sure you replace "boost-xyz.lib" with the actual name of one of the .lib files in the stage/libs directory (e.g. libboost_chrono-vc140-mt-1_64.lib for version 1.64 of boost and version 2015 of visual studio)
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
- Download OpenVR SDK from https://github.com/ValveSoftware/openvr/releases (tested with 1.3.22)
- Extract, e.g. to C:/Tools/openvr-1.3.22
- In VTK (>= 7? tried with 8.2.0):
  - In CMake, enable Module_vtkRenderingOpenVR (only available if rendering backend in VTK is set to OpenGL2), configure
  - After (failing) configuring, set OPENVR_ROOT_DIR to where OpenVR is located, e.g. C:/Tools/openvr-1.3.22
  - Configure, generate, Build
- In open_iA:
  - CMake -> Configure
  - Set OPENVR_ROOT_DIR to where OpenVR, e.g. C:/Tools/openvr-1.3.22
  - Enable Module_VR
  - Configure, Generate, Build
  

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
* Enable any modules you want to build (the Module_xyz flags). These Modules contain the [[Filters]] and [[Tools]] that make up much of the functionality of open\_iA. In case you want to build all modules, set the `openiA_BUILD_ALL_MODULES` flag (see the notes on that in the "Additional open_iA build options" section below).
  * If you enable the Random Walker segmentation module (Module_SegmentationRandomWalker), and want to improve performance, set `EIGEN3_INCLUDE_DIR` to the place where you extracted the archive downloadable from the [Eigen library homepage](http://eigen.tuxfamily.org); see also the section on Eigen above.
  * If you enable the ASTRA Toolbox module (Module_AstraReconstruction flag), you have to set the `ASTRA_TOOLBOX_DIR` to the base directory of your ASTRA Toolbox build.
* Press "Configure". it should run through without errors.
* Press "Generate".
* Open "open\_iA.sln" in open\_iA-bin-dir in VS 2015, and build the desired configuration(s) (for example Debug).

## Additional open_iA build options

During CMake configuration, you can set some additional options:
* openiA_BUILD_ALL_MODULES: Disabled by default. When enabled, always all modules (all Module_ options) will be automatically enabled. Note that you need to disable this option if you want to disable any single module option!
* openiA_COMPRESS_PDB: Enabled by default, only available when building with Visual Studio. When enabled, .pdb files are generated as compressed file. This can save considerable disk space for the generated debbuger symbol (.pdb) files (reduction to approximately a third of the file size), but might lead to slightly slower debugging performance.
* openiA_TESTING_ENABLED: Disabled by default. When enabled, a few additional targets/projects are generated, such as "Nightly", "Experimental" and so on, which are used for building and running tests using CTest/CDash. Only enable this if you want to run CDash builds or the unit tests.
* BUILD_TESTING: Disabled by default, only available when the TESTING_ENABLED flag is enabled. When enabled, unit tests are created.
* openiA_TEST_ITK: Disabled by default, only available when the TESTING_ENABLED flag is enabled. This creates a special ITK test project.
* openiA_USE_COTIRE: Disabled by default. If enabled, the [COmpileTImeREducer](https://github.com/sakra/cotire/) cmake module will be used on all projects, which introduces precompiled headers. Supposed to reduce build times, but in our experiments improves full build times by only 12% and even slightly increases incremental build times, at the expense of a much larger build folder (~4GB vs. 640MB in a Release build).
* openiA_USE_IDE_FOLDERS: Enabled by default. When enabled, projects will be grouped into subfolders in the Visual Studio's Solution Explorer: _CMake and _CTest for CMake/CTest-specific projects, "Libraries" for toolkit libraries used in any of the moudles, "Modules" for Filter/Tool modules with functionality available directly in the GUI, and "Tests" for any kind of test projects, e.g. unit tests. The core library (open_iA_core) and the applications (open_iA and open_iA_cmd) will always be placed in the "root" folder.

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
