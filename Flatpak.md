It is basically impossible to build a generic executable for any linux distribution without a framework such as flatpak; nor is it feasible with our time budget to build a separate binary release package for all linux distributions currently in use out there.

Therefore, we provide a flatpak repository for the installation of open_iA under linux. Please see the user manual or community of your distribution on how to install flatpak itself; to install the open_iA flatpak package, enter:
```
$ sudo flatpak install http://flatpak.3dct.at/openia.flatpakref
```
`$` designates the shell prompt, do not enter this; additionally, on non-Ubuntu systems, you might have to use another way than `sudo` to gain administrator privileges, please again, refer to the user manual or community of your distribution!

**Note:** This package does not include modules which rely on CUDA (i.e., the AI and ASTRA modules), since as far as we know there is no way to address CUDA devices from flatpak yet. If you need to run these modules on Linux, please refer to our [Build instructions](https://github.com/3dct/open_iA/wiki/Linux-Build) to build a version for your distribution.

Should you encounter any issues with our flatpak, please [submit an issue](https://github.com/3dct/open_iA/issues)!