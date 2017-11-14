# Windows
## System Requirements:
* [Perl](http://www.activestate.com/activeperl/downloads) (>=5.14)
* [Python](https://www.python.org/downloads/) (>=2.6.x, since recently can also be Python >= 3.x)
* Make sure perl and python binary folders are in your PATH
* make sure the Git\cmd folder occurs in PATH after perl folder.

## Source Options
Two options are availble for getting the source:
* Use source in [single zip file](https://www.qt.io/download-open-source/#section-2) (recommended)
* Use git sources (release branchh from `git clone https://code.qt.io/qt/qt5.git`)
Here we will only describe source zip build:

## Build Steps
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

## Custom build and Visual Studio Add-In
When trying to add a self-built out-of-source-build via Qt5 -> Qt Options in Visual Studio, you will get the message "This qt version uses an unsupported makefile generator (used: , supported MSVC.NET, MSBUILD)".
To fix this:
* Locate the "win32-msvc2015" folder, located in Qt-src-dir/qtbase/mkspecs/
* Copy it to Qt-bin-dir/qtbase/mkspecs/
* Edit the file Qt-bin-dir/qtbase/mkspecs/win32-msvc2015/qmake.conf
* Insert the following line at the end:
```
MAKEFILE_GENERATOR = MSBUILD
```

## Troubleshooting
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


# Linux
* Install build dependencies. On Ubuntu, execute:
  * `$ sudo apt-get build-dep qt5-default`
  * `$ sudo apt-get install libxcb-xinerama0-dev`
* Find the latest source release archive from https://download.qt.io/official_releases/qt/ (e.g. http://download.qt.io/official_releases/qt/5.6/5.6.1-1/single/qt-everywhere-opensource-src-5.6.1-1.tar.xz for release 5.6.1-1)
* Download archive to e.g. `/workspace/qt` and open terminal there (we use the version 5.6.1 here, adapt that to the actual version you are using)
* Extract: `$ tar xf qt-everywhere-opensource-src-5.6.1-1.tar.xz`
* `$ mv qt-everywhere-opensource-src-5.6.1 src-5.6.1`
* Remove archive: `$ rm qt-everywhere-opensource-src-5.6.1-1.tar.xz`
* `$ cd src-5.6.1`
* We don't need webengine: `$ rm -r qtwebengine`
* Create separate bin directory for out-of-source build: `$ cd .. && mkdir bin-5.6.1 && cd bin-5.6.1`
* Configure: `$ ../src-5.6.1/configure -opensource -confirm-license -nomake examples -nomake tests`
* Build: `$ make` (to build in parallel on e.g. 8 cores, use `make -j 8` instead)
* Optionally, to conserve disk space, you can delete some intermediate build files:
  * `$ find . -type d -and -name '.obj' | xargs rm -r`
  * `$ rm qtbase/qmake/*.o`
  * `$ find qtbase/config.tests/ -name '*.o' -delete`
  * `$ find . -type d -name '.pch' | xargs rm -r`
  * That should shrink down the binary directory from ~7.6GB to 1.2GB while still retaining all files needed when using this build for open\_iA. The only downside here is that future builds would be a full build again (but if you e.g. reconfigure it is recommended to build into a new or cleaned out directory anyway).