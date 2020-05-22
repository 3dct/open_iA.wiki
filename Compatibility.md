This page lists the versions of libraries and tools we used to build and test for recent open_iA releases.
Other versions might work, it is however possible that you encounter build problems.
In that case please switch to one of the library versions listed here.

# open_iA 2020.04

### Supported Build Tools
* Visual Studio 2015-2019
* g++ 4.8.x - 9.x
* clang 6.x - 9.x
* CMake 3.14 - 3.17.x

### Libraries accepted by our build system
* CUDA 8.0 - 10.x (10.2 currently)
* ITK 4.10.0 - 5.1.0 RC)
* VTK 8.0.0 - 9.0.0
* Qt 5.9.0 - 5.14.2 (pre-built Qt for VS2017 also works with VS2019)
* Eigen 3.2.10 - 3.3.7
* HDF5 1.10.x - 1.12.x
* OpenVR SDK 1.9.15 - 1.11.11

# open_iA 2020.01

Since this version, we report information on the build environment via "Help"->"Build information".

# open_iA 2019.12

The [released installers](https://github.com/3dct/open_iA/releases/tag/2019.12) were built with:
- All released versions: ITK 5.0.1, Astra Toolbox 1.9.9 (git revision 06322245 (built with boost 1.72.0 on Windows / boost 1.58 on Linux Mint), Qt 5.14.0, CMake 3.16.2, HDF5 1.10.6 on Windows / 1.10.5 on Linux (due to build problems there with 1.10.6), eigen 3.3.7, vtk 8.2.0 (OpenGL2 backend, with a minor parallel coordinate chart fix: https://gitlab.kitware.com/vtk/vtk/issues/17441), OpenVR 1.9.15, [ICD OpenCL](https://github.com/KhronosGroup/OpenCL-ICD-Loader)
- Linux version: g++ 5.4.0 (Ubuntu 5.4.0-6ubuntu1~16.04.11), CUDA SDK 8.0
- Windows version: Visual Studio 2019 16.4.2 / Windows SDK 10.0.17763.132 on Windows 10 (version 1909, Build 18363.535), CUDA SDK 10.2

### Typical Build Tools
* Visual Studio 2015-2019 (pre-built Qt for VS2017 also works with VS2019)
* g++ 4.8.x - 9.x
* clang 6.x - 9.x
* CMake 3.8 - 3.16.x

### Libraries accepted by our build system
* CUDA 8.0 - 10.x (10.2 currently)
* ITK 4.10.0 - latest (5.1.0 RC1 currently)
* VTK 8.0.0 - latest (8.2.0 currently)
* Qt 5.9.0 - latest (5.14.0 currently)
* Eigen 3.2.10 - latest (3.3.7 currently)
* HDF5 1.10.x (1.10.6 currently)

# open_iA 2019.07

The [released installers](https://github.com/3dct/open_iA/releases/tag/2019.07) were built with:
- All released versions: ITK 5.0.0, Astra Toolbox git revision 9a58b74 (built with boost 1.70.0 / boost 1.58 on Linux Mint), Qt 5.13.0, CMake 3.15.0, HDF5 1.10.5, eigen 3.3.7
- All "normal" version (without "c" suffix): vtk 8.2.0 (OpenGL2 backend)
- All Linux versions: g++ 5.4.0 (Ubuntu 5.4.0-6ubuntu1~16.04.11), CUDA SDK 8.0
- Compatibility version (with "c" suffix): vtk 8.1.2 (OpenGL backend)
- Windows "normal" version: Visual Studio 2017 15.9.14 on Windows 10, CUDA SDK 10.1
- Windows Compatibility version: Visual Studio 2015 version 14.0.25431.01 Update 3 on Windows 7, CUDA SDK 8.0
- VTK was always built with a minor parallel coordinate chart fix: https://gitlab.kitware.com/vtk/vtk/issues/17441

### Typical Build Operating Systems
* Windows 7-10
* Linux Distributions:
  * Ubuntu 16.04/18.04 LTS
  * Linux Mint 18.1
* Mac OS 10.13 High Sierra / 10.14 Mojave

### Typical Build Tools
* Visual Studio 2015-2017 (preliminary tests with 2019)
* g++ 4.8.x - 9.x
* clang 6.x - 9.x (supported only by current develop branch)
* CMake 3.8 - 3.16.x

### Libraries accepted by our build system
* CUDA 8.0 - 10.x (10.1 currently)
* ITK 4.10.0 - latest (5.0.1 currently)
* VTK 8.0.0 - latest (8.2.0 currently)
* Qt 5.9.0 - latest (5.13.2 currently)
* Eigen 3.2.10 - latest (3.3.7 currently)
* HDF5 1.10.x (1.10.5 currently)

# open_iA 2019.03

The [released installers](https://github.com/3dct/open_iA/releases/tag/2019.03) were built with:

* Windows 10, Visual Studio 2015 (14.0.25431.01 Update 3), CMake 3.13.4, Qt 5.12.1, VTK 8.2.0 (OpenGL2 backend, with a minor parallel coordinate chart fix: https://gitlab.kitware.com/vtk/vtk/issues/17441), ITK 4.13.1, Eigen 3.3.7, HDF 1.10.5, CUDA SDK 8.0, Astra Toolbox master commit 8190865 (built with boost 1.67.0)
* Linux version: Linux Mint 18.1 (glibc 2.23), g++ 5.4.0 (Ubuntu 5.4.0-6ubuntu1~16.04.10), CMake 3.13.4, Qt 5.12.1, VTK 8.2.0 (OpenGL2 backend, with a minor parallel coordinate chart fix: https://gitlab.kitware.com/vtk/vtk/issues/17441), ITK 4.13.1, Eigen 3.2.10, HDF 1.10.5, CUDA SDK 8.0, Astra Toolbox master commit 8190865 (built with boost 1.58.0)

### Typical Build Operating Systems
* Windows 8/10
* Linux Distributions:
  * Ubuntu 16.04/18.04 LTS
  * Linux Mint 18.1
* Mac OS 10.13 High Sierra / 10.14 Mojave

### Typical Build Tools
* Visual Studio 2015-2017 (recommended: 2015)
* g++ 5.4.x - 8.x
* CMake 3.8 - 3.13.x

### Typical Libraries
* CUDA 8.0 - 10.0 (recommended: 8.0)
* ITK 4.9.0 - 4.13.1
* VTK 7.0.0 - 8.2.0
* Qt 5.9.7 - 5.12.1
* Eigen 3.2.10 - 3.3.7 (3.3 branch doesn't seem to work under (older?) gcc versions)
* HDF5 1.10.1-1.10.5


# open_iA 2018.12

The [released installers](https://github.com/3dct/open_iA/releases/tag/2018.12) were built with:
* Windows 10, Visual Studio 2015 (14.0.25431.01 Update 3), CMake 3.13.2, Qt 5.11.2, VTK 8.1.2 (OpenGL2 backend, with a minor parallel coordinate chart fix: https://gitlab.kitware.com/vtk/vtk/issues/17441), ITK 4.13.1, Eigen 3.3.5, HDF 1.10.4, CUDA SDK 8.0, Astra Toolbox master commit 0a72d3f5 (built with boost 1.67.0)
* Linux version: Linux Mint (glibc 2.23), g++ 5.4.0 (Ubuntu 5.4.0-6ubuntu1~16.04.10), CMake 3.13.0, Qt 5.11.2, VTK 8.1.2 (OpenGL2 backend, with a minor parallel coordinate chart fix: https://gitlab.kitware.com/vtk/vtk/issues/17441), ITK 4.13.1, Eigen 3.2.10, HDF 1.10.4, CUDA SDK 8.0, Astra Toolbox master commit 0a72d3f5 (built with boost 1.58.0)

### Typical Build Operating Systems
* Windows 8/10
* Linux Distributions:
  * Ubuntu 16.04 LTS
  * Linux Mint 18.1
  * Debian 7
* Mac OS 10.13 High Sierra / 10.14 Mojave

### Typical Build Tools
* Visual Studio 2015-2017 (recommended: 2015)
* g++ 5.4.x - 8.x
* CMake 3.8 - 3.13.x

### Typical Libraries
* CUDA 8.0 - 10.0 (recommended: 8.0)
* ITK 4.9.0 - 4.13.1
* VTK 7.0.0 - 8.1.2
* Qt 5.9.7 - 5.12.0
* Eigen 3.2.10 - 3.3.7 (3.3 branch doesn't seem to work under (older?) gcc versions)
* HDF5 1.10.1-1.10.4

# open_iA 2018.05

The [released installers](https://github.com/3dct/open_iA/releases/tag/2018.05) were built with:
* Windows version: Windows 10, Visual Studio 2013 (12.0.40629.00 Update 5), CMake 3.11.0, Qt 5.10.1, VTK 8.1.0 (OpenGL backend), ITK 4.13.0, Eigen 3.3.4, HDF5 1.10.2
* Linux version: Debian 7 (glibc 2.13), g++ 4.7.2 (Debian 4.7.2-5), CMake 3.8.1, Qt 5.9.3, VTK 7.1.1, ITK 4.13.0, Eigen 3.2.10, HDF5 1.10.1

### Typical Build Operating Systems
* Windows 7/10
* Linux Distributions:
  * Ubuntu 16.04 LTS
  * Debian 7
* Mac OS 10.13 High Sierra

### Typical Build Tools
* Visual Studio 2013-2017 (recommended: 2015)
* g++ 5.4.x - 7.1.x
* CMake 3.8 - 3.11

### Typical Libraries
* ITK 4.9.0 - 4.13.0
* VTK 7.0.0 - 8.1.0
* Qt 5.9.3 - 5.10.1
* Eigen 3.2.10 - 3.3.4 (3.3 branch doesn't seem to work under gcc)
* HDF5 1.10.1-1.10.2

# open_iA 2017.11

The [released installers](https://github.com/3dct/open_iA/releases/tag/2017.11) were built with:
* Windows version: Windows 10, Visual Studio 2017 (15.4.5), CMake 3.10, Qt 5.9.2, VTK 8.0.1 (OpenGL backend), ITK 4.12.2, Eigen 3.3.4
* Linux version: Debian 7 (glibc 2.13), g++ 4.7.2, CMake 3.8.1, Qt 5.9.3, VTK 8.0.1, ITK 4.12.2, Eigen 3.2.10

### Typical Build Operating Systems
* Windows 7-10
* (Partially) Tested Linux Distributions:
  * Ubuntu 16.04
  * Fedora 25
  * openSUSE Leap 42.1
  * Debian 7
  * Manjaro 17.0.2
* Mac OS 10.13 High Sierra

### Typical Build Tools
* Visual Studio 2013-2017 (recommended: 2015)
* g++ 5.4.x - 7.1.x
* CMake 3.5 - 3.10

### Typical Libraries
* ITK 4.9.0 - 4.12.2
* VTK 7.0.0 - 8.0.1
* Qt 5.3.0 - 5.9.3
* Eigen 3.2.10 - 3.3.4 (3.3 branch doesn't seem to work under gcc)


# open_iA 2017.05

### Typical Operating Systems
* Windows 7-10
* Linux Distributions:
  * Ubuntu 16.04
  * Fedora 25
  * openSUSE Leap 42.1

### Typical Build Tools
* Visual Studio 2013-2017
* g++ 5.4.0 - 6.3.0
* CMake 3.5 - 3.9

### Typical Libraries
* ITK 4.9.0 - 4.11.1
* VTK 7.0.0 - 7.1.1
* Qt 5.3.0 - 5.8.0
* Eigen 3.2.10 - 3.3.3 (3.3 branch doesn't seem to work under gcc)


# open_iA 2016.12

* Windows 7-10
* Linux Distributions:
  * Ubuntu 16.04

### Typical Build Tools
* Visual Studio 2010-2015
* g++ 5.3.0 - 6.3.0
* CMake 3.5 - 3.7

### Libraries
* ITK 4.9.0 - 4.10.1
* VTK 7.0.0 - 7.1.1
* Qt 5.3.0 - 5.6.0
* Eigen 3.2.10 - 3.3.3 (3.3 branch doesn't seem to work under gcc)