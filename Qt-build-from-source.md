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
* Set `QMAKESPEC` environment variable in system settings, `QMAKESPEC=win32-msvc2015`
* Create a new bin directory (Qt-bin-dir, e.g. `C:\Tools\qt\bin-vs2015-5.6.0`)
* Start->All Programs->Visual Studio 2015->Visual Studio Tools->Windows Desktop Command Prompts->VS2015 x64 Native Tools Command Prompt
* Change Directory to Qt-bin-dir, e.g. `cd C:\Tools\qt\bin-vs2015-5.6.0`
* Run `Qt-src-dir\configure -opensource -confirm-license -nomake examples -nomake tests -opengl desktop -mp`.
  For a drastically reduced build size, see the configure script used in the Linux section below (consider the '-skip xyz' entries)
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
* Install build dependencies. On Ubuntu/Debian, execute:
  * `$ sudo apt-get build-dep qt5-default`
  * `$ sudo apt-get install libxcb-xinerama0-dev`
* Find the latest source release archive from https://download.qt.io/official_releases/qt/ (e.g. http://download.qt.io/official_releases/qt/5.9/5.9.3/single/qt-everywhere-opensource-src-5.9.3.tar.xz for release 5.9.3)
* Download archive to e.g. `/workspace/qt` and open terminal there (we use the version 5.9.3 here, adapt that to the actual version you are using)
* Extract: `$ tar xf qt-everywhere-opensource-src-5.9.3.tar.xz`
* `$ mv qt-everywhere-opensource-src-5.9.3 src-5.9.3`
* Remove archive: `$ rm qt-everywhere-opensource-src-5.9.3.tar.xz`
* `$ cd src-5.9.3`
* Create separate bin directory for out-of-source build: `$ cd .. && mkdir bin-5.9.3 && cd bin-5.9.3`
* Configure (make sure to adapt the /dir-to-install-... to the path where you want to install the final build): `$../src-5.9.3/configure -release -opensource -confirm-license -nomake examples -nomake tests -nomake tools -skip qtandroidextras -skip qtconnectivity -skip qtdeclarative -skip qtgamepad -skip qtlocation -skip qtmacextras -skip qtsensors -skip qtserialbus -skip qtserialport -skip qtwebchannel -skip qtwebengine -skip qtwebsockets -skip qtwayland -skip qtvirtualkeyboard -qt-xcb -prefix /dir-to-install-qt-5.9.3`
* Build: you'll typically want to utilize multiple cores. To compile using e.g. 8 threads, use `$ make -j 8`
* Install: `$ make install`
* After you have verified that the build works (by building and running vtk, itk and open\_iA using the install directory), and when you're not planning to re-build that same qt version again, you can conserve space by deleting the `src-5.9.3` directory