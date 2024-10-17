Up to [Build Environment](Building-open_iA).

The easiest way to set up a working build environment for open_iA in an *automated fashion* is through [our superbuild](https://github.com/3dct/open_iA-superbuild).
As we haven't had much opportunity to test our superbuild on macOS, we would be glad to [hear your feedback](https://github.com/3dct/open_iA-superbuild/issues), if you try it!

We currently are building open\_iA occasionally on macOS 14.0 (Sonoma). Please refer to the [Linux build instructions](https://github.com/3dct/open_iA/wiki/Linux-Build) as they should apply here as well, except for:
- Selection of XCode as generator
- We recommend using the pre-built binaries from the Qt project.
- OpenCL will work for open_iA, but not in ITK -> [do not enable `ITK_USE_GPU`, as it leads to build errors](https://github.com/InsightSoftwareConsortium/ITK/issues/3821).
- open_iA also requires OpenMP, which under mac OS requires separate installation, e.g. via homebrew.
    - For installation, run:
    ```
    $ brew install libomp
    ```
    - check which version was installed:
    ```
    $ ls /usr/local/Cellar/libomp
    ```
    Example output:
    ```
    17.0.2
    ```
    Take note of that version (and replace the references to "17.0.2" with the version number you get in the rest of this section, in case you have a different one)
    - Create a link to simplify including omp.h:
    ```
    $ ln -s /usr/local/Cellar/libomp/17.0.2/include/omp.h /usr/local/include/omp.h
    ```
    - You will have to adapt some open_iA configuration in CMake as well:
        - Set `OpenMP_CXX_FLAGS` to `-Xclang -fopenmp`
        - Set `OpenMP_CXX_INCLUDE_DIR` to `/usr/local/include` (you may have to create this variable with type "PATH")
        - Set `OpenMP_libomp_LIBRARY` to `/usr/local/Cellar/libomp/17.0.2/lib/libomp.dylib`
- For the Remote module, you can also install nodejs / npm via homebrew:
    ```
    brew install node
    ```
- For OpenVR and OpenXR, no pre-built binaries are available as far as we know, we therefore haven't yet built the ImNDT / XVRA modules on mac OS so far.
- In previous iterations, the HDF5 library seemed to have trouble building zlib and aec at least through our superbuild; this should be fixed with the [new, more direct way of building hdf5](https://github.com/3dct/open_iA-superbuild/commit/d230fa95ad8a60c3abcc84a7325e8f9d8e333403).
- We also do not support AstraToolbox (CUDA) or AI (onnx runtime).